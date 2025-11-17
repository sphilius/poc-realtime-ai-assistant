# CLAUDE.md - AI Assistant Guide

**Purpose:** This document provides AI assistants (like Claude, GPT, etc.) with comprehensive guidance on understanding, navigating, and contributing to this codebase effectively.

**Last Updated:** November 17, 2025
**Project:** POC Realtime AI Assistant (v0.3)
**Primary Language:** Python 3.12+
**Package Manager:** UV (Astral's hyper-modern Python tooling)

---

## Table of Contents

1. [Quick Start for AI Assistants](#quick-start-for-ai-assistants)
2. [Project Overview](#project-overview)
3. [Codebase Structure](#codebase-structure)
4. [Architecture & Design Patterns](#architecture--design-patterns)
5. [Key Modules & Their Responsibilities](#key-modules--their-responsibilities)
6. [Development Workflows](#development-workflows)
7. [Coding Conventions](#coding-conventions)
8. [Testing Strategy](#testing-strategy)
9. [Common Tasks & Patterns](#common-tasks--patterns)
10. [Known Issues & Gotchas](#known-issues--gotchas)
11. [External Dependencies](#external-dependencies)
12. [Helpful Context](#helpful-context)

---

## Quick Start for AI Assistants

### What You Need to Know Immediately

1. **This is a POC (v0.3)** - The codebase is acknowledged as "buggy" but contains core concepts. Don't over-engineer solutions.

2. **Main Entry Point:** `src/realtime_api_async_python/main.py`
   - Run with: `uv run main` or `uv run main --prompts "text|text|text"`

3. **Everything is Async** - This codebase uses modern async/await patterns extensively.

4. **The Big Files:**
   - `main.py` (382 lines) - WebSocket orchestration
   - `modules/tools.py` (1997 lines) - All 27 tool functions (VERY LARGE, consider splitting)

5. **Configuration:**
   - `.env` - API keys and environment settings
   - `personalization.json` - User preferences and behavior customization

6. **Key Concept:** This is a voice-powered AI assistant that uses OpenAI's Realtime API to enable natural conversation with tool execution capabilities.

---

## Project Overview

### Purpose
A proof-of-concept voice-enabled AI assistant named "Ada" that demonstrates the future of AI-assisted engineering through:
- Real-time voice interaction via OpenAI Realtime API
- Dynamic tool execution (27 tools including SQL, file ops, code execution)
- Persistent memory across sessions
- Multi-model orchestration (o1, GPT-4o, Claude)

### Core Technologies
- **Python 3.12+** with async/await
- **OpenAI Realtime API** for voice interaction
- **WebSockets** for bidirectional streaming
- **PyAudio** for audio I/O
- **Pydantic** for structured outputs
- **UV** for package management
- **Rich** for terminal formatting
- **FireCrawl** for web scraping
- **DuckDB/SQLite** for databases

### Target Use Cases
- Voice-controlled SQL queries
- Code validation and execution
- Data visualization
- Architecture diagram generation
- File management
- Web scraping
- Memory-based task continuity

---

## Codebase Structure

```
poc-realtime-ai-assistant/
│
├── src/realtime_api_async_python/
│   ├── main.py                          # Entry point & WebSocket orchestration
│   ├── __init__.py
│   │
│   ├── modules/                         # Core functionality modules
│   │   ├── __init__.py
│   │   ├── tools.py                     # 27 tool functions (1997 lines - LARGE!)
│   │   ├── utils.py                     # Configuration, decorators, helpers
│   │   ├── database.py                  # Multi-dialect DB abstraction
│   │   ├── memory_management.py         # Persistent memory system
│   │   ├── llm.py                       # OpenAI API wrappers
│   │   ├── mermaid.py                   # Diagram generation
│   │   ├── logging.py                   # Rich-formatted logging
│   │   ├── async_microphone.py          # Audio input handling
│   │   └── audio.py                     # Audio playback
│   │
│   ├── tests/                           # Test suite (pytest-asyncio)
│   │   ├── __init__.py
│   │   ├── memory_management.py
│   │   └── utils_test.py
│   │
│   └── test_realtime_connection.py      # Connection testing utility
│
├── db/                                  # Mock databases
│   ├── mock_sqlite.db
│   ├── mock_duck.duckdb
│   ├── mock_data_for_sqlite.sql
│   └── mock_data_for_duckdb.sql
│
├── scratchpad/                          # Working directory for file operations
│
├── AI_DOCS/                             # Reference documentation
│   ├── realtime_api_docs.md
│   ├── event_docs.md
│   └── js_implementation.md
│
├── images/                              # Screenshots and marketing
│
├── .env.sample                          # Environment template
├── .env                                 # Actual environment (gitignored)
├── personalization.json                 # User configuration
├── active_memory.json                   # Persistent memory storage
├── runtime_time_table.jsonl            # Performance metrics log
├── pyproject.toml                       # Project dependencies
├── README.md                            # User-facing documentation
├── TOOLS.md                             # Tool descriptions
├── UPDATES.md                           # Status report (this session)
└── CLAUDE.md                            # This file
```

---

## Architecture & Design Patterns

### 1. Async-First Architecture
**Pattern:** Everything uses `async`/`await`
- WebSocket communication is async
- All tools are async functions
- Audio streaming is async
- Tool execution is async

**Why:** Real-time audio streaming requires non-blocking I/O.

**Example:**
```python
async def some_tool(arg: str) -> dict:
    result = await some_async_operation(arg)
    return {"status": "success", "data": result}
```

### 2. WebSocket Event-Driven Flow
**Pattern:** Event handlers process incoming WebSocket messages
- `main.py` contains `handle_event()` method
- Different event types trigger different handlers
- State managed in `RealtimeAPI` class

**Key Events:**
- `response.created` - Assistant starts responding
- `response.function_call_arguments.done` - Tool execution needed
- `response.audio.delta` - Audio chunk received
- `response.done` - Response complete
- `input_audio_buffer.speech_stopped` - User stopped speaking

### 3. Tool Execution Pattern
**Pattern:** Function map + JSON argument parsing
```python
# In tools.py
function_map = {
    "get_current_time": get_current_time,
    "create_file": create_file,
    # ... 27 total tools
}

# In main.py
if function_name in function_map:
    result = await function_map[function_name](**args)
```

### 4. Decorator-Based Monitoring
**Pattern:** `@timeit_decorator` on all tools
```python
@timeit_decorator
async def some_tool():
    # Tool implementation
```
- Automatically logs execution time
- Writes to `runtime_time_table.jsonl`
- Provides performance metrics

### 5. Factory Pattern for Databases
**Pattern:** Database class selection based on configuration
```python
# In database.py
class DatabaseFactory:
    @staticmethod
    def get_database(dialect: str):
        if dialect == "sqlite":
            return SQLite(connection_string)
        elif dialect == "duckdb":
            return DuckDB(connection_string)
        # etc.
```

### 6. Persistent Memory Pattern
**Pattern:** JSON-based key-value storage with XML serialization
```python
# Storage format
{
    "key1": "value1",
    "key2": {"nested": "data"}
}

# LLM context injection format
<active_memory>
    <key1>value1</key1>
    <key2>{"nested": "data"}</key2>
</active_memory>
```

### 7. Multi-Model Orchestration
**Pattern:** Enum-based model selection
```python
class ModelName(str, Enum):
    state_of_the_art_model = "state_of_the_art_model"
    reasoning_model = "reasoning_model"
    fast_model = "fast_model"
    # ...

model_name_to_id = {
    ModelName.fast_model: "gpt-4o-mini",
    ModelName.reasoning_model: "o1-mini",
    # ...
}
```

---

## Key Modules & Their Responsibilities

### `main.py` - WebSocket Orchestration (382 lines)

**Primary Responsibilities:**
- Establish WebSocket connection to OpenAI Realtime API
- Manage bidirectional audio streaming
- Process incoming events
- Execute tool calls
- Handle session lifecycle

**Key Class:** `RealtimeAPI`

**Important Methods:**
- `run()` - Main entry point with reconnection logic
- `initialize_session()` - Configure session parameters
- `process_ws_messages()` - WebSocket message loop
- `handle_event()` - Event dispatcher
- `execute_function_call()` - Tool execution coordinator
- `send_audio_loop()` - Audio streaming to API

**When to Modify:**
- Adding new event handlers
- Changing VAD parameters
- Modifying audio format
- Adjusting session configuration

### `modules/tools.py` - Tool Library (1997 lines)

**⚠️ WARNING: This file is very large and should be split**

**Primary Responsibilities:**
- Define all 27 tool functions
- Maintain `function_map` dictionary
- Define OpenAI tool schemas
- Implement tool logic

**Tool Categories:**
1. **Utility:** `get_current_time`, `get_random_number`, `open_browser`
2. **File Ops:** `create_file`, `update_file`, `delete_file`, `discuss_file`, `read_file_into_memory`, `read_dir_into_memory`, `clipboard_to_file`
3. **Memory:** `clipboard_to_memory`, `add_to_memory`, `remove_variable_from_memory`, `reset_active_memory`
4. **Code:** `runnable_code_check`, `run_python`
5. **SQL:** `load_tables_into_memory`, `generate_sql_save_to_file`, `generate_sql_and_execute`, `run_sql_file`
6. **Visualization:** `generate_diagram`, `create_python_chart`
7. **Web:** `scrap_to_file_from_clipboard`
8. **Context:** `ingest_memory`, `ingest_file`

**When to Modify:**
- Adding new tools
- Modifying tool behavior
- Changing tool schemas
- Updating function_map

**Refactoring Recommendation:**
```
modules/tools/
├── __init__.py
├── utility_tools.py
├── file_tools.py
├── memory_tools.py
├── code_tools.py
├── sql_tools.py
├── visualization_tools.py
└── web_tools.py
```

### `modules/utils.py` - Configuration & Utilities (184 lines)

**Primary Responsibilities:**
- Global configuration constants
- Model name enumeration
- Timing decorator implementation
- Pattern matching utilities
- Web scraping helpers
- UV script execution

**Key Constants:**
- `SESSION_INSTRUCTIONS` - System prompt for assistant
- `RUN_TIME_TABLE_LOG_JSON` - Performance log file
- Audio parameters: `CHUNK`, `FORMAT`, `CHANNELS`, `RATE`
- VAD parameters: `PREFIX_PADDING_MS`, `SILENCE_THRESHOLD`, `SILENCE_DURATION_MS`

**Key Functions:**
- `timeit_decorator()` - Performance monitoring
- `match_pattern()` - Wildcard pattern matching
- `scrap_url()` - FireCrawl wrapper
- `run_uv_script()` - Execute Python code via UV

### `modules/database.py` - Database Abstraction (154 lines)

**Primary Responsibilities:**
- Multi-dialect database support
- Connection management
- Schema extraction
- Query execution

**Classes:**
- `DatabaseFactory` - Database instantiation
- `Postgres` - PostgreSQL support (⚠️ untested)
- `SQLite` - SQLite support (✅ working)
- `DuckDB` - DuckDB support (✅ working)

**Key Methods:**
- `get_table_names()` - List all tables
- `get_schema(table_name)` - Get table structure
- `execute_query(sql)` - Run SQL and return DataFrame

**When to Modify:**
- Adding new database dialects
- Changing connection parameters
- Adding query capabilities

### `modules/memory_management.py` - Persistent Memory (87 lines)

**Primary Responsibilities:**
- JSON-based memory storage
- CRUD operations on memory
- XML serialization for LLM context
- Pattern-based retrieval

**Class:** `MemoryManager`

**Key Methods:**
- `create(key, value)` - Add memory entry
- `read(pattern)` - Retrieve memory by pattern
- `update(key, value)` - Modify memory entry
- `delete(pattern)` - Remove memory entries
- `list_all()` - Get all memory
- `reset()` - Clear all memory
- `get_memory_xml(pattern)` - XML format for LLM context

**Storage Format:** JSON file at path from `ACTIVE_MEMORY_FILE` env var

**Pattern Matching:**
- `"*"` - Match all keys
- `"*suffix"` - Keys ending with suffix
- `"prefix*"` - Keys starting with prefix
- `"*contains*"` - Keys containing substring
- `"exact"` - Exact match only

### `modules/llm.py` - OpenAI API Wrappers (70 lines)

**Primary Responsibilities:**
- OpenAI API client configuration
- Chat completion wrapper
- Structured output parsing
- Markdown code block extraction

**Key Functions:**
- `chat_prompt()` - Simple chat completion
- `chat_prompt_with_structured_output()` - Pydantic-based structured responses
- `extract_markdown()` - Parse code blocks from responses

**When to Modify:**
- Adding new LLM providers
- Changing default models
- Adding new prompt patterns

### `modules/mermaid.py` - Diagram Generation (224 lines)

**Primary Responsibilities:**
- Generate Mermaid diagram syntax via LLM
- Render diagrams to PNG images
- Save diagrams to scratchpad

**Key Functions:**
- `generate_mermaid_diagram()` - LLM-powered diagram generation
- `render_mermaid_to_image()` - Convert syntax to image

**Dependencies:** Requires Mermaid CLI or online rendering service

### `modules/logging.py` - Rich Logging (74 lines)

**Primary Responsibilities:**
- Configure Rich console logger
- Provide formatted logging functions
- WebSocket event logging

**Key Functions:**
- `log_info()`, `log_warning()`, `log_error()` - Styled logging
- `log_tool_call()` - Tool execution logging
- `log_ws_event()` - WebSocket event logging (can be verbose)

### `modules/async_microphone.py` - Audio Input (54 lines)

**Primary Responsibilities:**
- Asynchronous audio capture
- PyAudio callback-based streaming
- Recording state management

**Class:** `AsyncMicrophone`

**Key Methods:**
- `start_recording()` - Begin audio capture
- `stop_recording()` - End audio capture
- `get_audio_data()` - Retrieve captured audio
- `start_receiving()` - Pause recording during assistant response
- `stop_receiving()` - Resume recording

**Threading:** Uses PyAudio callbacks in separate thread

### `modules/audio.py` - Audio Playback (26 lines)

**Primary Responsibilities:**
- Play audio response from assistant
- Add silence padding to prevent clipping

**Key Function:**
- `play_audio(audio_data)` - Play PCM16 audio with padding

**Known Issue:** Audio sometimes cuts off at the end despite padding

---

## Development Workflows

### Setting Up Development Environment

```bash
# 1. Clone repository
git clone <repo-url>
cd poc-realtime-ai-assistant

# 2. Install UV if not already installed
curl -LsSf https://astral.sh/uv/install.sh | sh

# 3. Copy environment template
cp .env.sample .env

# 4. Edit .env and add your API keys
# Required: OPENAI_API_KEY
# Optional: FIRECRAWL_API_KEY

# 5. Update personalization.json for your preferences

# 6. Install dependencies
uv sync

# 7. Run the assistant
uv run main

# Or with prompts
uv run main --prompts "Hello, Ada|What time is it?"
```

### Running Tests

```bash
# Run all tests
uv run pytest

# Run specific test file
uv run pytest src/realtime_api_async_python/tests/memory_management.py

# Run with verbose output
uv run pytest -v

# Run with coverage
uv run pytest --cov=src/realtime_api_async_python
```

### Adding a New Tool

**Step 1:** Define the async function in `modules/tools.py`

```python
@timeit_decorator
async def my_new_tool(param1: str, param2: int = 10) -> dict:
    """
    Description of what this tool does.

    Args:
        param1: Description of param1
        param2: Description of param2

    Returns:
        dict: Status and result data
    """
    try:
        # Tool implementation
        result = do_something(param1, param2)
        return {"status": "success", "data": result}
    except Exception as e:
        return {"status": "error", "message": str(e)}
```

**Step 2:** Add to `function_map` in `modules/tools.py`

```python
function_map = {
    # ... existing tools
    "my_new_tool": my_new_tool,
}
```

**Step 3:** Add OpenAI tool schema to `tools` list

```python
tools = [
    # ... existing tool schemas
    {
        "type": "function",
        "name": "my_new_tool",
        "description": "Description of what this tool does for the AI",
        "parameters": {
            "type": "object",
            "properties": {
                "param1": {
                    "type": "string",
                    "description": "Description of param1 for the AI"
                },
                "param2": {
                    "type": "integer",
                    "description": "Description of param2 for the AI"
                }
            },
            "required": ["param1"]
        }
    }
]
```

**Step 4:** Update `TOOLS.md` documentation

**Step 5:** Test the tool
```bash
uv run main --prompts "Use my new tool with value X"
```

### Modifying Configuration

**Environment Variables (.env):**
```bash
# Required
OPENAI_API_KEY=sk-...
PERSONALIZATION_FILE=./personalization.json
SCRATCH_PAD_DIR=./scratchpad
ACTIVE_MEMORY_FILE=./active_memory.json

# Optional
FIRECRAWL_API_KEY=fc-...
DATABASE_SQLITE_URL=./db/mock_sqlite.db
DATABASE_DUCKDB_URL=./db/mock_duck.duckdb
DATABASE_POSTGRES_URL=postgresql://user:pass@host:5432/db
```

**Personalization (personalization.json):**
```json
{
  "browser_urls": ["https://example.com"],
  "browser_command": "open -a 'Google Chrome'",
  "ai_assistant_name": "Ada",
  "human_name": "Your Name",
  "sql_dialect": "duckdb",
  "system_message_suffix": "Custom instructions here."
}
```

### Database Operations

**Reset SQLite Database:**
```bash
rm db/mock_sqlite.db
sqlite3 db/mock_sqlite.db < db/mock_data_for_sqlite.sql
```

**Reset DuckDB Database:**
```bash
rm db/mock_duck.duckdb
duckdb db/mock_duck.duckdb < db/mock_data_for_duckdb.sql
```

**Add New Tables:**
1. Edit `db/mock_data_for_sqlite.sql` or `db/mock_data_for_duckdb.sql`
2. Reset the database using commands above
3. Test with: `uv run main --prompts "Load tables into memory"`

---

## Coding Conventions

### Python Style
- **PEP 8 compliant** (mostly)
- **Type hints encouraged** but not consistently applied
- **Docstrings:** Inconsistent; add for new functions
- **Line length:** Generally follows 88-100 character limit

### Async/Await
- All tools must be `async def`
- Use `await` for async operations
- Don't block the event loop with synchronous I/O

### Error Handling
**Pattern:** Return error dictionaries rather than raising exceptions

```python
# Good
async def some_tool():
    try:
        result = risky_operation()
        return {"status": "success", "data": result}
    except Exception as e:
        return {"status": "error", "message": str(e)}

# Avoid
async def some_tool():
    result = risky_operation()  # Might crash entire assistant
    return result
```

### Logging
**Use the logging module, not print**

```python
from .modules.logging import logger, log_info, log_error

# Good
logger.info("Processing request")
log_error("Something went wrong")

# Avoid
print("Processing request")  # Not captured in logs
```

### Tool Return Format
**Consistent dictionary structure:**

```python
# Success
{
    "status": "success",
    "data": actual_result,
    "message": "Optional human-readable message"
}

# Error
{
    "status": "error",
    "message": "Error description",
    "details": "Optional additional context"
}
```

### File Operations
**Always use environment-configured paths:**

```python
import os

scratch_pad_dir = os.getenv("SCRATCH_PAD_DIR", "./scratchpad")
file_path = os.path.join(scratch_pad_dir, filename)
```

### LLM Prompts
**Structure prompts clearly:**

```python
prompt = f"""
Based on the following information:
{context}

Please {task_description}

Format: {format_instructions}
"""
```

### Performance
- Add `@timeit_decorator` to new tools
- Avoid unnecessary LLM calls
- Cache results when appropriate
- Use fast models for simple tasks

---

## Testing Strategy

### Current Test Coverage
- ✅ Memory management tests exist
- ✅ Utils tests exist
- ⚠️ Main WebSocket flow not tested
- ⚠️ Tool functions not tested
- ⚠️ Audio pipeline not tested

### Testing Philosophy
Given this is a POC:
- **Focus on core functionality** (memory, utils, database)
- **Manual testing for WebSocket flow** (hard to mock)
- **Integration tests more valuable than unit tests** for this project

### Writing Tests

```python
# tests/test_new_feature.py
import pytest
from ..modules.tools import my_new_tool

@pytest.mark.asyncio
async def test_my_new_tool_success():
    result = await my_new_tool("input", 5)
    assert result["status"] == "success"
    assert "data" in result

@pytest.mark.asyncio
async def test_my_new_tool_error_handling():
    result = await my_new_tool("invalid", -1)
    assert result["status"] == "error"
    assert "message" in result
```

### Manual Testing Checklist
When adding new features:
- [ ] Test with voice input
- [ ] Test with text prompts (`--prompts`)
- [ ] Test error scenarios
- [ ] Check logs for errors
- [ ] Verify performance metrics in `runtime_time_table.jsonl`
- [ ] Test with different models (fast vs. reasoning)

---

## Common Tasks & Patterns

### Task 1: Reading Memory in a Tool

```python
from .memory_management import MemoryManager

@timeit_decorator
async def my_tool_with_memory():
    memory_manager = MemoryManager()

    # Get specific memory
    user_prefs = memory_manager.read("user_preferences")

    # Get all memory as XML for LLM context
    memory_xml = memory_manager.get_memory_xml("*")

    # Use in LLM prompt
    prompt = f"""
    Context:
    {memory_xml}

    Task: Do something
    """
```

### Task 2: Calling LLM from a Tool

```python
from .llm import chat_prompt
from .utils import ModelName

@timeit_decorator
async def my_tool_with_llm(user_input: str):
    prompt = f"Based on: {user_input}, generate something"

    # Use fast model for simple tasks
    result = await chat_prompt(
        prompt=prompt,
        model_name=ModelName.fast_model
    )

    return {"status": "success", "data": result}
```

### Task 3: File Operations in Tools

```python
import os

@timeit_decorator
async def my_file_tool(content: str):
    scratch_pad_dir = os.getenv("SCRATCH_PAD_DIR")
    file_path = os.path.join(scratch_pad_dir, "output.txt")

    with open(file_path, "w") as f:
        f.write(content)

    return {"status": "success", "file_path": file_path}
```

### Task 4: Database Operations in Tools

```python
from .database import DatabaseFactory
from .utils import personalization

@timeit_decorator
async def my_db_tool(query: str):
    sql_dialect = personalization.get("sql_dialect", "sqlite")
    db = DatabaseFactory.get_database(sql_dialect)

    # Execute query
    df = db.execute_query(query)

    # Convert to dict
    result = df.to_dict(orient="records")

    return {"status": "success", "data": result, "rows": len(result)}
```

### Task 5: Structured Output with Pydantic

```python
from pydantic import BaseModel
from .llm import chat_prompt_with_structured_output

class MyStructuredOutput(BaseModel):
    field1: str
    field2: int
    field3: list[str]

@timeit_decorator
async def my_structured_tool(input: str):
    prompt = f"Analyze: {input}"

    result = await chat_prompt_with_structured_output(
        prompt=prompt,
        response_model=MyStructuredOutput
    )

    return {
        "status": "success",
        "field1": result.field1,
        "field2": result.field2,
        "field3": result.field3
    }
```

---

## Known Issues & Gotchas

### 1. Audio Cutoff Bug
**Issue:** Audio sometimes cuts out near the end of responses.

**Current Mitigation:** Silence padding added in `modules/audio.py`

**If Modifying Audio:** Test extensively with responses of varying lengths.

### 2. PostgreSQL Not Tested
**Issue:** Postgres class exists but marked as untested.

**Workaround:** Use SQLite or DuckDB for now.

**If Adding Postgres:** Test connection, schema extraction, and queries thoroughly.

### 3. Large tools.py File
**Issue:** 1997 lines in one file makes it hard to navigate.

**Workaround:** Use good IDE navigation, search functionality.

**Future:** Refactor into separate tool category files.

### 4. No Interruption Handling
**Issue:** Users cannot interrupt assistant mid-response.

**Reason:** Intentionally disabled for POC simplicity.

**Workaround:** Wait for response to complete.

**Future:** Implement interruption detection and handling.

### 5. Memory Persistence
**Issue:** Memory stored in JSON, no backup/versioning.

**Risk:** Manual edits to `active_memory.json` can corrupt data.

**Workaround:** Be careful when manually editing memory file.

**Future:** Add memory backup, versioning, or database storage.

### 6. Environment Variable Loading
**Issue:** Environment variables loaded at module import time.

**Implication:** Changing `.env` requires restart.

**Workaround:** Restart application after `.env` changes.

### 7. WebSocket Reconnection
**Issue:** Keepalive ping timeout can cause disconnection.

**Current Handling:** Automatic reconnection logic in `main.py:run()`

**If Experiencing:** Check internet connection, increase timeout values.

### 8. Tool Execution is Sequential
**Issue:** Tools run one at a time, not in parallel.

**Impact:** Slower for multi-tool workflows.

**Future:** Implement parallel tool execution with dependency management.

---

## External Dependencies

### Critical Dependencies
- **websockets** (>=13.1) - WebSocket client library
- **openai** (>=1.51.0) - OpenAI API client
- **pyaudio** (>=0.2.14) - Audio I/O (requires system libraries)

### PyAudio Installation Gotcha
PyAudio requires system-level dependencies:

**macOS:**
```bash
brew install portaudio
uv sync
```

**Ubuntu/Debian:**
```bash
sudo apt-get install portaudio19-dev
uv sync
```

### OpenAI API Requirements
- Valid API key in `.env`
- Access to Realtime API (may require waitlist approval)
- Sufficient API credits

### FireCrawl API
- Optional, only needed for `scrap_to_file_from_clipboard` tool
- Get API key from https://www.firecrawl.dev/

### Database Drivers
- **SQLite:** Built into Python
- **DuckDB:** Installed via pip
- **PostgreSQL:** Requires `psycopg2-binary`

---

## Helpful Context

### Voice Activity Detection (VAD) Parameters
Tuning for different environments:

```python
# In utils.py
PREFIX_PADDING_MS = 300      # Audio captured before speech detected
SILENCE_THRESHOLD = 0.5       # Sensitivity (0.0-1.0, lower = more sensitive)
SILENCE_DURATION_MS = 700     # Silence length before considering speech ended
```

**Too sensitive?** Increase `SILENCE_THRESHOLD` or `SILENCE_DURATION_MS`
**Not sensitive enough?** Decrease values

### Model Selection Strategy

| Task Type | Recommended Model | Why |
|-----------|------------------|-----|
| Simple selection/routing | `fast_model` (gpt-4o-mini) | Speed & cost |
| General tasks | `base_model` (gpt-4o) | Balance |
| Complex reasoning | `reasoning_model` (o1-mini) | Better logic |
| Most complex tasks | `state_of_the_art_model` (o1-preview) | Best quality |
| Alternative tasks | `sonnet_model` (Claude 3.5) | Different perspective |

### Memory Pattern Examples

```python
memory_manager.create("user_name", "Alice")
memory_manager.create("user_preferences", {"theme": "dark"})
memory_manager.create("project_status", "in_progress")

# Retrieve all
memory_manager.read("*")

# Retrieve by prefix
memory_manager.read("user_*")  # Gets user_name, user_preferences

# Retrieve by suffix
memory_manager.read("*_status")  # Gets project_status

# Retrieve by substring
memory_manager.read("*preferences*")  # Gets user_preferences
```

### Common CLI Patterns

```bash
# Single prompt
uv run main --prompts "What time is it?"

# Chained prompts
uv run main --prompts "Load tables into memory|Ingest active memory|Select all users"

# File operations
uv run main --prompts "Create a CSV file with 10 mock user records"

# SQL operations
uv run main --prompts "Generate SQL to find top 5 products by sales"

# Visualization
uv run main --prompts "Generate a diagram of a microservices architecture"

# Memory operations
uv run main --prompts "Add to memory the key 'task' with value 'implement auth'"
```

### Debugging Tips

1. **Check WebSocket logs:** All events logged with `log_ws_event()`
2. **Check runtime metrics:** `cat runtime_time_table.jsonl | jq`
3. **Verify memory state:** `cat active_memory.json | jq`
4. **Test connection:** `uv run python -m realtime_api_async_python.test_realtime_connection`
5. **Check environment:** Ensure all required env vars are set

### Performance Monitoring

```bash
# View all tool execution times
cat runtime_time_table.jsonl | jq -r '[.timestamp, .function, .duration] | @tsv'

# Find slowest operations
cat runtime_time_table.jsonl | jq -r '.function + ": " + .duration' | sort

# Average runtime per function
cat runtime_time_table.jsonl | jq -r '.function' | sort | uniq -c
```

---

## Final Notes for AI Assistants

### When Working with This Codebase

1. **Respect the POC nature** - Don't over-engineer. Simple solutions are better.

2. **Always test voice interaction** - This is a voice-first application.

3. **Watch for async/await** - Everything is async. Don't forget `await`.

4. **Check the logs** - Rich logging provides good debugging info.

5. **Consider the user experience** - Voice interaction has different UX than text.

6. **Be mindful of costs** - LLM API calls cost money. Use fast models when possible.

7. **Memory is persistent** - Changes to memory survive restarts.

8. **Tools are powerful** - They can execute code, modify files, run SQL. Be careful.

### Questions to Ask When Making Changes

- Does this maintain async compatibility?
- Have I added the `@timeit_decorator`?
- Have I updated the function_map and tools list?
- Have I tested with both voice and text input?
- Have I updated TOOLS.md if adding/changing tools?
- Does this handle errors gracefully?
- Have I tested the WebSocket flow?

### Getting Help

- **README.md** - User-facing documentation
- **TOOLS.md** - Tool descriptions
- **UPDATES.md** - Current status and roadmap
- **AI_DOCS/** - Realtime API reference
- **Videos:** YouTube videos linked in README

---

**Remember:** This is a POC showcasing future possibilities. Focus on demonstrating concepts rather than production perfection. The goal is to validate the vision of AI-assisted engineering through natural voice interaction.

**Happy coding! 🎙️🤖**
