## JD Generation Flow

            HR provides job information
                    |
                    v
            Backend validates request
                    |
                    v
            Prompt construction
                    |
                    v
            AI provider integration
                    |
                    v
            AI generates suggestions
                    |
                    v
        Structured response validation
                    |
                    v
            Business validation
                    |
                    v
            Return suggestions to HR
                    |
                    v
        HR reviews / edits / regenerates
                    |
                    v
                HR approves
                    |
                    v
            Save Job as DRAFT

## Prompt should look like

          TalentFlow Backend
                  |
                  v
          Prepare AI Request
                  |
          +-------+-------+
          |               |
          v               v
     System Prompt    User Prompt
          |               |
          |               |
          +-------+-------+
                  |
                  v
              LLM Model
                  |
                  v
              Response

## System Design
    modules/
        ai/
            config/
            client/
            provider/
            service/
            prompt/
                jd-system-prompt.txt
                jd-user-prompt-template.txt
            dto/
            validator/

## 3. Production security architecture
           HR User
              |
              v
        Spring Boot API
              |
              v
      Authentication Check
              |
              v
      Authorization Check
              |
              v
        Input Validation
              |
              v
       Prepare Safe Context
              |
              v
          AI Provider
              |
              v
       Validate AI Output
              |
              v
       Business Validation
              |
              v
         Return to HR

## Structured Response
    AI JSON Response
            |
            v
    Jackson ObjectMapper
            |
            v
    JobDescriptionSuggestion DTO
            |
            v
    Backend Validation
            |
            v
    Return to Frontend

## Learning Path

| Feature | Communication | Technology |
|---|---|---|
| AI JD Generation | Synchronous | Spring Boot + Spring AI / REST |
| Resume Analysis | Asynchronous | Spring Boot + RabbitMQ |
| Embedding Generation | Asynchronous | AI Provider |
| Candidate Matching | Potentially asynchronous | AI + database |
| Candidate Chatbot | Synchronous initially | AI + RAG |

## Connections
    Spring Boot
        |
        | 1. Establish connection
        |    Connection Timeout: 5 sec
        |
        v
    Gemini API
        |
        | 2. Process request
        |    Response Timeout: 30 sec
        |
        v
    Gemini Response

## RestClient response handling
    Spring Boot
        |
        | HTTP POST
        v
    Gemini API
        |
        | HTTP 200
        | JSON Response
        v
    Spring Boot

####
        Gemini JSON Response
                |
                v
            RestClient
                |
                v
        Jackson ObjectMapper
                |
                v
    JobDescriptionSuggestionResponse
                |
                v
        Business Validation
                |
                v
    Return suggestions to HR

####
         Gemini HTTP 200
               |
               v
    RestClient receives response
                |
                v
        Jackson deserialization
                |
                v
        Conversion failure
                |
                v
        Exception handling
                |
                X
    Business validation never executes

#### 
    HR Request
    |
    v
    Authentication
    |
    v
    Rate Limiter
    |
    +---- Limit exceeded → HTTP 429
    |
    v
    Idempotency Check
    |
    v
    AI Service
    |
    v
    Gemini API