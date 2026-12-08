# Catalog AI Agent

**A Windows application for finding automotive parts and the vehicles they fit through everyday questions.**

Automotive catalog work involves connecting a manufacturer’s part number to corresponding catalog parts, then checking which vehicles those parts fit. I built Catalog AI Agent to bring these related questions into one interface, with database results and query details available for review.

The application combines a conversational interface with AI-assisted query planning and controlled access to SQL Server. It appears as **SMP Intelligence** in the recording and original source.

**Status:** Working prototype developed for internal use and demonstrated to stakeholders.

**Core technologies:** C# · .NET 8 · WPF · SQL Server · OpenAI API

## The business problem

The existing catalog workflow involved Microsoft Access, SQL Server, and Excel. People investigating parts information needed to understand how records across these tools related to one another.

A manufacturer’s part number was often only the starting point. Identifying corresponding catalog parts led to another question: which vehicles do those parts fit, and what notes or conditions apply?

I wanted to make these connected lookups accessible without requiring users to write SQL—the language used to query databases—for each supported question.

## What I built

The application lets users ask catalog questions, review returned records in tables, and continue with follow-up questions. It also exposes the proposed SQL and the AI exchange so the interpretation can be inspected.

Two industry terms explain the main workflow:

- **Cross-reference:** A catalog relationship connecting one part number to another.
- **Vehicle application, or fitment:** The vehicle makes, models, years, and associated conditions recorded for a part.

In the recorded example, the user asks:

> “What parts do we have that cross to OE number 12692048?”

**OE means original equipment** and refers here to a vehicle manufacturer’s part number. The application finds corresponding catalog parts. The user then asks:

> “What applications does it fit?”

The application uses recent conversation context to interpret the follow-up and retrieve vehicle application records.

![The real application performing a parts lookup and vehicle follow-up, with sensitive values blurred](https://raw.githubusercontent.com/Kuvelet/SMP-Intelligence/main/assets/smp-demo.gif)

*Recorded from the actual Windows prototype using OpenAI and SQL Server. Company part numbers, usernames, and vehicle-count values are blurred.*

[Watch the two-minute walkthrough](https://kuvelet.github.io/portfolio/walkthrough/) · [Recording details](https://github.com/Kuvelet/SMP-Intelligence/blob/main/assets/README.md)

## How it works

1. **The user asks a question.** The desktop client submits it with a unique request ID and recent questions for context.
2. **The backend requests a plan.** OpenAI receives the question, catalog instructions, and a description of the approved database fields. It returns proposed queries, a clarification request, or an unsupported-request response.
3. **The application validates the queries.** Generated SQL is checked against permitted operations and tables. Every query in a plan must pass before execution begins.
4. **SQL Server returns the records.** The application formats the results locally and sends the response back to the desktop client.
5. **The user reviews the answer.** Tables, query details, and model exchanges remain available for inspection and follow-up.

The AI proposes how to retrieve information; the database supplies the records. Database result rows are not sent back to the model in this implementation.

## Technologies and system design

| Technology or component | Role |
| --- | --- |
| **C# / .NET 8** | Implements the application, background processing, AI integration, and database workflow. |
| **WPF — Windows Presentation Foundation** | Provides the Windows interface for conversations, tables, and query inspection. |
| **OpenAI Responses API** | Connects the application to the model for structured query planning. |
| **SQL Server / Microsoft.Data.SqlClient** | Stores catalog data and executes approved queries through the .NET database driver. |
| **Microsoft ScriptDom** | Parses SQL so the application can inspect its structure and reject unsupported operations. |
| **Shared-folder request queue** | Exchanges questions, processing status, and responses between the client and backend worker. |
| **xUnit / GitHub Actions** | Tests the public source extraction and runs automated checks on Windows, Linux, and macOS. |

```mermaid
flowchart LR
    Client["Windows desktop client"] <--> Queue["Shared-folder queue"]
    Queue <--> Worker["Backend worker"]
    Worker <-->|Question, schema, and query plan| AI["OpenAI"]
    Worker --> Validation["SQL validation"]
    Validation -->|Approved queries| Database["SQL Server"]
    Database -->|Result records| Worker
```

I chose a Windows desktop client and shared-folder communication to fit the existing environment. The backend coordinates processing separately from the interface and is configured to handle up to ten active requests, with additional requests waiting in the queue.

Several implementation choices support reliability:

- **Validate the whole plan first.** An invalid second query prevents the first query from executing.
- **Match responses to requests.** Unique IDs connect each returned answer to the question that produced it.
- **Handle temporary file-access problems.** Bounded retries and atomic file replacement support communication and usage tracking.
- **Keep diagnostic evidence.** Captured model exchanges and query details support troubleshooting; authentication headers are redacted.

These controls limit permitted operations and help explain failures. They do not establish that every AI-generated query answers the business question correctly.

[Architecture and tradeoffs](https://github.com/Kuvelet/SMP-Intelligence/blob/main/docs/architecture.md)

## My contribution

I initiated and developed the prototype, combining automotive catalog knowledge with application development.

I defined the supported workflows and used catalog questions to guide implementation and testing. I built the desktop experience, connected AI planning to database retrieval, and implemented validation before execution.

I also added request tracking, usage controls, diagnostic views, and Windows installation and update tools. My work connected the existing catalog database, OpenAI’s model service, and Microsoft’s application and SQL libraries into a working system.

I used AI coding assistance while defining requirements, directing iterations, and reviewing application behavior.

## Why it matters

The useful output is a set of catalog records that a person can examine: matching parts, their recorded vehicle applications, and supporting notes.

The application brings an initial lookup and its follow-up into one conversation. Users can investigate supported catalog questions without formulating each database query themselves, while knowledgeable reviewers can inspect the returned records and query logic.

The prototype demonstrates this workflow. Its intended benefit is easier access to catalog information; employee adoption, time savings, and answer accuracy have not yet been measured.

## Current status and limitations

The Windows prototype supports conversational catalog lookups, follow-ups, result tables, and inspection of SQL and model exchanges.

The public repository contains **106 offline test cases** covering SQL validation, AI request and response handling, rejection before database execution, concurrent trace isolation, credential redaction, result display, and usage accounting.

These tests use fictional inputs and controlled model responses. They do not evaluate a live AI model or execute queries against SQL Server. Passing them demonstrates the checked software behaviors, not overall answer accuracy or production readiness.

The next planned step is an answer-quality evaluation against independently checked reference results, followed by a limited employee pilot. A browser-based employee application with company sign-in remains a future proposal.

[Validation evidence and evaluation plan](https://github.com/Kuvelet/SMP-Intelligence/blob/main/docs/validation.md)

## Review the code and run the tests

This repository contains **sanitized original source**, rather than a separately rebuilt demonstration application.

Company connections, credentials, private instructions, operational history, and deployment infrastructure are excluded. The public build contains selected backend components and desktop excerpts; it does not recreate the complete internal application.

| Area | Source |
| --- | --- |
| AI planning, response handling, and local summaries | [Lookup.cs](https://github.com/Kuvelet/SMP-Intelligence/blob/main/src/Smp.Core/Lookup.cs) |
| SQL validation | [SqlGuard.cs](https://github.com/Kuvelet/SMP-Intelligence/blob/main/src/Smp.Core/SqlGuard.cs) |
| Database execution and result display rules | [Database.cs](https://github.com/Kuvelet/SMP-Intelligence/blob/main/src/Smp.Core/Database.cs) |
| Desktop SQL and model-exchange views | [Transparency.cs](https://github.com/Kuvelet/SMP-Intelligence/blob/main/source-excerpts/Desktop/Transparency.cs) |
| Automated checks | [Test suite](https://github.com/Kuvelet/SMP-Intelligence/tree/main/tests/Smp.Core.Tests) |

The original application targets .NET 8 on Windows. The public extraction and tests target **.NET 10**.

From the repository root, with the .NET 10 SDK installed:

```sh
dotnet restore SmpCaseStudy.slnx --locked-mode
dotnet test SmpCaseStudy.slnx --no-restore --configuration Release
```

No API key, SQL Server installation, or company access is required. The first restore downloads dependencies.

The [source guide](https://github.com/Kuvelet/SMP-Intelligence/blob/main/docs/source-guide.md) explains the retained code, public adaptations, and configuration boundaries. [Automated test results](https://github.com/Kuvelet/SMP-Intelligence/actions/workflows/source-ci.yml) are available on GitHub.

*The walkthrough preserves an earlier public sample and its historical test count. Its application footage shows the real prototype; this README describes the current repository.*

Built by [Can Kuvelet](https://kuvelet.github.io/portfolio/).
