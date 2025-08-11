# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Running the Application
```bash
# Quick start using the shell script
chmod +x run.sh
./run.sh

# Manual start
cd backend
uv run uvicorn app:app --reload --port 8000

# Running Python files directly
uv run python main.py
uv run python backend/app.py
```

### Dependencies and Environment
```bash
# Install dependencies
uv sync

# Create .env file (required)
echo "ANTHROPIC_API_KEY=your_key_here" > .env
```

### Development Server
- Application runs on port 8000
- Web interface: http://localhost:8000
- API docs: http://localhost:8000/docs
- Auto-reloads on code changes with `--reload` flag

## Architecture Overview

This is a **Retrieval-Augmented Generation (RAG) system** for course materials with the following key architectural components:

### Core RAG Pipeline
1. **Document Processing** (`document_processor.py`) - Parses structured course documents with metadata extraction and sentence-based chunking
2. **Vector Storage** (`vector_store.py`) - ChromaDB integration with dual collections for course metadata and content chunks
3. **RAG System** (`rag_system.py`) - Main orchestrator that coordinates all components and manages the query flow
4. **AI Generation** (`ai_generator.py`) - Anthropic Claude integration with tool-calling capabilities
5. **Search Tools** (`search_tools.py`) - Tool framework enabling Claude to search course content dynamically

### Document Structure Expected
Course documents follow this format:
```
Course Title: [title]
Course Link: [url]
Course Instructor: [instructor]

Lesson 0: Introduction
Lesson Link: [lesson_url]
[content...]
```

### Tool-Enhanced AI Workflow
- Claude can use `search_course_content` tool for course-specific queries
- Tool manager executes searches and formats results with source attribution
- Two-stage AI generation: tool execution → response synthesis

### Session Management
- Conversation history maintained per session (`session_manager.py`)
- Session IDs automatically generated and tracked in frontend
- Configurable history length (default: 2 messages)

### Configuration (`config.py`)
Key settings:
- `CHUNK_SIZE: 800` - Text chunk size for vector storage
- `CHUNK_OVERLAP: 100` - Overlap between chunks for context preservation
- `ANTHROPIC_MODEL: "claude-sonnet-4-20250514"` - Current Claude model
- `EMBEDDING_MODEL: "all-MiniLM-L6-v2"` - SentenceTransformers model

### Data Models (`models.py`)
- **Course**: title, link, instructor, lessons[]
- **Lesson**: number, title, link
- **CourseChunk**: content with course/lesson metadata and chunk indexing

## Key Implementation Details

### Vector Store Strategy
- **Dual collections**: separate storage for course metadata vs content chunks
- **Smart chunking**: sentence-based with overlap for context preservation
- **Deduplication**: prevents reprocessing existing courses on startup

### Query Processing Flow
1. Frontend sends query with optional session_id
2. RAG system builds prompt with conversation history
3. Claude decides whether to search (tool use) or respond directly
4. If searching: semantic search → format results → synthesize response
5. Sources tracked and returned to frontend for attribution

### Frontend Integration
- Vanilla JavaScript with markdown rendering
- Real-time course statistics sidebar
- Session-based conversation continuity
- Source attribution in collapsible sections

### Development Patterns
- FastAPI with automatic OpenAPI docs generation
- Pydantic models for request/response validation
- Comprehensive error handling with user-friendly messages
- Environment-based configuration with `.env` file
- **Always use `uv run` for executing Python files and scripts**

## File Organization

```
backend/          # Python FastAPI application
├── app.py        # Main FastAPI application and routes
├── rag_system.py # Core RAG orchestrator
├── ai_generator.py # Claude API integration
├── vector_store.py # ChromaDB interface
├── search_tools.py # Tool framework for Claude
├── document_processor.py # Course document parsing
├── session_manager.py # Conversation history
├── models.py     # Pydantic data models
└── config.py     # Configuration management

frontend/         # Static web interface
├── index.html    # Main chat interface
├── script.js     # Frontend logic and API calls  
└── style.css     # UI styling

docs/            # Course materials (auto-loaded on startup)
```

## Environment Requirements

- Python 3.13+ with uv package manager
- Anthropic API key in `.env` file
- Git Bash recommended for Windows users
- ChromaDB creates persistent storage in `./chroma_db/`
- always use uv to run the server do not use pip directly