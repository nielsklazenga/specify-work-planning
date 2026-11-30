# Specify Bystander Application Replacement

## Purpose

The Specify Bystander Application provides functionality that is either unavailable in the core Specify Collections Management System or better implemented outside it. The replacement application will be developed using Laravel, Inertia and React and will become the integration and workflow platform surrounding Specify at the National Herbarium of Victoria (MEL).

---

# Vision

The new application will:

- Support collection management workflows that are difficult or impossible in Specify.
- Provide specialised reporting and label generation.
- Act as an integration layer between Specify and other RBGV systems.
- Replace database triggers and stored procedures with an event-driven architecture.
- Provide foundations for future biodiversity data services and APIs.

---

# Scope

## 1. Label and Document Generation

### 1.1 Duplicate Labels

Generate PDF labels for specimens requiring multiple copies.

**Outputs**

- Duplicate label (4 per page)
- Duplicate label (2 per page)

**Technology**

- TCPDF

**Reason for external implementation**

Specify cannot print multiple labels based on a quantity field in a Collection Object.

---

### 1.2 Thermal Label Printing

Generate and print Zebra printer labels using ZPL.

**Outputs**

- Barcode labels
- Multisheet labels
- Spirit jar labels
- Determination slips

**Technology**

- Custom ZPL templates
- Labelary API (preview generation)
- Zebra Browser Print

**Reason for external implementation**

Specify's PDF-based printing workflow produces poor-quality output on thermal label printers.

---

### 1.3 Transaction Documentation

Generate loan, exchange and shipping paperwork.

**Outputs**

- Loan paperwork
- Loan preparation lists
- Loan conditions
- Exchange paperwork
- Exchange preparation lists
- Non-MEL loan paperwork
- Envelopes
- Parcel labels

**Technology**

- TCPDF

**Reason for external implementation**

Provides greater flexibility and consolidates transaction-related reporting outside Specify.

---

## 2. Collection Operations

### 2.1 MEL Number Management

Assign MEL catalogue number blocks to staff and external users.

**Functions**

- Number allocation
- Number tracking
- Usage monitoring

**Business value**

Maintains accountability and traceability of catalogue number assignment.

---

### 2.2 Record Set Management

Manage Specify Record Sets from barcode lists.

**Functions**

- Create Record Sets
- Delete Record Sets (permission controlled)
- Record Set dashboard
- Direct navigation via Record Set URLs

**Future enhancement**

Expand to a full Record Set Manager when single sign-on is available.

---

## 3. Loans and Exchanges

### 3.1 Outgoing Loan Management

Modules:

- Loan Finder
- Loan Returner
- Messy Loan Sorter

**Business value**

Supports herbarium-specific loan workflows, including partial returns and mixed-return shipments.

---

### 3.2 Incoming Loan Management

Equivalent functionality for non-MEL loans.

**Goal**

Consolidate all transaction workflows into a common framework.

---

### 3.3 Exchange Data Export

Generate specimen data exports accompanying exchanged specimens.

**Source**

Uses AVH/IPT publication logic with exchange-specific filtering.

---

## 4. Data Quality and Validation

### 4.1 Fancy Quality Control Machine (FQCM)

Perform automated biodiversity collection data quality checks.

**Current checks**

- Curation consistency
- Temporal consistency
- Missing related records

**Future checks**

- TDWG Biodiversity Data Quality (BDQ) validations
- Minimum Information about a Digital Specimen (MIDS) completeness measures
- Spatial quality tests

**Future architecture**

Validation results will be recorded incrementally through the Event System rather than generated retrospectively.

---

## 5. DNA Data Import

Import DNA-related data via spreadsheets.

**Functions**

- DNA sequence import
- GenBank accession import
- Material Sample creation

**Status**

Requirements to be reviewed with users before implementation.

---

## 6. Damage and Destructive Sampling Management

Import specimen damage assessments and destructive sampling records.

**Future improvements**

- Continue managing conservation records
- Migrate destructive sampling management to Material Samples where appropriate
- Improve linkage with Loans and Preparations

---

## 7. Event Processing Platform

### Strategic Capability

The Event System is the most significant new architectural component.

**Purpose**

Replace database triggers and stored procedures with a maintainable event-driven framework.

**Data source**

- SpAuditLog
- SpAuditLogField

**Initial use cases**

- Storage location assignment
- Label cheat-field maintenance
- Type-status generation
- Determination qualifier generation
- Collection transfer workflows
- GeoCoordDetail updates
- Data quality monitoring

**Future use**

Provide a platform for workflow automation throughout the Collections Management System.

---

## 8. Integration Services

### 8.1 Custom API

Provide APIs for downstream systems.

**Consumers**

- RBGV Image Portal
- Canto DAMS
- Other future systems

**Functions**

- Taxonomic backbone publication
- Classification synchronisation
- Specimen metadata publication
- Image-specimen synchronisation

---

## 9. Security and Identity

### Single Sign-On

Provide authentication through Microsoft Entra ID.

**Technology**

- Laravel Socialite
- Microsoft Entra ID
- Spatie Laravel Permission

**Benefits**

- Centralised authentication
- Role-based authorisation
- Support for future editing functions

---

# Out of Scope

The following functionality will move to other systems or be retired.

| Function | Disposition |
|-----------|------------|
| Standard specimen labels | Managed by Specify |
| Attachment metadata | Managed by the RBGV Image Portal |
| UTM/AMG/MGA conversion | Moved to the Geo API |
| MEL Census | Candidate for retirement |

---

# Future Opportunities

The following capabilities are desirable but not required for the initial replacement project.

## IPT Replacement

**Objectives**

- Faster AVH dataset publication
- PostgreSQL-compatible exports
- Cursor-based export processing
- Reduced publication times

**Priority**

Low

---

## Victorian Conservation Seed Bank

**Objectives**

- Germination test management
- Conservation datasets
- Seed and fungal culture management
- Separate database architecture where required

**Priority**

Low

---

# Suggested Delivery Phases

| Phase | Deliverables |
|---------|-------------|
| Phase 1 | Single Sign-On, MEL Number Management, Record Set Management, Duplicate Labels |
| Phase 2 | Thermal Label Printing, Transaction Documentation |
| Phase 3 | Loan Management, Non-MEL Loans, Exchange Data Export |
| Phase 4 | Event System |
| Phase 5 | FQCM and Data Quality Framework |
| Phase 6 | Custom API |
| Phase 7 | DNA Import and Damage Reporting |
| Future | IPT Replacement, Victorian Conservation Seed Bank, Additional Integrations |

---

# Potential Epics

The following areas are likely to become major project epics:

1. Label and Document Generation
2. Loan and Exchange Management
3. Event Processing Platform
4. Data Quality Framework
5. Integration APIs
6. Authentication and Authorisation
7. Collection Operations
8. DNA and Conservation Data Management

Each epic should subsequently be defined with:

- Business value
- Stakeholders
- Dependencies
- Priority
- Risks
- Success criteria
- Acceptance criteria
- Estimated effort