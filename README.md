# Catalog AI Agent

**A Windows desktop application that lets users find automotive parts and the vehicles they fit through conversational questions, with database results and query logic available for inspection.**

Investigating a part often requires connecting several pieces of catalog information: another manufacturer’s part number, corresponding catalog parts, and the vehicles those parts fit. Catalog AI Agent brings these connected lookups into one interface, allowing users to ask a question, inspect the returned records, and continue with a follow-up.

The application combines **C#/.NET, WPF, SQL Server, and the OpenAI API**. AI interprets the question and proposes queries; application code validates those queries before SQL Server retrieves the records.

**Status:** Working Windows prototype developed for internal use and demonstrated to stakeholders. This repository contains sanitized original source and offline tests for technical review.

The original application appears as **SMP Intelligence** in the recording and source code.

## The business problem

The existing catalog workflow involved Microsoft Access, SQL Server, and Excel. People investigating parts information needed to understand both the catalog relationships and how to retrieve the relevant records.

A part number was often only the beginning of an investigation. Finding corresponding catalog parts led to further questions about vehicle makes, models, years, and fitment conditions. Answering those questions required navigating the underlying data and expressing the right database query.

I built this prototype to make supported catalog lookups accessible through everyday questions while keeping the underlying records and query details visible for review.

Two industry terms are central to the project:

| Term | Meaning |
| --- | --- |
| **Cross-reference** | A catalog relationship connecting one part number to another. |
| **Vehicle application, or fitment** | The vehicles and associated conditions recorded for a part. |

## What the application does

A user can ask for matching parts, inspect the results in a table, and ask a related question without starting the investigation again. The interface also provides views of the proposed SQL, execution details, and messages exchanged with the AI service.

The recording demonstrates this sequence:

> “What parts do we have that cross to OE number 12692048?”

**OE means original equipment** and refers here to a vehicle manufacturer’s part number. The application retrieves corresponding catalog parts. The user then asks:

> “What applications does it fit?”

The application includes recent questions as context when planning the follow-up, then retrieves the recorded vehicle applications.

![Actual Windows prototype performing a parts lookup and vehicle-application follow-up](https://raw.githubusercontent.com/Kuvelet/SMP-Intelligence/main/assets/smp-demo.gif)

*Recorded from the actual prototype using OpenAI and SQL Server. Company part numbers, internal usernames, and vehicle-count values are blurred. Idle pauses are shortened; the recording is a workflow demonstration, not a response-time benchmark.*

[Watch the narrated walkthrough](https://kuvelet.github.io/portfolio/walkthrough/) · [Recording details](https://github.com/Kuvelet/SMP-Intelligence/blob/main/assets/README.md)

## How a question becomes a result

1. **Submit a question.** The desktop client creates a request with a unique ID and recent questions for conversational context.

2. **Plan the lookup.** The backend sends OpenAI the current question, up to three previous questions, catalog instructions, and descriptions of the approved database fields. The model returns a structured query plan, a clarification request, or an unsupported-request response.

3. **Validate the complete plan.** Application code checks every proposed query against permitted SQL syntax, tables, columns, and functions. All queries must pass before the execution connection is opened.

4. **Retrieve the records.** SQL Server executes the accepted, normalized queries. The backend formats the result tables and summary locally.

5. **Review the answer.** The client matches the response to its request and displays the records alongside inspection views for SQL and model exchanges.

**The AI plans the retrieval; SQL Server supplies the records.** Database result rows are not sent back to the model in this implementation. Questions, recent question history, schema descriptions, and instructions are included in planning requests.

## Technologies and system design

| Technology or component | Role |
| --- | --- |
| **C# / .NET** | Implements planning, validation, database access, diagnostics, and request processing. |
| **WPF — Windows Presentation Foundation** | Provides the Windows interface for conversations, result tables, and inspection views. |
| **OpenAI Responses API** | Produces structured plans from questions and catalog context. |
| **SQL Server / Microsoft.Data.SqlClient** | Stores the catalog records and executes validated queries. |
| **Microsoft ScriptDom** | Parses SQL into a structure the application can inspect and restrict. |
| **Shared-folder queue** | Exchanges requests, status updates, and responses between the desktop client and backend worker. |
| **xUnit / GitHub Actions** | Tests the public source extraction, with automated workflows configured for Windows, Linux, and macOS. |

```mermaid
flowchart LR
    Client["Windows desktop client"] <--> Queue["Shared-folder queue"]
    Queue <--> Worker["Backend worker"]
    Worker <-->|Question, schema, and query plan| AI["OpenAI API"]
    Worker --> Guard["SQL validation"]
    Guard -->|Validated queries| SQL["SQL Server"]
    SQL -->|Result records| Worker
```

The Windows client and shared-folder transport fit the existing environment. Processing runs separately from the interface, allowing the backend to coordinate requests and return results to the correct conversation.

### Design choices and reliability measures

**Constrained database access.** The validator uses an explicit allowlist of SQL syntax and functions. Queries are restricted to two approved logical catalog tables and one read-only `SELECT` statement per result query.

**Validation before execution.** A plan can contain up to three queries. An invalid later query prevents earlier queries from executing.

**Inspectable processing.** The application retains proposed SQL, normalized execution details, and captured model exchanges. Authentication headers are redacted from captured requests.

**Bounded output and execution time.** Database commands have a 40-second timeout, and displayed results are limited to 5,000 rows per table, with additional size limits. These limits do not eliminate expensive database work.

**Request and file handling.** Unique request IDs match replies to questions. Atomic file replacement and bounded retries help handle temporary file-access failures.

These measures constrain operations and make failures easier to investigate. They do not prove that a query uses the correct business interpretation, join, or counting method.

[Read the architecture and tradeoffs](https://github.com/Kuvelet/SMP-Intelligence/blob/main/docs/architecture.md)

## My contribution

I initiated and developed the prototype, combining automotive catalog knowledge with application development.

My work included defining the supported catalog workflows, building the desktop interaction and inspection views, connecting AI planning to SQL Server retrieval, and implementing validation before execution. I also developed request tracking, usage controls, diagnostics, and Windows installation and update tooling.

The catalog database was an existing system. OpenAI supplied the model service, and Microsoft libraries supplied the desktop framework, database driver, and SQL parser. My contribution was designing and implementing the application that connected these components around the catalog workflow.

I used AI coding assistance while defining requirements, directing iterations, and reviewing application behavior.

## Why it matters

The useful output is a set of database records that a person can examine: matching parts, their recorded vehicle applications, and relevant notes.

The prototype demonstrates that an initial lookup and a related follow-up can be handled within one conversation. Users can investigate supported questions without writing each database query themselves, while technical reviewers can inspect how the answer was retrieved.

Easier access to catalog information is the intended benefit. **Employee adoption, time savings, and overall answer accuracy have not been measured.**

## Current scope

The project is a working Windows prototype focused on part cross-references and vehicle applications. It supports conversational lookups, follow-up questions, tabular results, and inspection of SQL and model exchanges.

The public repository provides sanitized original backend components, selected desktop source, and offline tests for technical review. The complete internal application and its company deployment infrastructure are outside the public package.

The documented test suite contains **106 offline cases** covering query validation, model-response handling, execution boundaries, diagnostics, result presentation, and usage accounting. These tests use fictional schemas and controlled responses without connecting to OpenAI or SQL Server.

The recording demonstrates the application working with its real integrations. Broader answer-quality evaluation against independently checked results and a limited employee pilot are planned next steps. A browser-based version with company sign-in remains a future direction.

[Validation evidence and evaluation plan](https://github.com/Kuvelet/SMP-Intelligence/blob/main/docs/validation.md)

## Technical review and setup

### What is included publicly

This repository contains **sanitized source extracted from the original application**, with public packaging and test infrastructure identified separately.

Company connections, credentials, private catalog instructions, operational records, and deployment infrastructure are excluded. The full desktop client, worker host, installer, and updater are not distributed.

The public library retains the actual API and SQL Server integration code for inspection. Tests use replaceable HTTP and database boundaries so they can exercise the retained logic without accessing company systems.

### Where to start in the source

| Review area | Source |
| --- | --- |
| Planning, response handling, and local summaries | [Lookup.cs](https://github.com/Kuvelet/SMP-Intelligence/blob/main/src/Smp.Core/Lookup.cs) |
| Instructions and conversational context | [PlanningKnowledge.cs](https://github.com/Kuvelet/SMP-Intelligence/blob/main/src/Smp.Core/PlanningKnowledge.cs) |
| SQL parsing and validation | [SqlGuard.cs](https://github.com/Kuvelet/SMP-Intelligence/blob/main/src/Smp.Core/SqlGuard.cs) |
| Execution order and result handling | [Database.cs](https://github.com/Kuvelet/SMP-Intelligence/blob/main/src/Smp.Core/Database.cs) |
| Desktop SQL and model-exchange views | [Transparency.cs](https://github.com/Kuvelet/SMP-Intelligence/blob/main/source-excerpts/Desktop/Transparency.cs) |
| Offline regression tests | [Test suite](https://github.com/Kuvelet/SMP-Intelligence/tree/main/tests/Smp.Core.Tests) |

### Run the offline tests

The original Windows application targets **.NET 8**. The public extraction and tests target **.NET 10**.

With the .NET 10 SDK installed, run these commands from the repository root:

```sh
dotnet restore SmpCaseStudy.slnx --locked-mode
dotnet test SmpCaseStudy.slnx --no-restore --configuration Release
```

No API key, SQL Server installation, or company access is required for these tests. The initial restore downloads dependencies.

The retained integration code requires explicitly supplied API and SQL connection settings, a model selection, and an approved instruction file. Providing those settings alone does not recreate the internal application; there is no packaged application entry point.

[Source provenance and configuration boundaries](https://github.com/Kuvelet/SMP-Intelligence/blob/main/docs/source-guide.md) · [GitHub Actions test runs](https://github.com/Kuvelet/SMP-Intelligence/actions/workflows/source-ci.yml)

*The narrated walkthrough includes an earlier public sample and its historical test count. Its application footage shows the real prototype; use this README and the source guide for the current repository contents.*

Built by [Can Kuvelet](https://kuvelet.github.io/portfolio/).
