---
title: "06 - Agents, orchestration and MCP"
tags: [aws, aip-c01, flashcards, genai]
---

# 06 - Agents, orchestration and MCP

#flashcards

What is an orchestrator in a multi-agent system?::An orchestrator divides a complex task into subtasks, assigns them to specialist agents and coordinates their results, such as research followed by report writing.

What does a router agent do?::A router chooses a specialist based on the task, such as sending billing questions to a billing agent and technical questions to a support agent.

What does a synthesizer agent do?::A synthesizer combines specialist outputs into one coherent result, resolving overlap or inconsistencies where possible.

What is prompt chaining?::Prompt chaining passes the output of one model call into the next, such as extracting facts, then summarizing them.

What is an evaluator-optimizer loop?::An evaluator critiques a generated result against criteria and an optimizer revises it; repeat only within defined quality and cost limits.

When prefer Step Functions to autonomous agents?::Choose Step Functions when required steps, branching, retries and approvals must be explicitly defined and auditable rather than selected dynamically by a model.

When prefer Bedrock Agents to Step Functions?::Choose Bedrock Agents when a natural-language request requires the model to select tools dynamically, such as checking inventory and then arranging an order.

When consider Bedrock Flows?::Choose Bedrock Flows when a visually configured pipeline of model calls and supported integrations meets the requirements without custom orchestration code.

What is AWS Step Functions?::Step Functions coordinates tasks using a state machine with explicit transitions, branching, retries and error handling.

How can Lambda support agent workloads?::Lambda can execute a narrowly scoped agent tool, such as looking up an order, while validating inputs and enforcing permissions in code.

What does EventBridge provide?::EventBridge routes events between producers and consumers, such as triggering a document ingestion workflow after a source update.

What role does API (application programming interface) Gateway play?::Amazon API Gateway exposes application programming interfaces (APIs), such as HTTP endpoints for submitting prompts or WebSocket connections for incremental messages.

What does MCP stand for, and what does it standardize?::Model Context Protocol (MCP) standardizes how applications discover and interact with tools, resources and prompts, reducing custom integration interfaces.

Does MCP (Model Context Protocol) itself perform tool authorization?::No. Model Context Protocol (MCP) defines interaction interfaces; authentication, authorization and input validation still need to be enforced by the system.

Why validate agent tool arguments server-side?::Validate arguments against schemas and business rules on the server so an agent cannot bypass limits or perform unauthorized actions by generating unexpected parameters.

What is Bedrock AgentCore intended for?::Bedrock AgentCore offers managed components for running, securing and operating agents built with supported frameworks, reducing infrastructure work.

What does AgentCore Gateway help with?::AgentCore Gateway exposes supported tools and integrations through a common interface, reducing the need to build individual tool-discovery integrations.

What are Strands Agents?::Strands Agents is an open-source framework for building agents that use models and tools; the framework itself does not provide a managed hosting service.

Does MCP (Model Context Protocol) replace orchestration?::No. Model Context Protocol (MCP) defines how tools are exposed and invoked; an agent or workflow still decides which steps to execute.

What is a major risk of overly autonomous agents?::An autonomous agent may take unintended actions or access excessive data. Restrict its permissions and require approval for high-impact operations.

Is AWS Agent Squad itself a managed AWS runtime?::No. Agent Squad is an open-source multi-agent orchestration framework, not a managed AWS runtime. Hosting and operational requirements must still be addressed.

What is ReAct in agent design?::Reasoning and Acting (ReAct) alternates model reasoning, tool actions and observations to solve tasks. It is not inherently deterministic or specific to Step Functions.

What is a gate in a prompt chain?::A gate checks a condition before continuing a chain, such as routing an output to human review when it fails a quality threshold.

Does MCP (Model Context Protocol) prescribe one server per tool?::No. Model Context Protocol (MCP) does not require one server per tool; group tools based on trust boundaries, ownership and operational needs.

An agent can issue refunds. How should the refund tool enforce a maximum amount?::Validate the amount and caller authorization on the server and require approval when policy demands it; do not rely on the model to follow a prompt.

A regulated workflow requires every approval step to be predictable and recorded. Which orchestration service fits?::AWS Step Functions, because explicit states, branching and approval gates make the workflow easier to audit.

Source and caveats: [[00 - Study index and references]].
