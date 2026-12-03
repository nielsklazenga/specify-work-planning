# Specify Companion Application Rebuild

## Background

The Specify Companion Application replaces a legacy application that has supported collection management workflows at the National Herbarium of Victoria (MEL) since 2011.

The original intention was that much of this functionality would eventually be incorporated into Specify. While some workflows have since moved into Specify, experience has shown that a number of collection management, reporting, integration and automation requirements are better implemented outside the core Collections Management System.

The scope of these requirements has continued to grow rather than diminish. The Companion Application should therefore be viewed as a long-term component of the MEL collections-management ecosystem rather than a temporary workaround for limitations in Specify.

## Purpose

The Specify Companion Application extends the capabilities of the Specify Collections Management System through workflow support, document generation, integration services, data quality management, and event-driven automation.

---

## Vision

The new application will:

- Support collection management workflows that are difficult or impossible in Specify.
- Provide specialised reporting and label generation.
- Act as an integration layer between Specify and other RBGV systems.
- Replace database triggers and stored procedures with an event-driven architecture.
- Provide foundations for future biodiversity data services and APIs.

---

## Scope

### Labels and Reports

#### Duplicate Labels

Generate PDF labels for specimens requiring multiple copies.

**Outputs**

- Duplicate label (4 per page)
- Duplicate label (2 per page)

**Technology**

- TCPDF

**Reason for external implementation**

Specify cannot print multiple labels based on a quantity field in a Collection Object.

---

#### Thermal Label Printing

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

#### Transaction Documentation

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

### Infrastructure

#### MEL Number Management

Assign MEL catalogue number blocks to staff and external users.

**Functions**

- Number allocation
- Number tracking
- Usage monitoring

**Business value**

Maintains accountability and traceability of catalogue number assignment.

---

#### Record Set Management

Manage Specify Record Sets from barcode lists.

**Functions**

- Create Record Sets
- Delete Record Sets (permission controlled)
- Record Set dashboard
- Direct navigation via Record Set URLs

**Future enhancement**

- Expand to a full Record Set Manager when single sign-on is available
- Introduce user-facing Record Set Dashboards
- Support self-service Record Set management
- Distinguish between user-managed and system-managed Record Sets

---

### Data Quality and Validation

#### Fancy Quality Control Machine (FQCM)

The Fancy Quality Control Machine (FQCM) provides data quality monitoring, workflow monitoring and exception reporting.

The Event Processing Platform will allow quality issues and workflow exceptions to be recorded when they occur rather than discovered retrospectively through periodic checks.

**Current checks**

- Curation consistency
- Temporal consistency
- Missing related records

**Future checks**

- TDWG Biodiversity Data Quality (BDQ) validations
- Minimum Information about a Digital Specimen (MIDS) completeness measures
- Spatial quality tests
- Workflow exception monitoring
- User notifications
- Escalation workflows
- Operational dashboards

**Future architecture**

Validation results will be recorded incrementally through the Event System rather than generated retrospectively.

---

### Loans and Exchange

#### Outgoing Loan Management

Modules:

- Loan Finder
- Loan Returner
- Messy Loan Sorter

**Business value**

Supports herbarium-specific loan workflows, including partial returns and mixed-return shipments.

---

#### Incoming Loan Management

Equivalent functionality for non-MEL loans.

**Goal**

Consolidate all transaction workflows into a common framework.

---

#### Exchange Data Export

Generate specimen data exports accompanying exchanged specimens.

**Source**

Uses AVH/IPT publication logic with exchange-specific filtering.

---

### Collection Operations

#### Integrated Pest Management (IPM)

IPM remains within the existing conservation framework.

Recent versions of Specify allow Conservation Description records to join directly to Preparations..

Existing spreadsheet-based import workflows should be reviewed.

---

#### Destructive Sampling

Material Sample provides a more natural location for Destructive Sampling in the improved Specify data model.

Locating Destructive Sampling within Material Sample:
- Places it within the Preparation hierarchy
- Improves visibility within the system
- Creates clearer relationships with Loans
- Creates clearer relationships with DNA Sequences

Existing spreadsheet-based import workflows should be reviewed.

---

### DNA Sequence Metadata

Current functionality includes:

- Creation of DNASequence and DNASequenceRun records from spreadsheet data
- Linking DNA Sequences and associated identifiers to specimen records

The current implementation should be reviewed in light of changes to the Specify data model and potential changes in requirements since the functionality was originally developed.

---

### Security and Identity

#### Single Sign-On

Single Sign-On will provide a common identity across the Companion Application, Specify, the Image Portal and future systems using Microsoft Entra ID.

**Technology**

- Laravel Socialite
- Microsoft Entra ID
- Spatie Laravel Permission

**Benefits**

- Centralised authentication
- Role-based authorisation
- Support for future editing functions

---

### Event Processing Platform

#### Strategic Capability

The Event System is the most significant new architectural component.

**Purpose**

Replace trigger- and scheduler-based workflows with an audit-log-driven processing framework.

The Event Processing Platform will use Specify audit log records as the source of truth for workflow automation and integration.

**Data source**

- SpAuditLog
- SpAuditLogField

**Current use cases**

- Storage assignment
- Label cheat-field maintenance
  - Type status string
  - Determination qualifier string
  - Mixed sheet string
- Collection synchronisation
  - Incoming Exchange
  - Victorian Reference Set
  - Victorian Conservation Seed Bank

**Future use**

- Data quality monitoring (FQCM)
- User notifications
- Exception reporting
- Integration services
- Additional collection workflows
- Further workflow automation and remediation

---

### Integration Services

#### Custom API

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

## Out of Scope

The following functionality will move to other systems or be retired.

| Function | Disposition |
|-----------|------------|
| Standard specimen labels | Managed by Specify |
| Attachment metadata | Managed by the RBGV Image Portal |
| UTM/AMG/MGA conversion | Moved to the Geo API |
| MEL Census | Candidate for retirement |

---

## Future Opportunities

The following capabilities are desirable but not required for the initial replacement project.

### IPT Replacement

**Objectives**

- Faster AVH dataset publication
- PostgreSQL-compatible exports
- Cursor-based export processing
- Reduced publication times

**Priority**

Low

---

### Victorian Conservation Seed Bank

**Objectives**

- Germination test management
- Conservation datasets
- Seed and fungal culture management
- Separate database architecture where required

**Priority**

Low

---

## Suggested Delivery Phases

| Priority | Objective | Deliverables |
|----------|-----------|-------------|
| P1 | Replace critical operational functions | Single Sign-On, MEL Number Management, Record Set Management, Duplicate Labels, Thermal Label Printing, Transaction Documentation |
| P2 | Consolidate transaction workflows | Loan Management, Incoming Loan Management (Non-MEL Loans), Exchange Data Export |
| P3 | Establish the automation platform | Event Processing Platform |
| P4 | Improve data quality | FQCM and Data Quality Framework |
| P5 | Expand integration capabilities | Custom API |
| P6 | Support specialist collection workflows | DNA Import, Damage and Destructive Sampling Management |
| Future | Additional strategic initiatives | IPT Replacement, Victorian Conservation Seed Bank, Additional Integrations |
---

## Prioritisation

The primary objective of this project is to replace the legacy Specify Companion Application running on unsupported infrastructure while maintaining business continuity.

Priorities are therefore based on operational dependency and the ability to decommission the legacy application, rather than solely on strategic value.

| Priority | Capability | Rationale |
|-----------|-----------|-----------|
| P1 | Authentication and Authorisation | Foundation for all user-facing functionality. |
| P1 | Duplicate Labels | Existing operational dependency. |
| P1 | Thermal Label Printing | Existing operational dependency. |
| P1 | Transaction Documentation | Existing operational dependency. |
| P1 | MEL Number Management | Core collection management workflow. |
| P1 | Record Set Management | Existing operational dependency. |
| P2 | Loan Management | Important workflow that can coexist with the legacy application during transition. |
| P2 | Incoming Loans | Important workflow that can coexist with the legacy application during transition. |
| P2 | Exchange Data Export | Supports existing specimen exchange workflows. |
| P3 | Event Processing Platform | Strategic architectural capability. |
| P3 | Data Quality Framework (FQCM) | Builds on the Event Processing Platform. |
| P4 | Custom API | Strategic integration capability. |
| P4 | DNA Data Import | User-facing enhancement. |
| P4 | Damage and Destructive Sampling Management | User-facing enhancement. |
| Future | IPT Replacement | Separate strategic initiative. |
| Future | Victorian Conservation Seed Bank | Separate strategic initiative. |

## Potential Epics

The following areas are likely to become major project epics:

1. Label and Document Generation
2. Loan and Exchange Management
3. Event Processing Platform
4. Data Quality Framework
5. Integration APIs
6. Authentication and Authorisation
7. Collection Operations
8. DNA Metadata Management