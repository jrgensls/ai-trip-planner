# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AI Trip Planner is a production-ready multi-agent system for generating personalized travel itineraries. Built with FastAPI and LangGraph, it demonstrates three core AI engineering patterns: multi-agent orchestration, RAG (Retrieval-Augmented Generation), and API integration with graceful degradation.

## Tech Stack

- **Backend**: Python 3.10+, FastAPI, LangGraph, LangChain
- **LLM Providers**: OpenAI (primary) or OpenRouter (alternative)
- **Frontend**: Minimal HTML/JS (single file at `frontend/index.html`)
- **APIs**: Google Maps Distance Matrix, Tavily/SerpAPI (optional)
- **Observability**: Arize + OpenTelemetry (optional)
- **Data**: In-memory vector store with 60+ curated local guides

## Development Commands

### Starting the Server
```bash
# From project root
./start.sh

# Or manually
cd backend
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### Testing
```bash
# Quick API test
python "test scripts/test_api.py"

# Synthetic data generation (15 test requests)
python "test scripts/synthetic_data_gen.py" --base-url http://localhost:8000 --count 12
```

### Dependency Management
```bash
cd backend
uv pip install -r requirements.txt   # Recommended (faster)
# or
pip install -r requirements.txt      # Fallback
```

## Architecture

### Multi-Agent System (LangGraph)

The system uses **parallel agent execution** with 5 specialized agents:

```
┌─────────────────┐
│   TripRequest   │
└────────┬────────┘
         │
    ┌────┴────┐
    │  START  │
    └─┬─┬─┬─┬─┘
      │ │ │ │
      │ │ │ └──────────────┐
      │ │ └──────────┐     │
      │ └──────┐     │     │
      │        │     │     │
┌─────▼─┐  ┌──▼───┐ ┌▼────▼┐ ┌─────────┐
│Research│  │Budget│ │Local│ │Logistics│
│ Agent  │  │Agent │ │Agent│ │ Agent   │
└────┬───┘  └──┬───┘ └┬────┘ └────┬────┘
     │         │      │           │
     └────┬────┴──┬───┴───────────┘
          │       │
      ┌───▼───────▼───┐
      │   Itinerary   │
      │     Agent     │
      └───────┬───────┘
              │
          ┌───▼───┐
          │  END  │
          └───────┘
```

**Agent Responsibilities:**
- **research_agent**: Essential info, weather, visa requirements (tools: essential_info, weather_brief, visa_brief)
- **budget_agent**: Cost breakdown, attraction pricing (tools: budget_basics, attraction_prices)
- **local_agent**: Authentic experiences with RAG support (tools: local_flavor, local_customs, hidden_gems)
- **logistics_agent**: Distance calculations, route optimization (tools: calculate_distance, get_transit_mode, optimize_route)
- **itinerary_agent**: Synthesizes all outputs into final itinerary

**Graph Structure**: All information-gathering agents run in parallel (research, budget, local, logistics), then converge at itinerary_agent for synthesis.

### State Management

State is managed via `TripState` TypedDict:
```python
{
    "messages": List[BaseMessage],      # Accumulated with operator.add
    "trip_request": Dict[str, Any],     # Original request
    "research": Optional[str],          # Research agent output
    "budget": Optional[str],            # Budget agent output
    "local": Optional[str],             # Local agent output
    "logistics": Optional[str],         # Logistics agent output
    "final": Optional[str],             # Final itinerary
    "tool_calls": List[Dict],           # Accumulated tool call history
}
```

### Tool Architecture

All tools follow this pattern:
1. Attempt real API call (Google Maps, Tavily, SerpAPI)
2. On failure or missing API key, fall back to LLM-generated response
3. Return concise strings (max 200 chars for compact output)
4. Use `@tool` decorator for automatic LangChain integration

**Critical**: Tools must have clear docstrings - LLMs use these to decide when to invoke tools.

## Key Files

- **`backend/main.py`**: Entire application (1000+ lines)
  - FastAPI endpoints (`/plan-trip`, `/health`)
  - All 5 agent definitions
  - All tool implementations
  - Graph construction logic
  - Observability setup

- **`backend/data/local_guides.json`**: Curated experiences database
  - 60+ entries across 10 cities
  - Structure: `{city, interests[], description, source}`
  - Used by RAG system when ENABLE_RAG=1

- **`frontend/index.html`**: Minimal UI served at root
  - Single file, vanilla JS, TailwindCSS
  - Form for trip planning inputs
  - Displays itinerary results

- **`backend/.env`**: Configuration (not in git)
  - Required: OPENAI_API_KEY or OPENROUTER_API_KEY
  - Optional: GOOGLE_MAPS_API_KEY, TAVILY_API_KEY, ARIZE credentials
  - Feature flags: ENABLE_RAG (0/1)

## RAG System (Optional Feature)

**Enabling RAG:**
1. Set `ENABLE_RAG=1` in `backend/.env`
2. Provide `OPENAI_API_KEY` (for embeddings)
3. Restart server - embeddings generated at startup

**How it works:**
- On startup, loads `local_guides.json` and creates vector embeddings
- local_agent retrieves top 3 relevant experiences via semantic search
- Fallback: Keyword matching if embeddings unavailable
- Fallback: Empty results if ENABLE_RAG=0 (uses mock tools)

**Implementation**: See `LocalGuideRetriever` class in `backend/main.py:~100-200`

## Distance-Aware Itineraries (Recent Feature)

**Travel Pace Options** (user selects in request):
- **compact**: ≤5km radius, single neighborhood
- **moderate**: 5-15km, 2-3 neighborhoods (default)
- **explorer**: 15-30km, city-wide coverage

**Logistics Agent**:
- Calculates distances between activities using Google Maps Distance Matrix API
- Optimizes route order based on travel pace preference
- Provides transit mode suggestions (walk/subway/taxi)
- Falls back to estimated distances if API unavailable

**Output Format**:
```
Day 1
9:00 AM - Tokyo Tower (Minato)
  ↓ 3.2 km • 12 min by subway
11:30 AM - Senso-ji Temple (Asakusa)
```

## Code Style Guidelines

### Python
- Follow PEP 8
- Use type hints for all function parameters and returns
- Agent functions should be under 100 lines
- Use `@tool` decorator for LangChain tools
- Descriptive variable names (e.g., `travel_pace` not `tp`)

### Agent Pattern
Every agent follows this structure:
1. Extract data from state (destination, duration, interests, etc.)
2. Define prompt template with clear instructions
3. Bind tools to LLM using `.bind_tools()`
4. Execute with tool calls
5. Synthesize results
6. Return state update dict

### Tool Pattern
```python
@tool
def tool_name(param: str) -> str:
    """Clear docstring explaining what the tool does and when to use it."""
    try:
        # Attempt real API call
        result = call_external_api(param)
        return format_result(result)
    except Exception:
        # Graceful fallback to LLM
        return llm_generate_fallback(param)
```

## Observability & Tracing

**Setup**: Initialize once at module level (NOT per request):
```python
if ARIZE_SPACE_ID and ARIZE_API_KEY:
    tp = register(space_id=..., api_key=..., project_name="ai-trip-planner")
    LangChainInstrumentor().instrument(tracer_provider=tp, ...)
    LiteLLMInstrumentor().instrument(tracer_provider=tp, ...)
```

**Span Attributes** (added to traces):
- `agent_type`: Which agent is executing
- `travel_pace`: User's distance preference
- `destination`: Trip destination
- `prompt_template`: Full prompt for Arize Playground

**Critical**: Never initialize tracing inside request handlers - causes duplicate spans.

## Common Workflows

### Adding a New Agent
1. Define agent function following the pattern (extract → prompt → bind → execute → return)
2. Add agent as node to graph: `g.add_node("name", agent_function)`
3. Add edges for execution flow (parallel or sequential)
4. Update `TripState` TypedDict with new output field
5. Update itinerary_agent to synthesize new data

### Adding a New Tool
1. Create function with `@tool` decorator
2. Write clear docstring (LLM uses this!)
3. Implement API call with fallback logic
4. Add to relevant agent's tool list
5. Test with/without API keys to verify fallback

### Modifying RAG Data
1. Edit `backend/data/local_guides.json`
2. Ensure structure: `{city, interests[], description, source}`
3. Restart server - embeddings regenerate automatically

### Testing Changes
1. Run server locally: `./start.sh`
2. Quick test: `python "test scripts/test_api.py"`
3. Full test suite: `python "test scripts/synthetic_data_gen.py"`
4. Check Arize dashboard for traces (if configured)

## Important Constraints

### Never Do This
- Don't initialize tracing in request handlers (causes duplicates)
- Don't use MemorySaver checkpointer (causes state persistence issues)
- Don't add config with thread_id to graph.invoke() (not needed without checkpointer)
- Don't commit `.env` files (contains secrets)
- Don't make tools return complex objects (LLMs need strings)

### Always Do This
- Keep agent functions under 100 lines
- Provide fallback logic for all API calls
- Use descriptive tool docstrings
- Test with and without API keys
- Use parallel execution where possible (reduces latency)
- Return state updates as dicts from agents

## API Integration Notes

### Google Maps Distance Matrix
- **Purpose**: Calculate real distances between locations
- **Fallback**: Estimated distances based on lat/long haversine formula
- **Rate Limit**: 25,000 free requests/month
- **Usage**: logistics_agent tools (calculate_distance, get_transit_mode)

### Tavily/SerpAPI (Web Search)
- **Purpose**: Real-time travel info (weather, attractions, prices)
- **Fallback**: LLM generates based on training data
- **Recommended**: Tavily (1000 free searches/month)
- **Usage**: All tools can optionally use search APIs

### OpenAI Embeddings
- **Purpose**: Vector search for RAG (local_agent)
- **Fallback**: Keyword-based matching
- **Model**: text-embedding-3-small (default)
- **Usage**: Only when ENABLE_RAG=1

## Environment Variables

### Required (Choose One)
- `OPENAI_API_KEY`: Primary LLM provider
- `OPENROUTER_API_KEY` + `OPENROUTER_MODEL`: Alternative provider

### Optional Features
- `ENABLE_RAG`: Set to 1 to enable vector search (default: 0)
- `GOOGLE_MAPS_API_KEY`: Enable real distance calculations
- `TAVILY_API_KEY` or `SERPAPI_API_KEY`: Enable web search in tools

### Optional Observability
- `ARIZE_SPACE_ID` + `ARIZE_API_KEY`: Enable tracing
- `OPENAI_EMBED_MODEL`: Override embedding model (default: text-embedding-3-small)

### Testing
- `TEST_MODE`: Set to 1 to use fake LLM responses (for testing without API costs)

## Performance Notes

- Parallel agent execution reduces latency by ~22% vs sequential
- Average response time: 6-7 seconds for full itinerary
- Graph compilation happens per request (lightweight, no caching needed)
- RAG embeddings generated once at startup, cached in memory

## Related Documentation

- `README.md`: User-facing quickstart and learning paths
- `IMPLEMENTATION_SPEC.md`: Detailed architecture decisions and optimizations
- `API_INTEGRATION_SPEC.md`: Future roadmap for real API integrations
- `RAG.md`: RAG system deep dive and troubleshooting
- `PRD_Distance_Aware_Itineraries.md`: Product requirements for logistics feature
- `.cursor/rules/cursorrules.mdc`: Cursor AI-specific guidelines

## Troubleshooting

### Agents not executing in parallel
- Verify graph edges connect START to all parallel agents
- Check that MemorySaver checkpointer is NOT used
- Ensure no thread_id config passed to invoke()

### Duplicate traces in Arize
- Move tracing initialization to module level (outside request handlers)
- Verify instrumentation only called once at startup

### RAG not working
- Check `ENABLE_RAG=1` and `OPENAI_API_KEY` both set
- Verify `local_guides.json` exists and is valid JSON
- Check startup logs for embedding generation success

### API timeouts
- All tools have fallback logic - should never fail hard
- Check API key environment variables are set correctly
- Review tool timeout settings if needed
