
# Test Protocol

## 1. Objective

The objective of the testing phase was to evaluate the functionality, reliability, data integrity and usability of the automated ticket management system.

Testing was performed incrementally throughout the development process and included individual workflow components as well as end-to-end system behavior.

## 2. Test Environment

| Component | Configuration |
|-----------|---------------|
| Operating System | Windows with WSL2 |
| Docker Engine | 29.10.2 |
| n8n | 3.6.8 |
| Docker Compose | v5.8.1 |
| Deployment | Local Docker container |
| Data Storage | n8n Data Tables |
| Test Method | Manual testing |

Fictional customer data was used for the documented test scenarios.

## 3. Testing Approach

The following testing methods were applied:

- Functional testing
- Input validation testing
- Integration testing
- End-to-end testing
- Regression testing
- Usability testing
- Data persistence testing

Tests were conducted incrementally after implementing new functionality.

## 4. Ticket Management Tests

| ID | Test Scenario | Expected Result | Actual Result | Status |
|----|---------------|-----------------|---------------|--------|
| TM01 | Valid form submission | Request data is received correctly | As expected | Passed |
| TM02 | Missing customer name | Request is rejected | As expected | Passed |
| TM03 | Multiple missing fields | Dynamic error message identifies missing fields | As expected | Passed |
| TM04 | Invalid email format | Request is rejected | As expected | Passed |
| TM05 | Subject exceeding the configured length limit | Request is rejected | As expected | Passed |
| TM06 | Network outage request | IT-Support category and high priority are assigned | As expected | Passed |
| TM07 | Product inquiry | Sales category and medium priority are assigned | As expected | Passed |
| TM08 | Invoice inquiry | Administration category is assigned | As expected | Passed |
| TM09 | Non-urgent consultation request | Low priority is assigned | As expected | Passed |
| TM10 | Urgent payment request | Administration category and high priority are assigned | As expected | Passed |
| TM11 | General or unclear request | Request is forwarded for manual review | As expected | Passed |
| TM12 | Request matching multiple categories | Request is forwarded for manual review | As expected | Passed |
| TM13 | Multiple valid requests | Different ticket IDs are generated | As expected | Passed |
| TM14 | Database storage | Accepted tickets are stored correctly | As expected | Passed |
| TM15 | Customer confirmation | Displayed ticket ID matches the stored ID | As expected | Passed |
| TM16 | Duplicate submission | Existing ticket ID is returned without creating another ticket | As expected | Passed |
| TM17 | Simulated technical error | Customer-friendly technical error page is displayed | As expected | Passed |
| TM18 | Recovery after technical error | Normal ticket processing works after restoring the configuration | As expected | Passed |
| TM19 | Rejected request | No additional ticket is stored | As expected | Passed |
| TM20 | Container restart | Stored tickets remain available | As expected | Passed |

## 5. Usability and Navigation Tests

| ID | Test Scenario | Expected Result | Actual Result | Status |
|----|---------------|-----------------|---------------|--------|
| UX01 | Successful ticket creation | Confirmation page is displayed correctly | As expected | Passed |
| UX02 | Return from confirmation page | Customer can open the ticket form again | As expected | Passed |
| UX03 | Return from validation error page | Customer can submit corrected information | As expected | Passed |
| UX04 | Return from duplicate notification | Customer can create a different ticket | As expected | Passed |
| UX05 | Return from technical error page | Customer can return to the ticket form | As expected | Passed |
| UX06 | Multiple consecutive submissions | Form remains usable without manually starting the workflow | As expected | Passed |

## 6. Reporting and Integration Tests

| ID | Test Scenario | Expected Result | Actual Result | Status |
|----|---------------|-----------------|---------------|--------|
| RP01 | Retrieve ticket records | All stored tickets are retrieved | As expected | Passed |
| RP02 | Total ticket calculation | Total matches the data table row count | As expected | Passed |
| RP03 | Category aggregation | Category counts are calculated correctly | As expected | Passed |
| RP04 | Priority aggregation | Priority counts are calculated correctly | As expected | Passed |
| RP05 | Processing status calculation | Open and manual review counts match stored records | As expected | Passed |
| RP06 | Percentage calculation | High-priority ticket percentage is correct | As expected | Passed |
| RP07 | HTML dashboard generation | Dashboard is displayed correctly in the browser | As expected | Passed |
| RP08 | Production URL access | Reporting workflow starts automatically | As expected | Passed |
| RP09 | Repeated dashboard requests | Dashboard refreshes without modifying ticket data | As expected | Passed |
| RP10 | Closed workflow editor | Dashboard remains accessible | As expected | Passed |
| RP11 | New valid ticket | Dashboard statistics update after page refresh | As expected | Passed |
| RP12 | Invalid ticket submission | Dashboard statistics remain unchanged | As expected | Passed |
| RP13 | Duplicate submission | Dashboard statistics remain unchanged | As expected | Passed |
| RP14 | Container restart | Dashboard and ticket processing remain functional | As expected | Passed |

## 7. Representative End-to-End Test

### Test Input

| Field | Value |
|-------|-------|
| Customer name | Daniel Hoffmann |
| Email | daniel@example.com |
| Subject | Netzwerkausfall |
| Message | Mein Internet ist ausgefallen. Ich benötige dringend Hilfe. |

### Expected Ticket Classification

| Field | Expected Value |
|-------|----------------|
| Validation status | AKZEPTIERT |
| Category | IT-Support |
| Priority | HOCH |
| Department | Technischer Support |
| Processing status | OFFEN |

### Expected Dashboard Changes

- Total tickets: +1
- Open tickets: +1
- IT-Support tickets: +1
- High-priority tickets: +1

### Actual Result

The request was accepted and stored successfully.

The dashboard was refreshed and the corresponding KPI values increased as expected.

Status: Passed

## 8. Example KPI Validation

During development, a reporting output containing 18 stored tickets was evaluated.

### Ticket Distribution by Category

| Category | Number of Tickets |
|----------|-------------------|
| IT-Support | 10 |
| Vertrieb | 2 |
| Verwaltung | 2 |
| Unklar | 4 |
| Sonstige | 0 |
| Total | 18 |

### Ticket Distribution by Priority

| Priority | Number of Tickets |
|----------|-------------------|
| HOCH | 5 |
| MITTEL | 11 |
| NIEDRIG | 2 |
| SONSTIGE | 0 |
| Total | 18 |

### Additional KPIs

| KPI | Value |
|-----|-------|
| Open tickets | 14 |
| Manual review | 4 |
| High-priority ticket percentage | 27.78% |

Percentage calculation:

(5 / 18) * 100 = 27.78%

The calculated values were consistent with the stored test data.

## 9. Test Summary

| Test Area | Documented Checks | Passed |
|-----------|-------------------|--------|
| Ticket Management | 20 | 20 |
| Usability and Navigation | 6 | 6 |
| Reporting and Integration | 14 | 14 |
| Total | 40 | 40 |

All 40 documented functional checks were reported as passed.

Observed pass rate: 100%

The documented checks consolidate results from multiple development stages. Some checks were verified within the same workflow execution.

This pass rate applies only to the documented test scope and does not establish complete system reliability.

## 10. Testing Limitations

The following areas were not comprehensively evaluated:

- Automated regression testing
- High-volume request processing
- Concurrent duplicate submissions
- Performance benchmarking
- Penetration testing
- Cross-browser compatibility testing
- Long-term operational stability
- Production deployment
- Clean installation in a separate environment

Further testing would be required before using the system in a production environment.

## 11. Conclusion

The documented tests indicate that the implemented prototype meets its defined functional requirements within the tested local environment.

Customer requests can be validated, categorized, prioritized and stored automatically.

The system handles invalid requests, duplicate submissions and simulated technical errors.

The reporting workflow successfully aggregates stored ticket data and provides an updated management dashboard.

Both workflows remained functional after restarting the Docker container.

## 12. Supporting Evidence

### Input Validation

![Validation Error](../screenshots/validation-error.png)

### Duplicate Detection

![Duplicate Detection](../screenshots/duplicate-detection.png)

### Management Dashboard

![Management Dashboard](../screenshots/dashboard.png)
