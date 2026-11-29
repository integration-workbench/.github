# Integration Workbench

Integration Workbench is an independent Java 21 and Spring Boot project for managing contacts across Salesforce and HubSpot from a local workspace. It explores how to handle each CRM’s authentication and data format while giving the local application its own storage and editing rules.

## Services

| Service | What’s in place |
| --- | --- |
| **[CRM Integration Service](https://github.com/integration-workbench/crm-integration-service)** | Retrieves contacts from Salesforce and HubSpot in a common JSON format, retaining each contact’s source and external ID. Handles Salesforce JWT bearer authentication and HubSpot OAuth token refresh, with automated tests and GitHub Actions CI. |
| **[Record Service](https://github.com/integration-workbench/record-service)** | Provides a REST API to create, read, update, and delete local contacts. It uses MySQL with Flyway migrations and JPA optimistic locking to reject stale edits. The repository includes Docker Compose setup and integration tests that run against MySQL with Testcontainers. |

Record Service imports contacts from Salesforce and HubSpot into MySQL for local review and editing. It follows all provider pages and can resume a failed import from its last saved checkpoint. The next milestone is an Angular app for browsing, editing, and importing contacts. Outbound CRM updates and bidirectional sync are planned.

## Browse the code

Start with [Record Service](https://github.com/integration-workbench/record-service) for local persistence, CRUD API examples, and database integration tests. Explore [CRM Integration Service](https://github.com/integration-workbench/crm-integration-service) for Salesforce and HubSpot authentication, contact retrieval, and normalized responses. Each repository includes setup instructions and example requests. Browse all public projects in the [organization’s repository list](https://github.com/orgs/integration-workbench/repositories).
