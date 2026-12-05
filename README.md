# CodeMind AI – POC 1.0

**Tagline:** Intelligence for every line of code.

A local-first developer intelligence proof of concept. It indexes a Java repository, extracts Java types and methods with JavaParser, retrieves relevant code chunks using a lightweight lexical search, and asks a local Ollama model to explain the retrieved evidence.

## What works in this POC

- Local repository indexing using an absolute folder path.
- Java AST extraction for top-level types and methods.
- Text chunking for XML, YAML, properties, Markdown, JSON, SQL, JavaScript and TypeScript.
- Keyword-based retrieval of relevant code chunks.
- Ollama chat integration with source-file and line-range evidence.
- A browser-based developer workspace served by Spring Boot.
- Graceful fallback when Ollama is unavailable.

## Important scope notes

This is a demonstrable POC, not a production-ready enterprise product. Retrieval is currently in-memory and lexical; PostgreSQL/pgvector, Neo4j, GitHub OAuth, multi-user access, robust call-graph analysis, and automated test execution are future milestones. The POC does not execute generated code or change repository files.

## Prerequisites

- Java 17 or later
- Maven 3.8+
- Ollama installed locally (optional for indexing; required for LLM-generated answers)
- A local Git checkout of a Java project to analyze

## 1. Start Ollama

Install Ollama from https://ollama.com and run:

```bash
ollama pull qwen2.5-coder:7b
ollama serve
```

If your machine has limited memory, choose a smaller model and set `OLLAMA_MODEL` accordingly. The model must support Ollama's `/api/chat` endpoint.

## 2. Start CodeMind AI

From this folder:

```bash
mvn spring-boot:run
```

Or build and run:

```bash
mvn clean package
java -jar target/codemind-ai-poc-1.0.0.jar
```

Open http://localhost:8080.

## 3. Index a repository

Enter the absolute path to a local repository folder in the UI, for example:

```text
/Users/your-user/workspace/customer-service
```

Click **Analyze repository**. The backend process must be able to read that path. This POC indexes the current working tree, not Git history.

## 4. Ask questions

Try questions such as:

- Explain the customer onboarding flow.
- Where are the REST controllers defined?
- Explain what `CustomerService` does.
- Find code related to payment processing.
- Which repository classes access customer data?

The answer includes the retrieved source files, symbols and line ranges. Always verify generated explanations against the source.

## API quick reference

### Health

```bash
curl http://localhost:8080/api/health
```

### Index a local repository

```bash
curl -X POST http://localhost:8080/api/projects/index \
  -H 'Content-Type: application/json' \
  -d '{"repositoryPath":"/absolute/path/to/your/repository"}'
```

### Ask a question

```bash
curl -X POST http://localhost:8080/api/assistant/chat \
  -H 'Content-Type: application/json' \
  -d '{"question":"Explain the customer onboarding flow"}'
```

### Current index

```bash
curl http://localhost:8080/api/projects/current
```

## Configuration

Defaults are in `src/main/resources/application.yml`.

```bash
OLLAMA_URL=http://localhost:11434
OLLAMA_MODEL=qwen2.5-coder:7b
```

## Security warning

Run this POC only on a trusted local machine. The repository-index endpoint accepts a filesystem path and reads files accessible to the backend process. Do not expose the service to a public network. Do not index secrets, private keys, `.env` files or sensitive production data. Before enterprise use, add authentication, authorization, path allow-listing, secret scanning, audit logs, tenant isolation and secure credential handling.

## Current architecture

```text
Browser UI
   |
   v
Spring Boot REST API
   |
   +--> Repository Index Service
   |       +--> File filtering
   |       +--> JavaParser AST extraction
   |       +--> Text chunking
   |       +--> In-memory code index
   |
   +--> Developer Assistant Service
           +--> Lexical retrieval
           +--> Context assembly
           +--> Ollama /api/chat
           +--> Answer + evidence
```

## Suggested next milestones

1. Replace lexical retrieval with embeddings and PostgreSQL + pgvector.
2. Add a proper GitHub App integration and branch/commit-aware indexing.
3. Add a dependency graph using imports, annotations, injected beans and method calls.
4. Add a dedicated debugging workflow for stack traces and logs.
5. Add impact analysis using the dependency graph and Git diffs.
6. Add Angular frontend, authentication, RBAC and project isolation for enterprise deployment.
