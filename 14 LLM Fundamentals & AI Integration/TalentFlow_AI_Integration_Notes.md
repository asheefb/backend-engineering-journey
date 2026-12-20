# TalentFlow -- AI Integration Notes

## 1. High-level architecture

TalentFlow's Spring Boot backend communicates with the AI provider.
React must not call Gemini directly because the provider API key must
remain on the backend.

``` text
HR / React
    |
    | HTTP request
    v
Spring Boot Backend
    |
    | Validate request + authorization
    v
AI Integration Layer
    |
    | Prepare provider request
    v
Gemini API
    |
    | HTTP response (JSON)
    v
AI Integration Layer
    |
    | Parse + validate + map
    v
TalentFlow Application DTO
    |
    v
React (HR reviews and edits)
    |
    v
Save approved JD as DRAFT
```

**Important:** AI suggestions are not automatically saved or published.
HR reviews and approves them.

## 2. LLM fundamentals

-   **LLM (Large Language Model):** A model trained on large amounts of
    data that generates text by predicting likely next tokens from the
    supplied context and learned patterns.
-   **Probabilistic generation:** The same prompt can produce different
    responses.
-   **Temperature:** Controls randomness. Lower values generally produce
    more predictable output; higher values allow more variation. Low
    temperature does not guarantee correctness or identical output.
-   **Token:** A small unit of text, such as a word, part of a word, or
    punctuation.
-   **Context window:** The maximum amount of input and output tokens
    the model can handle in one request. Both prompt/input and generated
    output use this capacity.
-   **Hallucination:** The model may produce plausible-sounding but
    incorrect or unsupported information. Valid-looking output is not
    proof of factual correctness.

## 3. Prompts and security

-   **System instructions:** Reusable application-level instructions
    that guide how the model should behave.
-   **User prompt:** The task-specific information supplied for a
    particular request, such as role, department, experience and
    location.
-   Keep system instructions separate from user-provided content.
-   Prompt instructions are not a security boundary. A user may include
    prompt-injection text attempting to override instructions.
-   Enforce authentication, authorization, input validation and business
    rules in the backend.
-   Send only the information needed for the task. Never send secrets or
    unnecessary confidential data to the model.
-   Never rely on the model to decide permissions.

## 4. Structured output and validation

Prefer structured JSON output when the application needs predictable
fields that can be mapped to Java DTOs.

There are multiple validation stages:

  ----------------------------------------------------------------------------------
  Stage                   What it checks          Example
  ----------------------- ----------------------- ----------------------------------
  JSON parsing /          Can JSON be converted   `"two years"` cannot map to
  deserialization         into the expected Java  `Integer`
                          types?                  

  Bean/input validation   Do fields satisfy basic `experienceMin` must be
                          constraints?            non-negative

  Business validation     Does the data follow    `experienceMax >= experienceMin`
                          TalentFlow rules?       

  Human review            Is the suggestion       HR reviews responsibilities and
                          suitable for the actual skills
                          role?                   
  ----------------------------------------------------------------------------------

**Valid JSON does not necessarily mean valid business data.**

Example: Jackson can convert both values below into integers, but
TalentFlow must reject the invalid range:

``` json
{
  "experienceMin": 5,
  "experienceMax": 2
}
```

If deserialization fails, business validation cannot run because the
Java object was not successfully created.

## 5. Keep provider integration separate

Do not put Gemini-specific HTTP calls directly inside
`JobMasterService`.

Use an integration boundary so the business layer depends on an
application-level contract rather than a provider's request/response
format.

``` text
JobMasterController
        |
        v
JobMasterService
        |
        v
AI Service / Provider abstraction
        |
        +-------------------+
        |                   |
        v                   v
   Gemini adapter       Other provider adapter
        |                   |
        v                   v
     Gemini API          Other AI API
```

-   Provider request/response DTOs represent the external provider's
    API.
-   TalentFlow application DTOs represent the stable data contract used
    by our application and frontend.
-   Map provider responses into our own DTOs.
-   This helps keep the controller and business logic unchanged if the
    provider changes.
-   Relevant design ideas: Strategy Pattern and Dependency Inversion
    Principle.

## 6. Direct REST client and Spring options

Spring provides HTTP client options:

  Client           General use
  ---------------- -------------------------------
  `RestTemplate`   Older synchronous client
  `RestClient`     Modern synchronous client
  `WebClient`      Reactive, non-blocking client

For the first synchronous Gemini JD-generation integration, start by
learning `RestClient`. Later, learn `WebClient` for non-blocking use
cases.

A REST client does not automatically understand TalentFlow's business
requirements. We still configure and implement: - URL and HTTP method -
Headers and authentication - Request body - Response handling and
mapping - Timeouts - Error handling - Validation - Retry policy, where
appropriate

## 7. HTTP request basics

An HTTP request commonly contains:

1.  **Method:** The operation, such as GET or POST.
2.  **URL:** The endpoint being called.
3.  **Headers:** Metadata and authentication information.
4.  **Body:** Data sent with the request, when applicable.

### Common methods

-   `GET`: Retrieve information.
-   `POST`: Submit data or initiate an operation, commonly used for
    creation and login.
-   `PUT`: Replace/update a resource.
-   `PATCH`: Partially update a resource.
-   `DELETE`: Delete a resource.

**POST is not automatically secure.** HTTPS encrypts data in transit.
POST places submitted data in the request body rather than commonly
putting it in the URL, but request bodies can still be exposed through
debugging tools or unsafe logs.

### Important headers

  -----------------------------------------------------------------------
  Header                              Meaning
  ----------------------------------- -----------------------------------
  `Content-Type: application/json`    The request body is JSON

  `Accept: application/json`          The client prefers a JSON response

  Provider authentication header      Supplies credentials required by
                                      the provider
  -----------------------------------------------------------------------

Gemini API key authentication commonly uses the `x-goog-api-key` header.
Follow the provider's current API documentation for the exact endpoint
and authentication format.

## 8. API key handling

-   Create a Gemini API key through Google AI Studio.
-   A free tier is available for supported models, subject to quotas and
    data-use conditions. Check current terms, model availability and
    limits before use.
-   Keep the key on the backend, not in React.
-   Do not hardcode it in Java source code or commit it to Git.
-   Use environment variables during local development.
-   Use a managed secret store, such as AWS Secrets Manager, for
    production.
-   Use dummy data while learning. Do not send real candidate personal
    data or confidential company information unless the provider,
    account tier and organization's privacy/security requirements have
    been reviewed.

## 9. HTTP response status codes

  Status   Meaning
  -------- -----------------------------------------
  `200`    Request succeeded at the HTTP level
  `400`    Bad request
  `401`    Authentication failed or is missing
  `403`    Access forbidden
  `404`    Resource not found
  `429`    Too many requests / rate or quota limit
  `500`    Internal server error
  `503`    Service unavailable

A successful HTTP status does not guarantee successful AI generation.

For example, HTTP 200 may still contain no usable candidate content, a
safety-blocked result, or an empty result. Inspect the provider
response, verify required content, parse it, and run business validation
before returning success.

## 10. Error handling

Handle different failure types deliberately:

-   Connection failure
-   Connection-acquisition timeout
-   Response/read timeout
-   Provider HTTP error (for example, 401, 429 or 5xx)
-   Invalid or unexpected provider response
-   JSON deserialization failure
-   Business validation failure
-   Empty or blocked AI output

Translate provider errors into TalentFlow's standard `ApiResponse`
format. Do not expose raw provider payloads, API keys, stack traces or
internal details to React.

Keep useful diagnostic information in protected server-side logs, while
avoiding secrets and unnecessary personal data.

## 11. Timeouts and connection pooling

### Connection timeout

Maximum time allowed to establish a network connection to the provider.

### Response/read timeout

Maximum time allowed while waiting to receive response data after the
connection has been established. Exact semantics can vary by HTTP client
and configuration.

### Connection pooling

A pool keeps reusable network connections so requests do not need to
establish a fresh connection every time.

``` text
Many HR requests
       |
       v
Spring Boot HTTP client
       |
       v
Connection pool
  |     |     |
  v     v     v
 Gemini API connections
```

Different HR users do not automatically need separate provider
connections. Their requests reach Gemini through our backend.

If the pool has 10 available connections and 50 requests arrive: - Up to
10 may acquire connections immediately. - The others wait for a
connection, subject to client limits and acquisition timeout. - When a
connection becomes reusable, a waiting request may acquire it. - If the
acquisition timeout expires, fail gracefully rather than waiting
indefinitely.

Do not confuse: - **Thread pool:** Manages application execution
threads. - **Connection pool:** Manages reusable network connections. -
**Request queue:** Holds work waiting for capacity.

Long waits can occupy request threads and contribute to thread-pool
exhaustion. Timeouts and suitable concurrency limits help protect the
application.

## 12. Synchronous vs asynchronous processing

Initial TalentFlow direction:

  -----------------------------------------------------------------------
  Feature                 Initial approach        Reason
  ----------------------- ----------------------- -----------------------
  JD generation           Synchronous             Usually a short
                                                  interactive
                                                  request/response

  Resume analysis         Asynchronous            Multi-step, potentially
                                                  long-running workflow

  Embedding generation    Asynchronous            Can process many chunks
                                                  and take time

  Chatbot                 Synchronous initially   Interactive response
                                                  expected
  -----------------------------------------------------------------------

Asynchronous processing introduces additional responsibilities: task
status, retries, idempotency, failure recovery and possibly a message
broker such as RabbitMQ. It is not automatically the best choice for
every operation.

## 13. Idempotency, rate limiting and concurrency

These concepts solve different problems.

### Idempotency

Repeating the same logical operation with the same idempotency key
should not create duplicate effects in our application.

-   A retry of the same user action uses the same key.
-   A new intentional generation uses a new key.
-   Persist request status/result so retries can be recognized after
    application restarts.
-   Application-side idempotency does not automatically guarantee the
    provider will not process or charge for duplicate calls. Provider
    support and retry design matter.

Example:

  Action                                         Key
  ---------------------------------------------- -----------
  First Generate click                           `REQ-101`
  Retry after network issue                      `REQ-101`
  User intentionally generates another version   `REQ-102`

### Rate limiting

Controls how frequently requests are accepted, for example per user or
per organization. Different JD content does not mean unlimited requests
should be allowed.

### Concurrency limiting

Controls how many requests are executing at the same time.

Example architecture:

``` text
Incoming request
      |
      v
Authentication / Authorization
      |
      v
Rate limit check
      |
      v
Idempotency check
      |
      v
Concurrency / capacity check
      |
      v
AI integration layer
      |
      v
Provider API
```

If a limit is exceeded, return an appropriate response such as HTTP 429.
Limits must be selected using provider quotas, expected traffic, cost
and user experience---not copied blindly from illustrative examples.

## 14. Jackson: JSON and Java objects

Jackson is the JSON processing library commonly used by Spring Boot.

-   **Serialization:** Java object → JSON.
-   **Deserialization:** JSON → Java object.
-   `ObjectMapper` performs these conversions.
-   Spring Boot normally auto-configures an `ObjectMapper` when Jackson
    is on the classpath.
-   `@RequestBody` tells Spring to bind the HTTP request body to a Java
    parameter; Spring's HTTP message conversion infrastructure uses
    Jackson for JSON.

Useful `ObjectMapper` methods:

``` java
objectMapper.readValue(json, JobRequest.class); // JSON -> Java
objectMapper.writeValueAsString(request);      // Java -> JSON
```

Unknown JSON fields may be ignored or rejected depending on Jackson
configuration. Do not assume one behaviour without checking the
application's configuration.

Jackson handles type conversion, not TalentFlow business rules. For
example, it may successfully map `-5` into an `Integer`; a validation
rule such as `@Min(0)` must reject it.

When using typed response handling with Spring's `RestClient`, Spring's
message converters can use Jackson to deserialize JSON into a Java DTO.
We do not need to manually call `ObjectMapper` for every HTTP response.

## 15. TalentFlow AI JD generation flow

``` text
HR enters job context
        |
        v
Spring Boot authenticates and authorizes HR
        |
        v
Validate input + rate limit + idempotency
        |
        v
Job service calls AI abstraction
        |
        v
Provider adapter prepares HTTP request
        |
        v
Gemini API
        |
        v
Inspect HTTP status and provider response
        |
        v
Extract generated content
        |
        v
Jackson maps JSON to provider DTO
        |
        v
Map to TalentFlow application DTO
        |
        v
Validate required fields and business rules
        |
        v
Return suggestions to HR
        |
        v
HR reviews and edits
        |
        v
HR explicitly saves approved JD as DRAFT
```

## 16. Current learning checkpoint

Covered: - LLM, tokens, context window, temperature and hallucinations -
System prompts, user prompts and prompt injection - Structured output
and validation - Provider abstraction and provider-specific DTOs -
Direct REST clients and Spring HTTP client choices - HTTP methods,
headers and status codes - API key handling - Timeouts and connection
pooling - Synchronous vs asynchronous processing - Idempotency, rate
limiting and concurrency limiting - Jackson
serialization/deserialization and typed response mapping

**Next learning step:** Study the actual Gemini REST API request and
response structure, then build a small `RestClient` proof of concept
with dummy data before integrating it into the TalentFlow job workflow.
