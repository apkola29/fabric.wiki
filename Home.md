# Welcome to the Fabric Toolkit Wiki

A growing collection of use cases and scripts for working with Microsoft Fabric programmatically. These are real patterns that came out of hands-on work -- things that turned out to be useful enough to share.

More will be added as we explore new use cases.

## What's Here

Each project covers a specific Fabric integration pattern -- SPN authentication, Data Agent APIs, DAX queries, and more. Pick what's relevant to you, ignore the rest.

## Quick Start

1. Clone the repo
2. Pick a project
3. Run the script
4. Enter your SPN creds when prompted
5. Profit

```bash
git clone https://github.com/apkola29/fabric.git
cd fabric/data-agent-spn
pip install -r requirements.txt
python fabric_agent.py
```

## Projects at a Glance

| Project | What it does | Difficulty |
|---|---|---|
| [api-connectivity](https://github.com/apkola29/fabric/tree/master/api-connectivity) | "Can I even connect?" -- the sanity check | Beginner |
| [data-agent-spn](https://github.com/apkola29/fabric/tree/master/data-agent-spn) | Chat with a Data Agent (OpenAI style) | Intermediate |
| [mcp-client](https://github.com/apkola29/fabric/tree/master/mcp-client) | Chat with a Data Agent (MCP style) | Intermediate |
| [semantic-model-dax](https://github.com/apkola29/fabric/tree/master/semantic-model-dax) | Run DAX queries against semantic models | Intermediate |

## Wiki Pages

- **[Home](Home)** -- You are here
- **[SPN Authentication Guide](SPN-Authentication-Guide)** -- How auth works across all projects
- **[API Cheat Sheet](API-Cheat-Sheet)** -- Every endpoint in one place
- **[Choosing Your Weapon](Choosing-Your-Weapon)** -- OpenAI API vs MCP vs DAX -- when to use what
- **[Permissions Deep Dive](Permissions-Deep-Dive)** -- The "why is this 401" survival guide
- **[Lessons Learned](Lessons-Learned)** -- Things we discovered the hard way
