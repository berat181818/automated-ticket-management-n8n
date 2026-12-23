
# Automated Ticket Management & KPI Reporting System

An automated ticket management system built with n8n and Docker, designed to streamline customer request processing and provide dynamic KPI reporting through a management dashboard.

## Project Overview

Manually processing customer requests can be time-consuming and may result in inconsistent categorization, incorrect prioritization, duplicate tickets and unnecessary administrative effort.

This project demonstrates how rule-based workflow automation can improve the processing of customer requests by automating validation, classification, prioritization, routing and data storage.

A separate reporting workflow aggregates stored ticket data and provides an up-to-date overview of relevant operational KPIs.

## Key Features

- Automated customer request processing
- Input validation and dynamic error messages
- Rule-based ticket categorization
- Automatic priority assignment
- Department-based routing
- Unique ticket ID generation within the n8n instance
- Persistent ticket storage
- Time-based duplicate detection
- Technical error handling
- User-friendly confirmation and error pages
- Dynamic management dashboard
- Automated KPI calculation

## Technology Stack

| Technology | Purpose |
|------------|---------|
| n8n | Workflow automation |
| Docker | Containerized deployment |
| JavaScript | Business logic and data aggregation |
| HTML | Dashboard and feedback pages |
| CSS | User interface styling |
| JSON | Structured data and workflow exchange |
| n8n Data Tables | Persistent ticket storage |
| Webhooks | Browser-based reporting access |
| GitHub | Project documentation and version control |

## System Architecture

The system consists of two independent workflows that share a common data table.

### 1. Ticket Management Workflow

The ticket management workflow handles customer requests from initial submission to persistent storage.

Processing steps:

1. Customer form submission
2. Input validation
3. Ticket categorization
4. Priority assignment
5. Department-based routing
6. Ticket ID generation and duplicate detection
7. Persistent data storage
8. Customer confirmation

Invalid requests, duplicate submissions and technical errors are handled through dedicated workflow branches.

![Ticket Management Workflow](screenshots/ticket-workflow.png)

### 2. Reporting Workflow

The reporting workflow retrieves stored tickets, calculates operational KPIs and generates a dynamic HTML dashboard.

Processing steps:

1. HTTP GET request
2. Retrieval of stored tickets
3. Data aggregation
4. KPI calculation
5. HTML dashboard generation
6. Webhook response

![Reporting Workflow](screenshots/reporting-workflow.png)

For additional information, see the [Architecture Documentation](docs/architecture.md).

## Ticket Categorization

Customer requests are automatically assigned to one of the following categories:

| Category | Responsible Department |
|----------|------------------------|
| IT-Support | Technical Support |
| Vertrieb | Sales |
| Verwaltung | Administration |
| Unklar | Customer Service / Manual Review |

Requests that cannot be clearly categorized are forwarded for manual review.

## Ticket Prioritization

Tickets are assigned one of three priority levels:

| Priority | Description |
|----------|-------------|
| HOCH | Urgent or high-priority requests |
| MITTEL | Standard customer requests |
| NIEDRIG | Low-priority or non-urgent requests |

Categorization and prioritization are based on predefined rules and keywords.

## Data Storage

Accepted tickets are stored persistently using n8n Data Tables.

Each ticket includes information such as:

- Ticket ID
- Customer name
- Email address
- Subject
- Message
- Submission date
- Category
- Priority
- Responsible department
- Processing status

Invalid requests and detected duplicates are not stored as new tickets.

For the complete data model, see the [Data Schema](docs/data-schema.md).

## Screenshots

### Customer Request Form

![Customer Request Form](screenshots/ticket-form.png)

### Successful Ticket Submission

![Ticket Confirmation](screenshots/ticket-confirmation.png)

### Input Validation

![Validation Error](screenshots/validation-error.png)

### Duplicate Detection

Identical requests submitted within the configured ten-minute time window are identified as duplicates according to the defined matching criteria.

The existing ticket ID is returned instead of creating another ticket.

![Duplicate Detection](screenshots/duplicate-detection.png)

### Management Dashboard

The reporting dashboard provides a real-time overview on page load of the following KPIs:

- Total number of tickets
- Number of open tickets
- Number of high-priority tickets
- Number of tickets requiring manual review
- Distribution by category
- Distribution by priority
- Percentage of high-priority tickets

![Management Dashboard](screenshots/dashboard.png)

## Installation and Setup

### Prerequisites

- Docker
- A local n8n instance
- A web browser

### Setup

1. Clone or download this repository.
2. Start a local n8n instance using Docker.
3. Create the required data table.
4. Import both workflow JSON files.
5. Configure the data table references.
6. Update the form navigation URLs.
7. Publish both workflows.
8. Open the customer form and reporting dashboard.

The workflow exports are located in the `workflows` directory.

For detailed instructions, see the [Installation Guide](docs/installation.md).

## Testing and Validation

The system was evaluated through functional tests, integration tests, regression tests and usability checks.

The following areas were successfully tested:

| Test Area | Result |
|-----------|--------|
| Customer form submission | Passed |
| Input validation | Passed |
| Ticket categorization | Passed |
| Ticket prioritization | Passed |
| Department-based routing | Passed |
| Ticket ID generation | Passed |
| Persistent data storage | Passed |
| Duplicate detection | Passed |
| Technical error handling | Passed |
| Customer feedback pages | Passed |
| Form navigation | Passed |
| KPI calculation | Passed |
| Dynamic dashboard updates | Passed |
| Data persistence after restart | Passed |

For additional details, see the [Test Protocol](docs/test-protocol.md).

## Current Limitations

This project was developed as a locally hosted functional prototype.

Current limitations include:

- Rule-based classification instead of AI-based classification
- No dedicated authentication for the reporting dashboard
- No automated email notifications
- No employee-facing ticket editing interface
- No historical trend analysis
- Limited duplicate detection based on a configurable time window
- No extensive load or concurrency testing

Additional security measures and operational testing would be required before production deployment.

## Future Improvements

Potential extensions include:

- AI-based ticket classification
- Automated email notifications
- Role-based access control
- Integration with CRM or ITSM systems
- Ticket status management
- Historical KPI analysis
- Dashboard filtering by date and department
- SLA monitoring
- Advanced duplicate detection
- Secure server deployment

## Learning Outcomes

This project demonstrates practical knowledge in:

- Business process automation
- Workflow design and implementation
- Rule-based decision logic
- JavaScript programming
- Structured data processing
- Error handling and input validation
- Containerization using Docker
- KPI calculation and management reporting
- Functional and integration testing
- Technical project documentation

## Author

**Berat Ordu**

Computer Science Graduate  
FH Aachen – Specialization in IT Management

Interests: IT Consulting, Process Automation, Artificial Intelligence and IT Security.
