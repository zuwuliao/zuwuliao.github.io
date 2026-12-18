---
layout: post
title: "Two App Registrations and On-Behalf-Of for MCP Servers on Azure"
categories: Cloud
---

Once an MCP (Model Context Protocol) server leaves the laptop and becomes a shared enterprise service, the hardest part is often not the tools it exposes but **who is allowed to call it, and as whom**. A single MCP server may be reached by Microsoft Copilot, Claude, and MCP Inspector at the same time. Each client signs users in differently, some can hold a secret and some cannot, and the server itself may need to call other APIs, such as Microsoft Graph, as the signed-in user.

On Azure, all of this runs through **Microsoft Entra ID** (formerly Azure AD). Entra ID has its own rules for how a requested scope maps to an app registration, when a client must send a secret, when consent prompts appear, and how a server can exchange a user's token for a new one. These rules explain most of the `AADSTS` errors that show up during setup.

In this post I walk through a working design: an **Application Gateway** in front of an **Azure Web App** with **Easy Auth**, running an MCP server that reads from **Neo4j**. I cover why the design uses **two app registrations**, how the sign-in and token flows work, what each registration needs, how the **on-behalf-of (OBO)** flow lets the server call a downstream API as the user, and how to troubleshoot the errors I hit along the way. Placeholders such as `<tenant-id>` and `<custom-domain>` stand for your own values.

![pic 1](/images/mcp-obo-architecture.png "pic 1")

---

## Key Takeaways

Before going into the details, here are the five points that matter most:

- **The scope picks the resource.** A client asks for a scope such as `https://<custom-domain>/mcp/user_impersonation`. Entra ID issues the token for the app registration that owns that scope's identifier URI.
- **Two registrations separate the roles.** A *client* registration represents the AI tools. A *resource* registration represents the MCP server. Public tools use PKCE, and a web redirect that requires a secret uses one.
- **Authorized client applications suppress consent. They do not restrict access.** The server enforces access through token checks, user assignment, and tenant consent policy.
- **OBO needs a confidential server.** The server exchanges the incoming token for a token to a downstream API using its own secret or certificate. The incoming token is never forwarded.
- **Token refresh needs testing.** Whether a refresh request without a `scope` parameter fails should be tested directly before you settle on a design.

---

## The Components

The architecture has seven parts. Each one has a specific job in the authentication chain, and a misconfiguration in any of them can break sign-in even when the others are correct.

| Component | Role in the flow |
|-----------|------------------|
| Microsoft Copilot, Claude, MCP Inspector | AI clients. They start the sign-in, receive the authorization code, and call the MCP server with the access token. |
| Client app registration (frontend) | The identity for the AI tools, as a public or web-platform client. Holds redirect URIs and an API permission to the server's scope. |
| Resource app registration (backend) | Represents the MCP server. Exposes `user_impersonation`, pre-authorizes clients, and holds the secret or certificate for OBO. |
| Microsoft Entra ID | Authenticates the user, issues authorization codes, and issues tokens for the resource named in the scope. |
| Application Gateway | Routes requests to the Web App. Must forward the `Authorization` header unchanged and keep the original host header. |
| Azure Web App (Easy Auth) | Validates incoming bearer tokens against its allowed audiences before the MCP code runs. |
| MCP server and Neo4j | The server runs MCP tools and queries Neo4j, usually with database credentials or a managed identity. |

---

## Why Two App Registrations

An **app registration** is the identity of an application in Entra ID. It defines the application's client ID, redirect URIs, credentials, the APIs it exposes, and the APIs it is allowed to call. The MCP server and the AI tools that call it have different security needs, so most designs give them separate registrations.

**Public and confidential roles do not mix well**

OAuth 2.0 separates two kinds of clients:

- A **public client** cannot keep a secret. Browser apps, desktop tools, and local developer tools such as MCP Inspector fall into this category. They prove possession of the sign-in with **PKCE** (Proof Key for Code Exchange) instead of a secret.
- A **confidential client** can store a secret or certificate securely and authenticates itself every time it calls the token endpoint.

Copilot, Claude, and Inspector act as public clients (with one exception for Copilot, covered below). The MCP server, on the other hand, needs a secret or certificate for OBO and for Easy Auth's own login flow. Putting both roles on the same registration mixes platform settings that Entra ID treats differently.

**Several clients can share one resource**

Each AI tool can get its own client registration and be **pre-authorized** on the server under *Authorized client applications*. You can add or revoke a tool without changing the server's registration.

**Consent is separated**

An administrator can consent once to the server's scope, while each client keeps its own redirect URIs and settings.

**OBO depends on it**

A public client registration cannot cleanly perform the confidential OBO exchange, so the server's registration stays confidential.

A single registration can work if you have one client, a server with no downstream calls, and no secret requirement. It becomes harder to manage as you add clients or as the server needs a secret for OBO. I compare the two designs in detail later in this post.

![pic 2](/images/mcp-obo-two-registrations.png "pic 2")

---

## How Sign-In Works

All three AI clients use the **authorization code flow**. A user signs in interactively, and the client receives a delegated token that carries the user's identity. Pic 3 shows the sequence.

![pic 3](/images/mcp-obo-signin-flow.png "pic 3")

The steps are:

1. The AI tool sends the user to Entra ID's `/authorize` endpoint with its client ID, redirect URI, PKCE code challenge, and the scope, for example `https://<custom-domain>/mcp/user_impersonation offline_access`.
2. The user signs in. If the client is pre-authorized on the resource, the consent prompt is skipped.
3. Entra ID redirects to the tool's callback URL with an authorization code.
4. The tool exchanges the code at `/token`, sending the PKCE code verifier and, for a web-platform redirect, the client secret.
5. Entra ID returns an access token whose `aud` (audience) is the resource and whose `scp` (scope) claim is `user_impersonation`.
6. The tool calls the MCP server with `Authorization: Bearer <access token>`.
7. Easy Auth or the server checks the issuer, audience, and scope, then runs the requested tool.

**Where the Scope Appears**

A common point of confusion is where the scope actually travels. It is never sent as its own HTTP header. It appears in four places:

| Location | How the scope appears |
|----------|----------------------|
| Authorization request | Query parameter `scope` on the `/authorize` URL. |
| Token request | Form-body parameter `scope` on `/token`. On a refresh request, whether it is present is still an open question (see *Open Items and Risks*). |
| Access token | Claim `scp` inside the JWT, listing granted scopes such as `user_impersonation`. |
| Server challenge | `scope=` in the `WWW-Authenticate` response header, and `scopes_supported` in the protected resource metadata. This tells the client what to request. |

**Which App Does the Token Belong To?**

This is the core rule that makes the two-registration design work. Entra ID takes the **resource part** of the requested scope and looks for the app registration that owns that **Application ID URI**. For example, a scope of `api://<resource-client-id>/user_impersonation` resolves to the registration with that URI.

The resource must define the scope under **Expose an API**. Without an exposed scope, Entra ID cannot issue a delegated token for that resource, and the request fails.

The frontend's **API permissions** and the resource's **Authorized client applications** then decide whether the user gets the token without an error or a consent prompt.

One subtle detail: the access token's `aud` claim is normally the resource's **client ID (GUID)**, not its URI. The Web App's allowed token audiences must therefore include the GUID, or Easy Auth will reject tokens that are otherwise valid.

---

## Required Configuration

The settings below are what each component needs. Confirm each value in the Azure portal, since names and locations change between portal versions.

**Resource Registration (MCP Server)**

| Setting | Required value |
|---------|----------------|
| Application ID URI | `https://<custom-domain>/mcp` (or `api://<client-id>`). Must be unique in the tenant, so no other registration can own it. |
| Exposed scope | `user_impersonation`, enabled. Without it, Entra ID cannot issue a token for this resource. |
| Authorized client applications | The client registration's client ID, granted `user_impersonation`. This suppresses the consent prompt for that client. |
| Redirect URI | `https://<custom-domain>/.auth/login/aad/callback` for Easy Auth's own login flow. |
| Credential | Client secret or certificate. Required for OBO and for Easy Auth's own login flow. |
| API permissions | Only the downstream APIs the server calls through OBO, such as Microsoft Graph delegated `User.Read`, with admin consent. |
| Assignment required (optional) | On the Enterprise application, set to *Yes* and assign users or groups, so Entra ID refuses tokens to everyone else. |

**Client Registration (Copilot, Claude, Inspector)**

| Setting | Required value |
|---------|----------------|
| Redirect URIs | Grouped by platform. Copilot's consent-domain redirect goes under **Web** because it uses a secret. MCP Inspector's `http://127.0.0.1:6274/oauth/callback` goes under **Single-page application** or **Mobile and desktop**. Check Claude's `https://claude.ai/api/mcp/auth_callback` the same way. |
| API permission | The resource's `user_impersonation` scope, delegated. |
| Client secret | Only if a tool's web redirect requires one, such as Copilot's connector. Set an expiry date and rotate it. |
| Allow public client flows | Match the platform choices above. *Yes* for PKCE-only tools. |

**Azure Web App and Easy Auth**

- **Allowed token audiences** includes both the resource's client GUID and its custom-domain URI.
- **Unauthenticated requests** is set to *allow without redirect* when the app only validates bearer tokens. The MCP endpoint then returns a `401` challenge instead of redirecting to a sign-in page, which MCP clients cannot follow.
- **Protected resource metadata** at `/.well-known/oauth-protected-resource/mcp` returns `resource`, `authorization_servers`, and `scopes_supported`. The scope must match the one the resource exposes.

**Application Gateway**

- Forwards the `Authorization` header unchanged to the Web App.
- Keeps the host header that matches the custom domain. If the host is rewritten, Easy Auth rejects the token even when the registrations are correct.
- Does not block the protected resource metadata path or the MCP path, since AI clients must reach both before they have a token.

**Verifying the Endpoint**

A quick `curl` without a token is the fastest health check. It should return a `401` with a `WWW-Authenticate` header that names the scope and the metadata URL:

```
curl -i https://<custom-domain>/mcp

HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="<custom-domain>", scope="https://<custom-domain>/mcp/user_impersonation", resource_metadata="https://<custom-domain>/.well-known/oauth-protected-resource/mcp"
```

The metadata URL should return JSON with the same `resource` and `scopes_supported` values. The client's configured scope must match these exactly, character for character.

---

## How On-Behalf-Of Works

OBO applies when the MCP server must call another API **as the signed-in user**, such as Microsoft Graph. The server receives **Token A** from the client and exchanges it for **Token B**, which it uses for the downstream call.

![pic 4](/images/mcp-obo-exchange.png "pic 4")

The exchange is a POST to the token endpoint using the JWT bearer grant:

```
POST https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer
&client_id=<resource-client-id>
&client_secret=<secret>
&assertion=<incoming access token (Token A)>
&scope=https://graph.microsoft.com/User.Read
&requested_token_use=on_behalf_of
```

**Rules for OBO**

1. **Validate Token A first.** Its `aud` must be the server's own app, and its `scp` must include `user_impersonation`.
2. **Authenticate the server.** The `client_secret` or certificate proves the server's identity. This is why the server must be a confidential client.
3. **Never forward Token A.** Its audience is the MCP server, so the downstream API rejects it. Always exchange it for a new token.
4. **Token B has its own audience.** Its `aud` is the downstream API, and its `scp` lists that API's permissions. The user's identity (`oid`, `upn`) carries through.
5. **Declare the downstream permission.** The server's registration needs the downstream API permission with admin consent, or the exchange fails with a consent error such as `AADSTS65001`.
6. **Neo4j usually does not need OBO.** The server connects with database credentials or a managed identity unless Neo4j itself is protected by Entra ID.

OBO also works with a single registration, since the exchange uses the same `client_id` and secret. The real question is whether that same app can also serve the public clients, which I cover in the comparison below.

---

## Client-Specific Notes

**Microsoft Copilot**

The Copilot connector's OAuth form asks for a client ID and a client secret. Its redirect goes to Azure's consent domain (`global.consent.azure-apim.net`), which is a web-platform redirect, so Entra ID expects the secret when it redeems the code.

Use the **authorization code** flow, not **client credentials**. Client credentials produces an app-only token with no user, which cannot carry a delegated scope such as `user_impersonation`.

In the dynamic OAuth option, Copilot did not offer a client ID field. Use the **manual OAuth** option instead, with the client ID, the authorization and token URLs for your tenant, and the resource's scope.

**Claude**

Claude uses a PKCE sign-in with a callback under `claude.ai`. Its refresh requests may not include `scope`. Confirm this with a direct refresh test before you decide on the registration layout.

**MCP Inspector**

Inspector is the best tool for isolating problems. If Inspector can list tools with the same scope and audience that Copilot uses, the server side works and the problem is in the client's configuration.

---

## Authorization Code or Client Credentials?

Having both a client ID and a client secret does not tell you which flow a connector is using, because both OAuth flows use them. The difference is **whether a user signs in**. Check the behavior and the evidence rather than the form fields.

1. **Check the connector's grant type setting.** If the form offers a grant type or "Authorization code" option, select it. If there is no grant type field, the other fields usually decide the flow: an authorization URL plus a redirect URL means authorization code, while a token URL with no sign-in step means client credentials.

2. **Watch the connection setup.**
   - *Authorization code:* Copilot redirects you to the Microsoft sign-in page and then back to `global.consent.azure-apim.net`. You see an account picker or a consent prompt.
   - *Client credentials:* no sign-in page appears. The connection is made directly with the secret.

   Client credentials never uses a redirect, so if Copilot redirects to the consent domain you registered, the flow is authorization code.

3. **Check the Entra sign-in logs.** In *Microsoft Entra ID > Monitoring > Sign-in logs*, filter by the frontend client ID:
   - *Authorization code:* an **interactive user sign-in** entry with a user name and an authentication requirement of single-factor or multifactor.
   - *Client credentials:* a **service principal sign-in** entry with no user.

4. **Decode the token** at [jwt.ms](https://jwt.ms) or with a local decoder:
   - *Authorization code:* has `scp` (for example `user_impersonation`), and `upn` or `oid` identifies the user. No `idtyp` claim.
   - *Client credentials:* has `roles` and `idtyp: app`, with no `scp` or user claims.

5. **Confirm the scope format.** Authorization code uses a delegated scope such as `https://<custom-domain>/mcp/user_impersonation`. Client credentials uses `<resource>/.default`.

If the sign-in logs or the decoded token show a user, the flow is authorization code. If you see a service principal with no user, the connector is using client credentials, and the scope and consent setup would need to change.

---

## One Registration or Two?

| Concern | Two registrations | One registration |
|---------|-------------------|------------------|
| Public clients (PKCE) | Clean. Clients stay public on their own registration. | Works only if the same app can be public for those redirects. Needs testing. |
| Web redirect with secret (Copilot) | Secret stays on the client registration. | Secret added to the same registration, which then has mixed platform settings. |
| OBO from the server | Confidential resource registration. Standard pattern. | Works with the same secret, if the public clients still sign in. |
| Several clients | Each client added to Authorized client applications. Easy to add or revoke. | Every client shares one registration. Changes affect all of them. |
| Permissions and consent | Separated by role. | Mixed. Harder to audit. |
| Setup effort | More objects to maintain. | Fewer objects. Good for one client with no OBO. |

One registration is reasonable for a single client, a server with no downstream calls, and no secret requirement on the public flow. **Two registrations is the standard recommendation** once you have several clients, a web redirect that needs a secret, or OBO.

---

## Open Items and Risks

- **Refresh without scope.** Claude's refresh requests may omit `scope`. Test a refresh with a valid refresh token, first without `scope` and then with the full scope plus `offline_access`. Splitting the registrations does not change whether a refresh includes the scope, so base the decision on the test result.
- **Single-registration behavior is unverified.** I have not confirmed in this setup whether Entra ID accepts both public PKCE flows and a secret-based OBO exchange on the same registration. To test it, add a secret, run an Inspector sign-in, and then run the OBO request with that token.
- **Secret handling.** Any client secret stored in a connector is a credential. Record its expiry date, store it in a secret manager where possible, and rotate it before it expires.
- **Tools not appearing.** A successful connection does not guarantee that the client calls `tools/list`. Check the Web App logs or Application Insights for requests from the client after sign-in. If none arrive, the problem is in the connector's endpoint, transport, or cached definition rather than the token.

---

## Troubleshooting Reference

These are the errors I ran into during this setup, with their usual causes.

| Error | Meaning and typical fix |
|-------|------------------------|
| `AADSTS90009` | The app requested a token for itself using its `api://` URI. Use the GUID form of the scope, or request the resource's scope from a different app. |
| `AADSTS700025` | The client is public, but a client secret was sent. Remove the secret, or move the redirect to the correct platform so the registration is confidential. |
| `AADSTS7000218` | A confidential client sent no secret. Add the secret to the connector, or move the redirect to a public platform. |
| `AADSTS650056` / `AADSTS500011` | The scope or resource does not exist in the tenant, or the app does not define the requested scope. Check *Expose an API* and the scope spelling. |
| `AADSTS65001` | Consent is missing. Grant admin consent for the permission, or pre-authorize the client under *Authorized client applications*. |
| `AADSTS50011` | The redirect URI in the request does not match one registered on the app. Check the platform and the exact URI, including any trailing slash. |
| 403 "Ip Forbidden" on log stream | The SCM (Kudu) site blocks your IP. It does not affect the MCP endpoint. Allow your IP in the SCM access restrictions, or use Application Insights. |

---

## Glossary

| Term | Meaning |
|------|---------|
| Access token | A JWT that a client presents to a resource. Its `aud` names the resource and its `scp` names the granted scopes. |
| Audience (`aud`) | The resource the token is meant for. The resource must reject tokens whose audience is someone else. |
| Authorized client applications | Pre-authorization of client IDs for a resource's scope. Suppresses consent prompts but does not restrict callers. |
| OBO (on-behalf-of) | A server exchanges an incoming user token for a new token to a downstream API, keeping the user's identity. |
| PKCE | Proof Key for Code Exchange. A per-sign-in code challenge that lets public clients use the authorization code flow without a secret. |
| Public client | An app that cannot keep a secret, such as a browser or desktop tool. Uses PKCE. |
| Confidential client | An app that can keep a secret or certificate and authenticates when it calls the token endpoint. |
| `user_impersonation` | A delegated scope exposed by the resource. It lets a client act for the signed-in user. |

---

## Summary

Securing a shared MCP server with Entra ID comes down to a few rules. The **scope decides which resource** a token is issued for. **Two app registrations** keep public AI clients and the confidential MCP server apart, so each can be configured, consented, and revoked on its own. **Easy Auth and the Application Gateway** must preserve the `Authorization` and host headers and accept the resource's GUID as an audience. When the server needs to reach downstream APIs as the user, **OBO** exchanges the incoming token for a new one instead of forwarding it.

If you are starting out, build the two-registration layout first, verify the `401` challenge and the protected resource metadata with `curl`, get MCP Inspector working end to end, and only then add Copilot and Claude. When something breaks, decode the token and read the sign-in logs before you change a registration. The `aud`, `scp`, and sign-in type usually point straight to the cause.
