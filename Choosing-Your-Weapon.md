# Choosing Your Weapon

Three ways to talk to a Fabric Data Agent. Here's how to pick.

## The Contenders

```
                    +-----------------------+
                    |    Fabric Data Agent   |
                    +-----------------------+
                   /                          \
                  /                            \
    +-------------+                        +------------+
    | OpenAI API  |                       |  MCP (JSON-RPC) |
    | (Assistants)|                       |                 |
    +-------------+                        +----------------+ 
    data-agent-spn/                          mcp-client/        
```

## Quick Decision Tree

```
Do you need multi-turn conversations?
  YES -> OpenAI Assistants API (data-agent-spn/)
  NO  -> Keep reading

Are you building an MCP-compatible tool?
  YES -> MCP Client (mcp-client/)
  NO  -> Keep reading


## Feature Comparison

| Feature | OpenAI Assistants API | MCP Client | 
|---|---|---|---|
| **Ask questions in natural language** | Yes | Yes | 
| **Raw DAX queries** | No | No | 
| **Multi-turn conversations** | Yes (threads) | No (stateless) | 
| **Dependencies** | `openai` + `requests` | `requests` only | 
| **Protocol** | REST (OpenAI SDK) | JSON-RPC 2.0 | 
| **Session management** | You manage threads | Stateless | 
| **SPN auth** | Yes | Yes | 
| **Interactive auth** | No | No | 
| **Complexity** | Medium | Low |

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


## Mixing and Matching

Nothing stops you from using multiple approaches:

1. **Start with `api-connectivity/`** to verify your SPN works
2. **Use `mcp-client/`** to discover what the agent knows
3. **Use `data-agent-spn/`** for interactive exploration
