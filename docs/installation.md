
# Installation and Setup

## 1. Prerequisites

The following software is required:

- Docker Desktop or Docker Engine
- A web browser
- An internet connection for downloading the Docker image

No external database, paid API or AI service is required for the implemented functionality.

## 2. Tested Environment

| Component | Version |
|-----------|---------|
| Operating System | Windows with WSL2 |
| Docker Engine | 29.10.2 |
| n8n | 3.6.8 |
| Docker Compose | v5.8.1 |

Docker Compose was available in the tested environment but is not required for the Docker run command below.

## 3. Download the Repository

Download or clone this GitHub repository.

The workflow files are located in the workflows directory:

- ticket-management.json
- ticket-reporting.json

## 4. Start n8n

Start Docker Desktop.

Create a persistent Docker volume:

```powershell
docker volume create n8n_data
```

Start the n8n container:

```powershell
docker run -d --name n8n -p 127.0.0.1:5678:5678 -e GENERIC_TIMEZONE=Europe/Berlin -e TZ=Europe/Berlin -e N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true -v n8n_data:/home/node/.n8n --restart unless-stopped n8nio/n8n:3.6.8
```

The port is bound to the local machine intentionally.

The command is intended for a fresh installation. If an n8n container with this name already exists, do not create or remove containers without checking the existing configuration and stored data.

## 5. Access n8n

Open the following address in a web browser:

http://localhost:5678

Create a local n8n user account if prompted.

## 6. Create the Data Table

Create a new data table named:

Kundenanfragen

Use the column definitions provided in the following document:

[Data Schema](data-schema.md)

The table should initially be empty.

## 7. Import the Workflows

Import the following workflow files into the same n8n project as the data table:

1. workflows/ticket-management.json
2. workflows/ticket-reporting.json

Use the JSON import option in the n8n workflow menu.

## 8. Configure Data Table References

Open the imported workflows and check all Data Table nodes.

Select the newly created Kundenanfragen table in the nodes responsible for:

- Duplicate detection
- Ticket storage
- Reporting data retrieval

Imported references may point to a data table ID from the original n8n environment.

Verify the column mappings and duplicate detection conditions.

## 9. Configure Customer Form URLs

Open the Form Trigger node in the ticket management workflow.

Copy its Production URL.

Update all navigation links in the following form ending nodes:

- Customer confirmation
- Validation error
- Duplicate notification
- Technical error

Use the Production URL of the newly imported customer form.

## 10. Publish the Workflows

Save and publish both workflows.

Use the actual Production URLs displayed in the trigger nodes.

## 11. Access the Customer Form

Open the Production URL of the Form Trigger.

Submit a valid test request.

Expected result:

- A new ticket ID is generated.
- The ticket is stored in the data table.
- A confirmation page is displayed.

## 12. Access the Reporting Dashboard

Open the Production URL of the reporting webhook.

The default reporting path is:

http://localhost:5678/webhook/ticket-reporting

The dashboard should display the stored ticket information as aggregated KPIs.

## 13. Restart and Persistence

Restart the n8n container:

```powershell
docker restart n8n
```

After n8n has started, verify that both workflows remain accessible and that the stored tickets are still available.

## 14. Stop and Start the Application

Stop the container:

```powershell
docker stop n8n
```

Start the existing container:

```powershell
docker start n8n
```

## 15. Troubleshooting

### n8n is not accessible

Check whether the container is running:

```powershell
docker ps
```

Inspect the container logs:

```powershell
docker logs --tail 100 n8n
```

### The dashboard displays incorrect values

Verify the data table references and ensure that all ticket records are retrieved.

### Production URLs are not working

Check whether the corresponding workflows are published.

### Navigation links are not working

Check whether the links in all feedback pages use the current form Production URL.

## 16. Security Notice

This installation guide is intended for local development and demonstration.

The system should not be exposed directly to the public internet without additional security measures, access control and operational testing.
