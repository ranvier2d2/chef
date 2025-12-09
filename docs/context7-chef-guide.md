# Context7 MCP Usage Guide for Chef Development

This guide documents how to use Context7 MCP to pull documentation for Convex, Chef, and WorkOS during development sessions.

## Overview

Context7 is an MCP (Model Context Protocol) server that provides access to up-to-date documentation for various libraries and frameworks. It enables AI assistants to retrieve relevant code examples and conceptual guides on demand.

## Available Tools

Context7 provides two main tools:

### resolve-library-id

Resolves a package/product name to a Context7-compatible library ID. Call this first unless you already know the exact library ID.

### get-library-docs

Fetches documentation for a library using its Context7-compatible library ID. Supports two modes:

- `mode='code'` (default): API references and code examples
- `mode='info'`: Conceptual guides and architectural information

## Recommended Library IDs for Chef Development

### Convex (Primary Backend Platform)

| Library ID                          | Description               | Snippets | Best For                                                 |
| ----------------------------------- | ------------------------- | -------- | -------------------------------------------------------- |
| `/llmstxt/convex_dev_llms-full_txt` | Full Convex documentation | 6759     | Comprehensive API reference, queries, mutations, actions |
| `/llmstxt/convex_dev_llms_txt`      | Condensed Convex docs     | 2151     | Quick lookups, higher benchmark score (96.3)             |
| `/get-convex/convex-js`             | Convex JS client library  | 87       | Client-side integration, React hooks                     |

### WorkOS (Authentication)

| Library ID                      | Description               | Snippets | Best For                                      |
| ------------------------------- | ------------------------- | -------- | --------------------------------------------- |
| `/llmstxt/workos_llms-full_txt` | Full WorkOS documentation | 203447   | Authentication flows, SSO, user management    |
| `/websites/workos_reference`    | WorkOS API reference      | 1529     | API endpoints, SDK methods                    |
| `/workos/workos-node`           | WorkOS Node SDK           | 57       | Node.js integration (highest benchmark: 82.2) |

### Chef (This Repository)

| Library ID         | Description          | Snippets | Best For                               |
| ------------------ | -------------------- | -------- | -------------------------------------- |
| `/get-convex/chef` | Chef repository docs | 56       | Development setup, deployment, testing |

### Related Convex Components

| Library ID                 | Description             | Snippets | Best For                                    |
| -------------------------- | ----------------------- | -------- | ------------------------------------------- |
| `/get-convex/agent`        | Convex Agent component  | 202      | AI agent workflows, LLM integration         |
| `/get-convex/rate-limiter` | Rate limiting component | 14       | Application-level rate limiting             |
| `/get-convex/convex-ents`  | Convex Ents ORM         | 121      | Relationship management, row-level security |

## Example Usage

### Finding a Library ID

```
resolve-library-id: {"libraryName": "convex"}
```

This returns a list of matching libraries with their Context7-compatible IDs, snippet counts, and benchmark scores.

### Fetching Documentation

#### Convex Queries (Code Examples)

```
get-library-docs: {
  "context7CompatibleLibraryID": "/llmstxt/convex_dev_llms-full_txt",
  "mode": "code",
  "topic": "queries"
}
```

#### Convex Mutations (Code Examples)

```
get-library-docs: {
  "context7CompatibleLibraryID": "/llmstxt/convex_dev_llms-full_txt",
  "mode": "code",
  "topic": "mutations"
}
```

#### Convex Actions (Code Examples)

```
get-library-docs: {
  "context7CompatibleLibraryID": "/llmstxt/convex_dev_llms-full_txt",
  "mode": "code",
  "topic": "actions"
}
```

#### Convex Schema Design

```
get-library-docs: {
  "context7CompatibleLibraryID": "/llmstxt/convex_dev_llms-full_txt",
  "mode": "code",
  "topic": "schema"
}
```

#### WorkOS Authentication

```
get-library-docs: {
  "context7CompatibleLibraryID": "/llmstxt/workos_llms-full_txt",
  "mode": "code",
  "topic": "authentication"
}
```

#### Chef Development Setup

```
get-library-docs: {
  "context7CompatibleLibraryID": "/get-convex/chef",
  "mode": "code"
}
```

### Pagination

If the initial results are insufficient, use the `page` parameter:

```
get-library-docs: {
  "context7CompatibleLibraryID": "/llmstxt/convex_dev_llms-full_txt",
  "mode": "code",
  "topic": "queries",
  "page": 2
}
```

## Topic Suggestions by Domain

### Convex Topics

- `queries` - Read-only database operations
- `mutations` - Database write operations
- `actions` - External API calls, side effects
- `schema` - Database schema definition
- `indexes` - Query optimization
- `authentication` - Auth configuration
- `file storage` - File uploads and downloads
- `http endpoints` - HTTP API routes
- `scheduled functions` - Cron jobs and scheduling
- `validators` - Argument and return type validation
- `pagination` - Paginated queries
- `realtime` - Reactive subscriptions

### WorkOS Topics

- `authentication` - User authentication flows
- `sso` - Single Sign-On integration
- `directory sync` - User directory synchronization
- `organizations` - Organization management
- `sessions` - Session management
- `magic auth` - Passwordless authentication
- `oauth` - OAuth flows

### Chef Topics

- `development` - Local development setup
- `deployment` - Deploying to production
- `testing` - Running tests
- `template` - Project template structure

## Documentation Gaps

The following internal packages are NOT indexed in Context7 and must be understood from source code:

### test-kitchen

Located at `test-kitchen/` in the Chef repository. Contains evaluation and testing infrastructure using Braintrust.

Key files to reference:

- `test-kitchen/chefTask.ts` - Task definitions for evaluations
- `test-kitchen/chefScorer.ts` - Scoring logic
- `test-kitchen/initialGeneration.eval.ts` - Braintrust evaluations

### chef-agent

Located at `chef-agent/` in the Chef repository. Contains AI agent logic and prompts.

Key files to reference:

- `chef-agent/prompts/convexGuidelines.ts` - Convex API documentation for the AI
- `chef-agent/prompts/solutionConstraints.ts` - Development environment constraints
- `chef-agent/tools/` - Tool definitions (deploy, edit, view, npmInstall, etc.)
- `chef-agent/ChatContextManager.ts` - Message context preparation

### chefshot

Located at `chefshot/` in the Chef repository. CLI for automated testing using Playwright.

Key files to reference:

- `chefshot/cli.ts` - Command-line interface
- `chefshot/interact.ts` - Browser automation

## Best Practices

1. **Start with resolve-library-id** when unsure of the exact library ID
2. **Use mode='code'** for implementation tasks (default)
3. **Use mode='info'** for architectural understanding (note: not all libraries support this)
4. **Be specific with topics** to get more relevant results
5. **Use pagination** if initial results don't cover your needs
6. **Prefer higher benchmark scores** when multiple library IDs exist for the same library
7. **Check snippet counts** - higher counts generally mean more comprehensive coverage

## MCP Configuration

The `.mcp.json` file in the repository root configures Context7 for this project. See the file for the exact configuration used.
