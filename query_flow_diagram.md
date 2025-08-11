# RAG System Query Processing Flow

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend (script.js)
    participant API as FastAPI (app.py)
    participant RAG as RAG System
    participant AI as AI Generator
    participant TM as Tool Manager
    participant ST as Search Tool
    participant VS as Vector Store
    participant Claude as Anthropic Claude

    U->>FE: Types query & clicks Send
    FE->>FE: Disable input, show loading
    FE->>API: POST /api/query {query, session_id}
    
    API->>RAG: rag_system.query(query, session_id)
    RAG->>RAG: Get conversation history
    RAG->>AI: generate_response(query, history, tools, tool_manager)
    
    AI->>AI: Build system prompt + context
    AI->>Claude: API call with tools
    
    alt Claude wants to use tools
        Claude->>AI: Response with tool_use
        AI->>TM: Execute tool calls
        TM->>ST: search_course_content(query, filters)
        ST->>VS: search(query, course_name, lesson_number)
        VS->>VS: Semantic search in ChromaDB
        VS-->>ST: SearchResults (docs + metadata)
        ST->>ST: Format results + store sources
        ST-->>TM: Formatted search results
        TM-->>AI: Tool execution results
        AI->>Claude: Final API call with tool results
        Claude-->>AI: Synthesized response
    else Direct response
        Claude-->>AI: Direct text response
    end
    
    AI-->>RAG: Generated response
    RAG->>TM: Get last sources
    TM-->>RAG: Sources list
    RAG->>RAG: Update conversation history
    RAG-->>API: (response, sources)
    
    API-->>FE: JSON {answer, sources, session_id}
    FE->>FE: Remove loading animation
    FE->>FE: Render markdown response
    FE->>FE: Add sources as collapsible
    FE->>FE: Re-enable input
    FE->>U: Display complete response
```

## Component Breakdown

### Frontend Layer
- **User Input**: Chat interface with send button
- **Loading State**: Visual feedback during processing
- **Response Rendering**: Markdown parsing and source display

### API Layer  
- **FastAPI Endpoint**: `/api/query` route handler
- **Session Management**: Creates/maintains conversation sessions
- **Error Handling**: HTTP status codes and error responses

### RAG System Layer
- **Query Orchestration**: Coordinates all RAG components
- **Context Management**: Builds prompts with conversation history
- **Source Aggregation**: Collects and formats search sources

### AI Generation Layer
- **Claude Integration**: Anthropic API client
- **Tool Execution**: Handles tool calls and responses
- **Response Synthesis**: Combines search results with generated text

### Search Layer
- **Tool Manager**: Registers and executes available tools
- **Course Search Tool**: Semantic search with filtering
- **Vector Store**: ChromaDB interface for document retrieval

## Data Flow

1. **Query Input** → JSON payload with query and session
2. **Tool Search** → Semantic vectors → Relevant document chunks
3. **AI Processing** → System prompt + search results → Generated response  
4. **Response Output** → Formatted answer with source attribution

## Key Features

- **Session Continuity**: Maintains conversation context
- **Semantic Search**: Vector-based document retrieval
- **Tool Integration**: AI can search when needed
- **Source Attribution**: Tracks and displays search sources
- **Error Recovery**: Graceful handling of failures