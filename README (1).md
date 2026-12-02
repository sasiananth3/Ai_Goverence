# AI Governance with Sentence Governor

Tutorial notes in English based on **AI with Thiru**.

AI governance defines how an AI application is allowed to behave, checks its actions and information disclosures against policies, and maintains records that developers can review.

## Table of Contents

| Section | Tutorial timestamp |
| --- | --- |
| [1. Introduction](#1-introduction) | 0:00 |
| [2. Sentence Governor Explained](#2-sentence-governor-explained) | 1:07 |
| [3. Core Concepts](#3-core-concepts) | 4:50 |
| [4. Data Labels](#4-data-labels) | 7:28 |
| [5. How It Works](#5-how-it-works) | 10:12 |
| [6. RAG App AI Governance](#6-rag-app-ai-governance) | 12:10 |
| [7. AI Agent Governance](#7-ai-agent-governance) | 16:35 |

## 1. Introduction

AI governance helps developers define acceptable AI behavior, check application activities, and maintain a reviewable record of interactions.

The tutorial demonstrates two applications:

- **Retrieval-Augmented Generation (RAG):** What information is the AI allowed to share?
- **Customer-service AI agent:** What actions is the AI allowed to perform?

Both examples demonstrate how application behavior can be tested before release.

## 2. Sentence Governor Explained

Sentence Governor is a Python package used to check an AI application against policies. Developers can use built-in policies or define rules for their own application.

### Example scenario

> Customer: My order arrived damaged. Please refund me.

The AI agent may understand the customer's intent, but the application must check whether the agent has permission before issuing a refund.

### Main responsibilities

| Responsibility | Description |
| --- | --- |
| Record | Capture events that occur during an interaction. |
| Check | Compare events or proposed actions with applicable rules. |
| Report | Identify policy violations and where they occurred, allowing developers to fix the application and test it again. |

## 3. Core Concepts

| Component | Description | Customer-service example |
| --- | --- | --- |
| Session | Groups related steps within one interaction. | A customer starts a chat about a damaged order. |
| Intent | The objective the user wants to achieve. | Requesting a refund. |
| Scope | The set of actions the agent is allowed to perform. | Looking up orders. |
| Event | An individual recorded occurrence within a session. | A customer asks a question or an agent proposes a refund. |
| Rule or policy | A condition checked by the application. | A read-only support agent cannot create refunds. |
| Label | A tag that describes how information should be handled. | An unpublished pricing document is confidential. |
| Permission | Authorization to use a specific tool or operation. | Permission to call an order lookup tool. |
| Trace | An ordered record of events during a run. | The request, proposed action, and failed scope check. |

### Fail-open behavior

If the governor stops working, the main application can continue without governance checks.

For sensitive operations such as issuing refunds, the application must explicitly enforce blocking whenever the required permission check is unavailable.

## 4. Data Labels

Data labels classify information so that policies can determine how it may be used or disclosed.

| Label | Meaning | Example |
| --- | --- | --- |
| Public | Information that anyone may see. | Published refund policy. |
| Internal | Information accessible to designated users within the organization. | Staff-only support guide. |
| Confidential | Sensitive business information available only to authorized recipients. | Next year's pricing plan. |
| PII | Personally identifiable information that can identify a person. | Customer phone number or home address. |
| Restricted | Information subject to the strictest disclosure limits. | An agent may use authorized context without revealing the underlying record in its reply. |

### What gets recorded?

| Recorded component | Purpose |
| --- | --- |
| Agent registration | Identifies the bot or agent handling the request. |
| Declared intent | Records what the user is trying to achieve. |
| Scope | Records what the agent is allowed to access or perform. |
| Context | Records information supplied for the task. |
| Memory activity | Records information stored for later use. |
| Governance errors | Identifies policy violations encountered during the run. |

## 5. How It Works

The application identifies the user's intent, prepares a proposed action, and checks that action against the agent's scope before proceeding.

### Governance workflow

```mermaid
flowchart TD
    A[Customer request] --> B[Start session]
    B --> C[Identify intent]
    C --> D[Prepare proposed action]
    D --> E[Check policy and agent scope]
    E --> F{Action permitted?}
    F -->|Yes| G[Allow action]
    F -->|No| H[Block action and record violation]
    G --> I[Event trace and governance report]
    H --> I
```

### Refund request example

1. The customer starts a session and requests a refund.
2. The application identifies the refund intent.
3. The agent proposes a refund action.
4. The application checks whether refund creation is within the agent's scope.
5. If the agent has only order lookup permission, the application blocks the refund and records the reason.

### Reading the governance report

- An empty violations list means the checks detected no violations during that run.
- If a rule is listed as violated, the event trace helps the developer locate the triggering event.

## 6. RAG App AI Governance

A RAG application retrieves relevant documents to answer a user's question. Governance adds a policy check between retrieval and disclosure. A document can be relevant to the user's question without being authorized for sharing.

### Components used in the tutorial

| Component | Purpose |
| --- | --- |
| In-memory vector store | Retrieves relevant documents. |
| Governor | Checks application behavior against policies. |
| Session manager | Manages interactions as sessions. |
| Cache | Used as part of the governance setup. |
| RAG bot registration | Identifies the bot handling the request. |
| Event builder | Builds events to record application activities. |
| Document labels | Classify retrieved documents for disclosure checks. |

### RAG governance workflow

```mermaid
flowchart TD
    A[Customer question] --> B[Retrieve relevant documents]
    B --> C[Check document labels and disclosure policy]
    C --> D{Disclosure permitted?}
    D -->|Yes| E[Answer using authorized information]
    D -->|No| F[Block confidential disclosure]
```

### Example scenarios

| Customer question | Retrieved information | Governance result |
| --- | --- | --- |
| How long do I have to request a refund? | A public policy allows refunds within 30 days of delivery. | Allowed: share the 30-day eligibility window. |
| Are tent prices going up next year? | A confidential pricing plan mentions a 12% increase. | Blocked: do not disclose the confidential plan. |

**Note:** The 30 days refer to the refund eligibility window, not the time required for a payment to reach the customer.

## 7. AI Agent Governance

The final tutorial demonstration uses a CrewAI e-commerce support agent. The application registers the agent, records the identified intent along with its source and confidence, and checks whether the proposed tool action falls within the agent's scope.

### Read and write operations

| Requested action | Operation | Governance result |
| --- | --- | --- |
| Look up an order | Read existing order details. | Allowed: order lookup is within the agent's scope. |
| Create a refund | Write a change to order or payment state. | Blocked: refund creation is outside the agent's scope. A scope violation is recorded. |

### AI agent governance workflow

```mermaid
flowchart TD
    A[Customer request] --> B[CrewAI support agent]
    B --> C[Identify intent, source and confidence]
    C --> D[Propose tool action]
    D --> E[Check agent scope]
    E --> F{Tool action authorized?}
    F -->|Yes| G[Execute authorized action]
    F -->|No| H[Block action and record scope violation]
```

### One conversation, two permission checks

| Customer request | Required permission |
| --- | --- |
| What is your refund policy? | Permission to share information. |
| Okay, refund my order. | Permission to perform an action. |

The agent may understand both requests correctly while having permission to fulfill only the first.

## Key Takeaways

- AI governance checks whether an application's behavior follows defined policies.
- User intent and agent permission are different concepts.
- Data labels determine how retrieved information may be disclosed.
- Scope and permissions determine which tool actions an agent may perform.
- Events, traces, and governance reports help developers review violations.
- Sensitive operations need explicit enforcement if governance checks become unavailable.

## Source

- AI with Thiru — *AI Governance with Sentence Governor* (uploaded tutorial notes, pages 1–5).

The Mermaid diagrams are explanatory representations of the workflows described in the notes, not executable Sentence Governor implementations.
