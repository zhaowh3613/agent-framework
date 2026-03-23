# Microsoft Agent Framework - Source Code Analysis

## 1. Project Overview

Microsoft Agent Framework is a comprehensive multi-language (Python and .NET) framework for building, orchestrating, and deploying AI agents. It supports everything from simple chat agents to complex multi-agent workflows with graph-based orchestration, streaming, checkpointing, and human-in-the-loop capabilities.

**Key facts:**
- Languages: Python (3.10+), C#/.NET
- License: MIT
- Python package: `agent-framework` (25+ sub-packages)
- .NET package: `Microsoft.Agents.AI`
- Status: Pre-release (RC5)

## 2. Repository Structure

```
agent-framework/
├── python/                     # Python SDK
│   ├── packages/
│   │   ├── core/               # Core package (agent_framework)
│   │   ├── declarative/        # YAML-based workflow definitions
│   │   ├── devui/              # Interactive developer UI
│   │   ├── a2a/                # Agent-to-Agent protocol
│   │   ├── azure-ai-search/    # Azure AI Search integration
│   │   ├── azure-cosmos/       # Azure Cosmos DB integration
│   │   ├── redis/              # Redis storage backend
│   │   ├── orchestrations/     # Orchestration patterns
│   │   ├── durabletask/        # Durable Task integration
│   │   ├── azurefunctions/     # Azure Functions hosting
│   │   └── lab/                # Experimental (benchmarking, RL)
│   └── samples/                # Python samples (01~05)
├── dotnet/                     # .NET SDK
│   ├── src/                    # Source packages
│   └── samples/                # .NET samples (01~05)
├── docs/                       # Design docs, ADRs, specs
├── agent-samples/              # Cross-language agent samples
├── workflow-samples/           # Cross-language workflow samples
└── schemas/                    # JSON schemas
```

## 3. Core Architecture (Python)

### 3.1 Module Map

The Python core package lives at `python/packages/core/agent_framework/`:

| Module | Size | Purpose |
|--------|------|---------|
| `_agents.py` | ~66KB | Agent abstractions: `SupportsAgentRun`, `BaseAgent`, `Agent`, `RawAgent` |
| `_types.py` | ~134KB | Data types: `Message`, `Content`, `ChatResponse`, `AgentResponse`, `ResponseStream` |
| `_tools.py` | ~109KB | Tool system: `FunctionTool`, `@tool` decorator, `FunctionInvocationLayer` |
| `_middleware.py` | ~58KB | Middleware pipeline: `AgentMiddleware`, `ChatMiddleware`, `FunctionMiddleware` |
| `_clients.py` | ~34KB | Chat client protocols: `SupportsChatGetResponse`, `BaseChatClient` |
| `_sessions.py` | ~24KB | Session management: `AgentSession`, `SessionContext`, context/history providers |
| `_skills.py` | ~58KB | Skills system: `Skill`, `SkillResource`, progressive disclosure |
| `_mcp.py` | ~65KB | MCP integration: `MCPTool`, `MCPStdioTool`, `MCPWebsocketTool` |
| `_compaction.py` | ~49KB | Message compression: `SlidingWindowStrategy`, `SummarizationStrategy` |
| `_workflows/` | 26 modules | Workflow engine: `Workflow`, `Executor`, `Edge`, `WorkflowBuilder` |

### 3.2 Agent Protocol (`_agents.py`)

The framework uses **protocol-based design** (structural subtyping). Any class implementing the required methods qualifies as an agent, no inheritance necessary.

```python
@runtime_checkable
class SupportsAgentRun(Protocol):
    id: str
    name: str | None
    description: str | None

    def run(
        self,
        messages: AgentRunInputs | None = None,
        *,
        stream: bool = False,
        session: AgentSession | None = None,
        function_invocation_kwargs: Mapping[str, Any] | None = None,
        client_kwargs: Mapping[str, Any] | None = None,
        **kwargs: Any,
    ) -> Awaitable[AgentResponse] | ResponseStream[AgentResponseUpdate, AgentResponse]:
        ...

    def create_session(self, *, session_id: str | None = None) -> AgentSession:
        ...

    def get_session(self, service_session_id: str, *, session_id: str | None = None) -> AgentSession:
        ...
```

**Agent class hierarchy:**

- `SupportsAgentRun` (Protocol) - interface contract
  - `BaseAgent(SerializationMixin)` - minimal base class
    - `Agent` - full-featured agent with middleware, telemetry, tools, compaction
    - `RawAgent` - low-level agent without automatic tool handling

The `Agent` class wraps a `SupportsChatGetResponse` chat client and adds:
- Tool registration and automatic function calling
- Middleware pipeline (agent/chat/function layers)
- Session management with history providers
- Instructions and context providers
- Message compaction strategies
- OpenTelemetry observability

### 3.3 Message & Content Model (`_types.py`)

The type system is built on Pydantic models for serialization and schema generation.

**Message structure:**

```python
class Message:
    role: str           # "system", "user", "assistant", "tool"
    contents: list[Content]
    metadata: dict[str, Any]
```

**Content types (polymorphic):**

- `TextContent` - plain text
- `ImageContent` - image data (base64, URI, file_id)
- `AudioContent` - audio data
- `FunctionCallContent` - tool invocation request (name, arguments, call_id)
- `ToolResultContent` - tool execution result
- `FileContent`, `VideoContent`, etc.

**Response types:**

- `ChatResponse` - raw LLM response (messages, usage, finish_reason)
- `ChatResponseUpdate` - streaming delta
- `AgentResponse` - agent-level wrapper (text, messages, response_id)
- `AgentResponseUpdate` - agent-level streaming update
- `ResponseStream[UpdateT, FinalT]` - async iterator for streaming with `get_final_response()`

### 3.4 Tool System (`_tools.py`)

The tool system converts Python functions into LLM-callable tools with automatic JSON schema generation.

**Key constants:**
- `DEFAULT_MAX_ITERATIONS = 40` - max auto-invocation iterations per request
- `DEFAULT_MAX_CONSECUTIVE_ERRORS_PER_REQUEST = 3`

**Core classes:**

```python
class FunctionTool:
    name: str
    description: str
    parameters: dict        # JSON Schema auto-generated from type hints
    function: Callable      # The wrapped Python function
    strict: bool            # Strict parameter validation mode

class FunctionInvocationLayer:
    """Handles the tool-calling loop:
    1. Send messages to LLM
    2. If LLM returns function_call content, invoke the tool
    3. Append tool result as ToolResultContent
    4. Repeat until LLM returns a non-tool response or max iterations reached
    """
```

**The `@tool` decorator** converts any async function into a `FunctionTool`:
- Inspects type hints to generate JSON Schema parameters
- Supports Pydantic models, enums, unions, optional types
- Handles `Annotated[T, description]` for parameter documentation
- Integrates with OpenTelemetry for invocation tracing

### 3.5 Middleware Pipeline (`_middleware.py`)

Three-layer middleware system for intercepting execution at different levels:

```
Agent.run() invoked
    │
    ▼
┌──────────────────────┐
│  AgentMiddleware      │  Intercepts agent.run() calls
│  Context: AgentContext│  Access to: agent, messages, session, kwargs
│  next() → delegates  │
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  ChatMiddleware       │  Intercepts chat_client.get_response() calls
│  Context: ChatContext │  Access to: messages, tools, options
│  next() → delegates  │
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│  FunctionMiddleware   │  Intercepts tool/function invocations
│  Context: Function... │  Access to: function, args, tool_call_id
│  next() → delegates  │
└──────────┬───────────┘
           ▼
       LLM / Tool
```

**Context objects** provide read/write access to the pipeline state:

- `AgentContext` - agent, messages, session, stream flag, kwargs
- `ChatContext` - messages, tools, options, response
- `FunctionInvocationContext` - function, arguments, result, tool_call_id

Middleware can modify inputs (pre-processing), outputs (post-processing), or terminate execution early via `MiddlewareTermination`.

### 3.6 Chat Client Abstraction (`_clients.py`)

```python
class SupportsChatGetResponse(Protocol):
    """Protocol for LLM chat clients."""

    async def get_response(
        self, messages: Sequence[Message], **kwargs
    ) -> ChatResponse:
        ...

    def get_streaming_response(
        self, messages: Sequence[Message], **kwargs
    ) -> ResponseStream[ChatResponseUpdate, ChatResponse]:
        ...
```

**Built-in implementations (provider packages):**

| Provider | Module | Client Class |
|----------|--------|-------------|
| OpenAI (Chat) | `openai/_chat_client.py` | `OpenAIChatClient` |
| OpenAI (Responses) | `openai/_responses_client.py` | `OpenAIResponsesClient` |
| OpenAI (Assistants) | `openai/_assistants_client.py` | `OpenAIAssistantsClient` |
| Azure OpenAI (Chat) | `azure/_chat_client.py` | `AzureOpenAIChatClient` |
| Azure OpenAI (Responses) | `azure/_responses_client.py` | `AzureOpenAIResponsesClient` |
| Anthropic, Bedrock, Ollama, etc. | Lazy-loaded packages | Provider-specific clients |

All clients implement the same protocol, making them interchangeable.

### 3.7 Session Management (`_sessions.py`)

```python
class AgentSession:
    session_id: str
    state: dict                    # Arbitrary per-session state
    conversation_context: list[Message]

class BaseContextProvider(ABC):
    """Injects dynamic context (RAG, memory) before each invocation."""
    async def get_context(self, session: AgentSession) -> list[Message]

class BaseHistoryProvider(ABC):
    """Stores/retrieves conversation history."""
    async def get_history(self, session_id: str) -> list[Message]
    async def save_history(self, session_id: str, messages: list[Message]) -> None

class InMemoryHistoryProvider(BaseHistoryProvider):
    """Default in-memory history storage."""
```

### 3.8 Skills System (`_skills.py`)

Progressive disclosure pattern to avoid token bloat:

1. **Advertise** - Skill names and descriptions in system prompt
2. **Load** - Full skill definition fetched via tool call when needed
3. **Execute** - Resources and scripts executed on demand

```python
class Skill:
    name: str
    description: str
    resources: list[SkillResource]    # Files, templates, data
    scripts: list[SkillScript]        # Executable actions

class SkillsProvider:
    """Manages skill registration and discovery for agents."""
```

Security features:
- XML escaping for file-based skills (injection prevention)
- Path traversal guards for skill resource access

### 3.9 MCP Integration (`_mcp.py`)

First-class support for the Model Context Protocol:

```python
class MCPTool:
    """Base class for MCP tool connections."""

class MCPStdioTool(MCPTool):
    """Connect to MCP servers via stdio transport."""

class MCPWebsocketTool(MCPTool):
    """Connect to MCP servers via WebSocket transport."""

class MCPStreamableHTTPTool(MCPTool):
    """Connect to MCP servers via HTTP transport."""
```

MCP tools are automatically converted to `FunctionTool` instances and integrated into the function invocation pipeline.

### 3.10 Compaction Strategies (`_compaction.py`)

Manage context window limits by compressing conversation history:

```python
class CompactionStrategy(Protocol):
    async def compact(self, messages: list[Message], token_budget: int) -> list[Message]

class TokenizerProtocol(Protocol):
    def count_tokens(self, text: str) -> int
```

**Built-in strategies:**
- `SlidingWindowStrategy` - keeps most recent messages within token budget
- `SummarizationStrategy` - uses LLM to summarize older messages
- Custom strategies via protocol implementation

## 4. Workflow Engine (`_workflows/`)

### 4.1 Architecture

The workflow engine implements a **Pregel-like** graph execution model with 26 specialized modules:

| Module | Purpose |
|--------|---------|
| `_workflow.py` | `Workflow` class - graph definition and execution |
| `_workflow_builder.py` | `WorkflowBuilder` - fluent API for construction |
| `_executor.py` | `Executor` base class - processing unit |
| `_agent_executor.py` | `AgentExecutor` - wraps agents as executors |
| `_function_executor.py` | `FunctionExecutor` - wraps functions as executors |
| `_workflow_executor.py` | `WorkflowExecutor` - nested workflow composition |
| `_edge.py` | `EdgeGroup`, `FanOutEdgeGroup` - message routing |
| `_edge_runner.py` | Edge execution and conditional routing |
| `_runner.py` | `Runner` - superstep orchestrator |
| `_runner_context.py` | `RunnerContext` - runtime state for runners |
| `_workflow_context.py` | `WorkflowContext` - per-invocation context |
| `_state.py` | `State` - per-executor state management |
| `_checkpoint.py` | `CheckpointStorage` - state persistence |
| `_checkpoint_encoding.py` | Serialization for checkpoints |
| `_events.py` | `WorkflowEvent`, `WorkflowRunState` - event types |
| `_validation.py` | Type validation and workflow integrity checks |
| `_viz.py` | Graph visualization and debugging |
| `_request_info_mixin.py` | Human-in-the-loop request support |
| `_conversation_history.py` | Conversation tracking within workflows |

### 4.2 Execution Model

```
Superstep 1:
  ┌─────────┐    ┌─────────┐    ┌─────────┐
  │Executor A│    │Executor B│    │Executor C│  (all run in parallel)
  └────┬─────┘    └────┬─────┘    └────┬─────┘
       │               │               │
       ▼               ▼               ▼
  [Messages collected and delivered at superstep boundary]
       │               │               │
Superstep 2:
  ┌─────────┐    ┌─────────┐    ┌─────────┐
  │Executor A│    │Executor B│    │Executor C│  (only invoked if messages pending)
  └──────────┘    └──────────┘    └──────────┘
       ...continues until idle...
```

**Key behaviors:**
- Executors run in synchronized supersteps
- Messages are delivered at superstep boundaries (not immediately)
- Workflow becomes idle when no more messages are in transit
- Maximum iteration limit prevents infinite loops (`DEFAULT_MAX_ITERATIONS = 40`)

### 4.3 Executor Type System

```python
class Executor(RequestInfoMixin, DictConvertible):
    id: str
    name: str
    description: str | None

    # Types discovered from @handler decorators:
    input_types: list[type]           # Message types this executor handles
    output_types: list[type]          # Message types sent via ctx.send_message()
    workflow_output_types: list[type]  # Types yielded via ctx.yield_output()
```

**Handler discovery via `@handler` decorator:**

```python
class MyExecutor(Executor):
    @handler
    async def handle_text(self, message: str, ctx: WorkflowContext[int, str]) -> None:
        # input_types: [str]
        # output_types: [int]  (from WorkflowContext first type param)
        # workflow_output_types: [str]  (from WorkflowContext second type param)
        await ctx.send_message(42)        # Send to downstream executors
        await ctx.yield_output("result")  # Emit as workflow output
```

### 4.4 WorkflowRunResult

```python
class WorkflowRunResult(list[WorkflowEvent]):
    def get_outputs(self) -> list[Any]:
        """All outputs yielded during execution."""

    def get_request_info_events(self) -> list[WorkflowEvent]:
        """All human-in-the-loop requests."""

    def get_final_state(self) -> WorkflowRunState:
        """IDLE, IDLE_WITH_PENDING_REQUESTS, etc."""

    def status_timeline(self) -> list[WorkflowEvent]:
        """Complete status event history."""
```

### 4.5 Edge Routing

Edges connect executors and route messages with optional conditions:

```python
class EdgeGroup:
    source_id: str
    target_id: str
    condition: Callable | None  # Optional predicate for conditional routing

class FanOutEdgeGroup(EdgeGroup):
    """Fan-out: one source sends to multiple targets."""
```

### 4.6 Checkpointing & Human-in-the-Loop

**Checkpointing** captures full workflow state at superstep boundaries:
- Executor states, messages in transit, shared state
- Enables pause/resume across process restarts

**Human-in-the-loop** via `ctx.request_info()`:
1. Executor calls `ctx.request_info(data)` - workflow pauses
2. Workflow enters `IDLE_WITH_PENDING_REQUESTS` state
3. Caller processes request and provides response: `workflow.run(responses=...)`
4. Response routed to requesting executor's `response_handler()` method

## 5. .NET SDK Architecture

### 5.1 Core Package (`Microsoft.Agents.AI`)

| Component | Purpose |
|-----------|---------|
| `AIAgentBuilder.cs` | Fluent builder pattern for agent pipelines |
| `ChatClientAgent.cs` | Main agent implementation wrapping `IChatClient` |
| `AIAgent.cs` | Abstract base class for all agents |
| `Memory/` | Chat history and state management |
| `Skills/` | Agent skills system |
| `Compaction/` | Token-aware message compression |
| `AIContextProviderDecorators/` | Context injection middleware |

### 5.2 Execution Pipeline (.NET)

```csharp
// Builder pattern for composing agent pipelines
var agent = new OpenAIClient(apiKey)
    .GetResponsesClient("gpt-4o-mini")
    .AsAIAgent(name: "Bot", instructions: "...");

// Equivalent to:
IChatClient chatClient = new OpenAIChatClient(...)
    .WithDefaultAgentMiddleware()       // Adds function invocation, context providers
    .WithFunctionInvokingChatClient();  // Auto tool invocation

var agent = new ChatClientAgent(chatClient, options);
```

### 5.3 Workflow Package (`Microsoft.Agents.AI.Workflows`)

Mirrors the Python workflow engine:

- `Executor<TIn, TOut>` - typed executor with generic input/output
- `ExecutorBinding` - configuration for executor invocation
- `EdgeMap` - message routing definitions
- `IWorkflowExecutionEnvironment` - execution context with state
- Execution modes: Lockstep (synchronized) and asynchronous
- Checkpointing and recovery support

## 6. Provider Integration Pattern

All providers follow a consistent pattern:

```python
# 1. Provider-specific client wraps the provider's SDK
class OpenAIChatClient(BaseChatClient):
    def __init__(self, client: OpenAI, model: str, **kwargs):
        self._client = client
        self._model = model

    async def get_response(self, messages, **kwargs) -> ChatResponse:
        # Convert framework Message → provider format
        # Call provider API
        # Convert provider response → framework ChatResponse

# 2. Extension method creates agent from client
client = OpenAIChatClient(openai_client, "gpt-4o")
agent = client.as_agent(name="Bot", instructions="...")

# 3. Agent is interchangeable regardless of provider
response = await agent.run("Hello!")
```

**Lazy loading** for optional providers: packages like `anthropic`, `bedrock`, `ollama` are imported only when used, avoiding unnecessary dependencies.

## 7. Observability

Built-in OpenTelemetry integration throughout:

- **Agent spans**: `agent.run()` creates spans with agent name, session ID
- **Chat client spans**: LLM calls tracked with model, token usage
- **Function spans**: Tool invocations with name, duration, success/failure
- **Workflow spans**: Superstep execution, executor invocations, state transitions
- **Metrics**: Histograms for operation duration with configurable bucket boundaries

Key observability module: `observability.py` with helpers like `create_workflow_span()`, `get_function_span()`, `capture_exception()`.

## 8. Serialization & Type Registration

The framework uses `SerializationMixin` for consistent serialization:

```python
class SerializationMixin:
    """Provides to_dict/from_dict for Pydantic-based types."""
```

Key patterns:
- Pydantic models for schema generation and validation
- Type registry for custom content types (deserializing polymorphic `Content`)
- Checkpoint encoding/decoding for workflow state persistence
- TypedDict-based options for provider-specific parameters

## 9. Key Design Decisions

### Protocol-Based Interfaces
Both Python (Protocol) and .NET (interface) use structural subtyping. Custom implementations need not inherit from framework classes - implementing the required methods is sufficient.

### Streaming-First API
All APIs support both blocking and streaming modes. `ResponseStream` provides an async iterator with `get_final_response()` for the complete result.

### Middleware Composition
Three separate middleware layers (agent, chat, function) allow cross-cutting concerns at the appropriate abstraction level without coupling.

### Pregel-Like Workflow Execution
Synchronized supersteps with message delivery at boundaries provides deterministic execution while allowing parallel processing within each step.

### Progressive Skill Disclosure
Skills advertise minimal information in system prompts, with full definitions loaded on demand to control token usage.

## 10. Sample Organization

Both Python and .NET follow a progressive tutorial structure:

| Directory | Content |
|-----------|---------|
| `01-get-started/` | Hello world → tools → multi-turn → memory → workflows → hosting |
| `02-agents/` | Deep dives: providers, middleware, skills, MCP, memory, RAG, observability |
| `03-workflows/` | Workflow patterns: loops, concurrency, conditionals, checkpoints, HITL |
| `04-hosting/` | Deployment: A2A protocol, Azure Functions, Durable Tasks |
| `05-end-to-end/` | Complete applications |

## 11. Security Considerations

- XML escaping for file-based skills (prevents injection)
- Path traversal guards for skill resource access
- Tool approval patterns for side-effect operations
- Input validation at system boundaries via Pydantic
- LLM output sanitization recommendations in documentation
