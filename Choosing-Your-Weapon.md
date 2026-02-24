# Choosing Your Weapon

Three ways to talk to a Fabric Data Agent. Here's how to pick.

## The Contenders

```
                    +-----------------------+
                    |    Fabric Data Agent   |
                    +-----------------------+
                   /           |              \
                  /            |               \
    +-------------+  +----------------+  +------------+
    | OpenAI API  |  |  MCP (JSON-RPC) |  |  DAX Query |
    | (Assistants)|  |                 |  | (Power BI) |
    +-------------+  +----------------+  +------------+
    data-agent-spn/   mcp-client/        semantic-model-dax/
```

## Quick Decision Tree

```
Do you need multi-turn conversations?
  YES -> OpenAI Assistants API (data-agent-spn/)
  NO  -> Keep reading

Are you building an MCP-compatible tool?
  YES -> MCP Client (mcp-client/)
  NO  -> Keep reading

Do you want to run raw DAX queries?
  YES -> DAX Query Client (semantic-model-dax/)
  NO  -> Just pick one, they all work
```

## Feature Comparison

| Feature | OpenAI Assistants API | MCP Client | DAX Query |
|---|---|---|---|
| **Ask questions in natural language** | Yes | Yes | No (DAX only) |
| **Raw DAX queries** | No | No | Yes |
| **Multi-turn conversations** | Yes (threads) | No (stateless) | No |
| **Dependencies** | `openai` + `requests` | `requests` only | `requests` + `azure-identity` |
| **Protocol** | REST (OpenAI SDK) | JSON-RPC 2.0 | REST |
| **Session management** | You manage threads | Stateless | Stateless |
| **SPN auth** | Yes | Yes | List only* |
| **Interactive auth** | No | No | Yes |
| **Complexity** | Medium | Low | Low |

*DAX queries via SPN fail on Fabric-native semantic models. See [Permissions Deep Dive](Permissions-Deep-Dive).

## When to Use What

### OpenAI Assistants API (`data-agent-spn/`)
**Best for: Building chatbot-style applications**

- You want the agent to interpret your question and figure out what data to query
- You need thread-based conversations where context carries over
- You're already familiar with the OpenAI SDK
- You want the richest interaction model

```
You: "How many customers are in each city?"
Agent: "Based on the data, there are 635 customers distributed across..."
```

### MCP Client (`mcp-client/`)
**Best for: Simple integrations and MCP ecosystems**

- You want the lightest possible setup (`requests` only)
- You're integrating with other MCP-compatible tools
- You don't need conversation history
- Each question is independent

```
You: "What tables do you have?"
Agent: "dimension_city, dimension_customer, dimension_date..."
```

### DAX Query (`semantic-model-dax/`)
**Best for: Direct data access and analytics**

- You know DAX and want to run specific queries
- You want raw data, not natural language answers
- You're doing data analysis or building reports
- You need precise control over what gets queried

```
DAX> EVALUATE TOPN(5, dimension_city)
  City | Country | Region | ...
  San Isidro | Argentina | Americas | ...
```

## Mixing and Matching

Nothing stops you from using multiple approaches:

1. **Start with `api-connectivity/`** to verify your SPN works
2. **Use `mcp-client/`** to discover what the agent knows
3. **Use `data-agent-spn/`** for interactive exploration
4. **Use `semantic-model-dax/`** when you need exact data
