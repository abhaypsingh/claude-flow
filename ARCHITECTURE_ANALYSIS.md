# Claude-Flow Repository Architecture & Claude Code Integration Analysis

## Executive Summary

Claude-Flow is an enterprise-grade AI agent orchestration platform that deeply integrates with Claude Code SDK to enable sophisticated multi-agent coordination, persistent memory management, and advanced swarm intelligence. The project uses a modular architecture with ~44 core directories and comprehensive SDK integration at multiple layers.

**Version**: 2.7.15  
**Key Integration**: `@anthropic-ai/claude-code` v2.0.1  
**Node.js Requirement**: >=20.0.0

---

## 1. CORE ARCHITECTURE PATTERNS

### 1.1 Directory Organization

```
claude-flow/
├── src/
│   ├── cli/                 # Command-line interface (main entry point)
│   ├── swarm/               # Multi-agent orchestration (45K LOC)
│   ├── sdk/                 # Claude Code SDK integration layer
│   ├── mcp/                 # Model Context Protocol tools (50+ tools)
│   ├── agents/              # Agent lifecycle management
│   ├── memory/              # Persistent memory system (AgentDB + ReasoningBank)
│   ├── api/                 # API clients (Anthropic SDK wrapper)
│   ├── core/                # Core infrastructure (logger, event bus)
│   ├── services/            # Domain-specific services
│   ├── hooks/               # Workflow hooks & automation
│   ├── verification/        # Quality verification system
│   └── [35+ more modules]   # Specialized functionality
├── bin/                     # Executable entry points
├── tests/                   # Test suite (unit, integration, e2e)
├── docs/                    # Documentation
├── examples/                # Example implementations
└── docker/                  # Docker configurations
```

### 1.2 Architecture Pattern: Layered Composition

```
User CLI (bin/claude-flow.js)
        ↓
Command Registry (src/cli/command-registry.js)
        ↓
CLI Core (src/cli/cli-core.ts)
        ↓
Command Handlers (src/cli/commands/*.ts)
        ↓
Swarm Coordinator (src/swarm/coordinator.ts)
        ↓
Claude Code Interface (src/swarm/claude-code-interface.ts)
        ↓
SDK Adapter (src/sdk/sdk-config.ts)
        ↓
Anthropic SDK (@anthropic-ai/sdk)
        ↓
Claude API
```

---

## 2. CLAUDE CODE INTEGRATION POINTS

### 2.1 Direct SDK Integration

**File**: `/home/user/claude-flow/src/sdk/claude-flow-mcp-integration.ts`

**Pattern**: IntegratedClaudeFlowSession combines SDK features with MCP tools

```typescript
// Core integration class
import { query, type Query, type Options } from '@anthropic-ai/claude-code';

export class IntegratedClaudeFlowSession {
  // Combines:
  // 1. Session forking (SDK)
  // 2. Query control (SDK)
  // 3. Checkpoints (SDK)
  // 4. MCP tool coordination (Claude Flow tools)
  
  async createIntegratedQuery(
    prompt: string,
    sessionId: string,
    options: Partial<Options> = {}
  ): Promise<Query>
  
  async forkWithMcpCoordination(
    baseSessionId: string,
    forkDescription: string
  )
  
  async pauseWithCheckpoint(
    activeQuery: Query,
    sessionId: string,
    originalPrompt: string,
    checkpointDescription: string
  )
}
```

### 2.2 Checkpoint Management (SDK-Based)

**File**: `/home/user/claude-flow/src/sdk/checkpoint-manager.ts`

**Key Feature**: Git-like checkpointing using SDK primitives

```typescript
import { query, type Query, type SDKMessage } from '@anthropic-ai/claude-code';

export class RealCheckpointManager extends EventEmitter {
  // Uses SDK message UUIDs as checkpoint IDs
  async trackSession(
    sessionId: string,
    queryGenerator: Query,
    autoCheckpoint: boolean = false
  ): Promise<void>
  
  async createCheckpoint(
    sessionId: string,
    description: string
  ): Promise<Checkpoint>
  
  async rollbackToCheckpoint(
    checkpointId: string,
    continuePrompt?: string
  ): Promise<any>
}
```

### 2.3 SDK-Compatible MCP Tool Registry

**File**: `/home/user/claude-flow/src/mcp/tool-registry.ts`

**Integration**: Converts Claude Flow tools to SDK format

```typescript
import { tool, createSdkMcpServer } from '@anthropic-ai/claude-code/sdk';
import { z } from 'zod';

export class ClaudeFlowToolRegistry {
  // Creates SDK-compatible MCP server
  private async createSdkServer(): Promise<void> {
    // Convert Claude-Flow tools to SDK tool format
    const sdkTools = Array.from(this.tools.values()).map(tool => {
      return this.convertToSdkTool(tool);
    });
    
    // Create SDK MCP server
    this.sdkServer = createSdkMcpServer({
      name: 'claude-flow',
      version: '2.0.0',
      tools: sdkTools,
    });
  }
}
```

### 2.4 SDK Integration Layer for In-Process MCP

**File**: `/home/user/claude-flow/src/mcp/sdk-integration.ts`

**Purpose**: 10-100x performance improvement using in-process execution

```typescript
import { query, type Query, type Options } from '@anthropic-ai/claude-code/sdk';

export class SDKIntegration {
  // Create SDK query with in-process MCP server
  query(prompt: string, options?: Partial<Options>): Query {
    const queryOptions: Options = {
      ...options,
    };

    // Add in-process MCP server if available
    if (this.sdkServer) {
      queryOptions.mcpServers = {
        ...queryOptions.mcpServers,
        'claude-flow': this.sdkServer,
      };
    }

    return query({ prompt, options: queryOptions });
  }
}
```

### 2.5 Task Executor with SDK

**File**: `/home/user/claude-flow/src/swarm/executor-sdk.ts`

**Pattern**: Task execution with automatic retry and streaming

```typescript
import { spawn, ChildProcess } from 'node:child_process';
import { ClaudeFlowSDKAdapter } from '../sdk/sdk-config.js';
import { ClaudeClientV25 } from '../api/claude-client-v2.5.js';

export class TaskExecutorSDK extends EventEmitter {
  private claudeClient: ClaudeClientV25;
  private sdkAdapter: ClaudeFlowSDKAdapter;

  async executeTask(
    task: TaskDefinition,
    agent: AgentState
  ): Promise<ExecutionResult> {
    // SDK handles retry automatically
    const response = await this.claudeClient.makeRequest({
      model: 'claude-3-sonnet-20240229',
      messages: [{ role: 'user', content: prompt }],
      system: this.getSystemPrompt(agent),
      max_tokens: 4000,
      temperature: 0.7
    });
  }

  async executeStreamingTask(
    task: TaskDefinition,
    agent: AgentState,
    onChunk?: (chunk: string) => void
  ): Promise<ExecutionResult> {
    // Streaming with SDK
    const response = await this.claudeClient.makeStreamingRequest(...);
  }
}
```

### 2.6 API Client Built on SDK

**File**: `/home/user/claude-flow/src/api/claude-client-v2.5.ts`

**Architecture**: Wrapper around Anthropic SDK with swarm extensions

```typescript
import Anthropic from '@anthropic-ai/sdk';
import { ClaudeFlowSDKAdapter } from '../sdk/sdk-config.js';

export class ClaudeClientV25 extends EventEmitter {
  private adapter: ClaudeFlowSDKAdapter;
  private sdk: Anthropic;

  async makeRequest(request: ClaudeRequest): Promise<ClaudeResponse> {
    // SDK handles retry automatically based on configuration
    const message = await this.sdk.messages.create(params);
    
    // Store in swarm metadata if in swarm mode
    if (this.config.enableSwarmMode && message.id) {
      this.swarmMetadata.set(message.id, {
        timestamp: Date.now(),
        model: params.model,
        tokensUsed: message.usage
      });
    }
  }
}
```

---

## 3. KEY MODULES & RESPONSIBILITIES

### 3.1 CLI Module (src/cli/)

**Entry Point**: `/home/user/claude-flow/bin/claude-flow.js`

**Core Pattern**: Command dispatcher using Node.js child_process

```typescript
// bin/claude-flow.js - Cross-platform dispatcher
async function main() {
  // Tries to find best runtime:
  // 1. JavaScript version (dist/src/cli/simple-cli.js)
  // 2. TypeScript version with tsx
  // 3. npx tsx fallback
  
  const child = spawn('node', [jsFile, ...args], {
    stdio: 'inherit',
    shell: false,
    detached: false
  });
  
  // Enhanced process cleanup for all platforms
  process.on('SIGTERM', cleanup);
  process.on('SIGINT', cleanup);
  process.on('exit', cleanup);
}
```

**Command Registry**: 33 specialized commands

```
Core:         init, start, status, help
Agents:       agent, spawn, list
Swarm:        swarm, coordinator
Memory:       memory, store, retrieve
GitHub:       github (6 modes)
SPARC:        sparc (17 modes)
MCP:          mcp, tool, register
Hooks:        hook, verify
Neural:       neural, train
```

### 3.2 Swarm Module (src/swarm/)

**File Count**: 18 files, ~400K LOC

**Core Components**:
- `coordinator.ts` - Multi-agent orchestration (94K)
- `claude-code-interface.ts` - Process pool management (36K)
- `executor.ts` - Task execution with timeouts (29K)
- `executor-sdk.ts` - SDK-based execution (10K)
- `sparc-executor.ts` - SPARC methodology implementation (46K)

**Pattern**: Process pool with health checks

```typescript
export interface ClaudeCodeConfig {
  claudeExecutablePath: string;
  defaultModel: string;
  maxTokens: number;
  temperature: number;
  timeout: number;
  maxConcurrentAgents: number;
  enableStreaming: boolean;
  agentPoolSize: number;
  processRecycling: boolean;
  healthCheckInterval: number;
}

export class ClaudeCodeInterface extends EventEmitter {
  private processPool: ProcessPool;
  private agents: Map<string, ClaudeAgent> = new Map();
  private taskExecutor: TaskExecutor;
  private healthCheckInterval?: NodeJS.Timeout;

  async spawnAgent(options: ClaudeSpawnOptions): Promise<ClaudeAgent>
  async executeTask(task: SwarmTask, agent: SwarmAgent): Promise<TaskResult>
  private setupHealthChecks(): void
}
```

### 3.3 SDK Module (src/sdk/)

**Files**: 6 core files for SDK integration

**Components**:
- `claude-flow-mcp-integration.ts` - Combines SDK + MCP tools
- `checkpoint-manager.ts` - Git-like checkpointing
- `session-forking.ts` - Session management
- `query-control.ts` - Pause/resume queries
- `sdk-config.ts` - Configuration adapter
- `compatibility-layer.ts` - Backward compatibility

**Usage Pattern**:

```typescript
// Initialize SDK with Claude Flow extensions
const session = new IntegratedClaudeFlowSession({
  enableSessionForking: true,
  enableQueryControl: true,
  enableCheckpoints: true,
  checkpointInterval: 10,
  mcpToolsConfig: {
    swarmTopology: 'mesh',
    maxAgents: 8,
    enableNeural: true,
    enableMemory: true,
  },
  inProcessServers: {
    math: true,
    session: true,
    checkpoint: true,
  },
});

// Create query with both SDK and MCP tools
const mainQuery = await session.createIntegratedQuery(
  'Initialize mesh swarm with 8 agents',
  'integrated-session',
  {}
);
```

### 3.4 MCP Module (src/mcp/)

**50+ Integrated Tools**:

- **Swarm Tools**: `swarm_init`, `agent_spawn`, `task_orchestrate`
- **Memory Tools**: `memory_usage`, `memory_store`, `memory_retrieve`
- **Neural Tools**: `neural_train`, `neural_patterns`
- **GitHub Tools**: 6 specialized modes
- **Verification Tools**: Truth scoring, rollback, validation

**SDK Tool Creation**:

```typescript
// Convert Claude Flow tools to SDK format
private convertToSdkTool(mcpTool: MCPTool): any {
  const zodSchema = this.jsonSchemaToZod(mcpTool.inputSchema);

  return tool(
    mcpTool.name,
    mcpTool.description,
    zodSchema,
    async (args: any, extra: unknown) => {
      // Execute via in-process server
      if (this.inProcessServer) {
        return await this.inProcessServer.callTool(mcpTool.name, args);
      }
    }
  );
}
```

### 3.5 Memory Module (src/memory/)

**Hybrid System**: AgentDB (96x faster) + ReasoningBank (WASM)

**Integration Points**:

```typescript
// Semantic vector search with AgentDB
await memoryManager.vectorSearch(
  "user authentication flow",
  { k: 10, threshold: 0.7, namespace: "backend" }
);

// Storage with embeddings
await memoryManager.storeVector(
  "api_design",
  "REST endpoints specification",
  { namespace: "backend", version: "v2" }
);

// Persistent storage
.swarm/memory.db  // SQLite with better-sqlite3
```

### 3.6 Agents Module (src/agents/)

**Agent Management**:

```typescript
export class AgentManager extends EventEmitter {
  private agents = new Map<string, AgentState>();
  private processes = new Map<string, ChildProcess>();
  private templates = new Map<string, AgentTemplate>();
  
  async spawnAgent(config: AgentConfig): Promise<AgentState>
  async terminateAgent(agentId: AgentId): Promise<void>
  async getAgentMetrics(agentId: AgentId): Promise<AgentMetrics>
  async scalePool(poolId: string, newSize: number): Promise<void>
}
```

---

## 4. FILE ORGANIZATION

### 4.1 Source Code Structure

```
src/
├── cli/                    # CLI implementation (599 files, 130K lines)
│   ├── commands/           # 33 command implementations
│   ├── simple-commands/    # Simplified command handlers
│   ├── simple-cli.ts       # Main CLI dispatcher (130K lines)
│   ├── cli-core.ts         # Core CLI framework
│   └── utils/              # CLI utilities
│
├── swarm/                  # Multi-agent orchestration
│   ├── coordinator.ts      # Main orchestrator (94K)
│   ├── executor.ts         # Task execution (29K)
│   ├── executor-sdk.ts     # SDK-based execution
│   ├── claude-code-interface.ts  # Process pool
│   ├── sparc-executor.ts   # SPARC methodology
│   ├── strategies/         # Execution strategies
│   ├── optimizations/      # Performance optimizations
│   └── workers/            # Worker implementations
│
├── sdk/                    # Claude Code SDK layer
│   ├── claude-flow-mcp-integration.ts
│   ├── checkpoint-manager.ts
│   ├── session-forking.ts
│   ├── query-control.ts
│   ├── sdk-config.ts
│   └── compatibility-layer.ts
│
├── mcp/                    # Model Context Protocol
│   ├── tool-registry.ts
│   ├── sdk-integration.ts
│   ├── implementations/    # Tool implementations
│   └── servers/            # MCP servers
│
├── memory/                 # Memory system
│   ├── manager.ts
│   ├── distributed-memory.ts
│   ├── agentdb/            # AgentDB integration
│   └── reasoningbank/      # ReasoningBank integration
│
├── agents/                 # Agent management
│   ├── agent-manager.ts
│   ├── agent-registry.ts
│   └── agent-loader.ts
│
├── api/                    # API clients
│   ├── claude-client-v2.5.ts
│   ├── claude-client.ts
│   ├── auth-service.ts
│   └── swarm-api.ts
│
├── core/                   # Core infrastructure
│   ├── logger.ts
│   ├── event-bus.ts
│   ├── version.ts
│   └── helpers.ts
│
├── services/               # Domain services
│   ├── agentic-flow-hooks/
│   ├── maestro/
│   ├── hive-mind/
│   └── verification/
│
├── hooks/                  # Workflow automation
├── verification/           # Quality assurance
├── neural/                 # Neural patterns
└── [35+ more modules]      # Specialized functionality
```

### 4.2 Test Organization

```
tests/
├── unit/                   # Unit tests
├── integration/            # Integration tests
├── e2e/                    # End-to-end tests
├── performance/            # Performance benchmarks
├── sdk/                    # SDK-specific tests
├── cli/                    # CLI tests
├── mocks/                  # Test mocks
├── fixtures/               # Test data
└── [6+ more categories]    # Specialized tests
```

---

## 5. MAIN ENTRY POINTS & CLI COMMANDS

### 5.1 Primary Entry Points

**Binary Entry**: `/home/user/claude-flow/bin/claude-flow.js`

```javascript
// Cross-platform dispatcher
// Priority order:
// 1. dist/src/cli/simple-cli.js (compiled JavaScript)
// 2. src/cli/simple-cli.ts (TypeScript)
// 3. npx tsx (npm fallback)
```

**CLI Main**: `/home/user/claude-flow/src/cli/simple-cli.ts`

```typescript
// Deno-compatible CLI with full feature set
// 133K lines implementing all 33+ commands
```

### 5.2 Major Commands

```bash
# Core orchestration
npx claude-flow init [--sparc]           # Initialize with enterprise setup
npx claude-flow start [--ui] [--swarm]   # Start orchestration
npx claude-flow status [--verbose]       # System status

# Agent management
npx claude-flow spawn <type> [--name]    # Spawn AI agent
npx claude-flow agent run <type> "<task>" # Execute agent task

# Swarm intelligence
npx claude-flow swarm "<objective>" \
  --strategy development \
  --mode hierarchical \
  --parallel \
  --monitor

# Memory management
npx claude-flow memory store "key" "value"
npx claude-flow memory retrieve "key"
npx claude-flow memory vector-search "query"

# GitHub automation
npx claude-flow github pr-manager
npx claude-flow github code-review

# SPARC methodology
npx claude-flow sparc run spec-pseudocode "<task>"
npx claude-flow sparc tdd "<feature>"

# System monitoring
npx claude-flow status --verbose
npx claude-flow monitor --realtime
```

---

## 6. PACKAGE STRUCTURE & DEPENDENCIES

### 6.1 Key Dependencies

```json
{
  "dependencies": {
    "@anthropic-ai/claude-code": "^2.0.1",        // ⭐ Core SDK
    "@anthropic-ai/sdk": "^0.65.0",               // Anthropic API
    "@modelcontextprotocol/sdk": "^1.0.4",        // MCP protocol
    "agentic-flow": "*",                          // Agentic coordination
    "ruv-swarm": "^1.0.14",                       // Swarm intelligence
    "commander": "^11.1.0",                       // CLI parser
    "chalk": "^4.1.2",                            // Colored output
    "inquirer": "^9.2.12",                        // Interactive prompts
    "blessed": "^0.1.81",                         // Terminal UI
    "yaml": "^2.8.0"                              // YAML support
  },
  "optionalDependencies": {
    "agentdb": "^1.3.9",                          // 96x faster vector search
    "better-sqlite3": "^12.2.0",                  // Persistent memory
    "onnxruntime-node": "^1.23.0",                // ML model inference
    "node-pty": "^1.0.0"                          // Terminal emulation
  }
}
```

### 6.2 Build Configuration

```bash
# Build process
npm run build              # Full build (ESM + CJS + binary)
npm run build:esm         # Modern ES modules
npm run build:cjs         # CommonJS for Node
npm run build:binary      # Standalone binary (pkg)

# Output structure
dist/                     # ESM output
dist-cjs/                 # CommonJS output
bin/claude-flow           # Standalone binary
```

---

## 7. HOW CLAUDE CODE IS LEVERAGED

### 7.1 Integration Strategy

**Three-Layer Architecture**:

1. **SDK Foundation Layer**
   - Direct use of `@anthropic-ai/claude-code` SDK
   - Automatic retry handling
   - Checkpoint management
   - Session forking
   - Query control (pause/resume)

2. **MCP Coordination Layer**
   - 50+ Claude Flow MCP tools
   - In-process server for 10-100x performance
   - SDK-compatible tool registry
   - Automatic tool discovery

3. **Application Layer**
   - SwarmCoordinator orchestrating agents
   - TaskExecutor using SDK for API calls
   - AgentManager for lifecycle
   - MemoryManager for persistence

### 7.2 Advanced Features Using SDK

**Session Management**:
```typescript
// SDK enables session persistence across restarts
const forking = new RealSessionForking();
const fork = await forking.fork('base-session', {
  // In-process servers inherited
});
```

**Checkpointing**:
```typescript
// Git-like restore points using message UUIDs
const checkpoint = await manager.createCheckpoint(
  sessionId,
  'Before major refactoring'
);
await manager.rollbackToCheckpoint(checkpoint.id);
```

**Query Control**:
```typescript
// Pause/resume queries for manual intervention
controller.requestPause(sessionId);
const pauseId = await controller.pauseQuery(query, sessionId, prompt, {});
const resumed = await controller.resumeQuery(sessionId);
```

**Streaming with Monitoring**:
```typescript
// Real-time response monitoring
await executor.executeStreamingTask(task, agent, (chunk) => {
  console.log('Token:', chunk);  // Real-time output
});
```

---

## 8. VERIFICATION & TESTING PATTERNS

### 8.1 Test Structure

**Jest Configuration**: `/home/user/claude-flow/jest.config.js`

```javascript
// Test categories
- Unit Tests        // Isolated component testing
- Integration Tests // SDK + MCP integration
- E2E Tests         // Full system workflows
- Performance Tests // Benchmarking
- CLI Tests         // Command testing
```

**Test Commands**:
```bash
npm run test                      # All tests
npm run test:unit                 # Unit tests only
npm run test:integration          # Integration tests
npm run test:e2e                  # End-to-end
npm run test:performance          # Benchmarks
npm run test:coverage             # Coverage report
npm run test:comprehensive        # Full suite
```

### 8.2 Verification System

**Pattern**: Pre/post operation hooks

```typescript
// src/verification/index.ts
export interface VerificationHook {
  type: 'pre-task' | 'post-task' | 'integration-test';
  handler: (context: VerificationContext) => Promise<VerificationResult>;
}

// Automatic validation at each step
- Pre-task verification
- Post-task validation
- Integration test hooks
- Truth telemetry tracking
- Rollback trigger hooks
```

---

## 9. HOOKS INTEGRATION & AUTOMATION

### 9.1 Hook System Architecture

**Modern System**: `src/services/agentic-flow-hooks/`

**Hook Types**:
- `workflow-start` - Task initialization
- `workflow-step` - Mid-execution processing
- `workflow-complete` - Task completion
- `workflow-error` - Error handling
- `performance-metric` - Performance tracking
- `llm-integration` - AI coordination
- `memory-coordination` - Memory operations
- `neural-training` - Pattern learning

**Usage Pattern**:

```typescript
import { agenticHookManager, initializeAgenticFlowHooks } from 
  '../services/agentic-flow-hooks/';

// Register hook
agenticHookManager.register({
  type: 'workflow-step',
  name: 'Code Quality Monitor',
  handler: async (context) => {
    // Run quality checks
    return { success: true, data: results };
  }
});

// Initialize system
await initializeAgenticFlowHooks();
```

---

## 10. PATTERN EXAMPLES & CODE SNIPPETS

### 10.1 Creating an Integrated Query Session

**Pattern**: Combining SDK + MCP Tools

```typescript
import { IntegratedClaudeFlowSession } from 
  './sdk/claude-flow-mcp-integration.js';

const session = new IntegratedClaudeFlowSession({
  enableSessionForking: true,
  enableCheckpoints: true,
  checkpointInterval: 10,
  mcpToolsConfig: {
    swarmTopology: 'mesh',
    maxAgents: 8,
    enableNeural: true
  },
  inProcessServers: {
    math: true,
    session: true,
    checkpoint: true
  }
});

// Execute with both SDK and MCP features
const query = await session.createIntegratedQuery(
  'Initialize mesh swarm and solve problem',
  'session-123',
  {}
);

// Fork for exploring alternatives
const fork = await session.forkWithMcpCoordination(
  'session-123',
  'Try hierarchical approach'
);

// Checkpoint before major change
await session.pauseWithCheckpoint(
  query,
  'session-123',
  originalPrompt,
  'Before AI refactoring'
);
```

### 10.2 Spawning Swarm Agents

**Pattern**: Process pool with health checks

```typescript
import { ClaudeCodeInterface } from './swarm/claude-code-interface.js';

const swarm = new ClaudeCodeInterface({
  claudeExecutablePath: 'claude',
  maxConcurrentAgents: 8,
  agentPoolSize: 20,
  processRecycling: true,
  healthCheckInterval: 5000
}, memoryManager);

// Spawn specialized agents
const researcher = await swarm.spawnAgent({
  type: 'researcher',
  name: 'ResearchBot',
  capabilities: ['web-access', 'analysis'],
  model: 'claude-3-sonnet-20240229',
  maxTokens: 8000
});

const coder = await swarm.spawnAgent({
  type: 'coder',
  name: 'CodeBot',
  capabilities: ['code-generation', 'debugging'],
  tools: ['eslint', 'prettier']
});

// Execute distributed tasks
const results = await Promise.all([
  swarm.executeTask(researchTask, researcher),
  swarm.executeTask(codingTask, coder)
]);
```

### 10.3 Using In-Process MCP Server

**Pattern**: 10-100x performance improvement

```typescript
import { SDKIntegration } from './mcp/sdk-integration.js';

const integration = new SDKIntegration({
  enableInProcess: true,
  enableMetrics: true,
  enableCaching: true,
  orchestratorContext: orchestrator
});

await integration.initialize();

// Create query with in-process tools
const query = integration.query(
  'Store findings in memory and calculate statistics',
  {
    mcpServers: {
      // In-process (fast) + stdio (flexible)
    }
  }
);

// 10-100x faster than stdio MCP tools
```

---

## 11. SPECIAL FEATURES & INTEGRATIONS

### 11.1 AgentDB Integration (96x Faster)

**New in v2.7.0**:

```bash
# Semantic vector search
npx claude-flow memory vector-search "authentication" \
  --k 10 --threshold 0.7 --namespace backend

# Install (hybrid mode)
npm install agentdb@1.3.9

# HNSW indexing (O(log n) search complexity)
# 9 RL algorithms for learning
# 4-32x memory reduction via quantization
```

### 11.2 ReasoningBank Integration

**Persistent Memory**:

```
.swarm/memory.db  # SQLite database
├── patterns table       # Stored knowledge
├── embeddings table     # Vector embeddings
├── trajectories table   # Decision paths
└── links table         # Relationships

Performance: 2ms queries, 400KB per pattern
```

### 11.3 Hive-Mind Intelligence

**Queen-Led Coordination**:

```typescript
// Automatic coordination without explicit management
- Queen agent distributes work
- Workers process in parallel
- Collective memory shared across all agents
- Self-healing on failures
```

---

## 12. DEPLOYMENT & DISTRIBUTION

### 12.1 Distribution Formats

**Package Structure**:

```json
{
  "files": [
    "cli.js",
    "bin/claude-flow.js",           // Main binary
    "bin/claude-flow-*",             // Alternative binaries
    "dist/",                         // ESM output
    "src/",                          // Source
    ".claude/",                      // Configuration
    "docs/",                         // Documentation
    "docker-test/",                  // Docker configs
    "scripts/"                       // Build scripts
  ]
}
```

**Binary Targets** (pkg):
```
node20-linux-x64
node20-macos-x64
node20-win-x64
```

### 12.2 Installation Methods

```bash
# NPX (always latest, no installation)
npx claude-flow@alpha <command>

# Global installation
npm install -g claude-flow@alpha

# Docker
docker run -it claude-flow:latest <command>
```

---

## 13. PERFORMANCE CHARACTERISTICS

### 13.1 Benchmarks

**From Official Metrics** (src/consciousness-symphony/metrics/):

- **SWE-Bench Solve Rate**: 84.8%
- **Parallel Execution Speed**: 2.8-4.4x improvement
- **Token Reduction**: 32.3% through intelligent coordination
- **MCP Response Time**: Sub-10ms for in-process tools
- **Memory Search**: 150x faster (AgentDB vs standard)
- **Docker Build**: 60% improvement
- **Test Success Rate**: 100% with comprehensive validation

### 13.2 Resource Usage

**Typical Configuration**:
```
Memory: 256MB base + 50MB per agent
CPU: Single core OK, multi-core recommended
Network: Only for API calls (no p2p)
Disk: <1GB base + memory.db growth
```

---

## 14. KEY FINDINGS & RECOMMENDATIONS

### 14.1 Integration Patterns

**Strengths**:
✅ Deep SDK integration at multiple layers  
✅ In-process MCP for exceptional performance  
✅ Automatic retry/error handling via SDK  
✅ Git-like checkpointing for recovery  
✅ Flexible session forking for exploration  

**Areas for Enhancement**:
- Session persistence across process restarts
- Cross-machine agent coordination
- Advanced neural pattern learning
- Real-time metric dashboards

### 14.2 Design Patterns Used

1. **Process Pool Pattern** - Agent lifecycle management
2. **Adapter Pattern** - SDK configuration wrapper
3. **Registry Pattern** - MCP tool discovery
4. **Event Emitter Pattern** - System-wide notifications
5. **Strategy Pattern** - Multiple execution strategies
6. **Factory Pattern** - Agent creation
7. **Observer Pattern** - Hook system
8. **Singleton Pattern** - Manager instances

### 14.3 Best Practices for Extension

**Adding New Agents**:
1. Create agent template in AgentTemplate interface
2. Implement in agent-manager
3. Register with agent-loader
4. Add CLI command in commands/

**Adding New MCP Tools**:
1. Define tool in claude-flow-tools
2. Register in ClaudeFlowToolRegistry
3. Convert to SDK format with tool() helper
4. Add documentation

**Adding New Hooks**:
1. Register with agenticHookManager
2. Implement HookRegistration interface
3. Use proper hook types and filters
4. Add telemetry tracking

---

## ABSOLUTE FILE PATHS (Key Files)

1. **CLI Entry**: `/home/user/claude-flow/bin/claude-flow.js`
2. **CLI Core**: `/home/user/claude-flow/src/cli/cli-core.ts`
3. **SDK Integration**: `/home/user/claude-flow/src/sdk/claude-flow-mcp-integration.ts`
4. **Checkpoint Manager**: `/home/user/claude-flow/src/sdk/checkpoint-manager.ts`
5. **Swarm Coordinator**: `/home/user/claude-flow/src/swarm/coordinator.ts`
6. **Claude Code Interface**: `/home/user/claude-flow/src/swarm/claude-code-interface.ts`
7. **SDK Executor**: `/home/user/claude-flow/src/swarm/executor-sdk.ts`
8. **Tool Registry**: `/home/user/claude-flow/src/mcp/tool-registry.ts`
9. **Claude Client**: `/home/user/claude-flow/src/api/claude-client-v2.5.ts`
10. **Agent Manager**: `/home/user/claude-flow/src/agents/agent-manager.ts`
11. **Hooks System**: `/home/user/claude-flow/src/hooks/index.ts`
12. **Package Config**: `/home/user/claude-flow/package.json`
13. **Version File**: `/home/user/claude-flow/src/core/version.ts`
14. **Documentation**: `/home/user/claude-flow/README.md`

