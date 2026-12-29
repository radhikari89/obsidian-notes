# Agents Tools and Human Review

#flashcards

**Main idea:** Use an agent when the next tool depends on what it learns. Keep permissions and irreversible decisions outside the model. AWS calls the older managed orchestration product Bedrock Agents Classic. AWS says it is in maintenance mode and closed to new customers; AgentCore is the path to evaluate for new builds.

**Worked example:** A ticket agent can fetch ticket status on its own; reopening a closed case requires an explicit confirmation before your backend changes anything.

## Flashcards

When is an agent more useful than a fixed flow?::When the correct next action depends on intermediate results. Example: after looking up a ticket, choose either account lookup or delivery tracking based on its category.

What is a Bedrock Agents Classic action group?::A definition of callable operations, inputs and execution handling; configurations can use an OpenAPI schema or function details. Example: define getOrderStatus with a required order ID and execute it through Lambda.

When should agent tasks run in parallel rather than in sequence?::Run independent tasks concurrently; sequence tasks that depend on prior outputs. Example: check shipping status and support history together, but confirm eligibility before issuing a credit.

What problem does Model Context Protocol (MCP) address?::It standardizes how clients discover and interact with server-provided tools and context. Example: two assistants can use the same approved ticket lookup server instead of separate tool adapters.

What is the difference between short-term and long-term agent memory?::Short-term memory holds session context; long-term memory retrieves selected durable facts across sessions. Example: keep the current ticket ID in session and a stable formatting preference across chats.

When should a human approve an agent's action?::Before consequential changes or when evidence is inadequate for safe automation. Example: a bot may draft a credit note, but a supervisor must approve payment.

Can an LLM tool call replace server-side authorization?::No. The backend must check the acting identity and enforce permissions. Example: reject a plausible-looking order ID if the signed-in customer does not own it.

What is the role of Amazon Q Developer?::It assists software development tasks such as code suggestions, explanation and supported scans. Example: review a Spring Boot controller and suggest a test; a developer still verifies it.

## References

- [Primary reference 1](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-action-add.html)
- [Primary reference 2](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
- [Primary reference 3](https://modelcontextprotocol.io/specification/latest)
- [Primary reference 4](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-classic-maintenance-mode.html)
