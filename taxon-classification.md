# Taxon Classification in Specify

## Overview

Specify stores its taxon classification as an adjacency list in the `taxon` table, using `ParentID` to reference the parent taxon.

This document describes two complementary approaches to querying the hierarchy:

1. **Materialized paths** for retrieving descendants of a taxon, including collection objects belonging to that taxon and its descendants.
2. **Recursive Common Table Expressions (CTEs)** for generating a flattened  classification with separate fields for kingdom, phylum, class, order, family, genus, etc.

The flattened classification is stored in an auxiliary table and refreshed using a stored procedure.

The implementation uses MariaDB and has been tested against a Specify database containing approximately 175,000 `taxon` records.

## Database organisation

Custom database objects are kept in a separate database rather than added to the Specify database.

For example:

| Database | Purpose |
|---|---|
| `melisr` | Specify collection-management database |
| `specify_aux` | Auxiliary tables and stored procedures |

The Specify Companion application can configure these using `specifySchema` and `auxiliarySchema`.

In MariaDB, schemas and databases are equivalent. When Specify migrates to PostgreSQL, these can become separate schemas within the same database.

## Materialized taxon paths

### Creating the paths

The `Text10` field in the Specify `taxon` table stores a materialized path consisting of TaxonIDs.

Each TaxonID is enclosed in periods, resulting in paths such as:

```text
.1..208559..70582..70583..244364..244366..209429.
```

The double separators distinguish complete TaxonIDs and allow prefix matching without accidentally matching partial identifiers.

```sql
start transaction;

update taxon
set Text10 = null
where (AcceptedID is null or AcceptedID = TaxonID);

with recursive cte as (
    select
        t.TaxonID,
        t.ParentID,
        t.FullName,
        concat('.', cast(t.TaxonID as varchar(255)), '.') as path
    from taxon t
    where t.ParentID is null

    union

    select
        t.TaxonID,
        t.ParentID,
        t.FullName,
        concat(c.path, '.', t.TaxonID, '.')
    from taxon t
    join cte c on t.ParentID = c.TaxonID
)
update taxon t
join cte c on t.TaxonID = c.TaxonID
set t.Text10 = c.path;

commit;
```

Add an index:

```sql
alter table taxon
add index taxon_path_index (Text10);
```

A complete rebuild of approximately 175,000 taxon records takes around 11 seconds.

### Maintenance

Because the paths contain TaxonIDs rather than taxon names, nomenclatural changes do not affect them.

Only structural changes require updating the paths:

- Creating a taxon requires constructing its path from its parent's path.
- Moving a taxon requires updating its path and those of its descendants.

Individual updates take milliseconds. A complete rebuild is also sufficiently fast to be practical.

### Querying with materialized paths

The materialized path can be used to query both descendants and ancestors of a taxon. Depending on the purpose of the query, the taxon itself can either be included or excluded.

The double-dot notation allows these distinctions to be made using simple `LIKE` expressions.

#### Descendants

To retrieve all descendants of a taxon, excluding the taxon itself:

```sql
select t.TaxonID, t.FullName
from taxon t
where t.Text10 like '.1..208559..70582..70583..244364..244366..209429..244371..244372..209437..104246..104251..104271..%';
```

The additional period before `%` ensures that the path must continue beyond the selected taxon.

To include the taxon itself:

```sql
select t.TaxonID, t.FullName
from taxon t
where t.Text10 like '.1..208559..70582..70583..244364..244366..209429..244371..244372..209437..104246..104251..104271.%';
```

Removing the additional period allows the selected taxon's path to match as well.

Both queries can use the index on `Text10`.

#### Ancestors

To retrieve all ancestors of a taxon, excluding the taxon itself:

```sql
select t.TaxonID, t.FullName
from taxon t
where '.1..208559..70582..70583..244364..244366..209429..244371..244372..209437..115401..115540..116213..117181.'
    like concat(t.Text10, '.%')
order by length(t.Text10);
```

The additional period after `Text10` requires the supplied path to continue beyond the ancestor's path.

To include the taxon itself:

```sql
select t.TaxonID, t.FullName
from taxon t
where '.1..208559..70582..70583..244364..244366..209429..244371..244372..209437..115401..115540..116213..117181.'
    like concat(t.Text10, '%')
order by length(t.Text10);
```

Removing the additional period allows the selected taxon to match as well.

Unlike the descendant queries, these queries cannot efficiently use the index on `Text10`, because the indexed column is part of the expression on the right-hand side of `LIKE`.

#### Querying collection objects

Retrieve the materialized path for the required taxon:

```sql
select t.Text10
from taxon t
where t.FullName = 'Acacia'; 

-- .1..208559..70582..70583..244364..244366..209429..244371..244372..209437..104246..104251..104271.
```

Then use the path to retrieve collection objects:

```sql
select
    co.CatalogNumber,
    t.FullName,
    l.LocalityName
from taxon t
join determination d
    on t.TaxonID = d.TaxonID
join collectionobject co
    on d.CollectionObjectID = co.CollectionObjectID
join collectingevent ce
    on co.CollectingEventID = ce.CollectingEventID
join locality l
    on ce.LocalityID = l.LocalityID
where t.Text10 like
    '.1..208559..70582..70583..244364..244366..209429..244371..244372..209437..104246..104251..104271.%';
```

The prefix comparison includes the selected taxon itself and all its descendants.

In testing, this query returned approximately 53,000 collection records in 6 seconds.

#### Querying higher classification

The materialized path can also be used to retrieve the ancestors of a taxon.

```sql
select Text10
from taxon
where FullName = 'Eucalyptus regnans'; 

-- .1..208559..70582..70583..244364..244366..209429..244371..244372..209437..115401..115540..116213..117181.
```

```sql
select
    t.TaxonID,
    t2.Name as Rank,
    t.FullName
from taxon t
join taxontreedefitem t2
    on t.TaxonTreeDefItemID = t2.TaxonTreeDefItemID
where
    '.1..208559..70582..70583..244364..244366..209429..244371..244372..209437..115401..115540..116213..117181.'
    like concat(t.Text10, '.%')
order by length(t.Text10);
```

This returns the higher classification, excluding the taxon itself, ordered from the root towards the immediate parent.

## Flattened higher classification

For applications that need separate classification fields, a recursive CTE provides a particularly efficient solution.

Rather than traversing upwards from each taxon and aggregating its ancestors, the CTE traverses downwards from the roots.

Each taxon inherits its parent's classification and updates the field corresponding to its own rank.

This avoids both multiple self-joins and aggregation using `GROUP BY`.

### Create the classification table

The classification is stored in the auxiliary database.

```sql
create database if not exists specify_aux;
```

```sql
create table specify_aux.higher_classification as
with recursive classification as (
    select
        t.TaxonID,
        t.ParentID,
        t.FullName,
        cast(null as char(4096)) as higher_classification,
        cast(if(tdi.Name = 'Kingdom', t.FullName, null) as char(255)) as kingdom,
        cast(if(tdi.Name = 'Phylum', t.FullName, null) as char(255)) as phylum,
        cast(if(tdi.Name = 'Class', t.FullName, null) as char(255)) as class,
        cast(if(tdi.Name = 'Order', t.FullName, null) as char(255)) as `order`,
        cast(if(tdi.Name = 'Family', t.FullName, null) as char(255)) as family,
        cast(if(tdi.Name = 'Genus', t.FullName, null) as char(255)) as genus
    from melisr.taxon t
    join melisr.taxontreedefitem tdi
        on t.TaxonTreeDefItemID = tdi.TaxonTreeDefItemID
    where t.ParentID is null

    union all

    select
        t.TaxonID,
        t.ParentID,
        t.FullName,
        concat_ws(' / ', c.higher_classification, c.FullName),
        if(tdi.Name = 'Kingdom', t.FullName, c.kingdom),
        if(tdi.Name = 'Phylum', t.FullName, c.phylum),
        if(tdi.Name = 'Class', t.FullName, c.class),
        if(tdi.Name = 'Order', t.FullName, c.`order`),
        if(tdi.Name = 'Family', t.FullName, c.family),
        if(tdi.Name = 'Genus', t.FullName, c.genus)
    from melisr.taxon t
    join classification c
        on t.ParentID = c.TaxonID
    join melisr.taxontreedefitem tdi
        on t.TaxonTreeDefItemID = tdi.TaxonTreeDefItemID
    where t.AcceptedID is null or t.AcceptedID = t.TaxonID
)
select
    TaxonID as id,
    FullName as scientific_name,
    kingdom,
    phylum,
    class,
    `order`,
    family,
    genus,
    higher_classification
from classification;
```

The `CHAR(255)` casts are necessary because MariaDB determines the column types of a recursive CTE from its initial query.

### Add indexes

```sql
alter table specify_aux.higher_classification
    add primary key (id),
    add index idx_kingdom (kingdom),
    add index idx_phylum (phylum),
    add index idx_class (`class`),
    add index idx_order (`order`),
    add index idx_family (family),
    add index idx_genus (genus);
```

### Create the refresh procedure

The classification table can be refreshed without recreating its structure or indexes.

```sql
delimiter //

create or replace procedure specify_aux.refresh_higher_classification()
begin
    start transaction;

    delete from specify_aux.higher_classification;

    insert into specify_aux.higher_classification
    with recursive classification as (
        select
            t.TaxonID,
            t.ParentID,
            t.FullName,
            cast(null as char(4096)) as higher_classification,
            cast(if(tdi.Name = 'Kingdom', t.FullName, null) as char(255)) as kingdom,
            cast(if(tdi.Name = 'Phylum', t.FullName, null) as char(255)) as phylum,
            cast(if(tdi.Name = 'Class', t.FullName, null) as char(255)) as class,
            cast(if(tdi.Name = 'Order', t.FullName, null) as char(255)) as `order`,
            cast(if(tdi.Name = 'Family', t.FullName, null) as char(255)) as family,
            cast(if(tdi.Name = 'Genus', t.FullName, null) as char(255)) as genus
        from melisr.taxon t
        join melisr.taxontreedefitem tdi
            on t.TaxonTreeDefItemID = tdi.TaxonTreeDefItemID
        where t.ParentID is null

        union all

        select
            t.TaxonID,
            t.ParentID,
            t.FullName,
            concat_ws(' / ', c.higher_classification, c.FullName),
            if(tdi.Name = 'Kingdom', t.FullName, c.kingdom),
            if(tdi.Name = 'Phylum', t.FullName, c.phylum),
            if(tdi.Name = 'Class', t.FullName, c.class),
            if(tdi.Name = 'Order', t.FullName, c.`order`),
            if(tdi.Name = 'Family', t.FullName, c.family),
            if(tdi.Name = 'Genus', t.FullName, c.genus)
        from melisr.taxon t
        join classification c
            on t.ParentID = c.TaxonID
        join melisr.taxontreedefitem tdi
            on t.TaxonTreeDefItemID = tdi.TaxonTreeDefItemID
        where t.AcceptedID is null or t.AcceptedID = t.TaxonID
    )
    select
        TaxonID as id,
        FullName as scientific_name,
        kingdom,
        phylum,
        class,
        `order`,
        family,
        genus,
        higher_classification
    from classification;

    commit;
end //

delimiter ;
```

The refresh uses `DELETE` rather than `TRUNCATE` so that the operation can run within a transaction.

### Refresh the classification

```sql
call specify_aux.refresh_higher_classification();
```

### Query the classification

For example, retrieve all taxa belonging to Myrtaceae:

```sql
select *
from specify_aux.higher_classification
where family = 'Myrtaceae';
```

Or join the classification to the Specify taxon table:

```sql
select
    t.TaxonID as id,
    t.FullName as scientific_name,
    t.Author as scientific_name_authorship, 
    c.kingdom,
    c.phylum,
    c.class,
    c.`order`,
    c.family,
    c.genus,
    c.higher_classification
from melisr.taxon t
join specify_aux.higher_classification c
    on t.TaxonID = c.TaxonID;
```

## Performance

The following performance figures were observed during development.

| Operation | Result |
|---|---|
| Rebuild materialized paths | 175,000 records in approximately 11 seconds |
| Query collection objects for Acacia | 53,000 records in approximately 6 seconds |
| Generate flattened classification using recursive CTE | 175,000 records in approximately 650 ms |
| Create classification table and primary key | Less than 1 second |
| Refresh indexed classification table using stored procedure | Approximately 4.5 seconds |

These results demonstrate that recursive CTEs can efficiently generate flattened classifications directly in MariaDB.

## Integration with Specify Companion

The auxiliary database provides a place for custom database objects without modifying Specify's application schema.

Specify Companion can manage:

- Creation and migration of auxiliary tables.
- Creation and updating of stored procedures.
- Refreshing derived classification data.
- Access to the resulting tables from application code.

The database names should be configurable, allowing the same implementation to be used with different Specify installations.

When Specify migrates to PostgreSQL, the flattened classification table and its refresh procedure could be replaced by a native materialized view.

The underlying recursive CTE and the separation between Specify's data and Companion's auxiliary objects can be retained.