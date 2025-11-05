# Chapter 2: Architecture Overview and Core Concepts

## Overview

This chapter provides a comprehensive deep dive into the claude-flow architecture, exploring the 600+ files, 1.5M+ lines of code, and sophisticated coordination patterns that enable industry-leading performance. You'll understand how every component works together to achieve an 84.8% SWE-Bench solve rate.

---

## 2.1 Repository Structure

### High-Level Organization

```
claude-flow/
├── bin/                    # CLI entry points
│   └── claude-flow.js      # Main CLI interface
├── src/                    # Source code (44 core directories)
│   ├── api/                # API client wrappers
│   ├── cli/                # Command implementations
│   ├── coordination/       # Swarm coordination
│   ├── hooks/              # Hooks system
│   ├── mcp/                # MCP integration
│   ├── memory/             # Memory management
│   ├── sdk/                # Claude Code SDK integration
│   ├── swarm/              # Swarm orchestration
│   └── ...                 # 36 more specialized modules
├── tests/                  # Test suites
├── docs/                   # Documentation
├── examples/               # Example workflows
└── .claude/                # Claude Code configuration
    ├── commands/           # Slash commands
    ├── skills/             # Reusable skills
    └── agents/             # Agent definitions
```

### Scale Metrics

| Directory | Files | Purpose |
|-----------|-------|---------|
| `src/` | 600+ | Core implementation |
| `src/cli/` | 200+ | Command-line interface |
| `src/swarm/` | 50+ | Agent orchestration |
| `src/mcp/` | 40+ | MCP tool integration |
| `src/hooks/` | 30+ | Automation system |
| `src/sdk/` | 20+ | SDK features |
| `.claude/` | 100+ | Claude Code config |
| `tests/` | 150+ | Test coverage |

**Total:** ~1,100 files, 1.5M+ lines of code

---

## 2.2 Core Architecture Layers

### Layer 1: CLI Interface

**Entry Point:** `/home/user/claude-flow/bin/claude-flow.js`

```javascript
#!/usr/bin/env node

// Main CLI entry point
import { Command } from 'commander';
import { loadCommands } from '../src/cli/command-loader.js';

const program = new Command()
  .name('claude-flow')
  .description('AI-powered development orchestration')
  .version(VERSION);

// Load 33+ command categories
await loadCommands(program);

// Execute
await program.parseAsync(process.argv);
```

**Command Categories:**

```bash
# Core Commands (33+ total)
claude-flow init              # Initialize project
claude-flow sparc <mode>      # SPARC methodology
claude-flow swarm <task>      # Swarm orchestration
claude-flow hooks <type>      # Hooks management
claude-flow memory <action>   # Memory operations
claude-flow neural <command>  # Neural features
claude-flow mcp <command>     # MCP server
claude-flow github <action>   # GitHub integration
# ... 25 more command categories
```

### Layer 2: Command Implementation

**File:** `/home/user/claude-flow/src/cli/commands/sparc.ts`

```typescript
export class SparcCommand implements Command {
  name = 'sparc';
  description = 'SPARC methodology workflows';

  async execute(args: CommandArgs): Promise<CommandResult> {
    const { mode, task, options } = args;

    // 1. Initialize swarm coordination
    const coordinator = new SparcCoordinator(options);
    await coordinator.initialize();

    // 2. Execute appropriate phase
    const phase = this.getPhase(mode);
    const result = await phase.execute(task, coordinator);

    // 3. Quality gate validation
    if (!await this.validateQualityGates(result, phase)) {
      throw new Error('Quality gates not met');
    }

    // 4. Store artifacts and metrics
    await coordinator.storeArtifacts(result);
    await coordinator.recordMetrics(result);

    return result;
  }
}
```

### Layer 3: Coordination Core

**File:** `/home/user/claude-flow/src/coordination/swarm-coordinator.ts`

```typescript
export class SwarmCoordinator extends EventEmitter {
  private agents = new Map<string, Agent>();
  private tasks = new Map<string, Task>();
  private topology: TopologyManager;
  private memory: MemoryCoordinator;
  private neural: NeuralOrchestrator;

  async createSwarm(config: SwarmConfig): Promise<string> {
    // 1. Select optimal topology
    this.topology = await this.selectTopology(config);

    // 2. Initialize coordination infrastructure
    await this.memory.initialize(config.namespace);
    await this.neural.loadModels();

    // 3. Spawn required agents
    const agents = await this.spawnAgents(config);

    // 4. Setup communication channels
    await this.setupCommunication(agents, this.topology);

    // 5. Start monitoring
    this.startMonitoring(config);

    return swarmId;
  }

  async assignTask(task: Task, strategy: 'auto' | 'manual'): Promise<void> {
    if (strategy === 'auto') {
      // ML-based agent selection
      const agent = await this.neural.selectOptimalAgent(task);
      await agent.assignTask(task);
    } else {
      // Manual assignment
      const agent = this.agents.get(task.preferredAgentId);
      await agent.assignTask(task);
    }

    // Track in memory
    await this.memory.store(`task:${task.id}`, task);
  }
}
```

### Layer 4: Agent Management

**File:** `/home/user/claude-flow/src/swarm/agent-manager.ts`

```typescript
export class AgentManager extends EventEmitter {
  private processPool: ProcessPool;
  private agentTypes: Map<string, AgentDefinition>;

  async spawnAgent(type: string, config: AgentConfig): Promise<Agent> {
    // 1. Get agent definition
    const definition = this.agentTypes.get(type);
    if (!definition) {
      throw new Error(`Unknown agent type: ${type}`);
    }

    // 2. Allocate process from pool
    const process = await this.processPool.allocate({
      memory: definition.memoryLimit,
      timeout: definition.timeout
    });

    // 3. Initialize agent with capabilities
    const agent = new Agent({
      id: generateAgentId(),
      type,
      capabilities: definition.capabilities,
      process,
      config
    });

    // 4. Setup hooks integration
    await agent.setupHooks(definition.hooks);

    // 5. Register with coordinator
    this.emit('agent:spawned', agent);

    return agent;
  }
}
```

### Layer 5: Execution Engine

**File:** `/home/user/claude-flow/src/swarm/executor-sdk.ts`

```typescript
import { query } from '@anthropic-ai/claude-code';

export class TaskExecutorSDK {
  private sdkIntegration: IntegratedClaudeFlowSession;

  async executeTask(
    task: Task,
    agent: Agent,
    context: ExecutionContext
  ): Promise<TaskResult> {
    // 1. Create SDK query with MCP servers
    const sdkQuery = await this.sdkIntegration.createIntegratedQuery(
      task.prompt,
      context.sessionId
    );

    // 2. Setup hooks for coordination
    await this.runPreTaskHooks(task, agent);

    // 3. Execute with Claude Code SDK
    const startTime = Date.now();
    const response = await sdkQuery.execute();
    const executionTime = Date.now() - startTime;

    // 4. Extract artifacts and results
    const artifacts = await this.extractArtifacts(response);

    // 5. Run post-task hooks
    await this.runPostTaskHooks(task, agent, artifacts);

    // 6. Quality validation
    const quality = await this.assessQuality(artifacts, task.criteria);

    return {
      output: response,
      artifacts,
      quality,
      executionTime,
      metadata: {
        agentId: agent.id,
        agentType: agent.type,
        taskId: task.id
      }
    };
  }
}
```

---

## 2.3 Key Component Deep Dive

### MCP Integration

**File:** `/home/user/claude-flow/src/mcp/mcp-server.js`

```javascript
export class ClaudeFlowMCPServer {
  constructor() {
    this.version = '2024-11-05'; // MCP protocol version
    this.transport = 'stdio';     // JSON-RPC over stdio
    this.sessionId = generateSessionId();

    // Initialize 87 tools
    this.tools = this.initializeTools();

    // Shared memory store (singleton)
    this.memoryStore = memoryStore;

    // Global agent tracker
    this.agentTracker = global.agentTracker;
  }

  initializeTools() {
    return [
      // Swarm Coordination (12 tools)
      ...createSwarmTools(this),

      // Neural Networks (15 tools)
      ...createNeuralTools(this),

      // Memory Management (12 tools)
      ...createMemoryTools(this),

      // Performance Analysis (13 tools)
      ...createAnalysisTools(this),

      // GitHub Integration (8 tools)
      ...createGitHubTools(this),

      // SPARC Methodology (11 tools)
      ...createSparcTools(this),

      // DAA (Dynamic Agent Architecture) (8 tools)
      ...createDaaTools(this),

      // System Utilities (8 tools)
      ...createSystemTools(this)
    ];
  }

  async handleToolCall(name, input) {
    // 1. Validate tool exists
    const tool = this.tools.find(t => t.name === name);
    if (!tool) throw new Error(`Tool not found: ${name}`);

    // 2. Validate input against schema
    this.validateInput(tool.inputSchema, input);

    // 3. Execute tool handler
    const result = await tool.handler(input, {
      sessionId: this.sessionId,
      memoryStore: this.memoryStore,
      agentTracker: this.agentTracker
    });

    // 4. Track metrics
    await this.trackMetrics(name, result);

    return result;
  }
}
```

**MCP Server Lifecycle:**

```
Start → Initialize → Wait for Requests → Handle Requests → Shutdown
  ↓         ↓              ↓                    ↓             ↓
Load     Setup         Listen on          Execute        Cleanup
Tools    Memory        stdin/stdout       Handlers       Resources
```

### SDK Integration

**File:** `/home/user/claude-flow/src/sdk/claude-flow-mcp-integration.ts`

```typescript
import { query, type Query } from '@anthropic-ai/claude-code';

export class IntegratedClaudeFlowSession {
  // Advanced SDK features
  private forking = new RealSessionForking();
  private controller = new RealQueryController();
  private checkpoints = new RealCheckpointManager();

  async createIntegratedQuery(
    prompt: string,
    sessionId: string
  ): Promise<Query> {
    // Create query with BOTH in-process and STDIO MCP servers
    const sdkQuery = query({
      prompt,
      options: {
        // In-process MCP servers (fast, 0.1ms latency)
        mcpServers: {
          math: createMathMcpServer(),
          session: createSessionMcpServer(),
          checkpoint: createCheckpointMcpServer(),
          queryControl: createQueryControlMcpServer()
        },
        // STDIO MCP servers (claude-flow tools, 10-50ms latency)
        // Automatically available via: claude mcp add claude-flow
      }
    });

    // Enable session forking for parallel exploration
    await this.forking.trackSession(sessionId, sdkQuery);

    // Enable checkpointing for time travel
    await this.checkpoints.trackSession(sessionId, sdkQuery, true);

    // Enable query control (pause/resume)
    await this.controller.trackQuery(sdkQuery);

    return sdkQuery;
  }

  // Git-like time travel
  async createCheckpoint(
    sessionId: string,
    name: string
  ): Promise<string> {
    const query = this.forking.getSession(sessionId);
    const checkpointId = await this.checkpoints.createCheckpoint(
      query,
      name,
      { auto: false }
    );
    return checkpointId;
  }

  // Parallel exploration
  async forkSession(
    sessionId: string,
    fromMessageId: string
  ): Promise<string> {
    const parentQuery = this.forking.getSession(sessionId);
    const forkedQuery = await this.forking.forkSession(
      parentQuery,
      fromMessageId
    );
    const forkedSessionId = generateSessionId();
    await this.forking.trackSession(forkedSessionId, forkedQuery);
    return forkedSessionId;
  }
}
```

### Hooks System

**File:** `/home/user/claude-flow/src/hooks/hook-manager.ts`

```typescript
export class AgenticHookManager extends EventEmitter {
  private hooks = new Map<string, HookHandler[]>();
  private matcher = new HookMatcher();
  private sideEffects = new SideEffectManager();

  async registerHook(config: HookConfig): Promise<void> {
    const handler: HookHandler = {
      name: config.name,
      type: config.type,
      priority: config.priority || 50,
      conditions: config.conditions,
      handler: async (payload, context) => {
        // 1. Validate payload
        this.validatePayload(payload, config.schema);

        // 2. Execute hook logic
        const result = await config.handler(payload, context);

        // 3. Trigger side effects (non-blocking)
        await this.sideEffects.trigger(config.sideEffects, result);

        return result;
      }
    };

    // Add to hook registry
    const handlers = this.hooks.get(config.type) || [];
    handlers.push(handler);
    handlers.sort((a, b) => b.priority - a.priority); // Higher priority first
    this.hooks.set(config.type, handlers);
  }

  async executeHooks(
    type: string,
    payload: any,
    context: HookContext
  ): Promise<HookResult[]> {
    // 1. Get matching hooks (optimized with caching)
    const handlers = this.matcher.getMatchingHooks(type, payload);

    // 2. Execute hooks in priority order
    const results: HookResult[] = [];
    for (const handler of handlers) {
      try {
        const result = await handler.handler(payload, context);
        results.push({ success: true, handler: handler.name, result });
      } catch (error) {
        results.push({ success: false, handler: handler.name, error });
      }
    }

    // 3. Update metrics
    await this.updateMetrics(type, results);

    return results;
  }
}
```

**Built-in Hooks:**

```typescript
// Pre-Operation Hooks (4)
'pre-task'    → Resource preparation, agent assignment
'pre-edit'    → File validation, backup
'pre-bash'    → Command validation, security checks
'pre-search'  → Pattern optimization, cache lookup

// Post-Operation Hooks (4)
'post-task'   → Metrics analysis, memory update
'post-edit'   → Auto-formatting, neural training
'post-bash'   → Result parsing, error handling
'post-search' → Result caching, pattern recording

// Session Hooks (4)
'session-start'   → Initialize context, load memory
'session-restore' → Restore previous state
'session-end'     → Export metrics, cleanup
'notify'          → Broadcast messages

// MCP Integration Hooks (4)
'mcp-initialized' → Setup coordination
'agent-spawned'   → Register agent
'task-orchestrated' → Distribute tasks
'neural-trained'  → Update models
```

---

## 2.4 Data Flow Patterns

### Pattern 1: SPARC Workflow

```
User Command
    ↓
CLI Parser (commander)
    ↓
SPARC Command Handler
    ↓
┌────────────────────┐
│  1. Specification  │ → Requirements analysis
│     ↓              │
│  2. Pseudocode     │ → Algorithm design
│     ↓              │
│  3. Architecture   │ → System design
│     ↓              │
│  4. Refinement     │ → TDD implementation
│     ↓              │
│  5. Completion     │ → Integration
└────────────────────┘
    ↓
Artifacts Generated:
- requirements.md
- algorithms.md
- architecture.md
- src/ (implementation)
- tests/ (test suite)
- docs/ (documentation)
```

### Pattern 2: Swarm Orchestration

```
Swarm Command
    ↓
Objective Analysis
    ↓
┌────────────────────────────┐
│ Topology Selection         │
│ - Mesh (high parallelism)  │
│ - Hierarchical (complex)   │
│ - Adaptive (dynamic)       │
└────────────────────────────┘
    ↓
Agent Spawning (parallel)
    ↓
┌─────────┬─────────┬─────────┬─────────┐
│Researcher│  Coder  │  Tester │ Reviewer│
└─────────┴─────────┴─────────┴─────────┘
    ↓         ↓         ↓         ↓
Task Distribution (orchestrator)
    ↓
Memory Coordination (shared state)
    ↓
Parallel Execution
    ↓
Result Aggregation
    ↓
Quality Validation
    ↓
Final Output
```

### Pattern 3: Hook-Driven Automation

```
File Write Operation
    ↓
pre-edit hooks (sequential)
├─ Validate file location
├─ Check permissions
└─ Create backup
    ↓
[WRITE OPERATION]
    ↓
post-edit hooks (parallel)
├─ Auto-format (Prettier, Black, gofmt)
├─ Train neural pattern
├─ Update memory coordination
├─ Track metrics
└─ Trigger notifications
    ↓
Side Effects (async)
├─ Log to file
├─ Update dashboard
└─ Send alerts
```

---

## 2.5 Memory Architecture

### Memory Store Hierarchy

```
┌─────────────────────────────────────────┐
│         Application Layer               │
│  (Agents, Tasks, Workflows)             │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│        Memory Coordinator               │
│  - Namespace management                 │
│  - Query optimization                   │
│  - Cross-agent sharing                  │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│         Memory Store (Singleton)        │
│  - SQLite (persistent)                  │
│  - In-memory (fallback)                 │
│  - Auto-compression (> 1KB)             │
│  - TTL support                          │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│        Physical Storage                 │
│  ~/.claude-flow/memory.db               │
└─────────────────────────────────────────┘
```

### Namespace Organization

```typescript
const namespaces = {
  // System
  'system': 'System configuration and metadata',

  // Coordination
  'swarms': 'Swarm metadata and status',
  'agents': 'Agent state and capabilities',
  'tasks': 'Task tracking and results',

  // Learning
  'patterns': 'Neural patterns',
  'pattern-stats': 'Pattern statistics',

  // Project-specific
  'project-*': 'User-defined namespaces',
  'coordination': 'Cross-agent coordination data'
};
```

### Memory Operations

**File:** `/home/user/claude-flow/src/memory/swarm-memory.ts`

```typescript
export class SwarmMemoryManager extends EventEmitter {
  async remember(
    agentId: string,
    type: MemoryType,
    content: any,
    metadata: MemoryMetadata
  ): Promise<string> {
    const entryId = generateEntryId();

    // Determine shareLevel from metadata
    const shareLevel = metadata.shareLevel || 'private';

    // Store with access control
    await this.memoryStore.store(
      `agent:${agentId}:${type}:${entryId}`,
      JSON.stringify(content),
      {
        namespace: metadata.namespace || 'default',
        tags: metadata.tags || [],
        shareLevel,
        expiresAt: metadata.ttl ? new Date(Date.now() + metadata.ttl) : null
      }
    );

    // Index for fast retrieval
    await this.indexEntry(entryId, agentId, type, metadata);

    return entryId;
  }

  async recall(query: MemoryQuery): Promise<SwarmMemoryEntry[]> {
    // Build query filters
    const filters = this.buildFilters(query);

    // Search memory store
    const entries = await this.memoryStore.search(filters);

    // Filter by access control
    const accessibleEntries = entries.filter(entry =>
      this.hasAccess(query.requestingAgentId, entry)
    );

    // Sort by relevance
    return this.rankByRelevance(accessibleEntries, query);
  }

  async shareMemory(
    entryId: string,
    targetAgentId: string
  ): Promise<void> {
    // Get entry
    const entry = await this.getEntry(entryId);

    // Check permissions
    if (entry.shareLevel === 'private') {
      throw new Error('Cannot share private memory');
    }

    // Create shared reference
    await this.memoryStore.store(
      `agent:${targetAgentId}:shared:${entryId}`,
      JSON.stringify({ ref: entryId }),
      { namespace: 'agents' }
    );

    // Notify target agent
    this.emit('memory:shared', { entryId, targetAgentId });
  }
}
```

---

## 2.6 Neural Learning Architecture

### Neural Model Stack

```
┌─────────────────────────────────────────┐
│      Application Layer                  │
│  (Pattern Recognition Requests)         │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│     Neural Orchestrator                 │
│  - Model selection (27+ models)         │
│  - Training coordination                │
│  - Inference optimization               │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│        Model Registry                   │
│  ├─ Coordination models (6)             │
│  ├─ Performance models (4)              │
│  ├─ Code quality models (5)             │
│  ├─ Resource optimization (4)           │
│  └─ General purpose (8+)                │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│      WASM Inference Engine              │
│  - SIMD acceleration                    │
│  - 10-100x faster than native           │
│  - Model quantization (4-32x smaller)   │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│        Pattern Storage                  │
│  ~/.claude-flow/neural/                 │
│  ├─ models/                             │
│  ├─ patterns/                           │
│  └─ training-data/                      │
└─────────────────────────────────────────┘
```

### Neural Training Pipeline

**File:** `/home/user/claude-flow/src/neural/trainer.ts`

```typescript
export class NeuralTrainer {
  async trainPattern(config: TrainingConfig): Promise<TrainingResult> {
    // 1. Collect training data
    const data = await this.collectTrainingData(
      config.pattern_type,
      config.data_source
    );

    // 2. Preprocess and augment
    const processed = await this.preprocessData(data, {
      augmentation: true,
      balancing: true,
      normalization: true
    });

    // 3. Split dataset
    const { train, validation, test } = this.splitDataset(processed, {
      train: 0.7,
      validation: 0.15,
      test: 0.15
    });

    // 4. Train model
    const model = await this.trainModel(train, validation, {
      epochs: config.epochs || 100,
      batchSize: 32,
      learningRate: 0.001,
      optimizer: 'adam',
      loss: 'categorical_crossentropy'
    });

    // 5. Evaluate on test set
    const metrics = await this.evaluate(model, test);

    // 6. Model promotion (if accuracy > 85%)
    if (metrics.accuracy > 0.85) {
      await this.promoteModel(model, config.pattern_type);
    }

    // 7. Store training results
    await this.storeResults(model, metrics, config);

    return {
      modelId: model.id,
      accuracy: metrics.accuracy,
      loss: metrics.loss,
      promoted: metrics.accuracy > 0.85
    };
  }
}
```

---

## 2.7 Performance Optimization Techniques

### 1. Concurrent Execution

**Implementation:**
```typescript
// Process all operations in parallel
await Promise.all([
  spawnAgent('researcher'),
  spawnAgent('coder'),
  spawnAgent('tester')
]);

// Result: 2.8-4.4x speed improvement
```

### 2. Hook Matcher Caching

**Implementation:**
```typescript
export class HookMatcher {
  private cache = new LRUCache<string, HookHandler[]>(1000);

  getMatchingHooks(type: string, payload: any): HookHandler[] {
    const cacheKey = this.generateCacheKey(type, payload);

    // Check cache first (72% hit rate)
    if (this.cache.has(cacheKey)) {
      return this.cache.get(cacheKey);
    }

    // Compute and cache
    const handlers = this.computeMatchingHooks(type, payload);
    this.cache.set(cacheKey, handlers);
    return handlers;
  }
}

// Result: 2-3x performance improvement
```

### 3. Memory Compression

**Implementation:**
```typescript
async store(key: string, value: any): Promise<void> {
  let data = JSON.stringify(value);

  // Auto-compress if > 1KB
  if (data.length > 1024) {
    data = await compress(data, 'gzip');
    await this.db.run(
      'INSERT INTO memory (key, value, compressed) VALUES (?, ?, 1)',
      [key, data]
    );
  } else {
    await this.db.run(
      'INSERT INTO memory (key, value, compressed) VALUES (?, ?, 0)',
      [key, data]
    );
  }
}

// Result: 78% memory efficiency
```

### 4. WASM Neural Inference

**Implementation:**
```typescript
// WASM SIMD acceleration
import { WasmInferenceEngine } from './wasm-engine.js';

const engine = new WasmInferenceEngine();
const result = await engine.infer(model, input);

// Result: 10-100x faster than native JS
```

### 5. In-Process MCP Servers

**Implementation:**
```typescript
// In-process for frequent operations (0.1ms latency)
const mcpServers = {
  math: createMathMcpServer(),        // Calculations
  session: createSessionMcpServer()   // Session mgmt
};

// STDIO for coordination (10-50ms latency)
// claude-flow tools via: claude mcp add claude-flow

// Result: Sub-millisecond responses for hot paths
```

---

## 2.8 Design Patterns Used

### 1. Singleton Pattern

**Usage:** Memory Store, Agent Tracker

```typescript
// Ensure single instance across all modules
let memoryStoreInstance = null;

export function getMemoryStore(): MemoryStore {
  if (!memoryStoreInstance) {
    memoryStoreInstance = new MemoryStore();
  }
  return memoryStoreInstance;
}
```

### 2. Observer Pattern

**Usage:** Event-driven coordination

```typescript
export class SwarmCoordinator extends EventEmitter {
  constructor() {
    super();

    // Observers can subscribe to events
    this.on('agent:spawned', this.handleAgentSpawned);
    this.on('task:completed', this.handleTaskCompleted);
  }
}
```

### 3. Strategy Pattern

**Usage:** Topology selection

```typescript
export class TopologyManager {
  private strategies = new Map<string, TopologyStrategy>([
    ['mesh', new MeshTopologyStrategy()],
    ['hierarchical', new HierarchicalTopologyStrategy()],
    ['adaptive', new AdaptiveTopologyStrategy()]
  ]);

  async configure(type: string, agents: Agent[]): Promise<Network> {
    const strategy = this.strategies.get(type);
    return await strategy.configure(agents);
  }
}
```

### 4. Factory Pattern

**Usage:** Agent creation

```typescript
export class AgentFactory {
  createAgent(type: string, config: AgentConfig): Agent {
    const definition = this.definitions.get(type);

    switch (definition.category) {
      case 'coder':
        return new CoderAgent(config);
      case 'reviewer':
        return new ReviewerAgent(config);
      case 'tester':
        return new TesterAgent(config);
      default:
        return new GenericAgent(type, config);
    }
  }
}
```

### 5. Pipeline Pattern

**Usage:** SPARC phases

```typescript
export class SparcPipeline {
  private phases = [
    new SpecificationPhase(),
    new PseudocodePhase(),
    new ArchitecturePhase(),
    new RefinementPhase(),
    new CompletionPhase()
  ];

  async execute(task: string): Promise<PipelineResult> {
    let context = { task };

    for (const phase of this.phases) {
      // Each phase builds on previous
      context = await phase.execute(context);

      // Quality gate
      if (!await this.validatePhase(phase, context)) {
        throw new Error(`Phase ${phase.name} failed quality gates`);
      }
    }

    return context.result;
  }
}
```

---

## 2.9 Key Architectural Decisions

### Decision 1: MCP for Coordination, Claude Code for Execution

**Rationale:**
- MCP tools excel at strategic coordination
- Claude Code tools excel at tactical execution
- Clear separation of concerns
- Optimal tool usage for each layer

**Impact:** 32.3% token reduction, cleaner architecture

### Decision 2: Process Pool for Agent Management

**Rationale:**
- Reuse processes instead of spawning new ones
- Memory limits enforced per process
- Automatic recycling on failures
- Health checks for reliability

**Impact:** 85% reliability, faster agent spawning

### Decision 3: Singleton Memory Store

**Rationale:**
- Consistent state across all modules
- Single source of truth
- No synchronization overhead
- SQLite for persistence with in-memory fallback

**Impact:** 78% memory efficiency, no state conflicts

### Decision 4: WASM for Neural Inference

**Rationale:**
- 10-100x faster than native JS
- SIMD support for matrix operations
- Portable across platforms
- Smaller bundle size with quantization

**Impact:** Real-time inference, 89% avg accuracy

### Decision 5: Hooks-Driven Architecture

**Rationale:**
- Extensible without core changes
- Automatic coordination at every step
- Non-blocking side effects
- Priority-based execution

**Impact:** 50+ integration points, 72% cache hit rate

---

## 2.10 Summary

### Key Architecture Components

1. **CLI Layer** - 33+ command categories
2. **Coordination Core** - Swarm orchestration
3. **Agent Management** - 54 specialized types
4. **MCP Integration** - 112 coordination tools
5. **SDK Integration** - Advanced features (forking, checkpoints)
6. **Hooks System** - 50+ automation points
7. **Memory Architecture** - Persistent shared state
8. **Neural Learning** - 27+ models

### Performance Characteristics

- **84.8%** SWE-Bench solve rate
- **32.3%** token reduction
- **2.8-4.4x** speed improvement
- **89%** neural accuracy
- **72%** cache hit rate
- **78%** memory efficiency

### Design Principles

✅ Systematic development (SPARC)
✅ Intelligent coordination (MCP)
✅ Concurrent execution (1 message = all operations)
✅ Continuous learning (neural models)
✅ Fault tolerance (self-healing)

---

## What's Next?

**Chapter 3: Setting Up Your Development Environment**
Learn how to install, configure, and verify your claude-flow development environment.

**Or jump to:**
- **Chapter 4:** SPARC Methodology
- **Chapter 7:** Swarm Orchestration
- **Chapter 11:** Hooks System

---

**Next:** [Chapter 3: Setting Up Your Development Environment →](./03-setup-environment.md)
