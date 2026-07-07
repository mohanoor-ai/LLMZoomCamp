# LLM Zoomcamp 2026 - Homework 3
**Completed by Mohammed Sheikh-Noor**
## Module
AI Orchestration with Kestra

## Completed Tasks using Kestra locally

- Context Engineering
- RAG vs No-RAG comparison
- Token usage analysis
- Kestra AI agents
- Flow modification

## Answers

Q1: AI Copilot has access to current Kestra plugin documentation

Q2: Vague, generic, or fabricated — the model guesses from training data

Q3: 60-100 tokens

Q4: 2-5x more

Q5: 2-4x more

Q6: Use traditional task-based workflows for predictability and auditability



Kestra Logs

Logs count per date grouped by level

DEBUG

TRACE

INFO

ERROR

2026-07-07 01:11:38.702
zoomcamp
4_simple_agent
log_token_usage
6Zezbzq2fuHWCP4SysWR15
📊 Token Usage Summary:
Multilingual Agent:
- Input tokens: 282
- Output tokens: 189
- Total tokens: 471
English Brevity Agent:
- Input tokens: 204
- Output tokens: 94
- Total tokens: 298
💡 Tip: Monitor token usage to understand costs and optimize prompts!
2026-07-07 01:06:10.006
zoomcamp
4_simple_agent
log_token_usage
6OYM4IMkDgwB0ho5qO8ne
📊 Token Usage Summary:
Multilingual Agent:
- Input tokens: 282
- Output tokens: 180
- Total tokens: 462
English Brevity Agent:
- Input tokens: 195
- Output tokens: 52
- Total tokens: 247
💡 Tip: Monitor token usage to understand costs and optimize prompts!
2026-07-07 00:58:41.766
zoomcamp
2_chat_with_rag
log_results
4LTrpa42frgpgQItescYNh
✅ RAG Response (with retrieved context):
Kestra 1.1 introduced several major features. Here are at least 5 with brief descriptions:
1. **New Filters**: The UI filters were completely redesigned to be more intuitive and powerful. Users can now choose from explicit filter options, reset filters with a single click, save frequently used combinations, and customize table columns.
2. **No-Code Dashboard Editor**: This feature extends the no-code, multi-panel editor to custom dashboards, allowing users to build and customize dashboards directly from the UI without writing YAML.
3. **Multi-Agent AI Systems**: AI agents can now use other AI agents as tools, enabling the creation of sophisticated multi-agent orchestration workflows where a primary agent can delegate subtasks to specialized expert agents.
4. **Fix with AI**: When task runs fail, Kestra 1.1 provides AI-powered suggestions to help users quickly diagnose and resolve issues, offering intelligent recommendations for fixing the problem.
5. **Human Task**: For Enterprise Edition users, this feature allows workflows to be paused and require manual approval from specific users or groups before proceeding. This enables "human-in-the-loop" workflows for critical validation steps.
6. **Improved Air-Gapped Support**: Kestra's UI now fully adapts to run without internet connectivity. Blueprints fetch from the Kestra API instead of external sources, YouTube embeds hide automatically when offline, and internet-dependent sidebar features are hidden, ensuring smooth operation in isolated environments.
🎉 Note that this response is detailed, accurate, and grounded in the actual release documentation. Compare this with the output from 1_chat_without_rag.yaml!
2026-07-07 00:57:23.886
zoomcamp
1_chat_without_rag
log_results
1sR0Vux4sENbwHhg03sW6b
❌ Response WITHOUT RAG (no retrieved context):
Kestra 1.1 introduced several exciting features, significantly enhancing its capabilities. Here are 5 major features with brief descriptions:
1. **Worker Groups:** This feature allows users to categorize and assign specific workers to different groups. You can then configure individual flows to run only on workers belonging to a particular group. This is crucial for:
* **Resource Isolation:** Dedicate powerful workers to computationally intensive tasks.
* **Security:** Isolate sensitive data processing to specific, hardened machines.
* **Environment Segregation:** Run development, staging, and production tasks on separate worker pools.
2. **Plugin Development Kit (PDK) for Python:** Kestra 1.1 greatly simplified the process of creating custom plugins using Python. The PDK provides a structured framework and tools to easily define and build new tasks. This significantly lowers the barrier to entry for extending Kestra's functionality with custom logic and integrations, allowing users to:
* Create tasks that interact with internal APIs or legacy systems.
* Develop domain-specific operations not covered by existing plugins.
* Integrate with unique data sources or processing tools.
3. **Authentication & Authorization with External Providers (e.g., OIDC, LDAP):** This release brought enhanced security and integration capabilities by allowing Kestra to delegate user authentication and authorization to external identity providers like OpenID Connect (OIDC) and LDAP. This enables:
* **Single Sign-On (SSO):** Users can access Kestra using their existing corporate credentials.
* **Centralized User Management:** Leverage existing identity management systems for Kestra users and roles.
* **Improved Security:** Benefit from the robust security features of enterprise-grade identity providers.
4. **Flow Bundles:** Flow Bundles introduce a way to group multiple related flows and other Kestra resources (like tasks, scripts, or secrets) into a single, versionable unit. This feature is particularly useful for:
* **Version Control:** Manage and deploy collections of flows together, ensuring consistency.
* **Reusability:** Package common sets of workflows for easy reuse across different projects or teams.
* **Deployment Automation:** Simplify the deployment of complex applications composed of many interdependent flows.
5. **Blueprint Marketplace (and enhanced Blueprint System):** While the full Marketplace evolved further, Kestra 1.1 significantly enhanced the Blueprint system. Blueprints are pre-built, shareable flow templates that solve common use cases. The improved system made it easier to:
* **Discover and use pre-built solutions:** Accelerate development by starting from proven templates.
* **Share best practices:** Teams can create and share their own blueprints internally.
* **Learn Kestra:** Blueprints serve as excellent examples of Kestra's capabilities.
🤔 Did you notice that this response seems to be:
- Incorrect?
- Vague/generic?
- Listing features that haven't been added in exactly this version but rather a long time ago?
👉 This is why context matters! Run `2_chat_with_rag.yaml` to see the accurate, context-grounded response.
2026-07-07 00:53:37.990
zoomcamp
4_simple_agent
log_token_usage
48SaiiLaB7fmpI9A89ZX7Y
📊 Token Usage Summary:
Multilingual Agent:
- Input tokens: 282
- Output tokens: 129
- Total tokens: 411
English Brevity Agent:
- Input tokens: 144
- Output tokens: 35
- Total tokens: 179
💡 Tip: Monitor token usage to understand costs and optimize prompts!
2026-07-06 23:55:27.710
zoomcamp
1_chat_without_rag
chat_without_rag
6NmcGY5LMiYVxjpwyusN7s
io.pebbletemplates.pebble.error.PebbleException: Cannot find secret for key 'GEMINI_API_KEY'. ({{ secret('GEMINI_API_KEY') }}:1)
Total: 6
1.3.21
