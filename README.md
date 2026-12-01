# AI Agents from Scratch

This repository explores how to build AI agents with Python, LangChain, and LangGraph through hands-on examples. The first example uses a rule-based support ticket classifier as a baseline for ticket routing.

## Product phase 1 | Rule-Based Ticket Routing

![Rule-based ticket routing architecture: Ticket input flows through the rule classifier to the assigned team.](docs/images/rule-based-ticket-routing.png)

The classifier accepts a support ticket description and returns the name of the team responsible for handling it.

1. Normalize the description to lowercase for case-insensitive matching.
2. Check the description for predefined keywords in the order shown below.
3. Return the team associated with the first matching keyword. If no keyword matches, route the ticket to General Support.

| Keyword      | Assigned team       |
| ------------ | ------------------- |
| `login`    | Identity Team       |
| `payment`  | Payments Team       |
| `network`  | Infrastructure Team |
| `database` | Database Team       |

## Limitation of Rule based engine and Agentic Future Solution

Consider this ticket description:

> Customer cannot login after a database failure.

The classifier assigns the ticket to the Identity Team because it checks `login` before `database`. The database failure may be the root cause, while the login issue may be a symptom.

| Limitation                            | Future solution                                            |
| ------------------------------------- | ---------------------------------------------------------- |
| Fixed keyword matching                | Semantic classification using large language models (LLMs) |
| Multiple matching teams               | Multi-label classification                                 |
| No root cause analysis                | Incident investigation agent                               |
| No access to historical incident data | Retrieval-augmented generation (RAG)                       |
| No confidence score                   | Calibrated classification and evaluation                   |
| Risk of incorrect assignment          | Human-in-the-loop approval                                 |
| No monitoring                         | Observability and tracing                                  |

## Interview Question 1

You are designing an AI ticket classification system that receives one million support tickets every day. Would you send every ticket to an LLM?

Consider the following dimensions before answering:

- Infrastructure and inference cost.
- Latency and throughput.
- Classification accuracy.
- Deterministic versus probabilistic routing.
- Failure handling and fallback mechanisms.
- Security and sensitive customer information.

At one million tickets per day, the average throughput is approximately 11.6 tickets per second, but peak throughput could be considerably higher.

A strong Staff Engineer should evaluate whether a hybrid architecture using deterministic rules, lightweight ML models, and LLMs for complex cases would deliver better results than an LLM-only solution.

Write your proposed architecture in five to ten sentences. I will evaluate your reasoning as an interviewer.

## Phase 2 | New additional requirements to phase 1

The ticket classification system must support five new requirements.

1. Use traditional machine learning to classify support tickets.
2. Use OpenAI to classify complex incidents.
3. Use Ollama as a fallback when external APIs are unavailable.
4. Switch classification methods without rewriting the application.
5. Test the application without calling an actual LLM.



### Remaining Engineering Gaps in Phase 1

| Engineering gap                                                                                                                                      | Proposed solution                                                                                                                               |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Automated testing.** Manual checks are useful for exploring behavior. Automated tests should verify that behavior whenever the code changes. | Use pytest for automated regression testing.                                                                                                    |
| **Extensibility.** Adding a classification method should require minimal changes to the existing application.                                  | Define a classifier interface, implement each method using the strategy pattern, and supply the chosen classifier through dependency injection. |
| **Configuration management.** Updating routing rules currently requires editing Python source code.                                            | Store routing rules in external configuration and validate it on load.                                                                          |
| **Application accessibility.** Other enterprise applications need a network interface to use the classifier.                                   | Expose the classifier through a REST API built with FastAPI.                                                                                    |
| **Observability.** The application needs to track classification failures, latency, and routing decisions.                                     | Use structured logging, metrics, and distributed tracing.                                                                                       |

### Revised Architecture

![Phase 2 architecture: The Ticket Service uses a classifier interface for the rule-based classifier and future ML and LLM classifiers.](docs/images/phase-2-ticket-routing.png)

### Solution 1: Tightly Coupled Architecture

The main application calls a single classification function that selects the rule-based classifier, OpenAI, or Ollama through conditional branches. Adding a classification method requires modifying that function.

![Tightly coupled architecture showing the main application calling a classification function with branches for rule-based routing, OpenAI, and Ollama.](docs/images/tightly-coupled-architecture.png)

### Solution 2: Loosely Coupled Architecture

The main application delegates ticket classification to the Ticket Service, which uses a common classifier interface. The service can use a rule-based, OpenAI, or Ollama classifier through the same interface.

![Loosely coupled architecture showing the main application calling the Ticket Service, which uses a shared classifier interface for rule-based, OpenAI, and Ollama implementations.](docs/images/loosely-coupled-architecture.png)
