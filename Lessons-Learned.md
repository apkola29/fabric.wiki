# Lessons Learned

Things we discovered the hard way so you don't have to.

---

## 1. The URL is Case-Sensitive (and Lowercase)

The Data Agent API endpoint uses **lowercase** `dataagents`:
```
CORRECT:   /v1/workspaces/{id}/dataagents/{id}/aiassistant/openai
WRONG:     /v1/workspaces/{id}/DataAgents/{id}/aiassistant/openai
WRONG:     /v1/workspaces/{id}/dataAgents/{id}/aiassistant/openai
```

We tried about a dozen URL patterns before finding the right one. The Fabric REST API docs describe `DataAgent` as the item type, but the URL path is all lowercase. Classic.

---

## 2. Always Delete Your Threads

If your script crashes mid-conversation with the OpenAI Assistants API, the thread stays alive on the server. Next time you try to use it, you get:

```
400 - Can't add messages to thread while a run is active
```

**Fix:** Always wrap your conversation in `try/finally`:

```python
thread = client.beta.threads.create()
try:
    # ... send message, create run, poll, get response ...
finally:
    client.beta.threads.delete(thread_id=thread.id)
```

---

## 3. The MCP Parameter is `userQuestion`, Not `question`

When calling a Data Agent tool via MCP:

```json
CORRECT: {"arguments": {"userQuestion": "What tables do you have?"}}
WRONG:   {"arguments": {"question": "What tables do you have?"}}
```

The wrong parameter name gives you: `400 - User question must be provided.`

You'd think the error message would say "use `userQuestion`" but that would be too easy.

---

## 4. Publish Your Agent (Seriously)

The Data Agent API only works with **published** agents. If you skip this step:

```
"Stage configuration not found"
```

Go to the Fabric portal, open the agent, and click **Publish**. Save yourself 30 minutes of debugging.

---

## 5. Two Different Scopes for Two Different APIs

This one is subtle:

```
Fabric API calls:   scope = https://api.fabric.microsoft.com/.default
Power BI API calls: scope = https://analysis.windows.net/powerbi/api/.default
```

They're different OAuth2 audiences. A token scoped for Fabric won't work on Power BI endpoints (or rather, it will for some endpoints but not others, which is even more confusing).

---

## 6. SPNs Can See But Can't Always Touch

An SPN with Contributor + Build permission can:
- List workspace items
- List datasets
- Query Data Agents (OpenAI API)
- Query Data Agents (MCP)
- Use Admin APIs

But the same SPN **cannot**:
- Run DAX queries on Fabric-native (DirectLake/PremiumFiles) semantic models

This isn't a permissions issue. It's a platform limitation. We verified:
- `ReadWriteExplore` permission on the dataset
- All tenant settings enabled for the entire org
- Both scopes, all URL combinations

The only thing that works for DAX on these models is interactive browser auth with a user token.

---

## 7. MCP Can Return SSE Streams

The MCP endpoint sometimes returns `text/event-stream` instead of JSON for `tools/call` responses. Your parser needs to handle both:

```python
content_type = resp.headers.get("Content-Type", "")
if "text/event-stream" in content_type:
    # Parse SSE - extract JSON from "data:" lines
else:
    # Parse regular JSON
```

---

## 8. The `model` Parameter is Ignored

When creating an assistant for a Fabric Data Agent:

```python
client.beta.assistants.create(model="not used")
```

The `model` parameter is required by the OpenAI SDK but completely ignored by Fabric. The agent uses whatever backend model it's configured with. You can pass literally any string.

---

## 9. DateTime Values Can Break DAX Queries

If your dataset has dates before 1899-12-30, the `executeQueries` API will fail with:

```
DatasetExecuteQueriesError: A DateTime value is outside of the
transportation protocol's supported range.
```

**Workaround:** Use `SELECTCOLUMNS` to exclude the problematic date columns, or use `COUNTROWS` for testing:

```dax
EVALUATE ROW("count", COUNTROWS('dimension_city'))
EVALUATE SELECTCOLUMNS(TOPN(5, 'dimension_city'), "City", 'dimension_city'[City])
```

---

## 10. The Admin API Knows All

When debugging permission issues, the Admin API is your best friend:

```
GET https://api.powerbi.com/v1.0/myorg/admin/datasets/{datasetId}/users
```

This shows the actual permissions for every principal on the dataset, including the internal `identifier` (Object ID) vs `graphId` (Application ID). If you're unsure whether your SPN has the right access, this endpoint will tell you the truth.
