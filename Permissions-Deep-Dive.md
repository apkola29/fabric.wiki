# Permissions Deep Dive

The "why is this 401" survival guide. Because if you've worked with Fabric APIs and SPNs, you've seen this error. Probably more than once.

## The Permissions Stack

Fabric has **four layers** of permissions that must all be satisfied. Missing any one of them = 401. Think of it as a bouncer at every door.

```
Layer 1: Tenant Settings        "Is this type of API call even allowed?"
            |
Layer 2: SPN API Access          "Can service principals use APIs?"
            |
Layer 3: Workspace Role          "Can this SPN see this workspace?"
            |
Layer 4: Item Permissions        "Can this SPN touch this specific item?"
            |
         SUCCESS
```

## Layer 1: Tenant Settings

These are org-wide toggles set by your Power BI / Fabric admin.

**Where:** `app.powerbi.com` > Settings > Admin portal > Tenant settings

| Setting | Section | Must be |
|---|---|---|
| Service principals can call Fabric public APIs | Developer settings | Enabled |
| Allow XMLA endpoints | Integration settings | Enabled |
| Semantic Model Execute Queries REST API | Integration settings | Enabled |

> If any of these are off, no amount of permissions on the workspace or dataset will help. Talk to your admin.

## Layer 2: Workspace Role

The SPN needs a role on the Fabric workspace.

**Where:** Fabric portal > Workspace > Manage access > Add members

| Role | Can list items | Can query agents | Can run DAX |
|---|---|---|---|
| Viewer | Yes | No | No |
| Contributor | Yes | Yes | Maybe* |
| Member | Yes | Yes | Maybe* |
| Admin | Yes | Yes | Maybe* |

*DAX queries require additional item-level permissions (Layer 4).

## Layer 3: Item Permissions

Some operations require permissions on the specific item, not just the workspace.

### Semantic Models (for DAX queries)

| Permission | What it allows |
|---|---|
| Read | View the model metadata |
| Build | Run DAX queries and connect to the model |
| Write | Modify the model |

**Where:** Fabric portal > Semantic Model > Manage permissions

### Data Agents

| Permission | What it allows |
|---|---|
| Contributor (workspace) | Query the agent via API |
| N/A | The agent must be **published** |

## The Fabric-Native DAX Gotcha

Here's the one that will make you question your career choices:

```
SPN has:
  - ReadWriteExplore on the dataset    CHECK
  - Contributor on the workspace        CHECK
  - All tenant settings enabled         CHECK
  - Correct scope in the token          CHECK

Result: 401 PowerBINotAuthorizedException

Reason: The semantic model is Fabric-native (DirectLake/PremiumFiles)
        and SPNs simply cannot run executeQueries against these models.

Fix: Use Interactive Browser auth instead of SPN.
```

This is a **platform limitation**, not a misconfiguration. The same credentials that work perfectly for listing datasets, querying Data Agents, and using Admin APIs will fail on DAX queries against Fabric-native semantic models.

### How to Tell if You're Affected

Check the dataset's `TargetStorageMode` via the Admin API:

```
GET https://api.powerbi.com/v1.0/myorg/admin/datasets/{datasetId}
```

If the response includes `"targetStorageMode": "PremiumFiles"`, you're dealing with a Fabric-native model. Use interactive auth for DAX.

## Permission Errors by Symptom

| What you see | What it means | What to do |
|---|---|---|
| 401 on token request | Wrong tenant/client/secret | Double-check credentials |
| 401 on list items | SPN not added to workspace | Add SPN as Contributor |
| 401 on executeQueries | Missing Build permission OR Fabric-native model | Grant Build; if already granted, use interactive auth |
| 403 on any call | SPN blocked at tenant level | Check tenant admin settings |
| 404 on agent | Wrong agent ID or not published | Verify ID; publish the agent |
| "Stage configuration not found" | Agent isn't published | Publish it in the Fabric portal |
| "Can't add messages to thread" | Orphaned thread from crashed run | Use try/finally to always delete threads |

## The Permission Checklist

When something doesn't work, go through this in order:

- [ ] Client secret hasn't expired
- [ ] Using the correct scope for the API (`fabric.microsoft.com` vs `analysis.windows.net`)
- [ ] Tenant setting "Service principals can call Fabric public APIs" is enabled
- [ ] SPN has Contributor (or higher) on the workspace
- [ ] For DAX: SPN has Build permission on the semantic model
- [ ] For DAX: "Semantic Model Execute Queries REST API" tenant setting is enabled
- [ ] For DAX: "Allow XMLA endpoints" tenant setting is enabled
- [ ] For DAX on Fabric-native models: accept the limitation, use interactive auth
- [ ] For Data Agents: agent is published in the Fabric portal
