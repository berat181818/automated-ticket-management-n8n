
# Data Schema

## 1. Overview

The system uses n8n Data Tables for persistent ticket storage.

Both workflows access a shared data table named:

Kundenanfragen

The ticket management workflow writes accepted customer requests to the table.

The reporting workflow retrieves and aggregates the stored records.

## 2. Data Table Structure

| Column | Data Type | Description |
|--------|-----------|-------------|
| ticket_id | String | Unique ticket identifier within the instance |
| kundenname | String | Customer name |
| email | String | Customer email address |
| betreff | String | Request subject |
| nachricht | String | Request message |
| eingangsdatum | String | Request submission timestamp in ISO 8601 format |
| status | String | Validation result |
| statusmeldung | String | Validation feedback message |
| kategorie | String | Assigned ticket category |
| prioritaet | String | Assigned priority level |
| abteilung | String | Responsible department |
| bearbeitungsstatus | String | Current processing status |

## 3. Automatically Generated Fields

The following fields are managed automatically by n8n:

| Column | Description |
|--------|-------------|
| id | Internal row identifier |
| createdAt | Record creation timestamp |
| updatedAt | Record modification timestamp |

These fields do not need to be created manually.

## 4. Allowed Values

### Validation Status

| Value | Meaning |
|-------|---------|
| AKZEPTIERT | Valid customer request |
| ABGELEHNT | Invalid customer request |

Rejected requests are not stored as tickets.

### Category

| Value | Meaning |
|-------|---------|
| IT-Support | Technical support request |
| Vertrieb | Sales-related request |
| Verwaltung | Administrative request |
| Unklar | Request requiring manual classification |

### Priority

| Value | Meaning |
|-------|---------|
| HOCH | High priority |
| MITTEL | Medium priority |
| NIEDRIG | Low priority |

### Processing Status

| Value | Meaning |
|-------|---------|
| OFFEN | Open ticket |
| MANUELLE_PRUEFUNG | Ticket requiring manual review |

## 5. Department Mapping

| Category | Department |
|----------|------------|
| IT-Support | Technischer Support |
| Vertrieb | Vertriebsabteilung |
| Verwaltung | Verwaltung |
| Unklar | Kundenservice |

## 6. Example Ticket

The following example contains fictional customer data.

```json
{
  "ticket_id": "TKT-42",
  "kundenname": "Max Mustermann",
  "email": "max@example.com",
  "betreff": "Netzwerkausfall",
  "nachricht": "Meine Internetverbindung ist ausgefallen.",
  "eingangsdatum": "2026-12-23T12:00:00+01:00",
  "status": "AKZEPTIERT",
  "statusmeldung": "Die Kundenanfrage ist vollständig.",
  "kategorie": "IT-Support",
  "prioritaet": "HOCH",
  "abteilung": "Technischer Support",
  "bearbeitungsstatus": "OFFEN"
}
```

## 7. Duplicate Detection

Duplicate detection compares incoming requests with previously stored records using:

- Email address
- Subject
- Message
- Record creation time within the defined ten-minute window

Detected duplicates are not stored as additional tickets.

## 8. Data Integrity

The workflow validates customer input before storage.

Only accepted and non-duplicate requests are stored.

Ticket identifiers are based on n8n execution IDs.

The current implementation does not provide a database-level uniqueness guarantee for concurrent duplicate submissions.

## 9. Reporting Data

The reporting workflow calculates aggregated information from stored tickets.

Reporting fields include:

- tickets_gesamt
- offene_tickets
- manuelle_pruefung
- kategorien
- prioritaeten
- anteil_hoch_prozent
- berichtsdatum

These fields are calculated dynamically and are not stored as additional ticket columns.

## 10. Data Privacy

The reporting dashboard displays aggregated operational metrics rather than individual customer records.

Personal information is required for ticket processing but should not be included in public repository files or screenshots.
