# Cost Latency and Reliability

#flashcards

**Main idea:** Reduce unnecessary context first. Measure quality, cost and tail latency on the same traffic before changing routing or capacity.

**Worked example:** A 100-page policy is sent with every request. Retrieve just the applicable clauses; if a long supported prompt prefix is truly reused, test caching separately.

## Flashcards

What does Bedrock CountTokens measure before inference?::Model-specific input token count for supported requests. Example: test whether a prompt plus five retrieved chunks fits your input budget before generating.

What does prompt caching reuse?::A supported, identical prompt prefix, not the model's answer. Example: reuse a long stable policy prefix across questions while leaving each new question uncached.

When is context pruning preferable to increasing the context window?::When most of the extra text is irrelevant. Example: retrieve the two relevant laptop policy clauses instead of sending an entire employee handbook.

When is model routing useful?::When request complexity varies and you can measure quality and cost by segment. Example: use a cheaper model for routine classification and a stronger one for ambiguous policy comparisons.

What does time to first token (TTFT) measure?::Elapsed time before the first streamed output token, not total response time. Example: the first word appears in 400 ms but the answer finishes after 4 seconds.

When is provisioned throughput worth evaluating?::When a supported model serves sustained demand and predictable capacity justifies the commitment. Example: compare steady contact-center traffic against on-demand latency, throttling and cost.

Which errors are candidates for exponential backoff with jitter?::Transient errors such as throttling or temporary service failures, not invalid inputs. Example: wait and retry a 429, but repair a bad request rather than retrying it.

How does a circuit breaker differ from a retry?::A retry reruns a failed call; a breaker temporarily stops calls after repeated failure. Example: pause calls to an unhealthy model and use a fallback rather than queueing endless retries.

Why do tool retries need idempotency?::A timeout may hide a successful write, so a retry must not duplicate it. Example: use one request ID so reissuing create-ticket does not open a second ticket.

## References

- [Primary reference 1](https://docs.aws.amazon.com/bedrock/latest/userguide/count-tokens.html)
- [Primary reference 2](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html)
- [Primary reference 3](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-routing.html)
