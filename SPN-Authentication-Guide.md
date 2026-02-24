# SPN Authentication Guide

Every project in this repo uses the same authentication pattern. Once you understand it, you understand all of them.

## The 30-Second Version

```
Your SPN credentials
        |
        v
   Microsoft Entra ID
   (login.microsoftonline.com)
        |
        v
   Bearer Token  <-- This is your golden ticket
        |
        v
   Fabric / Power BI APIs
```

## How It Actually Works

### Step 1: Get a Token

All projects hit the same OAuth2 endpoint:

```
POST https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/token

Body:
  grant_type    = client_credentials
  client_id     = {your SPN's Application ID}
  client_secret = {your SPN's secret}
  scope         = {depends on which API you're calling}
```

### Step 2: Use the Token

Every subsequent API call includes:
```
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJS...
```

That's it. No cookies, no sessions, no "please log in again." The token is valid for about an hour.

## The Scope Matters

Different APIs need different scopes. This trips people up:

| API | Scope | Used by |
|---|---|---|
| Fabric REST API | `https://api.fabric.microsoft.com/.default` | api-connectivity, data-agent-spn, mcp-client |
| Power BI REST API | `https://analysis.windows.net/powerbi/api/.default` | semantic-model-dax |

Using the wrong scope is like bringing a movie ticket to a concert -- valid credential, wrong venue.

## What You Need from Your Azure Admin

Before any of this works, someone with Azure admin access needs to:

1. **Create an App Registration** (this gives you the Client ID)
2. **Create a Client Secret** (this is your password -- treat it like one)
3. **Grant workspace access** (Contributor role on the Fabric workspace)

```
Azure Portal
  > App Registrations
    > New Registration
      > Note the Application (client) ID   <-- this is your Client ID
    > Certificates & secrets
      > New client secret
        > Copy the value immediately        <-- you only see it once!

Fabric Portal
  > Workspace
    > Manage access
      > Add the SPN with Contributor role
```

## SPN vs Interactive Auth

| | SPN (Service Principal) | Interactive Browser |
|---|---|---|
| How it works | Client ID + Secret | Browser popup + MFA |
| Good for | Automation, CI/CD, scripts | Ad-hoc queries, testing |
| Token scope | App-level | User-level |
| Limitations | Can't run DAX on Fabric-native models | Must be at keyboard |
| Setup effort | Azure admin required | Just log in |

## Common Auth Mistakes

**"I get 401 on everything"**
> Your secret probably expired. Azure secrets have expiration dates. Check the portal.

**"Token works for listing but not for queries"**
> You're probably using an SPN against a Fabric-native semantic model. Use interactive auth. See [Permissions Deep Dive](Permissions-Deep-Dive).

**"I get a token but it's for the wrong API"**
> Check your scope. `fabric.microsoft.com` and `analysis.windows.net` are different audiences.
