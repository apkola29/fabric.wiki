# Welcome to the Fabric Toolkit Wiki

Your one-stop shop for programmatically talking to Microsoft Fabric -- because clicking buttons in a portal is *so* 2023.

## What's in the Box?

This repo is a collection of Python scripts that let you interact with Microsoft Fabric APIs using Service Principal (SPN) authentication. Think of it as your CLI-powered alternative to the Fabric portal.

```
You:     "Hey Fabric, what tables do you have?"
Fabric:  "dimension_city, dimension_customer, dimension_date..."
You:     "Cool. Now do that 10,000 times in a loop."
Portal:  *sweats nervously*
Script:  "Done."
```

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
