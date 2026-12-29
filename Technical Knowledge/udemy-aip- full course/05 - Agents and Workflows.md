# Agents and Workflows

#flashcards

**Source:** Course PDF pages 221–283. This is the architecture view: a model can propose an action; a runtime executes it only within the application's trust and policy boundaries.

## Mental model

```mermaid
flowchart TD
  A["Request and session context"] --> B{"Agent's next step?"}
  B -->|Evidence| C["Retrieve authorized sources"]
  B -->|Action| D{"Gateway policy check"}
  B -->|Done| H["Return answer"]
  D -->|Allowed| E["Call the tool"]
  D -->|Denied or approval needed| F["Stop or request review"]
  E --> G["Return observation and trace"]
  C --> G
  G --> B
```

**Vocabulary.** Tool schema = a callable operation's interface. Agent loop = reason, select a tool, observe its result, repeat if needed. MCP = Model Context Protocol; clients discover and use capabilities exposed by servers. OpenAPI describes HTTP APIs; it can be used to expose a particular HTTP operation as an agent tool. Cedar is the policy language used by AgentCore Policy. A trace is one execution path, not the whole user history.

## Source coverage and decision notes

- **221–226 | Single-agent anatomy:** Agent instructions and task decomposition operate over session context, memory, and a curated tool set. The model uses action and parameter descriptions, asks for missing mandatory data, and can choose a Lambda-backed action group, a knowledge base, or an optional code interpreter. Agentic RAG means the agent chooses retrieval when needed. The demo combines a live weather tool, retrieved book examples, and guardrails. Classic agent aliases point callers at a deployed version, invoked through the runtime rather than the control plane. On-demand quotas differ from committed capacity. [AWS migration notice](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-classic-maintenance-mode.html): Classic is in maintenance mode and no longer open to new customers; use current AgentCore packaging guidance instead of memorizing a CLI import command.
- **227–233 | Orchestration patterns:** A router chooses one specialized branch. Orchestrator–workers delegates subtasks and a synthesizer combines results. Parallel sectioning performs independent jobs, whereas voting compares multiple answers to the same job. Chaining is a known sequence with validation gates; evaluator–optimizer returns feedback to a generator. A deterministic workflow is simpler when all steps and approvals are known. Supplement: cap optimizer loops and budget tool use; consensus does not establish truth.
- **234–255 | Framework versus platform:** Short-term session events support the current conversation. A long-term memory strategy can derive preferences, semantic facts, or summaries as records. Strands is an open-source SDK with a model/tool loop, custom functions, and AWS and other model providers. Agent Squad illustrates intent classification, routing, shared context, and supervision; the lab routes some tasks to a deployed Strands tool agent and others to a general model. AgentCore provides managed Runtime endpoints and capabilities including Memory, Gateway, Identity, policy, evaluations, observability, and isolated browser/code tools. The course diagram also labels payments and insights; verify availability before design. Gateway turns eligible OpenAPI, function, and other targets into discoverable tools; Identity concerns the agent's identity and outbound credentials, not proof that the end user can access the requested record. Cedar policy evaluates principal, action, resource and context outside the model. In ENFORCE mode an applicable deny wins and an explicit permit is needed. LOG_ONLY evaluates without applying that policy outcome. Evaluations can sample filtered traces and assess task success, relevance, correctness, coherence, instruction/tool adherence, faithfulness, safety, and refusals. Define the judge, rubric/scale, and level (session, trace or tool call) for custom assessments. The CloudWatch image is a monitoring example, not a metric specification. Lab dependency versions and broad demo permissions are not production guidance. Evaluator inference geography needs its own verification; encrypted transit does not satisfy a no-cross-Region policy. [Policy semantics](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-core-concepts.html) · [Enforcement modes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-enforcement-modes.html).
- **256–259 | Interfaces and people:** MCP uses a JSON-RPC message layer with transports such as local stdio or Streamable HTTP; servers can expose tools, resources and prompts. Match hosting to the workload and protocol requirements: Lambda for suitable lightweight stateless work, ECS/Fargate or AgentCore for more complex or longer-lived hosting; API Gateway can front a suitable HTTP implementation. OpenAPI captures names, typed fields, required inputs and responses; it does not grant authority. Use human review for high-uncertainty or high-impact cases. The slide's feedback path is API Gateway → Lambda → DynamoDB with indexable feedback. [MCP specification](https://modelcontextprotocol.io/specification/latest).
- **260–265 | Q Business and Q Apps:** Employee question answering and actions over enterprise data: connectors acquire content, permission-aware retrieval scopes documents, plugins invoke external services, and admin controls can limit topics/knowledge. Q Apps describes no-code tasks using company data and plugins. [AWS availability history](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/doc-history.html) distinguishes legacy Q Business learning from a new rollout.
- **266–283 | Quick:** A chat request can use general knowledge, all accessible resources, or a chosen subset. System or custom agents combine instructions, chosen knowledge and actions. Spaces gather files, linked datasets/dashboard assets, topics, knowledge bases and actions without granting linked asset rights. Indexed knowledge supports retrieval and citations; not every external action connector is an indexable data source. Quick Flows are reusable work sequences using user input, AI responses, data insights, actions and logic. Quick Automate is a separate business-process tool with enterprise orchestration and human review, not just a larger Flow. Research produces cited synthesis; Apps are conversationally authored, previewed and published; Sight is the analytics experience. For production, verify single sign-on and role-based access, asset sharing, row and document controls, audit, networking, key options, regional support, quotas, and plan entitlements. Slide pricing, storage and upload figures are deliberately reference-only and superseded by live pricing/limits. [Quick overview](https://docs.aws.amazon.com/quick/latest/userguide/what-is.html) · [Spaces](https://docs.aws.amazon.com/quick/latest/userguide/working-with-spaces.html) · [Plans and pricing](https://docs.aws.amazon.com/quick/latest/userguide/standalone-plans.html).

**Visual details from the course.** Page 251’s CloudWatch dashboard separates session, trace and span evaluations; its sample widget scores are not thresholds. Page 257’s example routes a remote MCP client through CloudFront/WAF and an application load balancer, separates the Cognito-backed authorization service from Lambda/Fargate tools, and uses CloudWatch plus managed configuration/credential stores. This is an illustrative architecture, not a mandatory AWS stack. Page 261’s Q Business screenshot connects a health-plan answer to the cited PDF; it demonstrates why readers must be able to inspect the exact source. OpenAPI and MCP deployment requirements depend on the current specification and hosting mode.

## Flashcards

Why should the description of an agent tool parameter say where its value comes from?::The model needs to distinguish user-provided evidence from a guess. Example: describe orderId as the ID printed on the order receipt. If the user only says “yesterday’s order,” the agent should look it up through an authorized route or ask.

What distinguishes agentic RAG from retrieval on every request?::The agent selects retrieval when its instructions and task call for evidence. Example: a policy question invokes the handbook search, while “format this paragraph” does not query the index.

Why deploy a versioned Classic Bedrock agent through an alias?::The application invokes a stable alias tied to a chosen deployed version. Example: test version 12, then move the production alias from version 11 only after approval.

When does a router fit better than an orchestrator with multiple workers?::Use a router when one specialist can handle the request. Example: send “where is my package?” only to shipping instead of asking billing and returns to each produce an answer.

When is multi-agent delegation useful rather than needless complexity?::Use it when a request breaks into genuinely different specialist tasks whose results need synthesis. Example: a launch review combines separate cost, reliability, and accessibility findings; one SKU lookup does not need three agents.

How does parallel sectioning differ from voting in an AI workflow?::Sectioning gives different work to each branch; voting gives equivalent work to several branches. Example: validate formatting and citations in parallel, but ask several evaluators to classify the same ambiguous ticket if you want a vote.

Where does a validation gate help in a prompt chain?::Put the gate before a later step consumes a questionable intermediate result. Example: halt translation if the initial policy summary misses a required exception.

What prevents an evaluator–optimizer workflow from retrying forever?::Use a stopping rule such as an acceptance threshold plus an iteration ceiling. Example: ask for one rewrite of an unsupported summary, then escalate if the next evaluation still fails.

What does an AgentCore long-term memory strategy add beyond a raw conversation recording?::It derives reusable records such as preferences or facts for later retrieval. Example: preserve a user’s choice of metric units across future sessions without reinserting every word of the original chat.

What is the practical difference between Strands and AgentCore Runtime?::Strands helps implement the model-and-tool loop; Runtime hosts and runs the resulting agent. Example: write a Python order agent with Strands, then deploy it to AgentCore for user invocation.

What decision should a tool gateway make before invoking a refund function?::Check the authenticated principal and request against an enforceable policy outside the model. Example: a persuasive prompt cannot authorize a refund from a caller whose role permits order lookup only.

What is the difference between AgentCore Policy LOG_ONLY and ENFORCE?::LOG_ONLY reports what the policy would decide; ENFORCE applies the decision. Example: replay a limited test trace in LOG_ONLY to see whether a legitimate shipping lookup would be blocked before enforcing the policy.

Why separate an agent's tool identity from the person who asked?::The agent's credentials answer who is calling the tool, not which user-owned records the action may touch. Example: an agent can authenticate to the orders API while the API still refuses a record belonging to another customer.

When is a tool-call evaluator more useful than a final-answer evaluator?::Use it to check the selected operation or arguments even if the response looks right. Example: the agent correctly reports a refund status, but its trace reveals it queried a different order ID during the test.

How does MCP differ from OpenAPI when connecting an agent to tools?::MCP provides a protocol for discovering and using capabilities; OpenAPI describes HTTP operations. Example: a gateway can expose an OpenAPI-described shipping operation as an MCP tool to several agent clients.

When should an agent pause for human review instead of relying on model confidence alone?::Pause when an action is consequential or rules require judgment. Example: a vendor payment waits for a reviewer even if the model is highly confident that the invoice matches.

What is the difference between a content connector and a Q Business plugin?::A connector ingests searchable knowledge; a plugin invokes an external action. Example: index internal IT procedures, but submit an authorized ServiceNow ticket through a plugin.

Does sharing a Quick space automatically grant viewing rights to its linked dashboard?::No. Sharing the container does not replace the linked asset's permissions. Example: an employee can open a shared Finance space while its Payroll dashboard stays inaccessible.

Why distinguish an action connector from an indexed Quick knowledge base?::An action connector can call an external system now; indexed knowledge supplies retrieval evidence. Example: answer a question from indexed expense policies, but use an authorized connector to create the reimbursement ticket.

When is Quick Automate a better fit than Quick Flows?::Use Automate for complex enterprise processes that need longer-running orchestration and controls, where the plan supports it. Example: automate vendor onboarding with tracked cases and reviewer sign-off; use a Flow to assemble a recurring briefing.
