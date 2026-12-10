# Integration Workbench

Integration Workbench is an independent project for importing Salesforce and HubSpot contacts into a local workspace. It combines an Angular frontend with two Java 21 and Spring Boot services for CRM access, contact storage, and batch imports.

## Repositories

| Repository | What it does |
| --- | --- |
| [Infrastructure](https://github.com/integration-workbench/infrastructure) | Runs Angular, both backend services, and MySQL together with Docker Compose. Includes local setup and import instructions. |
| [Angular app](https://github.com/integration-workbench/angular-app) | Displays local contacts in an Angular Material table with server-side pagination. The Contacts screen can trigger HubSpot and Salesforce imports and refreshes after a successful import. |
| [Record Service](https://github.com/integration-workbench/record-service) | Stores local contacts in MySQL and exposes a REST API for CRUD and pagination. It uses Flyway for migrations and JPA optimistic locking to reject stale edits. |
| [CRM Integration Service](https://github.com/integration-workbench/crm-integration-service) | Authenticates with Salesforce and HubSpot and retrieves contacts in a shared JSON format that preserves each provider’s contact ID. |

## How imports work

The Angular app starts the import through Record Service. Record Service uses CRM Integration Service to follow provider pages and stores previously unlinked contacts in MySQL. Spring Batch saves checkpoints so a failed import can resume from the last saved position. The Angular table pages through the local records independently of how contacts are fetched from the CRM.

## Run locally

For the full local stack, clone the four repositories side by side and follow the Infrastructure README. Compose builds the three apps from source, starts MySQL, and exposes Angular on `localhost:4200`. [Docker Compose setup](https://github.com/integration-workbench/infrastructure#start-the-stack)

To run individual apps while developing, use the setup instructions in each repo. [Record Service](https://github.com/integration-workbench/record-service#local-setup) · [Angular app](https://github.com/integration-workbench/angular-app#run-locally) · [CRM Integration Service](https://github.com/integration-workbench/crm-integration-service#local-configuration)

Contact editing is available through the Record Service API. Editing in the Angular app, outbound CRM updates, and bidirectional sync are planned.

