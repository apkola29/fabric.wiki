# API Cheat Sheet

Every endpoint used across all projects, in one place. Bookmark this page.

## Authentication

```
POST https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/token
```

| Parameter | Value |
|---|---|
| `grant_type` | `client_credentials` |
| `client_id` | Your SPN's Application ID |
| `client_secret` | Your SPN's secret value |
| `scope` | See per-API sections below |

---

## Fabric REST API

**Scope:** `https://api.fabric.microsoft.com/.default`

### Workspace Items

```
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/items
```
Returns all items in a workspace: Lakehouses, Notebooks, DataAgents, SemanticModels, etc.

---

## Data Agent - OpenAI Assistants API

**Scope:** `https://api.fabric.microsoft.com/.default`

**Base URL:**
```
https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/dataagents/{agentId}/aiassistant/openai
```

All calls need `?api-version=2024-05-01-preview` appended.

| Step | Method | Path | What it does |
|---|---|---|---|
| 1 | `POST` | `/assistants` | Register an assistant handle |
| 2 | `POST` | `/threads` | Start a conversation |
| 3 | `POST` | `/threads/{threadId}/messages` | Send your question |
| 4 | `POST` | `/threads/{threadId}/runs` | Tell the agent to think |
| 5 | `GET` | `/threads/{threadId}/runs/{runId}` | "Are we there yet?" (poll) |
| 6 | `GET` | `/threads/{threadId}/messages` | Get the answer |
| 7 | `DELETE` | `/threads/{threadId}` | Clean up (always do this!) |

> **Pro tip:** Always wrap steps 3-6 in a `try/finally` with step 7 in the `finally` block. Orphaned threads cause `400 - Can't add messages to thread while a run is active` errors.

---

## Data Agent - MCP (Model Context Protocol)

**Scope:** `https://api.fabric.microsoft.com/.default`

**Endpoint:**
```
POST https://api.fabric.microsoft.com/v1/mcp/workspaces/{workspaceId}/dataagents/{agentId}/agent
```

Uses JSON-RPC 2.0. Three methods:

### 1. Initialize
```json
{
  "jsonrpc": "2.0", "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {"name": "my-client", "version": "1.0.0"}
  }
}
```

### 2. List Tools
```json
{
  "jsonrpc": "2.0", "id": 2,
  "method": "tools/list",
  "params": {}
}
```
Returns the tool name (e.g., `DataAgent_my_agent`) and its input schema.

### 3. Call a Tool
```json
{
  "jsonrpc": "2.0", "id": 3,
  "method": "tools/call",
  "params": {
    "name": "DataAgent_my_agent",
    "arguments": {"userQuestion": "What tables do you have?"}
  }
}
```

> **Gotcha:** The parameter is `userQuestion`, not `question`. Ask me how I know.

---

## Power BI REST API - Semantic Models

**Scope:** `https://analysis.windows.net/powerbi/api/.default`

### List Datasets
```
GET https://api.powerbi.com/v1.0/myorg/groups/{workspaceId}/datasets
```

### Execute DAX Query
```
POST https://api.powerbi.com/v1.0/myorg/datasets/{datasetId}/executeQueries
```
```json
{
  "queries": [
    {"query": "EVALUATE TOPN(5, 'dimension_city')"}
  ]
}
```

> **Warning:** SPNs cannot run DAX queries against Fabric-native (DirectLake/PremiumFiles) semantic models. Use interactive browser auth. See [Permissions Deep Dive](Permissions-Deep-Dive).

---

## Where to Find Your IDs

| ID | Where to find it |
|---|---|
| Tenant ID | Azure portal > Microsoft Entra ID > Overview |
| Client ID | Azure portal > App Registrations > your app > Application (client) ID |
| Client Secret | Azure portal > App Registrations > your app > Certificates & secrets |
| Workspace ID | Fabric portal URL: `app.fabric.microsoft.com/groups/{workspaceId}/...` |
| Agent ID | Fabric portal > Data Agent > Settings > Properties |
| Dataset ID | Listed when you run `list_datasets` or in the Fabric portal URL |
