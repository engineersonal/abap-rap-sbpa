# ADR-001: RAP and SBPA communication pattern

- [ADR-001: RAP and SBPA communication pattern](#adr-001-rap-and-sbpa-communication-pattern)
  - [Metadata](#metadata)
  - [Issue](#issue)
  - [Decision](#decision)
  - [Group](#group)
  - [Assumptions](#assumptions)
  - [Constraints](#constraints)
  - [Positions](#positions)
    - [1️⃣ Synchronous Integration Architecture](#1️⃣-synchronous-integration-architecture)
    - [2️⃣ Asynchronous Integration Architecture: The Event-Driven Paradigm](#2️⃣-asynchronous-integration-architecture-the-event-driven-paradigm)
      - [Event-Based Communication Using RAP Business Events](#event-based-communication-using-rap-business-events)
      - [Queue-Based Message Processing for High-Volume Scenarios](#queue-based-message-processing-for-high-volume-scenarios)
      - [Eventual Consistency Handling Through Periodic Synchronization](#eventual-consistency-handling-through-periodic-synchronization)
      - [SAP Build Process Automation Webhook Integration](#sap-build-process-automation-webhook-integration)
      - [Error Handling and Resilience Patterns](#error-handling-and-resilience-patterns)
  - [Argument](#argument)
  - [Clean Core Considerations](#clean-core-considerations)
  - [Implications](#implications)
  - [Related Decisions](#related-decisions)
  - [Related Requirements](#related-requirements)
  - [Related Artifacts](#related-artifacts)
  - [Related Principles](#related-principles)
  - [Compliance and Security](#compliance-and-security)
  - [Notes](#notes)

---

## Metadata

- **Status**: Proposed
- **Date**: 2026-01-26
- **Decision Makers**: venkata_ramu-1.sunkara, aliaksandr.shchurko_ext
- **BTP Services**: [SAP Build Process Automation](https://discovery-center.cloud.sap/serviceCatalog/sap-build-process-automation?region=all),
[SAP BTP ABAP environment](https://discovery-center.cloud.sap/serviceCatalog/abap-environment?region=all), [SAP Cloud Application Event Hub](https://discovery-center.cloud.sap/serviceCatalog/sap-cloud-application-event-hub?service_plan=standard&region=all&commercialModel=btpea), [SAP Event Mesh](https://discovery-center.cloud.sap/serviceCatalog/event-mesh?service_plan=event-mesh,-default-service-plan&region=all&commercialModel=cloud), [SAP Advanced Event Mesh](https://discovery-center.cloud.sap/serviceCatalog/advanced-event-mesh?service_plan=standard&region=all&commercialModel=btpea)
- **Account Scope**: Directory: RLT ArtWork
- **Environment**: Cloud Foundry, ABAP Cloud
- **Category**: Integration

## Issue

The integration between **SAP Build Process Automation (BPA)** and **SAP BTP ABAP** using the **RESTful Application Programming Model (RAP)** represents a critical architectural decision point for modern SAP cloud-native applications. While **synchronous** integration patterns dominate current tutorials and documentation, **asynchronous event-driven architectures** offer superior scalability, decoupling, and resilience for enterprise-grade implementations [1].

## Decision

**Following option is recomended**: 2️⃣ Asynchronous Integration Architecture: The Event-Driven Paradigm

PoC is required to mitigate the risks and choose Event Broker correcly.

## Group

Integration

## Assumptions

- **BTP landscape is available and supported**  
  SAP BTP ABAP Environment (ABAP Cloud) and SAP Build Process Automation are already provisioned and allowed for productive use in the target account/directory. Connectivity via **Communication Arrangements** is permitted (e.g., eventing scenario such as `SAP_COM_0092` for publishing RAP events).

- **An event broker service is (or will be) available**  
  The organization can provision and operate one of: **SAP Cloud Application Event Hub / SAP Event Mesh / SAP Advanced Event Mesh**, including topics/queues, retry policies, and dead-message handling. A PoC is acceptable/required to confirm the correct broker choice and operational fit.

- **Event-driven operational capabilities exist (or can be built)**  
  Teams can implement and run the necessary **observability** for async flows: correlation IDs end-to-end, monitoring dashboards, error triage, retries, and dead-letter investigation.

- **Business accepts eventual consistency for workflow orchestration**  
  Cross-system state between RAP BO and Build PA will be **eventually consistent**. “Immediate/atomic” status alignment across RAP and Build PA is *not* required for every interaction, as long as user experience and auditability are preserved (e.g., status fields in RAP reflect “Requested/In Process/Completed/Failed”).

- **Target workloads justify asynchronous architecture**  
  Either current or expected volume/latency requirements make synchronous request/response risky (timeouts, throughput limits, coupling to Build PA availability). The solution must remain stable during peaks and partial outages.

- **Team skills can cover eventing patterns**  
  The delivery team has (or can ramp up quickly on) RAP business events, message-driven integration patterns (idempotency, retries, deduplication), and Build PA event/webhook consumption.

- **Schedule/cost trade-off is acceptable**  
  The program can absorb higher upfront implementation effort (broker setup, monitoring, reconciliation) to reduce long-term operational risk and improve scalability and resilience.

---

## Constraints

{Additional constraints: regulatory, organizational, technical}

## Positions

**Quality attribute comparison**

Compact “why async despite higher cost” view. (Legend: 1=worse, 5=better)

| Quality attribute | Sync (direct API) | Async (event-driven) | Notes / implication |
|---|---|---|---|
| Cost (initial build) | ★★★★★ | ★★☆☆☆ | Async needs broker setup, monitoring, retries/DMQ, reconciliation |
| Time-to-market | ★★★★★ | ★★★☆☆ | Sync is faster to implement; async needs PoC + platform alignment |
| Simplicity | ★★★★★ | ★★☆☆☆ | Async introduces eventing, idempotency/dedup, operational patterns |
| Scalability / throughput | ★★☆☆☆ | ★★★★★ | Async decouples producer/consumer and smooths load via queues |
| Resilience / fault tolerance | ★★☆☆☆ | ★★★★★ | Async can continue when Build PA is slow/unavailable (retries/DMQ) |
| User-perceived immediacy | ★★★★★ | ★★★☆☆ | Sync returns workflow ID immediately; async typically returns “requested/processing” |
| Observability / traceability (end-to-end) | ★★★☆☆ | ★★★★☆ | Async can be excellent **if** correlation IDs + monitoring are implemented |
| Evolvability / change isolation | ★★☆☆☆ | ★★★★★ | Async reduces coupling and allows independent evolution of RAP and BPA |
| Operational complexity | ★★☆☆ | ★★★★★ | Async requires mature ops (monitoring, replay, DLQ handling) |

---

### 1️⃣ Synchronous Integration Architecture

Synchronous integration between RAP and SAP Build Process Automation follows a traditional request-response pattern, characterized by immediate, blocking communication.

**Direct OData API Calls for Process Initiation**

The synchronous approach leverages direct HTTP-based OData service invocations where RAP business objects trigger workflow processes through API endpoints. When a RAP action is executed, it immediately calls the SAP Build Process Automation API, establishing a blocking connection until the workflow engine responds. This pattern is implemented through:

- **API Trigger Configuration**: SAP Build Process Automation exposes REST endpoints that accept process input parameters defined in the process editor. These endpoints follow the pattern `https://<bpa-instance>/internal/be/v1/events` with OAuth2 client credentials authentication.
- **RAP HTTP Service Communication**: RAP applications invoke these endpoints using HTTP client services created via the IF_HTTP_SERVICE_EXTENSION interface. The communication arrangement requires inbound and outbound communication scenarios configured [2].

**Real-Time Status Updates and Error Propagation**

The synchronous model provides immediate feedback on process execution status. When a RAP business object initiates a workflow: [3]

1. **Immediate Response Handling**: The calling RAP application receives an HTTP 200/201 response with workflow instance metadata or an error code (4xx/5xx) if validation fails. [3]

2. **Error Propagation to RAP Validations**: Failed workflow initiations trigger RAP validation messages through the `FAILED` and `REPORTED` structures. The RAP framework automatically rolls back the entire transactional buffer if any validation fails, ensuring data consistency. [4]

3. **Business Object Validation Integration**: RAP validations defined with `validation <name> on save` are executed during the save sequence. If a synchronous workflow call fails, the validation can populate error messages using `new_message_with_text()` and return them via the `REPORTED` parameter, which propagates to the Fiori UI. [5]

**Architectural Limitations**

While synchronous integration offers simplicity and immediate consistency, it presents significant scalability constraints:

- **Tight Coupling**: Direct API dependencies create brittle integrations where BPA downtime blocks RAP operations [6]
- **Performance Bottlenecks**: Each workflow invocation requires an open HTTP connection, limiting throughput under high-volume scenarios [3]
- **Timeout Vulnerabilities**: Long-running approval processes can exceed HTTP timeout thresholds, causing transaction failures [3]

This sequence diagram illustrates the synchronous communication pattern between RAP Business Objects, Event Broker/Cloud Application Event Hub, and SAP Build Process Automation for workflow orchestration with immediate response handling and real-time status synchronization.

```mermaid
sequenceDiagram
    participant User as User Interface
    participant RAP as RAP Business Object
    participant SBPA as SAP Build Process Automation
    participant Email as Email Service
    participant Agent as Workflow Agent
    participant Inbox as Agent Inbox

    Note over User, Inbox: Workflow Initialization Phase with Data
    User->>+RAP: Trigger "WF Start" Action
    RAP->>RAP: Execute Business Logic
    RAP->>RAP: Prepare BO Data Context
    RAP->>+SBPA: Direct API Call - Create Workflow with BO Data
    Note right of SBPA: API: POST /workflow-instances - Authentication: OAuth 2.0 - Payload: BO Context + Workflow Data - Blocking Request with Timeout
    SBPA->>SBPA: Initialize Workflow Instance
    SBPA->>SBPA: Process BO Data Context
    SBPA->>+Email: Send Workflow Started Notification
    Email-->>-SBPA: Email Sent Confirmation
    SBPA-->>-RAP: Workflow ID and Status Response
    RAP-->>-User: Workflow Started Successfully

    Note over User, Inbox: Agent Assignment Phase
    SBPA->>SBPA: Determine Agent Synchronously
    Note right of SBPA: Business Rules Engine - Immediate Assignment Logic - Using BO Context Data
    SBPA->>+Inbox: Direct WorkItem Creation API
    Note right of Inbox: API: POST /workitems - Blocking Call - Include BO Context
    Inbox->>Inbox: Generate WorkItem ID
    Inbox-->>-SBPA: WorkItem Created Response
    SBPA->>Agent: Direct Agent Notification

    Note over User, Inbox: Approval Process Phase
    Agent->>+Inbox: Press Approve Button
    Inbox->>+RAP: Direct Approval API Call
    Note right of RAP: API: PUT /workitem/{id}/approve - Immediate Processing - Include Decision Context
    RAP->>RAP: Execute Approval Action
    RAP->>RAP: Update BO Status
    RAP->>+SBPA: Direct Status Update API
    Note right of SBPA: API: PATCH /workflow/{id}/status - Synchronous Update - Final Status: Completed
    SBPA->>SBPA: Complete Workflow Task
    SBPA-->>-RAP: Task Completion Confirmed
    RAP-->>-Inbox: Approval Processed Successfully
    Inbox-->>-Agent: WorkItem Status Updated
```

**Phase 1: Workflow Initialization with Data**

- **User Action with Context**: User triggers workflow start action, RAP immediately prepares complete business object context.
- **Enhanced API Call**: RAP makes single API call to SBPA including both workflow creation request and complete BO data context.
- **Integrated Processing**: SBPA processes workflow creation and business object initialization in single operation, sending immediate email notification.

**Phase 2: Agent Assignment**

- **Context-Driven Assignment**: SBPA uses business object context data for intelligent agent determination through business rules engine.
- **Direct WorkItem Creation**: WorkItem created with complete context information, eliminating need for additional data retrieval.
- **Immediate Notification**: Agent receives notification with full context for informed decision-making.

**Phase 3: Approval Process**

- **Contextual Approval**: Agent makes approval decision with complete business object context available in WorkItem.
- **Immediate Processing**: RAP processes approval with full context, updating business object status synchronously.
- **Complete Workflow Closure**: SBPA receives final status update and completes workflow with full audit trail.

### 2️⃣ Asynchronous Integration Architecture: The Event-Driven Paradigm

Asynchronous integration fundamentally transforms the coupling model through event-based communication patterns, enabling eventual consistency and horizontal scalability. [14]

#### Event-Based Communication Using RAP Business Events

**RAP Business Event Fundamentals**

RAP business events enable asynchronous communication between event providers (RAP business objects) and event consumers (SAP Build Process Automation, external systems, or local handlers). The architecture consists of four core components: [7]

1. **Event Definition in Behavior Definition (BDEF)**: Events are declared in the RAP behavior definition using the syntax `event <EventName> parameter <PayloadStructure>`. For example: [8]

```abap
managed implementation in class zbp_travel unique;
define behavior for ZR_Travel
{
  event TravelApprovalRequired parameter ZTravel_Event_Payload;
}
```

2. **Event Payload Structure**: Payloads are defined as abstract entities (CDS views with no database persistence) containing the data transmitted with the event: [9]

```abap
@EndUserText.label: 'Travel Approval Event Payload'
define abstract entity ZTravel_Event_Payload
{
  TravelID : abap.numc(8);
  CustomerID : abap.numc(8);
  TotalPrice : abap.curr(16,2);
  ApprovalStatus : abap.char(1);
}
```

3. **Event Raising in Behavior Implementation**: Events are raised within the RAP save sequence using the `RAISE ENTITY EVENT` statement: [10]

```abap
METHOD save_modified.
  DATA lt_events TYPE TABLE FOR EVENT ZR_Travel~TravelApprovalRequired.
  
  lt_events = VALUE #( FOR travel IN create-travel
                       ( TravelID = travel-TravelID
                         CustomerID = travel-CustomerID
                         TotalPrice = travel-TotalPrice
                         ApprovalStatus = 'P' ) ).
  
  RAISE ENTITY EVENT ZR_Travel~TravelApprovalRequired FROM lt_events.
ENDMETHOD.
```

**Critical Timing Constraint**: RAP events are raised only after all database commits complete successfully. This ensures that events represent actual state changes, not transient buffer modifications. The RAP framework automatically handles this through the late save phase of the transactional model. [11]

1. **Event Binding for External Publication**: Event bindings map internal RAP events to external event specifications using namespace, business object, and operation metadata: [12]

- **Namespace**: Custom identifier (e.g., `ztravel`)
- **Business Object**: Logical entity name (e.g., `Travel`)
- **Business Object Operation**: Action type (e.g., `ApprovalRequired`)
- **Topic**: Concatenated as `ztravel.Travel.ApprovalRequired.v1`

Event bindings are created in ABAP Development Tools (ADT) and published to SAP Event Mesh through communication arrangements using scenario `sap_com_0092`. [13]

This pattern enables event filtering and reduces callback requests to source systems, significantly improving integration efficiency.

This sequence diagram illustrates the asynchronous communication pattern between RAP Business Objects, Event Broker/Cloud Application Event Hub, and SAP Build Process Automation for workflow orchestration with comprehensive reconciliation mechanisms.

```mermaid
sequenceDiagram
    participant User as User Interface
    participant RAP as RAP Business Object
    participant EventBroker as Event Broker / Cloud Event Hub
    participant SBPA as SAP Build Process Automation
    participant Email as Email Service
    participant Agent as Workflow Agent
    participant Inbox as Agent Inbox
    participant Reconciliation as Reconciliation Service

    Note over User, Reconciliation: Workflow Initialization Phase
    User->>+RAP: Trigger "WF Start" Action
    RAP->>RAP: Execute Business Logic
    RAP->>+EventBroker: Publish Workflow Start Event
    Note right of EventBroker: Event: WorkflowStartRequested - Payload: BO Key, Context Data
    EventBroker->>+SBPA: Push WebHook / Event Notification
    SBPA->>+SBPA: Initialize Workflow Instance
    SBPA-->>-EventBroker: Acknowledge Event Processing
    EventBroker-->>-RAP: Event Delivery Confirmation
    RAP-->>-User: Action Completed Successfully

    Note over User, Reconciliation: System Task Execution Phase
    SBPA->>+RAP: Execute System Task - BO Initialization
    Note right of RAP: API Call: GET BO Details - Authentication: OAuth 2.0
    RAP->>RAP: Retrieve Business Object Data
    RAP-->>-SBPA: Return BO Data / Status
    SBPA->>+Email: Send Workflow Started Notification
    Email-->>-Agent: Email Notification Delivered

    Note over User, Reconciliation: Agent Assignment Phase
    SBPA->>+SBPA: Determine Agent from Context
    Note right of SBPA: Business Rules Engine - Agent Assignment Logic
    SBPA->>+Inbox: Create WorkItem for Agent
    Inbox->>Inbox: Generate WorkItem ID
    Inbox-->>-SBPA: WorkItem Created Successfully
    Inbox-->>Agent: WorkItem Available in Inbox

    Note over User, Reconciliation: Approval Process Phase
    Agent->>+Inbox: Press Approve Button
    Inbox->>+EventBroker: Publish Approval Event
    Note right of EventBroker: Event: WorkItemApproved - Payload: WorkItem ID, Decision
    EventBroker->>+RAP: Consume Approval Event
    RAP->>+RAP: Execute Approval Action
    RAP->>RAP: Update BO Status
    RAP->>+EventBroker: Publish WorkItem Status Event
    Note right of EventBroker: Event: WorkItemStatusChanged - Status: Finished
    EventBroker->>+SBPA: Update WorkItem Status to Finished
    SBPA->>SBPA: Complete Workflow Task
    SBPA-->>-EventBroker: Status Update Acknowledged
    EventBroker-->>-RAP: Event Processed
    RAP-->>-EventBroker: Approval Action Completed
    EventBroker-->>-Inbox: Approval Event Processed
    Inbox-->>-Agent: WorkItem Status Updated

    Note over User, Reconciliation: Reconciliation Phase
    loop Every 15 minutes
        Reconciliation->>+RAP: Query RAP Workflow Status
        RAP-->>-Reconciliation: Return Current Status
        Reconciliation->>+SBPA: Query SBPA Workflow Status
        SBPA-->>-Reconciliation: Return Workflow Instance Status
        Reconciliation->>+Reconciliation: Compare and Detect Drift
        alt Status Mismatch Detected
            Reconciliation->>+EventBroker: Publish Sync Events
            Note right of EventBroker: Event: StatusSyncRequired - Corrective Action Needed
            EventBroker->>RAP: Sync Status Update
            EventBroker->>SBPA: Sync Status Update
            EventBroker-->>-Reconciliation: Sync Events Published
        end
    end
```

**Phase 1: Workflow Initialization**

- **User Action Trigger**: User initiates "WF Start" action in RAP application.
- **Event Publication**: RAP publishes workflow start event to Event Broker with business context.
- **Webhook Delivery**: Event Broker triggers SBPA webhook with event payload.
- **Workflow Instance Creation**: SBPA creates new workflow instance and acknowledges event.

**Phase 2: System Task Execution**

- **BO Initialization**: SBPA executes system task to initialize RAP Business Object data.
- **Email Notification**: Automated email sent to notify workflow initiation.
- **Agent Determination**: SBPA business rules engine determines appropriate agent.
- **WorkItem Creation**: WorkItem created and made available in agent's inbox.

**Phase 3: Approval Processing**

- **Agent Approval Action**: Agent approves via inbox interface, triggering approval event.
- **Event-Driven Update**: RAP consumes approval event and executes corresponding action.
- **Status Synchronization**: WorkItem status updated across both systems via events.
- **Workflow Completion**: SBPA marks workflow task as finished.

**Phase 4: Reconciliation**

- **Periodic Status Check**: Reconciliation service queries both RAP and SBPA status.
- **Drift Detection**: Compares status across systems to identify inconsistencies.
- **Corrective Actions**: Publishes sync events when mismatches are detected.
- **Audit Trail**: Maintains comprehensive log of all reconciliation activities.

#### Queue-Based Message Processing for High-Volume Scenarios

**SAP Event Mesh Queue Architecture**

Selection will be required. Avaialble options:

- 🎯 SAP Cloud Application Event Hub
- SAP Event Mesh
- SAP Integration Suite, advanced event mesh (AEM), Solace
- Event Mesh capability in SAP Integration Suite

The queue-based architecture should supports:

1. Queue Creation and Topic Subscription (subscribe to specific topics using wildcard patterns)
2. Message Persistence and TTL (durability with configurable time-to-live (TTL))
3. Multiple Topic Handling Patterns (queue per topic vs. one queue for multiple topics)

**Dead Message Queue (DMQ) Configuration**

Resilient asynchronous architectures require handling undeliverable messages through DMQ patterns:

- **DMQ Eligibility**: Messages marked as DMQ-eligible by publishers are routed to configured dead message queues when max redelivery attempts are exceeded
- **TTL-Based Expiry**: Messages exceeding TTL limits (queue-level or publisher-set) are moved to DMQ instead of being discarded
- **Retry Configuration**: Queues support configurable `Max Redelivery` counts with exponential backoff strategies
- **Message Investigation**: DMQ messages retain original headers including source queue, enabling root cause analysis

#### Eventual Consistency Handling Through Periodic Synchronization

**RAP Transactional Buffer and Consistency Model**

The RAP transactional model divides the SAP Logical Unit of Work (LUW) into the interaction phase and save sequence:

- **Interaction Phase**: Data modifications occur on the transactional buffer in potentially inconsistent states. RAP validations and determinations execute during this phase, but database commits are deferred.

- **Save Sequence**: Divided into early save (final validations) and late save (database commit). Events are raised only after late save completion, guaranteeing that published events represent persisted state changes.

**Eventual Consistency Patterns**

In asynchronous event-driven architectures, eventual consistency replaces immediate consistency:

1. **Event-Based Consistency**: Services emit events on state changes; consumers update their data asynchronously. The system eventually converges to a consistent state, typically within seconds to minutes depending on queue processing rates.

2. **Read Repair Mechanisms**: When read operations detect stale data, the system automatically synchronizes with the latest state. This can be implemented through RAP event consumption models that trigger local data updates.

3. **Anti-Entropy Synchronization**: Periodic background jobs compare data between systems and reconcile differences. In RAP, this can be implemented using background job event triggers.

**Transactional Boundary Considerations**

Critical constraint: RAP events can only be raised within the save sequence context. Attempting to raise events outside RAP transactional contexts requires explicit save invocation.

#### SAP Build Process Automation Webhook Integration

**Webhook Configuration for Event Consumption**

SAP Build Process Automation consumes events from Event Mesh through webhook subscriptions:

1. **BPA Service Key Configuration**: Create a service instance and service key for SAP Build Process Automation containing OAuth2 credentials.
2. **Webhook Endpoint Setup**: Configure webhook in Event Mesh pointing to BPA endpoint:
3. **Queue Binding Configuration**: Bind the webhook to specific Event Mesh queues subscribing to relevant topics.

**Event Trigger in SAP Build Process Automation**

Process flows in SAP Build Process Automation can be triggered by events through "Wait for an Event" trigger types:

1. **Event Definition Upload**: Import AsyncAPI specification files defining the event schema into SAP Build.
2. **Process Trigger Configuration**: Select "Wait for an Event" as the trigger type and choose the published event.
3. **Payload Mapping**: Map event payload fields to process input variables for use in forms, approvals, and actions.

When an event matching the subscription topic arrives at Event Mesh, the webhook automatically invokes the BPA process, passing the event payload as process context.

#### Error Handling and Resilience Patterns

**RAP Event Handler Error Management**

RAP event handler methods support exception handling through the `CX_ABAP_BEHV_SAVE_FAILED` exception.

The exception provides access to `FAILED_ENTITIES` and `REPORTED_ENTITIES`, enabling detailed error analysis.

**Event Mesh Retry and Failure Handling**

Event Mesh queues support configurable retry mechanisms:

- **Max Redelivery Count**: Configure maximum retry attempts before moving messages to DMQ
- **Exponential Backoff**: Implement delivery delay strategies to prevent overwhelming downstream systems
- **Retry Queue Patterns**: Separate retry queues with delivery delays enable temporary parking of failed messages

**Failure Monitoring in SAP Build Process Automation**

BPA provides failure dashboards showing action execution status, error reasons, and retry capabilities:

- **Action Status Tracking**: View action execution results including failure reasons
- **Manual Retry Capability**: Process administrators can manually retry failed actions from the monitoring UI

## Argument

{Justification for selected position: implementation cost, TCO, time-to-market, clean core alignment}

## Clean Core Considerations

- **Core Impact**: {Yes/No - Does this affect SAP core systems?}
- **Extension Type**: {In-app | Side-by-side | N/A}
- **Upgradeability**: {Impact on future SAP upgrades}

## Implications

{Downstream effects: new decisions needed, requirements changes, training needs, compliance impacts}

## Related Decisions

{Links to related ADRs}

## Related Requirements

{Business requirements and objectives addressed}

## Related Artifacts

{Architecture diagrams, design documents, reference architectures}

## Related Principles

- **Core justification**
  - **Event-Driven Architecture (Principle: 4.1)**: The decision recommends the asynchronous, event-driven paradigm (RAP Business Events → Event Broker/Event Mesh → Build PA), directly implementing the stated event-driven integration approach for scalability and decoupling.
  - **Loose Coupling & Scalability (Principle: 1.16)**: A main reason to choose asynchronous over synchronous.
  - **Comprehensive Error Handling (Principle: 6.1)**: Mandatory for reliable async messaging (retries/DMQ/failure modes).
  - **Monitoring & Observability (Principle: 6.2)**: Mandatory to operate and troubleshoot an event-driven landscape end-to-end.

- **Enabling/guardrail principles**
  - **API-First & Contract-Driven Design (Principle: 1.1)**: Still required because events/webhooks/APIs need stable, versioned contracts.
  - **Upgrade-Safe Development / Clean Core (Principle: 5.1)**: The chosen pattern supports clean-core, side-by-side integration and reduces upgrade risk.

- **Related as a consistency implication (design consequence you must address)**
  - **Data Management & Consistency (Dimension: 2, esp. ACID in RAP + eventual consistency across systems)**: Async integration implies eventual consistency between RAP and Build PA, so the decision must acknowledge and manage it (e.g., reconciliation).

If you want a stricter list containing **only “directly/primarily related”** principles for the ADR, I can trim it to those four.

## Compliance and Security

- **Regulatory Drivers**: {GDPR, SOC 2, ISO 27001, etc.}
- **Security Implications**: {Data protection, access control, audit requirements}
- **Validation Method**: {How compliance will be verified}

## Notes

{Discussion points, open questions, issues during socialization}

[1]: https://help.sap.com/docs/build-process-automation/sap-build-process-automation/configure-and-test-api-call-to-trigger-process?ai=true "Configure an API Trigger to Start a Process"
[2]: https://developers.sap.com/tutorials/abap-environment-create-http-service..html "Create an HTTP Service in SAP BTP ABAP Environment"
[3]: https://community.sap.com/t5/technology-blog-posts-by-sap/asynchronous-processing-example-with-the-odata-v4-api-for-sap-sales-orders/ba-p/13922674 "Asynchronous Processing Example with the OData v4 API for SAP Sales Orders S/4HC Public Edition"
[4]: https://software-heroes.com/en/blog/abap-rap-validation "RAP - Validation"
[5]: https://community.sap.com/t5/abap-blog-posts/validation-in-draft-with-state-messages-in-rap/ba-p/14228996 "Validation in Draft with State Messages in RAP"
[6]: https://solace.com/blog/event-driven-integration-architectural-patterns/ "Event Driven Integration: Architectural Patterns"
[7]: https://community.sap.com/t5/technology-blog-posts-by-sap/introducing-rap-business-events/ba-p/13565543 "Introducing RAP Business Events"
[8]: https://developers.sap.com/tutorials/abap-environment-create-rap-business-events..html "Create a RAP Business Event in SAP BTP ABAP Environment"
[9]: https://community.sap.com/t5/technology-blog-posts-by-sap/rap-business-events-with-advanced-event-mesh-2-creating-custom-business/ba-p/13914171 "RAP Business Events with Advanced Event Mesh [2]: Creating custom business events"
[10]: https://community.sap.com/t5/technology-blog-posts-by-sap/working-with-rap-bo-events-end-to-end-event-driven-architecture-event/ba-p/14018775 "Working with RAP BO Events end-to-end - Event-driven-architecture - Event framework"
[11]: https://community.sap.com/t5/technology-blog-posts-by-sap/rap-event-consume-sap-standard-event-and-trigger-custom-rap-event/ba-p/14241235 "RAP Event: consume SAP standard event and trigger custom RAP event"
[12]: https://developers.sap.com/tutorials/abap-environment-create-s4hana-rap-business-events..html "How to Create RAP Business Events"
[13]: https://developers.sap.com/tutorials/abap-environment-expose-rap-business-events..html "Expose RAP Business Event in SAP BTP ABAP Environment"
[14]: https://community.sap.com/t5/technology-blog-posts-by-sap/how-to-create-rap-business-events-in-sap-btp-abap-environment/ba-p/13546199 "How to Create RAP Business Events in SAP BTP ABAP Environment"

