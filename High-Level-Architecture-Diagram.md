```mermaid
flowchart TB
    subgraph Backend ["Backend Services"]
        direction TB
        Backend1["Database"]
        Backend2["Microservices"]
        Backend3["Message Brokers"]
    end

    subgraph API ["API"]
        direction TB
        API1["Process Transcript"]
        API2["Mock API"]
    end

    subgraph Suggestion ["Suggestion Service"]
        direction TB
        Suggestion1["AI Service"]
        Suggestion2["Mock Suggestions"]
    end

    subgraph Client ["Client"]
        direction TB
            subgraph Transcript["Transcript Service"]
            Transcript1["Transcript (Text Data)"]
        end
        subgraph Audio["Game Session Audio"]
            Audio1["Individual Microphone Streams (e.g. Discord)"]
            Audio2["Broadcast Audio Source (e.g. Mobile)"]
            Audio3["Mock Audio (e.g. Mock Client)"]
        end
    end
    
    Audio -->|Game Session Audio| Transcript    
    Client <-->|Transcript & Suggestion WebSocket| API
    API --> |Transcript| Suggestion
    Suggestion --> |Suggestion| API    
    API --> |Transcript| Backend
```
