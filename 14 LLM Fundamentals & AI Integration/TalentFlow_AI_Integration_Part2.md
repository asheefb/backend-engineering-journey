# TalentFlow AI Integration — Part 2
## Gemini REST Communication, Reliability, Cost Control & Production Architecture

> Continuation of `TalentFlow_AI_Integration_Notes.md`.
> This part captures the deeper production concepts discussed before implementing Gemini integration in TalentFlow.

---

## 1. Gemini `generateContent` Request

TalentFlow's backend communicates with Gemini over HTTPS using an HTTP POST request.

General endpoint shape:

```text
https://generativelanguage.googleapis.com/v1beta/models/{MODEL_NAME}:generateContent
```

The exact model identifier should be configuration, not hardcoded into business logic.

### Important headers

| Header | Purpose |
|---|---|
| `Content-Type: application/json` | Request body is JSON |
| `x-goog-api-key` | Authenticates the Gemini API request |

Keep the API key on the backend:
- Local development: environment variable.
- Production: a secret manager such as AWS Secrets Manager.
- Never expose the key in React, source control, logs, or API responses.

### Main request-body sections

| Field | Purpose |
|---|---|
| `systemInstruction` | Reusable application-level instructions |
| `contents` | User input and conversation messages |
| `generationConfig` | Controls generation behaviour and output format |

`generationConfig` may include:
- `temperature`: controls output variability.
- `maxOutputTokens`: limits generated output size.
- `responseMimeType`: request JSON output, e.g. `application/json`.
- `responseSchema`: describe the expected structured response shape.

Structured output improves format consistency. It does **not** guarantee factual correctness or business validity.

### TalentFlow prompt preparation

Before calling Gemini:
1. Fetch authoritative job information from TalentFlow's database.
2. Validate the HR-provided input.
3. Detect conflicts between HR input and stored job data.
4. Build a concise prompt from relevant data only.
5. Keep reusable system instructions separate from request-specific content.

If HR supplies no extra instructions, TalentFlow can generate suggestions from the stored job context.

Do not send unnecessary personal or confidential data to the model.

---

## 2. Understanding the Gemini Response

A successful HTTP status does not automatically mean generation succeeded.

A response can contain:
- `candidates`
- `content`
- `parts`
- `finishReason`
- `usageMetadata`
- `promptFeedback`

The generated text may be inside:

```text
candidates[0].content.parts[0].text
```

The exact response structure should be represented by provider-specific Java DTOs.

### Response-handling sequence

1. Check the HTTP status.
2. Check whether a candidate exists.
3. Check whether content and parts exist.
4. Extract the generated text.
5. Inspect `finishReason`.
6. Deserialize the JSON text with Jackson.
7. Validate the application DTO.
8. Run business validation.
9. Persist the accepted suggestion result and usage data.
10. Return TalentFlow's own response DTO to the frontend.

### Common finish reasons

| Finish reason | Meaning / handling |
|---|---|
| `STOP` | Generation ended normally; continue validation |
| `MAX_TOKENS` | Output may be truncated; reject incomplete output |
| `SAFETY` | Generation was blocked by safety filtering |
| `RECITATION` | Provider stopped due to recitation-related handling |
| `OTHER` | Unexpected/other finish; handle as unsuccessful unless explicitly supported |

`STOP` is not proof that the generated content is correct. DTO and business validation are still required.

A response may have HTTP 200 but no candidate, empty parts, blocked prompt feedback, or invalid generated JSON. Treat these as application-level generation failures.

### Token usage metadata

Where available, record:
- `promptTokenCount`
- `candidatesTokenCount`
- `totalTokenCount`

Use actual provider usage metadata for reporting rather than assuming every generation costs the same.

---

## 3. Provider DTO vs Application DTO

Keep Gemini's response format separate from TalentFlow's internal API contract.

```text
Gemini JSON
    |
    v
Gemini Provider DTO
    |
    v
Mapping / extraction
    |
    v
TalentFlow Application DTO
    |
    v
Controller response
    |
    v
React
```

Why:
- Gemini's response structure may change.
- Another provider may use a different structure.
- The frontend should not depend on provider-specific fields.
- Internal responses should expose only the information the application needs.
- Provider metadata, safety details, and internal errors should not leak unnecessarily.

Switching providers should primarily affect the provider adapter/client and provider-specific DTOs—not the controller or job business service.

---

## 4. Jackson: Serialization, Deserialization & Validation

- **Serialization:** Java object → JSON.
- **Deserialization:** JSON → Java object.

Spring Boot commonly configures Jackson through its HTTP message converters when Jackson is on the classpath.

Examples:
- `@RequestBody` lets Spring bind an incoming JSON request body to a Java parameter.
- `RestClient` can use configured message converters to deserialize a provider response into a typed DTO.
- Manual `ObjectMapper.readValue(...)` is not required for every HTTP response.

Important distinction:

| Layer | Responsibility |
|---|---|
| Jackson | Convert JSON into Java objects |
| DTO validation | Check structural/input constraints such as `@NotNull`, `@Size`, `@Min` |
| Business validation | Check domain rules, such as a maximum experience value not being lower than minimum experience |

Valid JSON does not guarantee valid business data.

For generated JSON, validate:
1. JSON can be parsed.
2. Required fields are present.
3. DTO constraints pass.
4. Business rules pass.
5. Content is suitable for the requested job.

---

## 5. HTTP Errors: Retryable vs Non-Retryable

Do not retry every failure. Inspect the HTTP status, provider error details, and whether the operation is safe to repeat.

| Status | Typical meaning | Typical handling |
|---|---|---|
| `400` | Invalid request | Do not retry unchanged request; fix payload |
| `401` | Authentication/credentials issue | Do not retry unchanged request; fix credentials |
| `403` | Permission/access denied | Do not retry unchanged request; fix permissions/configuration |
| `404` | Endpoint/model/resource not found | Do not retry unchanged request; check URL, API version, model |
| `429` | Rate limit or quota exceeded | Retry only when temporary and policy permits; inspect retry guidance |
| `500` | Provider internal error | Usually retry with bounded policy if safe |
| `503` | Provider temporarily unavailable | Usually retry with bounded policy if safe |

The status alone is not always enough. Inspect provider error codes and messages.

### Special case: 429

A 429 can mean:
- Temporary rate limiting: wait as instructed and retry if permitted.
- Quota exhausted: repeated immediate retries will not fix it; quota/billing/configuration may need attention.

Respect `Retry-After` or provider-specific retry guidance when supplied.

### Application-facing errors

Do not expose raw Gemini payloads, stack traces, API keys, or internal details to HR.

Map provider failures to stable TalentFlow error codes/messages, for example:

```text
AI_SERVICE_UNAVAILABLE
AI_RATE_LIMITED
AI_GENERATION_INCOMPLETE
AI_RESPONSE_INVALID
AI_GENERATION_BLOCKED
```

The exact API error structure should follow TalentFlow's existing `ApiResponse` conventions.

---

## 6. Connection Timeout vs Response Timeout

### Connection timeout

Maximum time allowed to establish the network connection.

If the connection cannot be established, the request generally has not been sent to the provider, so retrying is usually safer.

### Response/read timeout

Maximum time waiting for response data after the connection is established and the request is sent.

A response timeout creates an **ambiguous outcome**:
- Gemini may not have processed the request.
- Gemini may have processed it but the response was lost.
- Gemini may still be processing it.

Do not assume a response timeout means the provider did nothing.

### Ambiguous outcome and duplicate generation

If TalentFlow retries blindly after Gemini has already processed the request:
- A second generation may happen.
- The application may incur duplicate cost.
- Different output may be generated.

Use application-side task tracking and idempotency to prevent duplicate logical submissions within TalentFlow. If the provider supports idempotency for the relevant endpoint, use its documented mechanism. Application-side idempotency alone cannot guarantee that the provider executes a request only once.

A useful state for uncertain cases is `OUTCOME_UNKNOWN`, rather than incorrectly marking the generation as definitely failed.

---

## 7. Idempotency

An idempotency key identifies one logical operation.

Example:
1. HR clicks Generate.
2. Frontend sends an idempotency key for that generation attempt.
3. Backend records the key and task.
4. If the same operation is submitted again with the same key, backend checks the existing task/result instead of creating another logical generation.
5. A deliberate new generation uses a new key.

Distinguish:
- Retry of the same logical operation → reuse the same key.
- User intentionally asks for a fresh generation → new key.

Persisting task state/result makes recovery possible. Provider-side duplicate execution still depends on provider capabilities and the retry strategy.

---

## 8. Retry Strategy: Exponential Backoff, Jitter & Limits

### Exponential backoff

Increase the delay between retries:

```text
delay = initialDelay × 2^(retryAttempt - 1)
```

Illustrative schedule with a one-second initial delay:

| Retry | Delay before jitter/cap |
|---|---:|
| 1 | 1 second |
| 2 | 2 seconds |
| 3 | 4 seconds |
| 4 | 8 seconds |

Set a maximum delay and maximum retry count. Never retry indefinitely.

### Thundering herd

If many users receive an error at the same time and all retry on the same schedule, they may send another burst of requests together.

### Jitter

Add randomness to retry delays so clients do not all retry simultaneously.

```text
Without jitter:
User A: 1s, 2s, 4s
User B: 1s, 2s, 4s
User C: 1s, 2s, 4s

With jitter:
User A: 1.2s, 2.5s, 4.3s
User B: 1.8s, 2.1s, 5.2s
User C: 1.1s, 3.0s, 4.7s
```

These values are illustrative, not production settings.

### Production retry rules

- Retry only eligible transient failures.
- Respect `Retry-After` and provider guidance.
- Use exponential backoff with jitter.
- Set a maximum retry count and total retry time budget.
- Avoid retrying permanent request/configuration errors.
- Consider ambiguous outcomes and idempotency before retrying.
- Ensure retries also pass through rate and concurrency controls.
- Log each attempt and the final outcome.

After retries are exhausted, return a clear TalentFlow error. For an ambiguous timeout, preserve the unknown outcome in task state and provide a way to check status rather than claiming the provider definitely failed.

---

## 9. Rate Limiting, Concurrency Limiting & Queues

These controls solve different problems.

| Control | What it controls |
|---|---|
| Rate limiter | Number of requests allowed over a time window |
| Concurrency limiter | Number of requests executing simultaneously |
| Queue | Holds accepted work until capacity is available |

Example: if a provider policy allows 10 requests per second and 100 requests arrive:
- Rate limiting controls how quickly requests are sent.
- Concurrency limiting prevents too many in-flight calls.
- A bounded queue can hold excess work temporarily.

Never use an unlimited in-memory queue. Define:
- Maximum queue capacity.
- Maximum wait time.
- Task expiry.
- Behaviour when the queue is full.
- Monitoring and alerting.
- Recovery behaviour after application restart.

### TalentFlow usage limits

Potential controls:
1. Per-user short-window limit, e.g. one generation per minute.
2. Per-user rolling-window limit, e.g. ten requests per ten minutes.
3. Per-user or organization token budget.
4. Organization-wide shared budget.
5. Global provider rate and concurrency limits.

Numbers are examples only; final values should come from product requirements, provider quotas, and observed usage.

### Shared organization budget

An organization budget is shared consumption, not a fixed allocation reserved for each user.

If an organization has many HR users but only a small number actively use AI, active users can consume the shared budget.

For concurrent requests, budget checking/reservation must be atomic. Otherwise multiple requests may all pass a check against the same remaining balance and collectively exceed the budget.

A practical approach is to reserve an estimated amount before sending the request, then reconcile the reservation with actual token usage after the response. Define how to release or reconcile reservations after failures and ambiguous outcomes.

---

## 10. Asynchronous Tasks & Persistence

Not every AI operation should be asynchronous.

| Feature | Initial approach | Reason |
|---|---|---|
| JD suggestion generation | Synchronous initially | Short request/response; HR expects suggestions immediately |
| Resume processing | Asynchronous | Upload, extraction, chunking, embeddings and analysis can take longer |
| Embedding generation | Asynchronous | Often part of a larger processing pipeline |
| Candidate matching | Potentially asynchronous | May involve many candidates and substantial processing |
| Chatbot | Synchronous initially | Interactive request/response |

For long-running work, create a task record and return a task identifier. The accepted task should continue even if the HR user logs out. When the user later checks the result, backend authorization must still be performed.

### Possible AI task fields

| Field | Purpose |
|---|---|
| `task_id` | Unique identifier for one generation attempt |
| `reference_type` | Business type, e.g. `JD`, `RESUME` |
| `reference_id` | Related business record ID |
| `conversation_id` | Optional related AI conversation |
| `status` | Current task lifecycle state |
| `request_data` | Relevant request/context snapshot |
| `result` | Generated result, subject to retention/security policy |
| `created_by` | User who initiated the task |
| `created_at` | Creation time |
| `completed_at` | Completion time |

Use `task_id` to identify an individual attempt. `reference_type + reference_id` links the task to a business record.

A polymorphic `reference_id` generally cannot have a conventional foreign key to several different tables. Enforce and validate those relationships in application logic or use a more explicit relational design.

Possible task statuses:

```text
PENDING
PROCESSING
SUCCESS
FAILED
OUTCOME_UNKNOWN
CANCELLED
```

Choose states and transitions deliberately. Do not mark an ambiguous provider outcome as a definite failure without a reconciliation policy.

### Conversation history

Store TalentFlow conversation history in TalentFlow's database rather than relying on provider memory.

The `contents` sent to Gemini contains the relevant conversation turns for that request. Do not send unbounded history; select or summarize relevant context.

Possible later tables:
- `ai_conversations`
- `ai_conversation_messages`

Keep conversation history separate from generation task tracking.

---

## 11. Token Usage, Cost & Monitoring

A JD generation is not a fixed-cost unit. Different prompts and outputs consume different token counts.

Track actual provider usage metadata when available.

### Suggested usage fields

| Field | Purpose |
|---|---|
| `user_id` | User who triggered the operation |
| `organization_id` | Organization responsible for usage |
| `feature_type` | JD generation, resume analysis, etc. |
| `provider` | AI provider |
| `model_name` | Model used |
| `input_tokens` | Input token consumption |
| `output_tokens` | Output token consumption |
| `total_tokens` | Total token consumption |
| `estimated_cost` | Cost calculated using applicable pricing |
| `status` | Success/failure/other outcome |
| `task_id` | Related generation task |
| `created_at` | Usage event time |

Actual pricing depends on provider, model, token category, and current pricing rules. Keep pricing configuration/version information if accurate historical cost reporting is required.

### Why track usage?

- Estimate monthly and annual expenditure.
- Understand usage per user, organization and feature.
- Forecast token/quota requirements.
- Identify unusually high consumption.
- Compare models by quality, latency and cost.
- Apply fair usage limits.
- Investigate failures and retry-related cost.

### Input optimization

Potential optimizations:
- Validate and normalize input.
- Remove duplicate or irrelevant context.
- Keep system instructions concise and reusable.
- Send only relevant conversation history.
- Avoid repeating information already available in a trusted context.
- Set sensible output token limits.
- Cache only when reuse is safe and appropriate.

Do not remove meaningful instructions just to reduce tokens; generation quality matters.

### Monitoring metrics

Track:
- Input/output/total tokens.
- Estimated cost.
- Successful and failed generations.
- Average and percentile latency.
- Provider status/error frequency.
- 429 and 503 frequency.
- Retry attempts and exhausted retries.
- Unknown outcomes.
- Queue depth and wait time for asynchronous work.
- Usage by user, organization, model and feature.

Avoid logging API keys, full sensitive prompts, resumes, or unnecessary personal data.

---

## 12. TalentFlow JD Generation: Production Flow

### Request and generation flow

```text
HR Frontend
    |
    | Generate JD (jobId + request/idempotency key)
    v
Spring Security
    |
    v
Authenticate user
    |
    v
Authorize user, organization and access to this JD
    |
    v
Job Controller
    |
    v
Job Service
    |
    +--> Fetch authoritative job context from MySQL
    |
    +--> Validate HR input and detect conflicts
    |
    v
AI Service
    |
    +--> Check user/org/global usage limits
    |
    +--> Create generation task / idempotency record
    |
    +--> Prepare concise system + user instructions
    |
    v
Gemini Provider Client (RestClient initially)
    |
    +--> Apply timeout and connection settings
    |
    +--> Send HTTPS POST
    |
    v
Gemini API
    |
    v
HTTP response
    |
    +--> Check HTTP status and provider error
    |
    +--> Apply bounded retry only when eligible and safe
    |
    +--> Check candidates, content and parts
    |
    +--> Check finishReason
    |
    +--> Extract generated JSON text
    |
    v
Jackson deserialization into provider/application DTO
    |
    v
DTO validation
    |
    v
Business validation
    |
    v
Persist suggestions + token usage + task outcome
    |
    v
Return TalentFlow application response
    |
    v
HR reviews, edits and approves selected sections
    |
    v
Frontend submits only approved/edited fields
    |
    v
Backend re-authenticates/authorizes and validates fields
    |
    v
Update only approved fields in job data
    |
    v
Record approval/audit information
```

### Important transaction boundary

Do not hold a database transaction open while waiting for Gemini's network response.

Prefer short database transactions:
1. Create task/idempotency record.
2. Call the external provider outside a long-running DB transaction.
3. Persist validated result, token usage and final task state in a short transaction.

If result persistence fails after successful provider generation, record enough task/usage information to investigate and recover. Consider the possibility that the provider incurred cost even though TalentFlow failed to save the result.

### Suggestions vs approved job data

Keep AI suggestions separate from authoritative job data.

AI must not automatically overwrite the job record.

Example sections:
- Suggested job title.
- Suggested description.
- Suggested responsibilities.
- Suggested mandatory skills.
- Suggested optional skills.

HR can approve, reject or edit individual sections.

When submitting approval:
- Send only approved/edited fields.
- Use a dedicated approval/update DTO, not the entire JPA entity.
- Recheck authentication, authorization and job access.
- Validate each field and its business rules.
- Update only submitted/approved fields.
- Preserve all other fields.
- Record who approved/edited the content and when.
- Consider optimistic locking/version checks to prevent stale updates overwriting newer edits.

---

## 13. Key Production Principles to Remember

1. A 200 HTTP response does not guarantee valid AI output.
2. `STOP` does not guarantee business correctness.
3. Structured JSON still needs DTO and business validation.
4. Never trust the frontend for authorization or authoritative job data.
5. Never expose provider API keys to React.
6. Keep provider DTOs separate from application DTOs.
7. Do not blindly retry ambiguous network failures.
8. Exponential backoff needs jitter, a retry cap and a time budget.
9. Rate limiting, concurrency limiting and queues are different controls.
10. Use shared organization budgets and atomic accounting.
11. Do not hold DB transactions open during external network calls.
12. Store task state, usage and results with a clear recovery strategy.
13. Keep AI suggestions separate from HR-approved job data.
14. HR makes the final decision; AI provides suggestions.
15. Minimize sensitive data sent to the model and retained in logs.

---

## 14. Implementation Plan After Learning

Start with a synchronous JD-generation path and add complexity only when required.

Suggested order:

1. Confirm Gemini API access, selected model and current API documentation.
2. Add configuration for provider, model, API key and timeouts.
3. Configure Spring `RestClient`.
4. Create Gemini request/response provider DTOs.
5. Create TalentFlow application request/response DTOs.
6. Create a provider abstraction and Gemini adapter/client.
7. Add prompt construction using validated job data.
8. Implement response extraction and finish-reason handling.
9. Implement Jackson parsing, DTO validation and business validation.
10. Map provider errors into TalentFlow exceptions/API errors.
11. Add bounded retry policy for eligible failures, with backoff and jitter.
12. Persist generation task, suggestions and usage safely.
13. Add HR approval of selected/edited fields.
14. Test success, malformed output, empty candidates, MAX_TOKENS, SAFETY, 429, 500/503, timeout, duplicate submission and persistence failure.
15. Add monitoring, budgets and more advanced asynchronous processing as the workflow grows.

> Before coding against Gemini, verify the current official API schema, model availability, supported structured-output features, quota behaviour and pricing. These can change independently of our application design.
