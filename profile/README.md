# Integration Workbench

Integration Workbench is an independent project for importing Salesforce and HubSpot contacts into a local workspace. It combines an Angular frontend with two Java 21 and Spring Boot services for CRM access, contact storage, and batch imports.

## Repositories

| Repository | What it does |
| --- | --- |
| [Angular app](https://github.com/integration-workbench/angular-app) | Displays local contacts in an Angular Material table with server-side pagination. The Contacts screen can trigger HubSpot and Salesforce imports and refreshes after a successful import. |
| [Record Service](https://github.com/integration-workbench/record-service) | Stores local contacts in MySQL and exposes a REST API for CRUD and pagination. It uses Flyway for migrations and JPA optimistic locking to reject stale edits. |
| [CRM Integration Service](https://github.com/integration-workbench/crm-integration-service) | Authenticates with Salesforce and HubSpot and retrieves contacts in a shared JSON format that preserves each provider’s contact ID. |

## How imports work

The Angular app starts the import through Record Service. Record Service uses CRM Integration Service to follow provider pages and stores previously unlinked contacts in MySQL. Spring Batch saves checkpoints so a failed import can resume from the last saved position. The Angular table pages through the local records independently of how contacts are fetched from the CRM.

## Run locally

1. Start Record Service and MySQL. [Record Service setup](https://github.com/integration-workbench/record-service#local-setup)
2. Start the Angular app to browse local contacts. [Angular app setup](https://github.com/integration-workbench/angular-app#run-locally)
3. To try live imports, configure and start CRM Integration Service and set the matching CRM connections in Record Service. [CRM setup](https://github.com/integration-workbench/crm-integration-service#local-configuration) · [Import prerequisites](https://github.com/integration-workbench/record-service#import-contacts)

Contact editing is available through the Record Service API. Editing in the Angular app, outbound CRM updates, and bidirectional sync are planned.
