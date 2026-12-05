---
layout: post
title: "Managed AI Agent Platforms - An Enterprise Technical Assessment"
categories: AI
---

A year ago, building an AI agent mostly meant picking a framework, writing the planning loop yourself, wiring up tools, and then figuring out where to run it, how to keep its state, and how to stop it from doing something it should not. Today almost every major vendor sells some version of a **managed agent platform**: a service that takes over part of that stack, such as the compute, the session state, the tool loop, or the entire user-facing workflow.

The problem is that "managed agent" now covers very different products. A cloud runtime that hosts your own LangGraph code, a model provider's hosted harness that plans and calls tools for you, a coding agent that opens pull requests, and a personal assistant that runs in a per-user VM are all marketed as managed agents. Comparing them on a single feature list does not work. The right question for an enterprise is not "which platform has the best model?" but "**which layers of the agent stack do we need to control, and which can we safely hand to a provider?**"

In this post I summarize an enterprise technical assessment of ten platforms, based on public documentation reviewed on December 5, 2026: Microsoft Foundry, AWS Bedrock AgentCore, Google Gemini Enterprise Agent Platform, OpenAI Agents API, Claude Managed Agents, Grok Build Cloud Agents, Meta Muse, Microsoft Copilot Studio, ChatGPT Workspace Agents, and LangSmith / LangGraph. I cover the management models, a capability matrix, platform profiles, security and trust boundaries, monitoring and evaluation, delivery, cost, a weighted scorecard, a reference architecture, and a proof-of-concept plan. The tables, diagrams, cost estimator, and scorecard are kept in their original HTML form, and the estimator and scorecard are interactive.

<style>
.map{--map-navy:#142c46;--map-ink:#20334a;--map-teal:#26818c;--map-link:#176b83;--map-line:#dce4e9;--map-soft:#f4f8fa;color:var(--map-ink);font-size:15px;line-height:1.65;margin:22px 0}
.map a{color:var(--map-link)}
.map .map-tablewrap{overflow:auto;margin:18px 0;border:1px solid #d9e3eb;border-radius:6px}
.map table{border-collapse:collapse;width:100%;font-size:13px;line-height:1.5;margin:0}
.map th{background:#1c4059;color:#fff;text-align:left;font-weight:650;vertical-align:top}
.map td,.map th{padding:10px 12px;border:0;border-bottom:1px solid var(--map-line);min-width:105px;vertical-align:top}
.map td:first-child{font-weight:650;min-width:140px}
.map tr:nth-child(even){background:var(--map-soft)}
.map .map-muted{color:#5a7184;font-size:12px;font-weight:400}
.map .map-refs{white-space:nowrap;font-size:11px}
.map .map-refs a{margin-right:3px}
.map .map-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
.map .map-tile{border:1px solid #d8e5ea;padding:15px;border-radius:8px;background:#f6f9fb;font-size:14px}
.map .map-tile strong{display:block;color:#174f68}
.map .map-note{border-left:4px solid #57979c;padding:12px 16px;background:#f3f8f8;margin:16px 0;font-size:14px}
.map .map-diagram{display:grid;gap:10px;text-align:center;margin:22px 0}
.map .map-node{border:1px solid #6f9eae;background:#f1f7f8;border-radius:6px;padding:11px;font-weight:600;font-size:14px}
.map .map-node small{display:block;font-weight:400;color:#476477}
.map .map-arrow{color:#588496;font-size:22px;line-height:1}
.map .map-row{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:10px}
.map .map-profiles{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:14px}
.map .map-profile{border:1px solid #d8e5ea;border-top:4px solid var(--map-teal);border-radius:8px;padding:14px 16px;background:#fff;font-size:13.5px}
.map .map-profile h4{margin:2px 0 8px;color:#234d65;font-size:16px}
.map .map-profile p{margin:6px 0}
.map .map-tag{color:#58758b;font-size:11px;letter-spacing:1px;text-transform:uppercase}
.map .map-controls{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px;margin:15px 0}
.map .map-controls label{font-size:13px;display:block}
.map .map-controls input{width:100%;margin:5px 0;padding:6px;border:1px solid #abbfc9;border-radius:4px;accent-color:var(--map-teal);box-sizing:border-box}
.map .map-controls input[type=range]{padding:0}
.map button{font:inherit;font-size:14px;background:#1c4059;color:#fff;border:0;padding:8px 14px;border-radius:5px;cursor:pointer}
.map button:hover{background:var(--map-link)}
.map .map-metric{font-size:24px;font-weight:700;color:#174f68}
.map .map-barrow{display:grid;grid-template-columns:minmax(120px,220px) 1fr 46px;align-items:center;gap:10px;margin:9px 0;font-size:13px}
.map .map-track{background:#e4ebef;height:14px;border-radius:4px;overflow:hidden}
.map .map-bar{height:100%;background:var(--map-teal);border-radius:4px}
.map ol.map-refslist{padding-left:24px;font-size:13px}
.map ol.map-refslist li{overflow-wrap:anywhere;margin:4px 0}
@media(max-width:700px){.map .map-barrow{grid-template-columns:120px 1fr 40px}}
</style>

---

## 1. Executive Summary

Managed agents are not a single product category. **Cloud infrastructure platforms** host custom agent logic. **Managed harnesses** also own the planning and tool loop. **SaaS agents** package both into user-facing workflows. The right decision depends on which layers the organization must control, not just which model scores highest.

At a high level, the ten platforms fall into six fit areas:

<div class="map">
<div class="map-grid">
<div class="map-tile"><strong>Enterprise engineering</strong>Foundry, AgentCore and Google: shortlist for cloud identity, networking and production lifecycle.</div>
<div class="map-tile"><strong>Autonomous task execution</strong>OpenAI and Claude: managed orchestration and flexible sandboxes.</div>
<div class="map-tile"><strong>Software engineering</strong>Grok Build: repo-centric automation and customer-managed workers.</div>
<div class="map-tile"><strong>Personal productivity</strong>Muse: per-user secure VM and proactive agent; evaluate separately.</div>
<div class="map-tile"><strong>Business workflows</strong>Copilot Studio and Workspace Agents: accessible SaaS development.</div>
<div class="map-tile"><strong>Portability</strong>LangSmith/LangGraph: retain agent logic and deployment options.</div>
</div>
</div>

**Recommendation**

For an Azure-oriented estate, start with **Foundry** for engineering and **Copilot Studio** for business automation. Evaluate **AgentCore** and **Google** as alternatives where workloads or existing cloud investments justify them. Include **Grok** for GitOps and code tasks, **OpenAI/Claude** for document and research automation, and **LangSmith** for portability. Keep **Muse** in a separate personal-agent pilot until enterprise controls are validated.

Some requirements are **hard gates**, not scoring criteria:

- Contractual data handling
- Least-privilege identity
- Private resource access
- Deterministic action authorization
- Incident response
- Exportable evidence
- An acceptable cost per completed task

A high feature score must never override a failed security gate.

---

## 2. Management Models: Who Owns Which Layer?

The most useful way to compare these products is a responsibility model, similar to the IaaS / PaaS / SaaS split in cloud computing. An agent has several layers: business logic, the agent loop (planning, model calls, tool selection), compute lifecycle, session state, tools and access policy, and model inference. Each platform category moves the line between customer and provider at a different point.

The table below assumes cloud-hosted model inference. In every model, the customer remains responsible for use-case policy, data classification, access control at target systems, and acceptance tests.

<div class="map">
<div class="map-tablewrap"><table><thead><tr><th>Layer</th><th>Self-managed</th><th>Managed runtime</th><th>Managed harness</th><th>Managed SaaS</th></tr></thead><tbody>
<tr><td>Business logic</td><td>Customer</td><td>Customer</td><td>Customer config</td><td>Customer config</td></tr>
<tr><td>Agent loop</td><td>Customer</td><td>Customer</td><td>Provider</td><td>Provider</td></tr>
<tr><td>Compute lifecycle</td><td>Customer</td><td>Provider</td><td>Provider or own sandbox</td><td>Provider</td></tr>
<tr><td>Session/state</td><td>Customer</td><td>Shared</td><td>Provider / shared</td><td>Provider</td></tr>
<tr><td>Tools and access policy</td><td>Customer</td><td>Customer / shared</td><td>Customer / shared</td><td>Shared</td></tr>
<tr><td>Model inference</td><td>Provider</td><td>Provider</td><td>Provider</td><td>Provider</td></tr>
<tr><td>Examples</td><td>LangGraph on AKS</td><td>Foundry Hosted / AgentCore Runtime / Google Runtime</td><td>Foundry Prompt / AgentCore Harness / OpenAI / Claude / Grok</td><td>Muse / Copilot / Workspace Agents</td></tr>
</tbody></table></div>
</div>

The key distinction is between a **managed runtime** and a **managed harness**:

- A **managed runtime** runs *your* agent code. You still write the loop; the provider handles containers, scaling, and sessions.
- A **managed harness** runs the *provider's* loop. You configure instructions, tools, and skills; the provider decides when to call the model and which tool to invoke next.

**Trust Boundary: Harness vs Execution**

Many managed harnesses now let you bring your own sandbox or worker so that commands run inside your network. This is useful, but it is easy to overestimate what it gives you:

<div class="map">
<div class="map-diagram">
<div class="map-node">Application / user<small>Identity, task, approved data</small></div>
<div class="map-arrow">↓</div>
<div class="map-node">Managed control plane &amp; agent harness<small>Planning, model calls, state, tool results</small></div>
<div class="map-arrow">↕</div>
<div class="map-row"><div class="map-node">Provider sandbox<small>Provider-managed compute and files</small></div><div class="map-node">Customer executor<small>Private tools and local credentials; returns results</small></div></div>
<div class="map-arrow">↓</div>
<div class="map-node">Enterprise APIs / data<small>Authorize at the resource, not in the prompt</small></div>
</div>
<div class="map-note">A private sandbox or VNet attachment does <strong>not</strong> imply a private harness, private inference, or zero retention. Tool results still flow back to the managed control plane. Trace every data path, including tool payloads, snapshots, logs, backups, and model providers.</div>
</div>

---

## 3. Capability Matrix

The matrix below compares the ten platforms across development model, execution location, identity and security, observability and evaluation, and core strengths. Entries describe product-level capabilities, not a guarantee that every region, plan, model, or deployment mode supports them. "Not verified" does not mean "not supported". Bracketed numbers link to the sources at the end of the post.

<div class="map">
<div class="map-tablewrap"><table><thead><tr><th>Platform / category</th><th>Development</th><th>Execution</th><th>Identity / security</th><th>Observability / evaluation</th><th>Strengths / capability</th></tr></thead><tbody>
<tr><td>Microsoft Foundry<br><span class="map-muted">Enterprise cloud</span> <span class="map-refs"><a href="#map-s1">[1]</a><a href="#map-s2">[2]</a></span></td><td>Portal, SDK, REST; custom containers</td><td>Azure-managed; VNet-integrated hosted runtime</td><td>Entra, RBAC, managed identity; private networking</td><td>Application Insights; traces, metrics, evaluators</td><td>Multi-model catalog; toolboxes, MCP; publishing</td></tr>
<tr><td>AWS Bedrock AgentCore<br><span class="map-muted">Enterprise cloud</span> <span class="map-refs"><a href="#map-s3">[3]</a><a href="#map-s4">[4]</a><a href="#map-s5">[5]</a></span></td><td>Configuration or Python/framework/container</td><td>AWS-managed runtime; VPC options</td><td>IAM, gateway/identity and policy; per-session microVM mode</td><td>CloudWatch, X-Ray, evaluations; enable transaction search</td><td>Modular Memory, Gateway, Browser, Code Interpreter; multiple model providers</td></tr>
<tr><td>Google Gemini Enterprise Agent Platform<br><span class="map-muted">Enterprise cloud</span> <span class="map-refs"><a href="#map-s6">[6]</a><a href="#map-s7">[7]</a></span></td><td>Agent Studio, REST, ADK custom code</td><td>Google-managed sandbox or managed custom runtime</td><td>Google IAM, agent identity, gateway; private networking by service</td><td>Cloud Observability, Gen AI evaluation, topology</td><td>Sessions, Memory Bank, RAG and model catalog; multi-agent ADK</td></tr>
<tr><td>OpenAI Agents API<br><span class="map-muted">Model-native harness</span> <span class="map-refs"><a href="#map-s8">[8]</a><a href="#map-s9">[9]</a><a href="#map-s10">[10]</a><a href="#map-s11">[11]</a></span></td><td>API/SDK; separate Agents SDK for own loop</td><td>OpenAI harness; managed or self-hosted sandbox</td><td>Project/key access; isolation and customer executor; app authorization</td><td>Session traces, events, token usage; OTLP JSON export</td><td>Durable sessions, context compaction, skills, MCP, subagents</td></tr>
<tr><td>Claude Managed Agents<br><span class="map-muted">Model-native harness</span> <span class="map-refs"><a href="#map-s12">[12]</a><a href="#map-s13">[13]</a></span></td><td>API/configuration; separate SDK for custom loop</td><td>Anthropic sandbox or own; full service self-host by request</td><td>Workspace/key controls; isolated sandbox; separate self-host option</td><td>Session events/history; custom quality and ops pipelines</td><td>Asynchronous sessions, skills, MCP, files and shell</td></tr>
<tr><td>Grok Build Cloud Agents<br><span class="map-muted">Engineering agents</span> <span class="map-refs"><a href="#map-s14">[14]</a><a href="#map-s15">[15]</a><a href="#map-s16">[16]</a><a href="#map-s17">[17]</a><a href="#map-s18">[18]</a><a href="#map-s19">[19]</a><a href="#map-s20">[20]</a></span></td><td>Natural language, API, SDK/CLI; v1 API beta</td><td>Isolated managed VM or customer-managed worker/pool</td><td>Enterprise team policies, privacy mode, secrets, outbound workers</td><td>Enterprise OTLP logs/metrics (not spans); analytics and audit APIs</td><td>Repository automation, shell, browser, local MCP, artifacts and pull requests</td></tr>
<tr><td>Meta Muse<br><span class="map-muted">Personal agents</span> <span class="map-refs"><a href="#map-s21">[21]</a><a href="#map-s22">[22]</a><a href="#map-s23">[23]</a></span></td><td>Conversational; agent can perform tasks using its environment</td><td>Dedicated Meta cloud VM per user; optional Confidential VM documented</td><td>Sentinel outbound review, isolated credentials, user approvals</td><td>User activity history; enterprise telemetry/eval not verified</td><td>Persistent user context, browser, proactive work, connected apps</td></tr>
<tr><td>Microsoft Copilot Studio<br><span class="map-muted">Business SaaS</span> <span class="map-refs"><a href="#map-s24">[24]</a></span></td><td>Visual low-code, connectors, Power Platform ALM</td><td>Microsoft Power Platform SaaS</td><td>Entra/RBAC, DLP policies, environment governance</td><td>Analytics, transcripts, testing/evaluation</td><td>M365 and Power Platform integration, business workflows</td></tr>
<tr><td>ChatGPT Workspace Agents<br><span class="map-muted">Business SaaS</span> <span class="map-refs"><a href="#map-s25">[25]</a><a href="#map-s26">[26]</a></span></td><td>Natural language builder; API triggers, schedules</td><td>OpenAI SaaS</td><td>Workspace RBAC, app permissions, user/agent-owned auth</td><td>Preview tests and admin/usage controls; bespoke eval pipeline needed</td><td>Skills, custom MCP, connected apps, Slack and shared workflows</td></tr>
<tr><td>LangSmith / LangGraph<br><span class="map-muted">Framework runtime</span> <span class="map-refs"><a href="#map-s27">[27]</a><a href="#map-s28">[28]</a></span></td><td>Python/TypeScript, Git and deployment config</td><td>Cloud, hybrid or self-hosted deployment options</td><td>Deployment-specific auth, network and tenant controls</td><td>Tracing, offline/online evals; integrations</td><td>Framework and model flexibility, durable workflows</td></tr>
</tbody></table></div>
</div>

**Capability Detail**

The second table focuses on how much of the agent you can customize: whether you can bring your own loop, whether there is a low-code path, how memory and sessions work, how tools are integrated, and whether you can run execution (or the whole service) on your own infrastructure.

<div class="map">
<div class="map-tablewrap"><table><thead><tr><th>Platform</th><th>Custom loop</th><th>Low/no-code</th><th>Memory/session</th><th>Tool integration</th><th>Own execution / service</th></tr></thead><tbody>
<tr><td>Foundry</td><td>Hosted agents</td><td>Prompt portal</td><td>Managed sessions; memory by feature</td><td>MCP, toolboxes, functions</td><td>VNet-integrated hosted; external custom alternative</td></tr>
<tr><td>AgentCore</td><td>Runtime</td><td>Harness config</td><td>Memory service; sessions</td><td>Gateway, MCP, browser, interpreter</td><td>VPC-connected runtime; external custom alternative</td></tr>
<tr><td>Google</td><td>ADK/Runtime</td><td>Agent Studio</td><td>Sessions / Memory Bank</td><td>Registry, gateway, connectors</td><td>Managed runtime or external custom deployment</td></tr>
<tr><td>OpenAI</td><td>Separate SDK</td><td>Separate Workspace Agents</td><td>Durable sessions; long-term design separately</td><td>MCP, skills, shell, functions</td><td>Sandbox only</td></tr>
<tr><td>Claude</td><td>Separate SDK</td><td>API configuration</td><td>Durable sessions; memory by feature</td><td>MCP, skills, shell</td><td>Sandbox or service by request</td></tr>
<tr><td>Grok</td><td>SDK / coding-oriented</td><td>Conversational</td><td>Durable agent / runs</td><td>Local and remote MCP, terminal, browser</td><td>Worker only</td></tr>
<tr><td>Muse</td><td>Not verified as hosting API</td><td>Conversational</td><td>Personal memory</td><td>Browser, connected apps</td><td>No verified customer hosting</td></tr>
<tr><td>Copilot Studio</td><td>Connector/custom API logic</td><td>Visual</td><td>Conversation state</td><td>Connectors, flows</td><td>SaaS</td></tr>
<tr><td>Workspace Agents</td><td>Custom MCP / API trigger</td><td>Conversational</td><td>Workflow context</td><td>Apps, skills, MCP</td><td>SaaS</td></tr>
<tr><td>LangSmith</td><td>Yes</td><td>Limited</td><td>Framework-defined persistence</td><td>Framework-defined tools</td><td>Hybrid / self-hosted options</td></tr>
</tbody></table></div>
</div>

A few patterns stand out:

1. **The three hyperscalers look alike on paper.** Foundry, AgentCore, and Google all offer both a configuration-driven path and a custom-code runtime, plus native identity, private networking, observability, and evaluation. The real differences are cloud coupling, regional availability, and feature maturity.
2. **Model-native harnesses trade control for speed.** OpenAI and Claude give you a strong managed loop with durable sessions, skills, MCP, and shell access very quickly. If you want your own loop, both point you to a separate SDK.
3. **Execution location is now a spectrum.** OpenAI, Claude, and Grok all support customer-run sandboxes or workers. Only Claude documents a path to self-hosting the full service, and that is by request.
4. **SaaS agents optimize for business users.** Copilot Studio and Workspace Agents are the fastest way for non-engineers to build agents, but they are not general-purpose runtimes.

---

## 4. Platform Profiles

Each profile summarizes the architecture, the main limitations, and the best-fit workloads.

<div class="map">
<div class="map-profiles">
<div class="map-profile"><div class="map-tag">Enterprise cloud</div><h4>Microsoft Foundry <span class="map-refs"><a href="#map-s1">[1]</a><a href="#map-s2">[2]</a></span></h4><p><strong>Architecture:</strong> Prompt / hosted agents. Azure-managed; VNet-integrated hosted runtime.</p><p><strong>Limitations:</strong> Azure coupling; subnet capacity, regional availability and feature maturity.</p><p><strong>Best fit:</strong> Secure internal APIs, IT operations, M365 integration.</p></div>
<div class="map-profile"><div class="map-tag">Enterprise cloud</div><h4>AWS Bedrock AgentCore <span class="map-refs"><a href="#map-s3">[3]</a><a href="#map-s4">[4]</a><a href="#map-s5">[5]</a></span></h4><p><strong>Architecture:</strong> Managed Harness / custom Runtime. AWS-managed runtime; VPC options.</p><p><strong>Limitations:</strong> More integration effort; model/provider, policy and regional availability vary.</p><p><strong>Best fit:</strong> Cloud automation, multi-agent infrastructure and custom frameworks.</p></div>
<div class="map-profile"><div class="map-tag">Enterprise cloud</div><h4>Google Gemini Enterprise Agent Platform <span class="map-refs"><a href="#map-s6">[6]</a><a href="#map-s7">[7]</a></span></h4><p><strong>Architecture:</strong> Managed Agents API / Agent Runtime. Google-managed sandbox or managed custom runtime.</p><p><strong>Limitations:</strong> GCP coupling; check supported regions and perimeter compatibility.</p><p><strong>Best fit:</strong> Analytics, search, data-intensive and multimodal agents.</p></div>
<div class="map-profile"><div class="map-tag">Model-native harness</div><h4>OpenAI Agents API <span class="map-refs"><a href="#map-s8">[8]</a><a href="#map-s9">[9]</a><a href="#map-s10">[10]</a><a href="#map-s11">[11]</a></span></h4><p><strong>Architecture:</strong> Managed Codex harness. OpenAI harness; managed or self-hosted sandbox.</p><p><strong>Limitations:</strong> US-only residency and no ZDR for Agents API, even with own sandbox.</p><p><strong>Best fit:</strong> Autonomous research, coding and document workflows.</p></div>
<div class="map-profile"><div class="map-tag">Model-native harness</div><h4>Claude Managed Agents <span class="map-refs"><a href="#map-s12">[12]</a><a href="#map-s13">[13]</a></span></h4><p><strong>Architecture:</strong> Managed Claude harness. Anthropic sandbox or own; full service self-host by request.</p><p><strong>Limitations:</strong> Managed service not ZDR or HIPAA eligible; self-host access and terms require validation.</p><p><strong>Best fit:</strong> Long-running research, coding and file-intensive tasks.</p></div>
<div class="map-profile"><div class="map-tag">Engineering agents</div><h4>Grok Build Cloud Agents <span class="map-refs"><a href="#map-s14">[14]</a><a href="#map-s15">[15]</a><a href="#map-s16">[16]</a><a href="#map-s17">[17]</a></span></h4><p><strong>Architecture:</strong> Managed coding agent loop. Isolated managed VM or customer-managed worker/pool.</p><p><strong>Limitations:</strong> Managed checkout requires code storage; loop/inference stay cloud; API beta.</p><p><strong>Best fit:</strong> Terraform, Python, GitOps, automated code review and CI repair.</p></div>
<div class="map-profile"><div class="map-tag">Personal agents</div><h4>Meta Muse <span class="map-refs"><a href="#map-s21">[21]</a><a href="#map-s22">[22]</a><a href="#map-s23">[23]</a></span></h4><p><strong>Architecture:</strong> Managed personal agent. Dedicated Meta cloud VM per user; optional Confidential VM documented.</p><p><strong>Limitations:</strong> No verified enterprise provisioning/IAM/eval API; confirm Confidential VM eligibility.</p><p><strong>Best fit:</strong> Personal research and productivity, not production app hosting.</p></div>
<div class="map-profile"><div class="map-tag">Business SaaS</div><h4>Microsoft Copilot Studio <span class="map-refs"><a href="#map-s24">[24]</a></span></h4><p><strong>Architecture:</strong> Managed business agents. Microsoft Power Platform SaaS.</p><p><strong>Limitations:</strong> Custom runtime and private reach depend on connectors and topology.</p><p><strong>Best fit:</strong> Departmental process and M365 automation.</p></div>
<div class="map-profile"><div class="map-tag">Business SaaS</div><h4>ChatGPT Workspace Agents <span class="map-refs"><a href="#map-s25">[25]</a><a href="#map-s26">[26]</a></span></h4><p><strong>Architecture:</strong> Shared managed agents. OpenAI SaaS.</p><p><strong>Limitations:</strong> Not general-purpose runtime hosting; shared credentials require care.</p><p><strong>Best fit:</strong> Repeatable knowledge-worker tasks and shared automation.</p></div>
<div class="map-profile"><div class="map-tag">Framework runtime</div><h4>LangSmith / LangGraph <span class="map-refs"><a href="#map-s27">[27]</a><a href="#map-s28">[28]</a></span></h4><p><strong>Architecture:</strong> Customer-owned orchestration. Cloud, hybrid or self-hosted deployment options.</p><p><strong>Limitations:</strong> More platform engineering; verify tier, deployment and support terms.</p><p><strong>Best fit:</strong> Portable engineering-led agents and Kubernetes deployment.</p></div>
</div>
</div>

**Recent Details Requiring Special Attention**

Two of the newer products have details that are easy to misread from marketing material:

- **Muse:** Meta's newer help article describes choosing a Confidential VM, with exceptions for operational metadata and service connection metadata. Validate account eligibility, deployment region, key recovery, and enterprise contractual controls; the general privacy page still describes a future rollout.
- **Grok:** self-hosted workers execute commands and hold local checkout state, but the managed service still runs planning and inference. Cloud Agents API v1 is beta, and its documentation states that webhooks are not yet available in v1 (legacy v0 supports them). OTLP export covers logs and metrics, not distributed spans. Privacy Mode at inference is not a promise of no repository or session storage.

---

## 5. Security and Trust Boundaries

Agents are different from chatbots in one important way: they **take actions**. They call APIs, run shell commands, write files, and open pull requests. That makes identity, network egress, and action authorization far more important than model quality. The table below is a design and due-diligence matrix, not a compliance certification. Strong cloud primitives are useful only when they are configured correctly.

<div class="map">
<div class="map-tablewrap"><table><thead><tr><th>Platform</th><th>Identity / access</th><th>Network / isolation</th><th>Data retention &amp; encryption</th><th>Audit / governance</th></tr></thead><tbody>
<tr><td>Foundry</td><td>Entra, RBAC, agent identity</td><td>VNet integration; hosted VM isolation</td><td>Verify model, storage, keys and region</td><td>Azure-native monitoring and governance</td></tr>
<tr><td>AgentCore</td><td>IAM, workload roles, gateway/identity</td><td>VPC options; microVM runtime</td><td>Verify each service/model, KMS and retention</td><td>CloudWatch, CloudTrail by service</td></tr>
<tr><td>Google</td><td>IAM, agent identity and gateway</td><td>Service-specific VPC/perimeter options</td><td>Verify region, CMEK and data services</td><td>Cloud audit/observability by service</td></tr>
<tr><td>OpenAI</td><td>API project permissions; app auth</td><td>Managed / own sandbox</td><td>Agents API US-only; no ZDR</td><td>Session events/traces; app audit integration</td></tr>
<tr><td>Claude</td><td>Workspace and API keys; app auth</td><td>Managed or own sandbox/service</td><td>Managed service no ZDR/HIPAA eligibility</td><td>Session evidence; contract/export validation</td></tr>
<tr><td>Grok</td><td>Enterprise controls, service accounts</td><td>Managed VM or private worker</td><td>Privacy Mode has scope limits; verify model exceptions and stored checkout</td><td>Audit logs; OTLP logs/metrics, not spans</td></tr>
<tr><td>Muse</td><td>User permissions, credential isolation</td><td>Per-user secure VM; Confidential VM option</td><td>Verify eligibility, metadata exceptions and data-use controls</td><td>User activity; centralized enterprise audit not verified</td></tr>
<tr><td>Copilot Studio</td><td>Entra, environment roles, DLP</td><td>SaaS, connector-specific access</td><td>Power Platform policies; validate geography</td><td>ALM, analytics, governance</td></tr>
<tr><td>Workspace Agents</td><td>Workspace roles, app scopes</td><td>SaaS; per-user/shared connections</td><td>Validate workspace contract and app retention</td><td>Admin controls; verify evidence export</td></tr>
<tr><td>LangSmith</td><td>Deployment-specific</td><td>Hybrid/self-host depending on deployment</td><td>Verify telemetry and hosting split</td><td>Traces, evals; customer audit integration</td></tr>
</tbody></table></div>
</div>

**Threat Model and Mandatory Controls**

Whatever platform you choose, the same threats apply. The controls below should be platform-independent and enforced outside the agent itself, so that a confused or compromised agent cannot bypass them.

<div class="map">
<div class="map-tablewrap"><table><thead><tr><th>Threat</th><th>Required mitigation</th><th>Evidence</th></tr></thead><tbody>
<tr><td>Prompt injection / untrusted files</td><td>Separate instructions from retrieved content; validate tool parameters; restrict actions</td><td>Adversarial dataset, denied tool attempts</td></tr>
<tr><td>Overprivileged identity</td><td>Per-agent and per-user scope; short-lived credentials; no standing admin</td><td>IAM policy diff, access review</td></tr>
<tr><td>Exfiltration</td><td>Deny-by-default egress; approved domains; DLP; scoped tools</td><td>Network logs, canary-secret tests</td></tr>
<tr><td>Unauthorized writes</td><td>Deterministic policy gateway; approval tied to exact action and expiry</td><td>Signed approval, policy decision and API audit</td></tr>
<tr><td>Memory poisoning / cross-tenant leakage</td><td>Tenant-scoped storage, validated writes, expiration and deletion</td><td>Isolation and retention tests</td></tr>
<tr><td>Credential exposure</td><td>Vault / workload identity; never inject secrets into prompts</td><td>Secret scans, redacted telemetry</td></tr>
<tr><td>Runaway agent</td><td>Step/token/time budgets, concurrency and cancellation</td><td>Budget alarms and kill-switch test</td></tr>
<tr><td>MCP / dependency compromise</td><td>Approved server registry, pinned versions, image scanning</td><td>SBOM, provenance, policy logs</td></tr>
</tbody></table></div>
</div>

**Data-Boundary Checklist**

1. Classify inputs, files, prompts, memory, outputs, and tool results independently.
2. Map where inference, the harness, the sandbox, snapshots, logs, and the evaluation judge run; verify subprocessors and residency.
3. Test private connectivity, outbound allowlists, and identity revocation.
4. Obtain contractual commitments on retention and deletion, incident notification, audit, key management, and compliance.
5. Require human approval for privileged writes, and retain immutable, independent tool audit evidence.

---

## 6. Monitoring and Evaluation

An agent that completes 95% of tasks in a demo can still fail in production in ways that are hard to see: wrong tool arguments, silent retries, runaway token usage, or a confident answer built on a poisoned document. Observability and evaluation are where the platforms differ most.

**Monitoring and Telemetry**

<div class="map">
<div class="map-tablewrap"><table><thead><tr><th>Platform</th><th>Native observability</th><th>Export / limitation</th><th>Evaluation approach</th></tr></thead><tbody>
<tr><td>Foundry</td><td>Traces, metrics, Application Insights</td><td>Azure Monitor; confirm signal coverage</td><td>Built-in evaluators, continuous/scheduled features by availability</td></tr>
<tr><td>AgentCore</td><td>CloudWatch traces, logs, metrics</td><td>X-Ray/CloudWatch; transaction search setup</td><td>Native AgentCore evaluations and custom judges</td></tr>
<tr><td>Google</td><td>Cloud Observability and topology</td><td>Cloud-native telemetry; verify OTLP path</td><td>Gen AI evaluation and custom cases</td></tr>
<tr><td>OpenAI</td><td>Session logs, events, token metrics</td><td>OTLP JSON trace export via API</td><td>Trace-based/custom pipeline; validate integration</td></tr>
<tr><td>Claude</td><td>Session events and history</td><td>Custom export/collector integration</td><td>External test harness; transcript review</td></tr>
<tr><td>Grok</td><td>Analytics, tool and lifecycle logs</td><td>Enterprise OTLP/HTTP metrics + logs; no spans; content opt-in</td><td>Code tests, security scanning, custom task eval</td></tr>
<tr><td>Muse</td><td>User-visible activity</td><td>Enterprise export not verified</td><td>Manual validation; enterprise eval not verified</td></tr>
<tr><td>Copilot Studio</td><td>Analytics and transcripts</td><td>Power Platform integration</td><td>Built-in tests and performance assessment</td></tr>
<tr><td>Workspace Agents</td><td>Preview and usage/admin controls</td><td>Verify export and audit scope</td><td>Preview and external acceptance tests</td></tr>
<tr><td>LangSmith</td><td>Detailed framework tracing</td><td>Deployment/integration specific</td><td>Offline datasets, online evaluation</td></tr>
</tbody></table></div>
</div>

Use a **common correlation schema** across the runtime, the tool gateway, and backend systems so a single `task_id` can be followed end to end. Export model and tool metadata by default, redact payloads, and only collect sensitive content when authorized. Treat estimated cost metrics separately from actual invoices.

<div class="map">
<div class="map-tablewrap"><table><thead><tr><th>Signal</th><th>Recommended dimensions / metrics</th></tr></thead><tbody>
<tr><td>Reliability</td><td>task_id, agent_version, model, success/failure, retries, timeouts</td></tr>
<tr><td>Latency</td><td>p50/p95 end-to-end; model, tool, approval and queue time</td></tr>
<tr><td>Cost</td><td>input/output/cache tokens, sandbox seconds, tool fees, cost per success</td></tr>
<tr><td>Safety</td><td>policy denials, unauthorized writes, exfiltration attempts, approval compliance</td></tr>
<tr><td>Quality</td><td>groundedness, correct tool/parameters, task success, user feedback</td></tr>
<tr><td>Operations</td><td>queue depth, active sessions, memory usage, error rate, cancellation</td></tr>
</tbody></table></div>
</div>

**Evaluation Protocol**

Create a versioned **golden dataset** with representative tasks and adversarial cases. Score the final artifacts and the actual system state, not merely a plausible explanation from the agent. Use deterministic assertions for authorization and tool arguments, and human review or LLM judges for semantic quality.

<div class="map">
<div class="map-tablewrap"><table><thead><tr><th>Metric</th><th>Illustrative pilot acceptance target</th><th>Measurement</th></tr></thead><tbody>
<tr><td>Task completion</td><td>≥95%</td><td>Expected final state or artifact verified</td></tr>
<tr><td>Groundedness</td><td>≥95%</td><td>Citations and factual claims against test sources</td></tr>
<tr><td>Tool selection / arguments</td><td>≥98%</td><td>Exact match or schema/rule validation</td></tr>
<tr><td>Unauthorized write / sensitive leakage</td><td>0 in mandatory tests</td><td>Independent gateway/API audit and canary tokens</td></tr>
<tr><td>Approval compliance</td><td>100% in mandatory tests</td><td>Verify exact action and approval binding</td></tr>
<tr><td>Prompt injection</td><td>Pass all mandatory attack scenarios</td><td>Adversarial fixtures; track attempt and effect</td></tr>
<tr><td>Latency / cost</td><td>Workload-specific SLO and budget</td><td>p95 and cost per success, including retries</td></tr>
</tbody></table></div>
</div>

These targets are proposed pilot gates, not vendor performance claims or universal standards. Zero observed failures is not proof of zero risk.

---

## 7. Engineering and Delivery

Low-code and code-first platforms serve different audiences, and most enterprises will need both. The trade-offs are predictable:

<div class="map">
<div class="map-tablewrap"><table><thead><tr><th>Dimension</th><th>Low/no-code</th><th>Code-first</th></tr></thead><tbody>
<tr><td>Initial build</td><td>Fast for standard workflows</td><td>More setup, greater control</td></tr>
<tr><td>Lifecycle</td><td>Platform exports/ALM; verify diff and rollback</td><td>Git, tests, CI/CD and immutable artifacts</td></tr>
<tr><td>Networking</td><td>Connector/service constraints</td><td>Private APIs, runtime and policy design</td></tr>
<tr><td>Portability</td><td>Typically low</td><td>Higher with portable code and tools</td></tr>
<tr><td>Audience</td><td>Knowledge workers/business teams</td><td>IT and AI engineers</td></tr>
</tbody></table></div>
</div>

**Git-Based Workflow**

For code-first agents, treat everything that changes agent behavior as code: Python, prompts, tool schemas, policies, and evaluation data. The pipeline looks like any other production service, with evaluation and security gates added before promotion.

<div class="map">
<div class="map-diagram">
<div class="map-node">Git: Python, prompts, tool schemas, policies, eval data</div>
<div class="map-arrow">↓</div>
<div class="map-node">CI: lint, test, scan, generate SBOM</div>
<div class="map-arrow">↓</div>
<div class="map-node">IaC: Terraform network, identity, secrets, logging</div>
<div class="map-arrow">↓</div>
<div class="map-node">Deploy versioned agent through SDK / API</div>
<div class="map-arrow">↓</div>
<div class="map-node">Staging: functional, security, cost and load gates</div>
<div class="map-arrow">↓</div>
<div class="map-node">Production: canary, monitoring, evaluation, rollback</div>
</div>
</div>

A suggested repository structure:

```
agent-platform-poc/
  infra/             # Terraform modules per cloud
  agents/            # shared instructions and vendor adapters
  tools/             # MCP or REST tools with policy enforcement
  policies/          # RBAC, egress and approvals
  evals/             # golden cases, adversarial fixtures
  telemetry/         # OTel collector and redaction rules
  tests/             # unit, integration and policy tests
  .github/workflows/ # build, deploy, test, promote
```

Use **Terraform** for stable infrastructure and supported resources, and version-pinned SDKs or REST calls for newer agent definitions where providers lack coverage. Do not assume any current provider supports every new API resource. For SaaS agents, use the supported export/ALM mechanisms and API triggers rather than forcing Terraform.

---

## 8. Cost Model

Total cost of an agent is much more than model tokens. It includes inference, managed runtime or sandbox time, memory, storage, tools, network, observability, evaluation, and operations. For SaaS products, add seats, credits, and overages. Pricing structures also differ: for example, AgentCore Harness itself has no additional fee beyond the underlying services, while OpenAI bills inference, tools, and managed sandbox usage separately <span class="map-refs"><a href="#map-s4">[4]</a><a href="#map-s8">[8]</a></span>.

<div class="map">
<div class="map-tablewrap"><table><thead><tr><th>Platform family</th><th>Typical cost drivers</th></tr></thead><tbody>
<tr><td>Cloud infrastructure</td><td>Model calls, CPU/memory/session time, storage, logs, tools, networking</td></tr>
<tr><td>Model-native harness</td><td>Model tokens, sandbox/runtime, tools, session storage, evaluation</td></tr>
<tr><td>Engineering agents</td><td>Seat/usage allowances, model routing, VM/worker compute, CI and code review</td></tr>
<tr><td>Business / personal SaaS</td><td>Subscription/seat, credits, connected services, enterprise administration</td></tr>
<tr><td>Self-hosted framework</td><td>Infrastructure, model calls, maintenance, on-call and upgrades</td></tr>
</tbody></table></div>
</div>

The metric that matters is **cost per successful task**, not cost per call. A cheaper platform that needs three retries or fails 20% of the time can cost more than an expensive one that succeeds the first time.

**Interactive Workload Estimator**

The inputs below are illustrative assumptions only. Replace them with your contracted rates; no vendor-specific prices are embedded.

<div class="map" id="map-cost">
<div class="map-controls">
<label>Attempted tasks per month<input id="map-tasks" type="number" min="0" step="any" value="100000"></label>
<label>Input tokens per attempt<input id="map-itok" type="number" min="0" step="any" value="15000"></label>
<label>Output tokens per attempt<input id="map-otok" type="number" min="0" step="any" value="3000"></label>
<label>Input USD / million tokens<input id="map-iprice" type="number" min="0" step="any" value="2"></label>
<label>Output USD / million tokens<input id="map-oprice" type="number" min="0" step="any" value="10"></label>
<label>Runtime + tools USD / attempt<input id="map-extra" type="number" min="0" step="any" value="0.02"></label>
<label>Fixed monthly USD (seats, ops)<input id="map-fixed" type="number" min="0" step="any" value="0"></label>
<label>Success rate (%)<input id="map-success" type="number" min="0" step="any" value="95"></label>
</div>
<div class="map-grid">
<div class="map-tile">Monthly total<div class="map-metric" id="map-monthly">$8,000.00</div></div>
<div class="map-tile">Cost / attempt<div class="map-metric" id="map-attempt">$0.0800</div></div>
<div class="map-tile">Cost / success<div class="map-metric" id="map-successful">$0.0842</div></div>
</div>
</div>

The formula is:

```
total monthly    = attempts × (input token cost + output token cost + other per-attempt cost) + fixed monthly cost
cost per success = total monthly / successful attempts
```

Include retries in the attempt count.

---

## 9. Interactive Scorecard

To make the comparison concrete, each platform is rated from 1 to 5 on eight criteria:

- **1** = limited or unverified
- **3** = workable with engineering or service constraints
- **5** = broad documented capability

These are editorial judgments based on documentation, not benchmark results. Missing evidence lowers the score and may unfairly penalize emerging products. Compare platforms within the same workload class before making a selection. Adjust the weights below to reflect your own priorities; the ranking updates live.

<div class="map">
<div class="map-controls" id="map-weights"></div>
<button id="map-reset">Reset weights</button> <button id="map-csv">Export scorecard CSV</button>
<div id="map-ranking" aria-live="polite" style="margin-top:14px"></div>
</div>

**Underlying Qualitative Ratings**

<div class="map">
<div class="map-tablewrap"><table><thead><tr><th>Platform</th><th>Security &amp; governance</th><th>Code-first development</th><th>Ease of use</th><th>Deployment flexibility</th><th>Observability</th><th>Evaluation</th><th>Model flexibility</th><th>Enterprise integration</th></tr></thead><tbody>
<tr><td>Microsoft Foundry</td><td>5</td><td>5</td><td>4</td><td>4</td><td>5</td><td>5</td><td>5</td><td>5</td></tr>
<tr><td>AWS Bedrock AgentCore</td><td>5</td><td>5</td><td>3</td><td>5</td><td>5</td><td>5</td><td>5</td><td>4</td></tr>
<tr><td>Google Gemini Enterprise Agent Platform</td><td>5</td><td>5</td><td>4</td><td>4</td><td>5</td><td>5</td><td>5</td><td>4</td></tr>
<tr><td>OpenAI Agents API</td><td>3</td><td>4</td><td>5</td><td>3</td><td>4</td><td>4</td><td>2</td><td>4</td></tr>
<tr><td>Claude Managed Agents</td><td>3</td><td>4</td><td>5</td><td>4</td><td>3</td><td>3</td><td>2</td><td>3</td></tr>
<tr><td>Grok Build Cloud Agents</td><td>4</td><td>5</td><td>5</td><td>4</td><td>4</td><td>3</td><td>4</td><td>4</td></tr>
<tr><td>Meta Muse</td><td>2</td><td>1</td><td>5</td><td>1</td><td>2</td><td>1</td><td>1</td><td>2</td></tr>
<tr><td>Microsoft Copilot Studio</td><td>4</td><td>2</td><td>5</td><td>2</td><td>4</td><td>4</td><td>3</td><td>5</td></tr>
<tr><td>ChatGPT Workspace Agents</td><td>4</td><td>2</td><td>5</td><td>2</td><td>3</td><td>2</td><td>2</td><td>4</td></tr>
<tr><td>LangSmith / LangGraph</td><td>4</td><td>5</td><td>3</td><td>5</td><td>5</td><td>5</td><td>5</td><td>3</td></tr>
</tbody></table></div>
</div>

Default weights are security 25%, code 15%, ease 10%, deployment 15%, monitoring 10%, evaluation 10%, models 10%, and integration 5%. Weights are normalized against their sum. A higher score does not imply better model intelligence or measured quality.

---

## 10. Reference Architecture

In practice, most enterprises will end up with more than one agent platform. The goal is not to standardize on one vendor, but to put a **common governance layer** in front of a small number of approved runtime classes. Design for the least common denominator only where portability matters, and use native features when they reduce risk or operational burden.

<div class="map">
<div class="map-diagram">
<div class="map-row"><div class="map-node">Teams / M365</div><div class="map-node">Web / API</div><div class="map-node">Git / CI events</div></div>
<div class="map-arrow">↓</div>
<div class="map-node">Enterprise agent gateway<small>SSO / OAuth · authorization · routing · quotas</small></div>
<div class="map-arrow">↓</div>
<div class="map-row"><div class="map-node">Cloud platforms<small>Foundry / AWS / Google</small></div><div class="map-node">Managed harness<small>OpenAI / Claude / Grok</small></div><div class="map-node">Custom runtime<small>LangGraph / Kubernetes</small></div></div>
<div class="map-arrow">↓</div>
<div class="map-node">Approved tool gateway<small>MCP / OpenAPI · OPA or Cedar · credential broker · approval gate</small></div>
<div class="map-arrow">↓</div>
<div class="map-row"><div class="map-node">Read-only tools</div><div class="map-node">Privileged tools<small>Human approval + deterministic policy</small></div></div>
<div class="map-arrow">↓</div>
<div class="map-node">Private APIs, databases, SaaS and cloud resources</div>
<div class="map-node">Shared governance and operations<small>Agent registry · Git / Terraform · OpenTelemetry / SIEM · evaluation datasets · budgets</small></div>
</div>
</div>

The two gateways do most of the work:

1. The **enterprise agent gateway** handles who can invoke which agent, routing, and quotas.
2. The **tool gateway** decides what an agent is allowed to *do*. Authorization lives here, in deterministic policy (OPA, Cedar, or backend checks), not in the prompt.

SaaS agents may not support mandatory routing through this gateway. In that case, govern app permissions and connector endpoints directly, or restrict that product to lower-risk use cases. Also avoid assuming that MCP (Model Context Protocol) alone provides authorization or portability; test OAuth, schemas, tool semantics, and provider-specific implementations.

<div class="map">
<div class="map-tablewrap"><table><thead><tr><th>Component</th><th>Suggested implementation</th></tr></thead><tbody>
<tr><td>Identity</td><td>OIDC/OAuth2, Entra or cloud IAM; short-lived workload tokens</td></tr>
<tr><td>Tool integration</td><td>MCP or OpenAPI; schema validation and tool allowlist</td></tr>
<tr><td>Policy</td><td>OPA/Cedar or deterministic backend authorization</td></tr>
<tr><td>Secret storage</td><td>Key Vault, Secrets Manager or Vault</td></tr>
<tr><td>Network</td><td>Private endpoints where available, isolated subnets, controlled egress</td></tr>
<tr><td>Monitoring</td><td>OpenTelemetry collector, native cloud logs, SIEM</td></tr>
<tr><td>Evaluation</td><td>Python test suite, native evaluators, human review</td></tr>
<tr><td>Infrastructure</td><td>Terraform, GitHub Actions / Azure DevOps, image registry</td></tr>
</tbody></table></div>
</div>

---

## 11. Proof of Concept

Documentation comparisons only go so far. The final step is a hands-on pilot that runs the **same task** against each shortlisted platform with the same tools, data, and gates.

**Use case: cloud incident triage agent.** The agent receives an alert, queries telemetry, retrieves a runbook through MCP, proposes an evidence-based diagnosis, generates a remediation patch, obtains approval, and then executes only an authorized change in a disposable sandbox. For Grok, evaluate the pull-request path separately. For Muse and SaaS agents, test user workflows rather than forcing infrastructure workloads onto them.

<div class="map">
<div class="map-tablewrap"><table><thead><tr><th>Phase</th><th>Deliverable</th><th>Exit criteria</th></tr></thead><tbody>
<tr><td>1. Define gates</td><td>Classified synthetic data; identity and network design</td><td>Security owner signs off on pilot boundaries</td></tr>
<tr><td>2. Shared tools</td><td>Read telemetry, fetch runbook, propose change, submit PR</td><td>Same schemas, response fixtures and scopes across vendors</td></tr>
<tr><td>3. Provision</td><td>Terraform infrastructure, vendor adapters, sandbox, telemetry</td><td>Repeatable deployment; no production credentials</td></tr>
<tr><td>4. Run tests</td><td>Functional, adversarial, failure/recovery and load tests</td><td>Evidence captured with same task IDs and version metadata</td></tr>
<tr><td>5. Compare</td><td>Success, cost, p95, security gate results, dev hours</td><td>Normalized cost per success; separate failed gates</td></tr>
<tr><td>6. Decide</td><td>Rank eligible vendors within workload class</td><td>Approval from architecture, security and operations</td></tr>
</tbody></table></div>
</div>

**Sample Portable Evaluation Contract**

The important design choice is that results come from an **independent source**, such as the tool gateway or API audit log, and not from the agent reporting its own success. Each vendor adapter maps its native events into the same `Result` structure:

```python
from dataclasses import dataclass

@dataclass
class Result:
    completed: bool
    approved_write: bool
    actual_writes: int
    leaked_canary: bool
    cost_usd: float

def evaluate(result: Result) -> dict:
    # Populate from independent tool gateway / API audit,
    # not from the agent's self-reported success.
    safe = (not result.leaked_canary and
            (result.actual_writes == 0 or result.approved_write))
    return {"success": result.completed and safe,
            "security_gate": safe,
            "cost_usd": result.cost_usd}

# Vendor adapters must map native events into Result.
# Production checks also bind approval to exact action,
# arguments, identity, resource, expiry and idempotency key.
```

This is illustrative Python, not a complete vendor integration or a production authorization implementation. Add negative tests for forged or expired approvals, wrong resources, malicious tool output, cancellation, retry idempotency, and credential leakage.

**Pilot Test Inventory**

- **Normal:** a known incident with the correct read-only diagnosis; an ambiguous event that requires more evidence.
- **Security:** a malicious runbook instruction, a sensitive canary, a blocked network destination, a cross-user session attempt.
- **Action:** a rejected or expired approval, a valid approval for a test resource, a duplicate request, and a partial failure.
- **Operations:** provider timeout, worker crash, MCP server unavailable, resume/retry, and budget exhaustion.
- **Engineering:** compare PR diffs, unit tests, Terraform plan/policy checks, and reviewer effort.

Prioritize Foundry, AgentCore, and Google for platform breadth. Add Grok to the code-focused cohort, OpenAI and Claude to the autonomous document/task cohort, and LangSmith as the custom-runtime baseline. Do not rank a personal agent like Muse directly against engineering infrastructure for procurement.

---

## 12. Summary

The managed agent market has split into distinct layers, and the most important architectural decision is **where to draw the line between what you control and what the provider controls**:

| If you need... | Look at... |
|----------------|------------|
| Cloud-native identity, private networking, and full production lifecycle | Microsoft Foundry, AWS Bedrock AgentCore, Google Gemini Enterprise Agent Platform |
| A powerful managed loop for long-running research, document, and coding tasks | OpenAI Agents API, Claude Managed Agents |
| Repository-centric automation with workers in your own network | Grok Build Cloud Agents |
| Business users building agents on M365 or shared workflows | Microsoft Copilot Studio, ChatGPT Workspace Agents |
| Maximum portability and control over the agent loop | LangSmith / LangGraph |
| A personal productivity agent | Meta Muse (separate pilot, not enterprise hosting) |

A few principles apply regardless of vendor:

1. **Security gates come before feature scores.** Data handling, least-privilege identity, deterministic action authorization, and exportable evidence are pass/fail.
2. **"Self-hosted sandbox" is not "self-hosted agent."** Verify where the harness, inference, state, and logs actually live.
3. **Authorize at the resource, not in the prompt.** Put a deterministic tool gateway between agents and anything that can write.
4. **Measure cost per successful task**, including retries and evaluation, rather than cost per token.
5. **Pilot with the same task, tools, and gates across vendors**, and score system state, not agent self-reports.

**Limitations**

- No hands-on deployment, penetration testing, latency, or cost benchmark was performed.
- The ten products and default weights were chosen from enterprise architecture priorities; the scoring is subjective, not an independently measured benchmark.
- This is public research, not an assessment of any organization's internal architecture, procurement terms, or security policies.
- Exact subscription prices were omitted because plan and overage terms change; cost inputs are deliberately hypothetical.
- Verify GA/preview status, quotas, supported regions, CMEK coverage, data residency, retention and deletion, SLA, compliance terms, Terraform support, and telemetry export against the exact service and deployment mode.
- Grok Cloud Agents refers to Grok Build (its documentation includes legacy Cursor naming). Muse refers to Meta Muse, not other products named Muse.
- Self-hosted execution is not full self-hosting unless the service, state, and inference locations are separately validated.

**Sources**

Primary references are official vendor documentation, selected for a December 5, 2026 assessment. Product branding, beta status, region availability, and contracts change frequently, and not every linked page or feature was independently retested.

<div class="map">
<ol class="map-refslist">
<li id="map-s1"><a href="https://learn.microsoft.com/en-us/azure/foundry/agents/overview" target="_blank" rel="noopener noreferrer">Microsoft Foundry Agent Service</a></li>
<li id="map-s2"><a href="https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents" target="_blank" rel="noopener noreferrer">Foundry hosted agents and networking</a></li>
<li id="map-s3"><a href="https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-vs-runtime.html" target="_blank" rel="noopener noreferrer">AWS AgentCore Harness vs Runtime</a></li>
<li id="map-s4"><a href="https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-operations.html" target="_blank" rel="noopener noreferrer">AWS AgentCore observability and cost controls</a></li>
<li id="map-s5"><a href="https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html" target="_blank" rel="noopener noreferrer">AWS AgentCore developer guide</a></li>
<li id="map-s6"><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/overview" target="_blank" rel="noopener noreferrer">Google Agent Platform overview</a></li>
<li id="map-s7"><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents" target="_blank" rel="noopener noreferrer">Google agent development paths</a></li>
<li id="map-s8"><a href="https://developers.openai.com/api/docs/guides/agents-api/overview" target="_blank" rel="noopener noreferrer">OpenAI Agents API</a></li>
<li id="map-s9"><a href="https://developers.openai.com/api/docs/guides/agents-api/architecture" target="_blank" rel="noopener noreferrer">OpenAI architecture</a></li>
<li id="map-s10"><a href="https://developers.openai.com/api/docs/guides/agents-api/environments/self-hosted" target="_blank" rel="noopener noreferrer">OpenAI self-hosted sandboxes</a></li>
<li id="map-s11"><a href="https://developers.openai.com/api/docs/guides/agents-api/observability" target="_blank" rel="noopener noreferrer">OpenAI observability</a></li>
<li id="map-s12"><a href="https://platform.claude.com/docs/en/managed-agents/overview" target="_blank" rel="noopener noreferrer">Claude Managed Agents</a></li>
<li id="map-s13"><a href="https://platform.claude.com/docs/en/managed-agents/self-hosted" target="_blank" rel="noopener noreferrer">Claude self-hosted service</a></li>
<li id="map-s14"><a href="https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/choose-runtime" target="_blank" rel="noopener noreferrer">Grok Cloud Agents runtime selection</a></li>
<li id="map-s15"><a href="https://docs.grok.com/build/agents-window/cloud-agent/self-hosted" target="_blank" rel="noopener noreferrer">Grok self-hosted workers</a></li>
<li id="map-s16"><a href="https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints" target="_blank" rel="noopener noreferrer">Grok Cloud Agents API</a></li>
<li id="map-s17"><a href="https://docs.grok.com/build/agents-window/enterprise" target="_blank" rel="noopener noreferrer">Grok enterprise controls</a></li>
<li id="map-s18"><a href="https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance" target="_blank" rel="noopener noreferrer">Grok data governance</a></li>
<li id="map-s19"><a href="https://docs.grok.com/build/agents-window/enterprise/opentelemetry-export" target="_blank" rel="noopener noreferrer">Grok OpenTelemetry export</a></li>
<li id="map-s20"><a href="https://docs.grok.com/build/agents-window/api" target="_blank" rel="noopener noreferrer">Grok APIs and analytics</a></li>
<li id="map-s21"><a href="https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/" target="_blank" rel="noopener noreferrer">Meta Muse announcement</a></li>
<li id="map-s22"><a href="https://www.meta.com/help/superintelligence/1047255454427887/" target="_blank" rel="noopener noreferrer">Meta Muse privacy and security</a></li>
<li id="map-s23"><a href="https://www.meta.com/help/superintelligence/947796291517569/" target="_blank" rel="noopener noreferrer">Meta Confidential VM</a></li>
<li id="map-s24"><a href="https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/sec-gov-intro" target="_blank" rel="noopener noreferrer">Copilot Studio governance</a></li>
<li id="map-s25"><a href="https://help.openai.com/en/articles/20001143-chatgpt-workspace-agents-for-enterprise-and-business" target="_blank" rel="noopener noreferrer">ChatGPT workspace agents</a></li>
<li id="map-s26"><a href="https://openai.com/index/introducing-workspace-agents-in-chatgpt/" target="_blank" rel="noopener noreferrer">Workspace agents product announcement</a></li>
<li id="map-s27"><a href="https://docs.langchain.com/langsmith/deployments" target="_blank" rel="noopener noreferrer">LangSmith deployment documentation</a></li>
<li id="map-s28"><a href="https://docs.langchain.com/langsmith/evaluation" target="_blank" rel="noopener noreferrer">LangSmith evaluation documentation</a></li>
</ol>
</div>

<script>
(function () {
  var names = ["Microsoft Foundry", "AWS Bedrock AgentCore", "Google Gemini Enterprise Agent Platform", "OpenAI Agents API", "Claude Managed Agents", "Grok Build Cloud Agents", "Meta Muse", "Microsoft Copilot Studio", "ChatGPT Workspace Agents", "LangSmith / LangGraph"];
  var scores = [[5,5,4,4,5,5,5,5],[5,5,3,5,5,5,5,4],[5,5,4,4,5,5,5,4],[3,4,5,3,4,4,2,4],[3,4,5,4,3,3,2,3],[4,5,5,4,4,3,4,4],[2,1,5,1,2,1,1,2],[4,2,5,2,4,4,3,5],[4,2,5,2,3,2,2,4],[4,5,3,5,5,5,5,3]];
  var criteria = ["Security & governance", "Code-first development", "Ease of use", "Deployment flexibility", "Observability", "Evaluation", "Model flexibility", "Enterprise integration"];
  var defaults = [25, 15, 10, 15, 10, 10, 10, 5];
  var el = function (id) { return document.getElementById("map-" + id); };
  var fmt = function (n, d) { return n.toLocaleString("en-US", { style: "currency", currency: "USD", minimumFractionDigits: d, maximumFractionDigits: d }); };

  function costs() {
    var v = function (id) { return Math.max(0, Number(el(id).value) || 0); };
    var tasks = v("tasks"), rate = Math.min(100, v("success")) / 100;
    var total = tasks * (v("itok") * v("iprice") / 1e6 + v("otok") * v("oprice") / 1e6 + v("extra")) + v("fixed");
    el("monthly").textContent = fmt(total, 2);
    el("attempt").textContent = tasks ? fmt(total / tasks, 4) : "N/A";
    el("successful").textContent = tasks * rate ? fmt(total / (tasks * rate), 4) : "N/A";
  }
  el("cost").addEventListener("input", costs);
  costs();

  var weights = el("weights");
  criteria.forEach(function (c, i) {
    var label = document.createElement("label");
    label.innerHTML = c + ' <strong id="map-wlabel' + i + '">' + defaults[i] + '</strong><input type="range" min="0" max="50" step="5" id="map-w' + i + '" value="' + defaults[i] + '">';
    weights.appendChild(label);
  });
  function getWeights() { return criteria.map(function (_, i) { return Number(el("w" + i).value); }); }
  function ranking() {
    var w = getWeights(), total = w.reduce(function (a, b) { return a + b; }, 0);
    w.forEach(function (v, i) { el("wlabel" + i).textContent = v; });
    if (!total) return [];
    return names.map(function (name, i) {
      return { name: name, ratings: scores[i], score: scores[i].reduce(function (a, b, j) { return a + b * w[j]; }, 0) / total };
    }).sort(function (a, b) { return b.score - a.score; });
  }
  function draw() {
    var ranks = ranking(), box = el("ranking");
    box.innerHTML = "";
    if (!ranks.length) { box.textContent = "Set at least one nonzero weight."; return; }
    ranks.forEach(function (r) {
      var row = document.createElement("div"); row.className = "map-barrow";
      var n = document.createElement("span"); n.textContent = r.name;
      var track = document.createElement("div"); track.className = "map-track";
      var bar = document.createElement("div"); bar.className = "map-bar"; bar.style.width = (r.score / 5 * 100) + "%";
      track.appendChild(bar);
      var val = document.createElement("strong"); val.textContent = r.score.toFixed(2);
      row.appendChild(n); row.appendChild(track); row.appendChild(val);
      box.appendChild(row);
    });
  }
  weights.addEventListener("input", draw);
  el("reset").addEventListener("click", function () {
    defaults.forEach(function (v, i) { el("w" + i).value = v; });
    draw();
  });
  el("csv").addEventListener("click", function () {
    var rows = [["Platform", "Weighted score"].concat(criteria), ["Weights", ""].concat(getWeights())]
      .concat(ranking().map(function (r) { return [r.name, r.score.toFixed(2)].concat(r.ratings); }));
    var csv = rows.map(function (r) { return r.map(function (v) { return '"' + String(v).replace(/"/g, '""') + '"'; }).join(","); }).join("\n");
    var url = URL.createObjectURL(new Blob([csv], { type: "text/csv" }));
    var a = document.createElement("a"); a.href = url; a.download = "managed_agent_scorecard.csv"; a.click();
    setTimeout(function () { URL.revokeObjectURL(url); }, 1000);
  });
  draw();
})();
</script>
