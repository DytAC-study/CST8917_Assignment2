# Serverless Service Alternatives Report

**Course**: CST8917 – Serverless Applications  
**Author**: Yuntian Du  
**Date**: August 12, 2025  

---

## Introduction

This report compares key Microsoft Azure serverless services covered in the course with their closest equivalents in Amazon Web Services (AWS) and Google Cloud Platform (GCP).  
The comparison focuses on the following dimensions:

- **Overview** — a concise description of each service
- **Core Features** — triggers, bindings, language support, and service capabilities
- **Integration Options** — how each integrates with other cloud services and CI/CD pipelines
- **Monitoring & Observability** — available tools and features for tracking performance and issues
- **Pricing Model** — high-level cost considerations
- **Strengths & Weaknesses** — from a serverless architecture perspective
- **Example Use Cases**

All findings are presented in Markdown format to simulate industry-standard technical documentation practices.

---

## Quick Mapping of Azure to AWS and GCP Equivalents

| Azure Service                       | AWS Equivalent                            | GCP Equivalent              |
| ----------------------------------- | ----------------------------------------- | --------------------------- |
| Azure Functions                     | AWS Lambda                                | Cloud Functions             |
| Durable Functions                   | AWS Step Functions + Lambda               | Workflows + Cloud Functions |
| Azure Logic Apps                    | AWS Step Functions / EventBridge + Lambda | Workflows                   |
| Azure Service Bus (Queues & Topics) | Amazon SQS (Queues) + SNS (Topics)        | Pub/Sub                     |
| Azure Event Grid                    | Amazon EventBridge                        | Eventarc                    |
| Azure Event Hubs                    | Amazon Kinesis Data Streams               | Pub/Sub (Streaming mode)    |

```mermaid
flowchart LR
    subgraph Azure
      AF[Azure Functions]
      DF[Durable Functions]
      LA[Logic Apps]
      SB[Service Bus Queues & Topics]
      EG[Event Grid]
      EH[Event Hubs]
    end

    subgraph AWS
      AL[AWS Lambda]
      SF[Step Functions]
      SQS[SQS Queues]
      SNS[SNS Topics]
      EB[EventBridge]
      KDS[Kinesis Data Streams]
    end

    subgraph GCP
      GCF[Cloud Functions]
      WF[Workflows]
      PS[Pub/Sub]
      EA[Eventarc]
    end

    AF --- AL --- GCF
    DF --- SF
    DF --- AL
    DF --- WF
    LA --- SF
    LA --- EB
    SB --- SQS
    SB --- SNS
    EG --- EB
    EH --- KDS
    PS --- KDS
    EG --- EA
    AF -. bindings .- SB
    AF -. triggers .- EG
    AF -. bindings .- EH

```



---

## 1. Azure Functions vs AWS Lambda vs GCP Cloud Functions

### Overview

| Provider | Service         | Description                                                  |
| -------- | --------------- | ------------------------------------------------------------ |
| Azure    | Azure Functions | Event-driven serverless compute with native triggers and bindings for Azure services. |
| AWS      | AWS Lambda      | Event-driven compute with extensive event sources, highly integrated into AWS ecosystem. |
| GCP      | Cloud Functions | Lightweight event-driven compute with HTTP and event triggers, rapid deployment. |

### Core Features

| Dimension           | Azure Functions                                              | AWS Lambda                                                | GCP Cloud Functions                               |
| ------------------- | ------------------------------------------------------------ | --------------------------------------------------------- | ------------------------------------------------- |
| Supported Languages | C#, Java, JavaScript/TypeScript, Python, PowerShell, Go      | Python, Node.js, Java, Go, .NET, Ruby                     | Node.js, Python, Go, Java, .NET                   |
| Triggers            | HTTP, Timer, Blob Storage, Queue, Event Grid, Service Bus, Cosmos DB, Event Hub | API Gateway, S3, DynamoDB, EventBridge, SQS, SNS, Kinesis | HTTP, Cloud Storage, Pub/Sub, Firestore, Eventarc |
| Bindings            | Native input/output bindings reduce boilerplate code         | Not applicable — integrations coded manually              | Not applicable — integrations coded manually      |
| Deployment          | Azure DevOps, GitHub Actions, Azure CLI                      | AWS SAM, CDK, CodePipeline, GitHub Actions                | Cloud Build, Cloud Deploy, GitHub Actions         |
| Monitoring          | Application Insights                                         | CloudWatch, AWS X-Ray                                     | Cloud Monitoring, Cloud Logging                   |
| Scalability         | Automatic scaling based on load                              | Automatic scaling based on load                           | Automatic scaling based on load                   |

```mermaid
flowchart LR
    subgraph Triggers
      HTTP[HTTP/API]
      TIMER[Timer]
      STORAGE[Blob/Storage]
      MSG[Queue/Service Bus/SQS/Pub/Sub]
      EVENTS[Event Grid/EventBridge/Eventarc]
    end

    HTTP --> FUNC[Function]
    TIMER --> FUNC
    STORAGE --> FUNC
    MSG --> FUNC
    EVENTS --> FUNC

    FUNC --> OUT1[Storage/DB]
    FUNC --> OUT2[Queue/Topic]
    FUNC --> OUT3[Event Router]
    FUNC --> OUT4[HTTP Response/API]

```



### Integration Options

- **Azure Functions**: Deep integration with Azure Storage, Event Grid, Service Bus, Cosmos DB. CI/CD with Azure DevOps or GitHub Actions.
- **AWS Lambda**: Integrates with API Gateway, Step Functions, EventBridge, DynamoDB, and over 200 AWS services.
- **GCP Cloud Functions**: Works seamlessly with Eventarc, Pub/Sub, Cloud Run, and Firebase.

### Monitoring & Observability

- **Azure**: Application Insights with telemetry, performance tracking, and distributed tracing.
- **AWS**: CloudWatch metrics/logs, AWS X-Ray for tracing.
- **GCP**: Cloud Monitoring dashboards, Cloud Logging, Error Reporting.

### Pricing Model

- **Azure**: First 1 million executions free each month, then billed per million executions plus GB-seconds of execution time. Memory and execution duration directly affect cost.
- **AWS**: First 1 million requests and 400,000 GB-seconds free per month; beyond that, charged per request and GB-second.
- **GCP**: First 2 million invocations free each month; charges apply thereafter based on invocations, compute time, and memory allocation.

### Strengths & Weaknesses

- **Azure**: Rich bindings simplify integration but lock you into Azure ecosystem.
- **AWS**: Broad event source support; no native bindings, so integration may require more coding.
- **GCP**: Fast and simple; fewer enterprise-level orchestration patterns.

### Example Use Cases

- API backends
- Event-driven data processing
- Real-time file transformations

---

## 2. Durable Functions vs Step Functions + Lambda vs Workflows + Cloud Functions

### Overview

| Provider | Service                     | Description                                                  |
| -------- | --------------------------- | ------------------------------------------------------------ |
| Azure    | Durable Functions           | Code-based orchestration with built-in state management for long-running workflows. |
| AWS      | Step Functions + Lambda     | Managed workflow orchestration using a JSON-based state machine, integrated with AWS services. |
| GCP      | Workflows + Cloud Functions | Serverless orchestration with YAML/JSON workflow definitions calling Google Cloud services or APIs. |

### Core Features

| Dimension           | Durable Functions                                            | Step Functions                        | Workflows                          |
| ------------------- | ------------------------------------------------------------ | ------------------------------------- | ---------------------------------- |
| Orchestration Model | Code-as-orchestration (Orchestrator Functions)               | JSON-based state machines             | YAML-based workflow definitions    |
| State Management    | Automatic via Durable Task Framework                         | Automatic                             | Automatic                          |
| Patterns            | Function chaining, fan-out/fan-in, async HTTP APIs, compensation (sagas) | Same patterns, strong visual designer | Same patterns, API-first           |
| Integration         | Functions + Azure services                                   | Lambda + AWS services                 | Cloud Functions/Run + GCP services |
| Visual Tools        | Portal monitoring                                            | Visual workflow editor                | Workflow execution viewer          |

```mermaid
flowchart TD
    START([Start])
    A[Step A: Validate/Input]
    B[Step B: Reserve Inventory]
    C[Step C: Charge Payment]
    D[Step D: Notify/User]
    COMP[Compensation: Release Inventory/Refund]
    END([End])

    START --> A --> B --> C --> D --> END
    C -- failure --> COMP --> END

    subgraph Orchestration
      A
      B
      C
      D
      COMP
    end

```



### Monitoring & Observability

- **Azure**: Application Insights, Durable History for instance tracking.
- **AWS**: CloudWatch + X-Ray for tracing workflows.
- **GCP**: Cloud Logging, Workflow execution history.

### Pricing Model

- **Azure**: Durable Functions pricing is based on Azure Functions execution plus storage transactions for state management. First 1 million executions free per month.
- **AWS**: Step Functions Standard Workflows charge per state transition; first 4,000 transitions free monthly. Express Workflows billed per request and duration.
- **GCP**: Workflows charges per step execution; first 5,000 steps free per month.

### Strengths & Weaknesses

- **Azure**: Developer-friendly, strong local debugging.
- **AWS**: Best visual orchestration and service integration depth.
- **GCP**: Clean syntax, easy API orchestration, lighter enterprise documentation.

### Example Use Cases

- Multi-step order processing
- Approval workflows
- Long-running business processes

---

### Integration Options

- **Azure Logic Apps**: Connects with Azure Functions, Service Bus, Event Grid, and 300+ built-in connectors for SaaS and enterprise applications.
- **AWS**: Step Functions integrate with Lambda, SNS/SQS, DynamoDB, and external APIs; EventBridge connects AWS services with SaaS partners and custom apps.
- **GCP**: Workflows integrate with Cloud Functions/Run, Pub/Sub, BigQuery, and external HTTP endpoints.

## 3. Azure Logic Apps vs Step Functions / EventBridge + Lambda vs Workflows

### Overview

| Provider | Service                               | Description                                                  |
| -------- | ------------------------------------- | ------------------------------------------------------------ |
| Azure    | Logic Apps                            | Low-code integration platform with hundreds of connectors for SaaS and enterprise systems. |
| AWS      | Step Functions / EventBridge + Lambda | Orchestration (Step Functions) or event routing (EventBridge) for integration workflows. |
| GCP      | Workflows                             | Serverless orchestration service for calling GCP services and external APIs. |

### Core Features

| Dimension         | Logic Apps                         | Step Functions / EventBridge             | Workflows                     |
| ----------------- | ---------------------------------- | ---------------------------------------- | ----------------------------- |
| Type              | iPaaS / Workflow Automation        | Orchestration / Event Bus                | Workflow orchestration        |
| Triggers          | HTTP, timers, events, connectors   | Events, API calls, schedules             | HTTP, timers, events          |
| Connectors        | 300+ (Salesforce, SAP, O365, etc.) | EventBridge SaaS partners, AWS SDK calls | Primarily GCP services + APIs |
| Integration Style | Drag-and-drop designer             | JSON state machine or event routing      | YAML workflow definitions     |

### Monitoring & Observability

- **Azure**: Run History, App Insights.
- **AWS**: CloudWatch, X-Ray.
- **GCP**: Cloud Logging, Monitoring.

### Pricing Model

- **Azure**: Consumption plan charges per action execution and trigger run; Standard plan offers fixed monthly pricing for unlimited runs within a capacity limit.
- **AWS**: Step Functions/ EventBridge pricing applies; Step Functions charges per state transition, EventBridge per event published/matched.
- **GCP**: Workflows charges per step execution; first 5,000 steps free monthly.

### Strengths & Weaknesses

- **Azure**: Best connector library, fast enterprise integration.
- **AWS**: Strong orchestration/events, more manual connector setup.
- **GCP**: Lightweight, clean integration but fewer SaaS connectors.

### Example Use Cases

- Automating SaaS workflows such as syncing CRM (Salesforce) with email marketing tools.
- Event-driven integration between ERP systems and cloud storage.
- Data synchronization pipelines between on-premises SQL and cloud databases.
- Automating document processing with OCR and approval workflows.

---

### Integration Options

- **Azure Service Bus**: Integrates with Azure Functions, Logic Apps, Event Grid; supports advanced enterprise messaging scenarios.
- **AWS**: SQS integrates with Lambda, EventBridge, Step Functions; SNS integrates with SQS, Lambda, and mobile push notifications.
- **GCP**: Pub/Sub integrates with Cloud Functions, Dataflow, BigQuery, and Cloud Run.

## 4. Azure Service Bus vs SQS + SNS vs Pub/Sub

### Overview

| Provider | Service     | Description                                                  |
| -------- | ----------- | ------------------------------------------------------------ |
| Azure    | Service Bus | Enterprise-grade message broker with queues and topics, supports sessions, duplicate detection. |
| AWS      | SQS + SNS   | Separate queue (SQS) and topic (SNS) services; FIFO and standard queues available. |
| GCP      | Pub/Sub     | Fully managed pub/sub messaging system with push/pull delivery. |

### Core Features

| Dimension       | Service Bus                | SQS + SNS                 | Pub/Sub              |
| --------------- | -------------------------- | ------------------------- | -------------------- |
| Messaging Model | Queue + Topic/Subscription | Queue (SQS) + Topic (SNS) | Topic + Subscription |
| Ordering        | FIFO queues and sessions   | FIFO queues               | Ordering keys        |
| Filtering       | Subscription-level filters | SNS subscription filters  | Subscription filters |
| Dead Letter     | Yes                        | Yes                       | Yes                  |

```mermaid
flowchart LR
    P[Producer] --> T[Topic]
    T -->|Filter A| SUBA[Subscription A / Queue A]
    T -->|Filter B| SUBB[Subscription B / Queue B]
    SUBA --> C1[Consumer Group 1]
    SUBB --> C2[Consumer Group 2]
    SUBB --> C3[Consumer Group 3]
    C1 -. DLQ .-> DLQ1[Dead Letter Queue]
    C2 -. DLQ .-> DLQ2[Dead Letter Queue]

```



### Monitoring & Observability

- **Azure**: Metrics in Portal, Log Analytics.
- **AWS**: CloudWatch metrics, DLQ monitoring.
- **GCP**: Cloud Monitoring, subscriber health.

### Pricing Model

- **Azure**: Pricing tiers (Basic, Standard, Premium) with charges for operations, message size, and brokered connections. Standard allows topics/queues with advanced features.
- **AWS**: SQS pricing based on requests and payload size; SNS based on notifications and data transfer. FIFO queues cost more than standard.
- **GCP**: Pub/Sub pricing based on message ingestion, delivery, storage, and optional message retention; first 10GB and 10,000 messages free each month.

### Strengths & Weaknesses

- **Azure**: Rich features, ideal for complex enterprise messaging.
- **AWS**: Simple, reliable, scalable.
- **GCP**: High throughput, easy integration with analytics.

### Example Use Cases

- Asynchronous order processing in e-commerce applications.
- Event broadcasting to multiple microservices with filtering rules.
- Reliable decoupling between payment services and fulfillment systems.
- Queue-based load leveling for high-volume transactional workloads.

---

### Integration Options

- **Azure Event Grid**: Natively integrates with Azure Functions, Logic Apps, Event Hubs, and custom webhooks.
- **AWS**: EventBridge integrates with Lambda, Step Functions, SQS/SNS, and SaaS partner events.
- **GCP**: Eventarc integrates with Cloud Run, Cloud Functions, Workflows, and supports direct webhook delivery.

## 5. Azure Event Grid vs EventBridge vs Eventarc

### Overview

| Provider | Service     | Description                                                  |
| -------- | ----------- | ------------------------------------------------------------ |
| Azure    | Event Grid  | Event routing with deep integration into Azure resource events. |
| AWS      | EventBridge | Event bus with routing/filtering and SaaS partner integration. |
| GCP      | Eventarc    | Event routing to Cloud Run/Functions, supports CloudEvents.  |

### Core Features

| Dimension     | Event Grid                      | EventBridge                 | Eventarc                        |
| ------------- | ------------------------------- | --------------------------- | ------------------------------- |
| Event Sources | Azure services, custom topics   | AWS services, SaaS, custom  | GCP services, Audit Logs, SaaS  |
| Filtering     | Attribute/content               | Pattern/content             | Attribute/content               |
| Targets       | Functions, Logic Apps, Webhooks | Lambda, SQS, Step Functions | Cloud Run, Functions, Workflows |

```mermaid
flowchart LR
    subgraph Sources
      S1[Cloud Resource Events]
      S2[SaaS/Webhook]
      S3[Custom App]
    end

    subgraph Router
      R[Event Router Filtering/Rules]
    end

    subgraph Targets
      T1[Function/Run]
      T2[Queue/Topic]
      T3[Workflow/Step Functions]
      T4[Webhook/API]
    end

    S1 --> R
    S2 --> R
    S3 --> R
    R -->|Rule 1| T1
    R -->|Rule 2| T2
    R -->|Rule 3| T3
    R -->|Rule 4| T4

```



### Monitoring & Observability

- Event delivery success rates, retries, DLQ integration in all platforms.

### Pricing Model

- **Azure**: Charged per million operations (event ingress, match, delivery); first 100,000 operations per month are free.
- **AWS**: EventBridge charges per million events published, matched, or delivered; some quotas free.
- **GCP**: Eventarc charges based on the number of events delivered; includes a free tier.

### Strengths & Weaknesses

- **Azure**: Fastest path for Azure-native events.
- **AWS**: Best SaaS partner ecosystem.
- **GCP**: Best fit for Cloud Run/Functions with CloudEvents.

### Example Use Cases

- Resource lifecycle automation (e.g., automatically tagging VMs when created).
- Integrating SaaS systems like GitHub or Jira with internal workflows.
- Event-driven microservices in an IoT environment.
- Triggering automated compliance checks upon resource creation.

---

### Integration Options

- **Azure Event Hubs**: Works with Azure Functions, Stream Analytics, Databricks, and Synapse Analytics.
- **AWS**: Kinesis Data Streams integrates with Lambda, Firehose, Analytics, and external consumers via API.
- **GCP**: Pub/Sub integrates with Dataflow, BigQuery, Cloud Functions, and third-party stream processors.

## 6. Azure Event Hubs vs Kinesis Data Streams vs Pub/Sub (Streaming)

### Overview

| Provider | Service              | Description                                               |
| -------- | -------------------- | --------------------------------------------------------- |
| Azure    | Event Hubs           | High-throughput event ingestion for telemetry, IoT, logs. |
| AWS      | Kinesis Data Streams | Scalable real-time data streaming service.                |
| GCP      | Pub/Sub (Streaming)  | High-throughput messaging, integrates with analytics.     |

### Core Features

| Dimension         | Event Hubs             | Kinesis        | Pub/Sub                   |
| ----------------- | ---------------------- | -------------- | ------------------------- |
| Throughput        | Very high              | Very high      | Very high                 |
| Partitions/Shards | Partitions             | Shards         | Ordering keys             |
| Retention         | Configurable           | Configurable   | Configurable              |
| Protocols         | AMQP, Kafka compatible | Native Kinesis | Native + Kafka connectors |

```mermaid
flowchart LR
    subgraph Producers
      P1[IoT Devices]
      P2[Apps/Logs]
      P3[Clickstream]
    end

    P1 --> IN[Ingestion Partitions/Shards]
    P2 --> IN
    P3 --> IN

    IN --> CG1[Consumer Group A: Real-time Analytics]
    IN --> CG2[Consumer Group B: ETL/Batch]
    CG1 --> SA[Stream Processing / Window Aggregation]
    CG2 --> DW[Data Lake/Warehouse]

    SA --> DASH[Dashboards/Alerts]
    DW --> BI[BI/ML]

```



### Monitoring & Observability

- Metrics for throughput, latency, backlog.
- Integrated with cloud-native monitoring tools.

### Pricing Model

- **Azure**: Pricing based on throughput units or processing units, with charges for ingress/egress, retention, and capture. Basic tier is more limited.
- **AWS**: Kinesis Data Streams pricing depends on shard-hour usage, PUT payload units, and enhanced fan-out; first 5 shards free for 12 months in the free tier.
- **GCP**: Pub/Sub streaming pricing same as regular Pub/Sub; based on data volume and delivery, with free quotas for ingestion and delivery.

### Strengths & Weaknesses

- **Azure**: Kafka compatibility eases migration.
- **AWS**: Strong with analytics pipeline (Firehose, Analytics).
- **GCP**: Integrates seamlessly with Dataflow/BigQuery.

### Example Use Cases

- Real-time IoT sensor ingestion for predictive maintenance.
- Streaming clickstream data for personalized recommendations.
- Centralized log ingestion for security monitoring.
- Capturing and processing stock market tick data with low latency.

---

## Summary Tables

### Compute & Orchestration

| Use Case             | Azure             | AWS                        | GCP             |
| -------------------- | ----------------- | -------------------------- | --------------- |
| Stateless functions  | Azure Functions   | AWS Lambda                 | Cloud Functions |
| Stateful workflows   | Durable Functions | Step Functions             | Workflows       |
| Low-code integration | Logic Apps        | Step Functions/EventBridge | Workflows       |

### Messaging & Events

| Use Case            | Azure              | AWS         | GCP      |
| ------------------- | ------------------ | ----------- | -------- |
| Queue messaging     | Service Bus        | SQS         | Pub/Sub  |
| Topic messaging     | Service Bus Topics | SNS         | Pub/Sub  |
| Event routing       | Event Grid         | EventBridge | Eventarc |
| Streaming ingestion | Event Hubs         | Kinesis     | Pub/Sub  |

---

## References

- Microsoft Azure Documentation: Azure Functions, Durable Functions, Logic Apps, Service Bus, Event Grid, Event Hubs  
- AWS Documentation: Lambda, Step Functions, EventBridge, SQS, SNS, Kinesis  
- Google Cloud Documentation: Cloud Functions, Workflows, Eventarc, Pub/Sub

