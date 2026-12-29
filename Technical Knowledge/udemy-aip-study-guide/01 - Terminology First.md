# Terminology First

Read the rows for the topic you are starting. No need to memorize the whole glossary up front.

| Term                     | Plain English                                                                             | Mental picture                                                |
| ------------------------ | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Foundation model (FM)    | A broadly pretrained model that can be adapted to many tasks                              | One model writes a summary or classifies the ticket           |
| Inference                | Asking a trained model to produce an output                                               | Send a ticket; get a category back                            |
| Token                    | A model-specific unit of input or output text                                             | A word may take one token or several                          |
| Context window           | How much tokenized information the model can handle in one request, subject to its limits | The size of the desk it can work on                           |
| Fine-tuning              | Updating an existing model through training examples                                      | Teach it the regular patterns in reviewed tickets             |
| Few-shot prompt          | Instructions with a few examples of the desired behavior                                  | Show two finished tickets before assigning the third          |
| JSON Schema              | A contract for the structure and types of JSON                                            | A refund amount must be a number                              |
| RAG                      | Retrieve external evidence and give it to the model before it answers                     | Open the current runbook before answering                     |
| Chunk                    | A piece of source content indexed or retrieved as a unit                                  | A handbook subsection plus its heading                        |
| Embedding                | A numeric representation used for similarity search                                       | “Login fails” sits near “cannot sign in”                      |
| Vector index             | A structure for finding nearby embeddings efficiently                                     | Look up related support tickets without rereading every one   |
| Hybrid search            | Combine keyword and semantic/vector matching                                              | Find E409 and its paraphrased symptom                         |
| Reranker                 | Reorders the first batch of results by relevance                                          | Read the best-looking results again and promote the strongest |
| Metadata                 | Extra facts about a chunk or document                                                     | Product, date, classification, owner                          |
| Recall                   | How much relevant evidence your retrieval actually finds                                  | Find 8 of 10 known relevant passages = 80% recall             |
| Quantization             | Representing numbers with fewer bits                                                      | Smaller vectors may lose fine detail                          |
| NER                      | Named entity recognition: identifying spans such as people or organizations               | Highlight company names in a transcript                       |
| PII                      | Personally identifiable information                                                       | A customer name plus account details                          |
| ETL                      | Extract, transform, load                                                                  | Receive a file, normalize it, and store it                    |
| Agent                    | Model-driven software that selects and uses tools toward a goal                           | Look up an order, then decide what to check next              |
| Tool contract            | An operation's name, inputs and expected outputs                                          | “Get order” needs an order ID                                 |
| MCP                      | Model Context Protocol, a standard interface for tools and context                        | Different assistants can use the same approved tool server    |
| Human in the loop        | A person reviews evidence or approves a decision at a defined point                       | Supervisor signs off before issuing a credit                  |
| Least privilege          | Give each identity only the permissions it needs                                          | A lookup tool can read tickets but cannot close them          |
| Tenant isolation         | One organization's private records cannot reach another                                   | Team A never retrieves Team B's handbook                      |
| Data residency           | Where data is stored or processed                                                         | Check storage, inference and logs separately                  |
| Grounding / faithfulness | Whether an answer's claims follow the evidence it was given                               | A cited policy actually supports the statement                |
| Drift                    | A meaningful change from the data or behavior you used as a baseline                      | Missing values become common in production                    |
| TTFT                     | Time to first token                                                                       | How long you wait for the first piece of a streamed answer    |
| Idempotency              | Retrying the same operation does not repeat its side effect                               | One retry does not create a second ticket                     |
| IaC                      | Infrastructure as code                                                                    | Deploy the same API setup from versioned files                |
| p95 latency              | The time at or below which roughly 95% of requests finish                                 | Averages can look fine while some users still wait            |
