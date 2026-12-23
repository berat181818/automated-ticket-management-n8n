
# System Architecture

## 1. Overview

The Automated Ticket Management System consists of two independent n8n workflows connected through a shared persistent data table.

The system separates operational ticket processing from analytical reporting.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A[Customer Form] --> B[Input Normalization]
    B --> C{Input Validation}
    C -->|Invalid| D[Validation Error]
    C -->|Valid| E[Categorization]
    E --> F[Prioritization]
    F --> G[Department Routing]
    G --> H[Ticket ID Generation]
    H --> I{Duplicate Detection}
    I -->|Duplicate| J[Duplicate Feedback]
    I -->|New Request| K[Ticket Storage]
    K --> L[(Data Table)]
    K --> M[Customer Confirmation]
    I -. Technical Error .-> N[Technical Error Feedback]
    K -. Technical Error .-> N
    O[Reporting Webhook] --> P[Retrieve Tickets]
    L --> P
    P --> Q[KPI Calculation]
    Q --> R[HTML Generation]
    R --> S[Management Dashboard]
```

## 3. Ticket Management Workflow

### 3.1 Input Collection

Customer requests are submitted through an n8n form containing the following fields:

- Customer name
- Email address
- Subject
- Message

The submission timestamp is recorded automatically.

### 3.2 Input Validation

The workflow checks whether the submitted request meets the defined validation requirements.

Invalid requests are rejected and a dynamic error message informs the customer about incorrect or missing input.

### 3.3 Categorization

Requests are classified using predefined keywords and rule-based decision logic.

The available categories are:

- IT-Support
- Vertrieb
- Verwaltung
- Unklar

Ambiguous or unrecognized requests are assigned to the category Unklar and require manual review.

### 3.4 Prioritization

Requests are assigned one of three priority levels:

- HOCH
- MITTEL
- NIEDRIG

Priority assignment considers the content of the customer request according to predefined rules.

### 3.5 Department Routing

A Switch node routes tickets to the responsible department based on the assigned category.

Clearly categorized requests receive the processing status OFFEN.

Unclear requests receive the status MANUELLE_PRUEFUNG.

### 3.6 Ticket ID Generation

Ticket identifiers are generated using the n8n execution ID.

Example:

TKT-31

This approach provides distinct ticket identifiers within the n8n instance without requiring a separate numbering service.

Ticket IDs are not necessarily consecutive because rejected requests, duplicates and other workflow executions can consume execution IDs.

### 3.7 Duplicate Detection

Before storage, the workflow checks whether a matching request has already been submitted within the previous ten minutes.

The matching criteria include:

- Email address
- Subject
- Message
- Submission time window

If a duplicate is detected, the existing ticket ID is returned and no additional ticket is created.

### 3.8 Persistent Storage

Accepted and non-duplicate requests are stored in the shared n8n data table Kundenanfragen.

Docker volume persistence allows stored information to remain available after container restarts.

### 3.9 Error Handling

The workflow handles three main error scenarios:

- Invalid customer input
- Duplicate submissions
- Technical errors during data access or storage

Dedicated feedback pages inform customers without exposing internal technical error details.

### 3.10 Customer Feedback

Customers receive an appropriate response after submitting their request.

The response pages include navigation links that allow customers to return to the ticket creation form.

## 4. Reporting Workflow

The reporting workflow consists of five main processing steps.

### 4.1 Webhook Trigger

An HTTP GET request initiates the reporting workflow.

### 4.2 Ticket Retrieval

All stored tickets are retrieved from the shared data table.

### 4.3 KPI Calculation

A JavaScript Code node aggregates the records and calculates:

- Total tickets
- Open tickets
- Tickets requiring manual review
- Ticket distribution by category
- Ticket distribution by priority
- Percentage of high-priority tickets

The calculation also handles an empty data set.

### 4.4 HTML Generation

A second JavaScript Code node generates an HTML dashboard using the aggregated KPI data.

CSS is used for layout, formatting and bar chart visualization.

### 4.5 Dashboard Response

A Respond to Webhook node returns the generated HTML to the browser.

The dashboard is recalculated whenever the reporting URL is requested.

## 5. Design Decisions

### Separation of Concerns

Ticket processing and reporting are implemented as separate workflows.

This improves maintainability and allows changes to the reporting logic without modifying the customer-facing ticket workflow.

### Rule-Based Automation

Predefined rules provide deterministic behavior and make classification decisions easier to understand and test.

### Persistent Data Storage

n8n Data Tables were selected to avoid the complexity of operating an additional external database for this prototype.

### Local Deployment

Docker provides an isolated local execution environment and persistent storage.

## 6. Security and Limitations

The current implementation is a locally hosted prototype.

The reporting dashboard does not contain personal customer data, but access is not protected by a dedicated authentication mechanism.

Further security measures, concurrency testing and operational monitoring would be required before production deployment.

## 7. Workflow Screenshots

### Ticket Management Workflow

![Ticket Management Workflow](../screenshots/ticket-workflow.png)

### Reporting Workflow

![Reporting Workflow](../screenshots/reporting-workflow.png)
