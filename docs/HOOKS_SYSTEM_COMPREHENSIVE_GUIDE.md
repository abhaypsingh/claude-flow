# Claude Flow Hooks System - Comprehensive Guide

## Executive Summary

The Claude Flow hooks system is a sophisticated automation framework that coordinates, validates, and learns from Claude Code operations. It provides intelligent automation through pre/post operation hooks, session management, memory coordination, and neural pattern training, enabling seamless multi-agent collaboration and continuous improvement.

**Key Statistics:**
- **50+ Hook Types**: Pre-operation, post-operation, MCP integration, session management
- **2-3x Performance Improvement**: Through hook matcher optimization and caching
- **27+ Neural Models**: For pattern learning and adaptive optimization
- **84.8% SWE-Bench Solve Rate**: Enhanced by automated coordination
- **32.3% Token Reduction**: Via intelligent caching and pattern reuse

---

## Table of Contents

1. [Overview](#overview)
2. [Hook Types](#hook-types)
3. [Architecture](#architecture)
4. [Automation Capabilities](#automation-capabilities)
5. [Session Management](#session-management)
6. [Integration Patterns](#integration-patterns)
7. [Command Reference](#command-reference)
8. [Configuration](#configuration)
9. [Real-World Examples](#real-world-examples)
10. [Performance & Monitoring](#performance--monitoring)
11. [Best Practices](#best-practices)

---

## Overview

### What Are Hooks?

Hooks are automated scripts that execute at specific points in the development workflow. They enable:

- **Pre-operation validation** - Check conditions before operations execute
- **Post-operation processing** - Format, analyze, and learn after operations
- **Agent coordination** - Synchronize multi-agent workflows
- **Memory persistence** - Maintain context across sessions
- **Neural training** - Continuously improve from patterns
- **Performance tracking** - Monitor and optimize operations

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                     Claude Code                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Edit Tool   │  │  Bash Tool   │  │  Task Tool   │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                  │              │
│    PreToolUse         PreToolUse        PreToolUse         │
│         │                 │                  │              │
└─────────┼─────────────────┼──────────────────┼──────────────┘
          │                 │                  │
          ▼                 ▼                  ▼
┌─────────────────────────────────────────────────────────────┐
│              AgenticHookManager (Central Hub)                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Hook Registration │ Priority Queue │ Filter/Match  │   │
│  │  Pipeline Support  │ Side Effects   │ Caching       │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Neural  │  │  Memory  │  │   Perf   │  │ Workflow │   │
│  │  Hooks   │  │  Hooks   │  │  Hooks   │  │  Hooks   │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       │             │              │             │          │
└───────┼─────────────┼──────────────┼─────────────┼──────────┘
        │             │              │             │
        ▼             ▼              ▼             ▼
┌─────────────────────────────────────────────────────────────┐
│                    Side Effects                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Memory  │  │  Neural  │  │  Metric  │  │  Notify  │   │
│  │  Store   │  │  Train   │  │  Track   │  │  Emit    │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
        │             │              │             │
        ▼             ▼              ▼             ▼
┌─────────────────────────────────────────────────────────────┐
│                  MCP Integration                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Swarm   │  │  Memory  │  │  Neural  │  │  GitHub  │   │
│  │  Tools   │  │  Tools   │  │  Tools   │  │  Tools   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## Hook Types

### 1. Pre-Operation Hooks

Execute **BEFORE** operations to prepare and validate.

#### pre-task
Auto-spawn agents and prepare for complex tasks.

```bash
npx claude-flow hooks pre-task \
  --description "Implement authentication system" \
  --auto-spawn-agents true \
  --complexity high
```

**Features:**
- Automatic agent spawning based on task complexity
- Memory loading for context continuity
- Topology optimization (hierarchical, mesh, adaptive)
- Complexity estimation and time prediction

**Auto-Agent Mapping:**
```javascript
{
  low: { coordinator: 1, developer: 1 },           // 2 agents
  medium: { coordinator: 1, developer: 2, researcher: 1 },  // 4 agents
  high: { coordinator: 2, developer: 3, researcher: 2, analyzer: 1 },  // 8 agents
  enterprise: { coordinator: 3, developer: 5, researcher: 3, analyzer: 2, tester: 2 }  // 15 agents
}
```

#### pre-edit
Validate and assign agents before file modifications.

```bash
npx claude-flow hooks pre-edit \
  --file "src/auth/login.js" \
  --auto-assign-agents true \
  --load-context true
```

**Features:**
- Auto-agent assignment by file extension
- Syntax validation before editing
- Conflict detection for concurrent edits
- Context loading from memory

**Agent Assignment Map:**
```javascript
{
  '.js': 'javascript-developer',
  '.ts': 'typescript-developer',
  '.py': 'python-developer',
  '.go': 'golang-developer',
  '.rs': 'rust-developer',
  '.java': 'java-developer',
  '.jsx/.tsx': 'frontend-developer',
  '.css/.html': 'frontend-developer',
  '.md': 'technical-writer',
  '.yml/.yaml': 'devops-engineer',
  '.sql': 'database-expert',
  '.sh': 'system-admin'
}
```

#### pre-bash (pre-command)
Check command safety and resource requirements.

```bash
npx claude-flow hooks pre-bash \
  --command "rm -rf /tmp/cache" \
  --validate-safety true \
  --prepare-resources true
```

**Features:**
- Command safety validation
- Dangerous command detection
- Resource requirement estimation
- Working directory preparation

**Safety Checks:**
```javascript
const dangerousCommands = [
  'rm -rf /',
  'rm -rf .',
  'rm -rf *',
  'format',
  'fdisk',
  'mkfs',
  'curl * | bash',
  'wget * | sh',
  'eval',
  'exec',
  'chmod 777'
];
```

### 2. Post-Operation Hooks

Execute **AFTER** operations to process and learn.

#### post-edit
Auto-format, validate, and update memory.

```bash
npx claude-flow hooks post-edit \
  --file "src/components/Button.jsx" \
  --memory-key "ui/button-component" \
  --format true \
  --update-memory true \
  --train-neural true
```

**Features:**
- Language-specific auto-formatting
- Memory storage for edit context
- Neural pattern training
- Output validation with linting

**Formatter Support:**
```javascript
{
  '.js/.ts': 'prettier',
  '.json': 'prettier',
  '.css/.html': 'prettier',
  '.py': 'black',
  '.go': 'gofmt',
  '.rs': 'rustfmt',
  '.java': 'google-java-format',
  '.cpp/.c': 'clang-format'
}
```

#### post-task
Performance analysis and decision storage.

```bash
npx claude-flow hooks post-task \
  --task-id "auth-implementation" \
  --analyze-performance true \
  --store-decisions true
```

**Features:**
- Execution time measurement
- Token usage tracking
- Decision recording
- Learning pattern export

**Metrics Tracked:**
```javascript
{
  taskId: string,
  duration: number,  // milliseconds
  durationHuman: string,  // "3.45s"
  success: boolean,
  decisions: number,
  tokensUsed: number,
  agentsInvolved: string[]
}
```

#### post-bash (post-command)
Log execution and update metrics.

```bash
npx claude-flow hooks post-bash \
  --command "npm test" \
  --exit-code 0 \
  --track-metrics true \
  --store-results true
```

**Features:**
- Command execution logging
- Performance metric tracking
- Result storage for analysis
- Error pattern detection

### 3. MCP Integration Hooks

Coordinate with MCP swarm tools.

#### mcp-initialized
Persist swarm configuration.

```bash
npx claude-flow hooks mcp-initialized \
  --server "claude-flow" \
  --session-id "swarm-123"
```

**Stores:**
- Swarm topology and configuration
- Agent roster in memory
- Coordination namespace initialization

#### agent-spawned
Update agent roster and memory.

```bash
npx claude-flow hooks agent-spawned \
  --name "CodeReviewer" \
  --type "reviewer" \
  --swarm-id "default"
```

**Features:**
- Register agent in coordination memory
- Update agent roster
- Initialize agent-specific namespace

#### task-orchestrated
Monitor task progress.

```bash
npx claude-flow hooks task-orchestrated \
  --task-id "feature-123" \
  --strategy "balanced" \
  --priority "high"
```

#### neural-trained
Save pattern improvements.

```bash
npx claude-flow hooks neural-trained \
  --model "default-neural" \
  --accuracy 0.89 \
  --patterns 150
```

### 4. Session Hooks

Manage session lifecycle.

#### session-start
Initialize new session.

```bash
npx claude-flow hooks session-start \
  --session-id "dev-session" \
  --load-previous true
```

#### session-restore
Load previous session state.

```bash
npx claude-flow hooks session-restore \
  --session-id "swarm-20241019" \
  --load-memory true \
  --load-agents true
```

**Restores:**
- Previous session context
- Memory state and decisions
- Agent configurations
- In-progress tasks

#### session-end
Cleanup and persist session state.

```bash
npx claude-flow hooks session-end \
  --session-id "dev-session" \
  --export-metrics true \
  --generate-summary true
```

**Exports:**
- Session metrics (duration, commands, tokens, files)
- Work summary with decisions
- Next steps
- Temporary file cleanup

### 5. PreToolUse Modification Hooks (v2.0.10+)

Modify tool inputs before execution.

#### modify-bash
Modify bash commands before execution.

```bash
echo '{"tool_input":{"command":"rm test.txt"}}' | \
  npx claude-flow hooks modify-bash
```

**Modifications:**
- Safety: Adds `-i` flag to rm commands
- Aliases: `ll` → `ls -lah`, `la` → `ls -la`
- Path correction: Redirects test files to `/tmp/`
- Secret detection: Warns about sensitive keywords

#### modify-file
Modify file paths before operations.

```bash
echo '{"tool_input":{"file_path":"test.js"}}' | \
  npx claude-flow hooks modify-file
```

**Modifications:**
- Root folder protection: Moves files to appropriate directories
- Organization: Tests → `/tests/`, Sources → `/src/`, Docs → `/docs/`
- Format hints: Suggests appropriate formatters

#### modify-git-commit
Format git commit messages.

```bash
echo '{"tool_input":{"command":"git commit -m \"fix bug\""}}' | \
  npx claude-flow hooks modify-git-commit
```

**Enhancements:**
- Conventional commits: Auto-adds `[feat]`, `[fix]`, `[docs]`, etc.
- Ticket extraction: Extracts JIRA tickets from branch names
- Co-author: Adds Claude Flow co-author footer

---

## Architecture

### AgenticHookManager

Central manager for all hooks with registration, execution, and lifecycle management.

```typescript
class AgenticHookManager extends EventEmitter {
  private hooks: Map<AgenticHookType, HookRegistration[]>;
  private pipelines: Map<string, HookPipeline>;
  private metrics: Map<string, any>;
  private hookMatcher: HookMatcher;

  // Core methods
  register(registration: HookRegistration): void;
  unregister(id: string): void;
  executeHooks(type, payload, context): Promise<HookHandlerResult[]>;
  createPipeline(config): HookPipeline;
  executePipeline(pipelineId, payload, context): Promise<HookHandlerResult[]>;
}
```

### Hook Registration

```typescript
interface HookRegistration {
  id: string;
  type: AgenticHookType;
  priority: number;  // Higher executes first
  handler: HookHandler;
  filter?: HookFilter;
  options?: HookOptions;
}
```

### Hook Execution Flow

1. **Registration** - Hooks register with manager
2. **Matching** - Filter applicable hooks using HookMatcher (2-3x faster)
3. **Priority Sorting** - Execute in priority order
4. **Handler Execution** - Run hook logic with timeout
5. **Side Effects** - Process memory, neural, metrics, notifications
6. **Result Aggregation** - Collect and return results

### Hook Pipeline

Complex workflows with multiple stages:

```typescript
interface HookPipeline {
  id: string;
  name: string;
  stages: PipelineStage[];
  errorStrategy: 'fail-fast' | 'continue' | 'rollback';
  metrics: PipelineMetrics;
}

interface PipelineStage {
  name: string;
  hooks: HookRegistration[];
  parallel: boolean;
  condition?: (context) => boolean;
  transform?: (result) => result;
}
```

**Example Pipeline:**
```typescript
const mlePipeline = hookManager.createPipeline({
  name: 'MLE-STAR Workflow',
  stages: [
    {
      name: 'research',
      hooks: [webSearchHook, analysisHook],
      parallel: true
    },
    {
      name: 'foundation',
      hooks: [modelBuildHook],
      parallel: false
    },
    {
      name: 'refinement',
      hooks: [ablationHook, optimizationHook],
      parallel: false
    }
  ],
  errorStrategy: 'rollback'
});
```

### Side Effects System

Hooks can trigger side effects for coordination:

```typescript
interface SideEffect {
  type: 'memory' | 'neural' | 'metric' | 'notification' | 'log';
  action: string;
  data: any;
}
```

**Side Effect Types:**

1. **Memory** - Store/retrieve/sync memory
```javascript
{
  type: 'memory',
  action: 'store',
  data: {
    key: 'swarm/agent/result',
    value: { ... },
    ttl: 3600
  }
}
```

2. **Neural** - Train patterns
```javascript
{
  type: 'neural',
  action: 'train',
  data: {
    patterns: [...],
    modelId: 'workflow-optimizer'
  }
}
```

3. **Metric** - Track performance
```javascript
{
  type: 'metric',
  action: 'update',
  data: {
    name: 'hook.execution.time',
    value: 150
  }
}
```

4. **Notification** - Emit events
```javascript
{
  type: 'notification',
  action: 'emit',
  data: {
    event: 'task:completed',
    data: { taskId, result }
  }
}
```

5. **Log** - Write logs
```javascript
{
  type: 'log',
  action: 'write',
  data: {
    level: 'info',
    message: 'Hook completed',
    data: { duration: 150 }
  }
}
```

---

## Automation Capabilities

### 1. Auto-Agent Assignment

Automatically assigns optimal agents based on file type:

```javascript
// pre-edit hook
const agentMapping = {
  '.js': 'javascript-developer',
  '.ts': 'typescript-developer',
  '.py': 'python-developer',
  // ... full mapping
};

const assignedAgent = agentMapping[fileExtension] || 'general-developer';
```

**Benefits:**
- No manual agent selection
- Optimal expertise matching
- Consistent agent assignment
- Stored in memory for coordination

### 2. Auto-Formatting

Language-specific code formatting after edits:

```javascript
// post-edit hook
const formatters = {
  '.js/.ts': 'prettier',
  '.py': 'black',
  '.go': 'gofmt',
  '.rs': 'rustfmt',
  '.java': 'google-java-format',
  '.cpp/.c': 'clang-format'
};

if (formatter) {
  await runFormatter(file, formatter);
}
```

**Benefits:**
- Consistent code style
- No manual formatting
- Language-specific rules
- Integrated with linting

### 3. Neural Pattern Training

Continuous learning from successful patterns:

```javascript
// post-edit hook with --train-neural
const patterns = {
  fileType: ext,
  fileName: basename,
  editTime: timestamp,
  confidence: 0.85,
  patterns: [
    `${ext}_edit_pattern`,
    `${basename}_modification`,
    `edit_${timestamp}_sequence`
  ]
};

await store.store(`neural-pattern:${patternId}`, patterns, {
  namespace: 'neural-training'
});
```

**27+ Neural Models:**
- Decision Transformer
- Q-Learning
- SARSA
- Actor-Critic
- Deep Q-Network (DQN)
- Policy Gradient
- A2C/A3C
- PPO
- DDPG
- TD3
- SAC
- ... and more

### 4. Memory Coordination

Synchronize knowledge across swarm agents:

```javascript
// Memory Coordination Protocol
// Phase 1: STATUS
await memory.store('swarm/agent/status', {
  status: 'running',
  agent: 'backend-dev',
  task: 'implementing-auth'
});

// Phase 2: PROGRESS
await memory.store('swarm/agent/progress', {
  progress: 50,
  action: 'writing-tests'
});

// Phase 3: COMPLETE
await memory.store('swarm/agent/complete', {
  status: 'complete',
  result: 'success',
  artifacts: ['auth.js', 'auth.test.js']
});
```

**Cross-Provider Sync:**
- AgentDB (150x faster vector search)
- SQLite (persistent storage)
- Redis (distributed cache)
- Memory (in-memory cache)

### 5. Performance Monitoring

Comprehensive metrics tracking:

```javascript
// Metrics collected automatically
{
  'hooks.executions': 1234,
  'hooks.totalDuration': 45000,
  'hooks.errors': 5,
  'hooks.cacheHits': 890,
  'hooks.matcher.cacheHitRate': 0.72,
  'hooks.pre-edit.executions': 450,
  'hooks.post-edit.duration': 150,
  'memory.compressions': 23,
  'neural.predictions.confidence': 0.89
}
```

---

## Session Management

### Session Persistence

```typescript
interface SessionData {
  id: string;
  name: string;
  description?: string;
  tags: string[];
  createdAt: Date;
  updatedAt: Date;
  state: {
    agents: any[];
    tasks: any[];
    memory: any[];
    configuration: any;
  };
  metadata: {
    version: string;
    platform: string;
    checksum: string;
  };
}
```

### Session Commands

```bash
# List sessions
npx claude-flow session list

# Save session
npx claude-flow session save "feature-auth" \
  --description "Authentication feature development" \
  --tags "auth,security"

# Restore session
npx claude-flow session restore abc123

# Export session
npx claude-flow session export abc123 session.json \
  --include-memory

# Import session
npx claude-flow session import session.json \
  --name "restored-session"

# Session info
npx claude-flow session info abc123

# Clean old sessions
npx claude-flow session clean \
  --older-than 30 \
  --dry-run
```

### Session Workflow

```bash
# Day 1: Start feature work
npx claude-flow hooks session-start --session-id "feature-auth"
npx claude-flow hooks pre-task --description "Implement auth"
# ... work on feature ...
npx claude-flow hooks session-end --session-id "feature-auth"

# Day 2: Continue work
npx claude-flow hooks session-restore --session-id "feature-auth"
# Context, memory, and decisions restored!
# ... continue work ...
npx claude-flow hooks session-end --session-id "feature-auth"
```

### What Gets Persisted

✅ **Conversation History** - Full message history
✅ **Background Processes** - Running tasks with shell IDs
✅ **File Context** - Files read, edited, created
✅ **Agent State** - Agent configurations and roster
✅ **Memory** - Coordination memory namespace
✅ **Decisions** - Task decisions and implementations
✅ **Metrics** - Performance data and statistics
✅ **Tool Permissions** - Approved tools and patterns

---

## Integration Patterns

### 1. Claude Code Integration

Configure hooks in `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^(Write|Edit|MultiEdit)$",
        "hooks": [{
          "type": "command",
          "command": "npx claude-flow hooks pre-edit --file '${tool.params.file_path}' --auto-assign-agents"
        }]
      },
      {
        "matcher": "^Bash$",
        "hooks": [{
          "type": "command",
          "command": "npx claude-flow hooks pre-bash --command '${tool.params.command}' --validate-safety"
        }]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "^(Write|Edit|MultiEdit)$",
        "hooks": [{
          "type": "command",
          "command": "npx claude-flow hooks post-edit --file '${tool.params.file_path}' --format --train-neural",
          "async": true
        }]
      }
    ]
  }
}
```

### 2. MCP Tool Integration

Hooks automatically call MCP tools:

```javascript
// Internal hook implementation
async function preTaskCommand(args, flags) {
  // Check if ruv-swarm is available
  if (await checkRuvSwarmAvailable()) {
    // Call MCP tool for agent spawning
    await execRuvSwarmHook('pre-task', {
      description: args.description,
      'auto-spawn-agents': true
    });
  }

  // Store in memory via MCP
  await mcp__claude_flow__memory_usage({
    action: 'store',
    key: `task:${taskId}`,
    namespace: 'hooks:pre-task',
    value: taskData
  });
}
```

### 3. Git Integration

```bash
# .git/hooks/pre-commit
#!/bin/bash
FILES=$(git diff --cached --name-only --diff-filter=ACM)

for FILE in $FILES; do
  npx claude-flow hooks pre-edit --file "$FILE" --validate-syntax
  [ $? -ne 0 ] && exit 1

  npx claude-flow hooks post-edit --file "$FILE" --format
done

npm test
```

### 4. CI/CD Integration

```yaml
# .github/workflows/quality-gate.yml
name: Quality Gate
on: [push, pull_request]

jobs:
  hooks-validation:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Install claude-flow
        run: npm install -g claude-flow@alpha

      - name: Run pre-commit hooks
        run: |
          for file in $(git diff --name-only HEAD~1); do
            npx claude-flow hooks pre-edit \
              --file "$file" \
              --validate-syntax
          done

      - name: Session metrics
        run: |
          npx claude-flow hooks session-end \
            --session-id "ci-${{ github.run_id }}" \
            --export-metrics \
            --generate-summary
```

---

## Command Reference

### Hooks Commands

```bash
# Show help
npx claude-flow hooks --help

# Pre-operation hooks
npx claude-flow hooks pre-task --description <desc>
npx claude-flow hooks pre-edit --file <path>
npx claude-flow hooks pre-bash --command <cmd>
npx claude-flow hooks pre-search --query <query>

# Post-operation hooks
npx claude-flow hooks post-task --task-id <id>
npx claude-flow hooks post-edit --file <path>
npx claude-flow hooks post-bash --command <cmd>
npx claude-flow hooks post-search --query <query>

# MCP integration hooks
npx claude-flow hooks mcp-initialized --server <name>
npx claude-flow hooks agent-spawned --name <name> --type <type>
npx claude-flow hooks task-orchestrated --task-id <id>
npx claude-flow hooks neural-trained --model <name>

# Session hooks
npx claude-flow hooks session-start --session-id <id>
npx claude-flow hooks session-restore --session-id <id>
npx claude-flow hooks session-end --session-id <id>
npx claude-flow hooks notify --message <msg>

# Modification hooks (v2.0.10+)
echo '{"tool_input":{...}}' | npx claude-flow hooks modify-bash
echo '{"tool_input":{...}}' | npx claude-flow hooks modify-file
echo '{"tool_input":{...}}' | npx claude-flow hooks modify-git-commit
```

### Session Commands

```bash
npx claude-flow session list [--active]
npx claude-flow session save [name] [--description <desc>] [--tags <tags>]
npx claude-flow session restore <session-id> [--force]
npx claude-flow session delete <session-id> [--force]
npx claude-flow session export <session-id> <file> [--include-memory]
npx claude-flow session import <file> [--name <name>]
npx claude-flow session info <session-id>
npx claude-flow session clean [--older-than <days>] [--dry-run]
```

---

## Configuration

### Basic Configuration

`.claude/settings.json`:

```json
{
  "hooks": {
    "enabled": true,
    "debug": false,
    "timeout": 5000,

    "PreToolUse": [
      {
        "matcher": "^Edit$",
        "hooks": [{
          "type": "command",
          "command": "npx claude-flow hooks pre-edit --file '${tool.params.file_path}'"
        }]
      }
    ],

    "PostToolUse": [
      {
        "matcher": "^Edit$",
        "hooks": [{
          "type": "command",
          "command": "npx claude-flow hooks post-edit --file '${tool.params.file_path}' --format",
          "async": true
        }]
      }
    ]
  }
}
```

### Advanced Configuration

```json
{
  "hooks": {
    "enabled": true,
    "debug": false,
    "timeout": 5000,
    "maxConcurrent": 3,
    "retryOnError": true,
    "retryAttempts": 3,
    "retryDelay": 1000,

    "PreToolUse": [
      {
        "matcher": "^(Write|Edit|MultiEdit)$",
        "hooks": [
          {
            "type": "command",
            "command": "npx claude-flow hooks pre-edit --file '${tool.params.file_path}' --auto-assign-agents --validate-syntax",
            "timeout": 3000,
            "continueOnError": true,
            "cache": {
              "enabled": true,
              "ttl": 300
            }
          }
        ]
      },
      {
        "matcher": "^Task$",
        "hooks": [
          {
            "type": "command",
            "command": "npx claude-flow hooks pre-task --description '${tool.params.task}' --auto-spawn-agents --load-memory",
            "async": true,
            "priority": 100
          }
        ]
      }
    ],

    "PostToolUse": [
      {
        "matcher": "^(Write|Edit|MultiEdit)$",
        "hooks": [
          {
            "type": "command",
            "command": "npx claude-flow hooks post-edit --file '${tool.params.file_path}' --memory-key 'edits/${tool.params.file_path}' --format --train-neural",
            "async": true,
            "continueOnError": false
          }
        ]
      }
    ],

    "SessionStart": [
      {
        "hooks": [{
          "type": "command",
          "command": "npx claude-flow hooks session-start --session-id '${session.id}' --load-context"
        }]
      }
    ],

    "SessionEnd": [
      {
        "hooks": [{
          "type": "command",
          "command": "npx claude-flow hooks session-end --session-id '${session.id}' --export-metrics --generate-summary"
        }]
      }
    ]
  }
}
```

### Hook Options

```typescript
interface HookOptions {
  timeout?: number;           // Execution timeout (ms)
  retries?: number;          // Retry attempts on failure
  async?: boolean;           // Run asynchronously
  continueOnError?: boolean; // Continue if hook fails
  priority?: number;         // Execution priority (higher first)

  cache?: {
    enabled: boolean;
    ttl: number;            // Cache TTL (seconds)
    key: (payload) => string;
  };

  fallback?: (payload, context) => HookHandlerResult;
  errorHandler?: (error: Error) => void;
}
```

---

## Real-World Examples

### Example 1: Full-Stack Feature Development

```bash
# Initialize session
npx claude-flow hooks session-start --session-id "user-profile-feature"

# Pre-task: Spawn agents for full-stack work
npx claude-flow hooks pre-task \
  --description "Build user profile feature with backend API, frontend UI, and tests" \
  --complexity high \
  --auto-spawn-agents

# Backend implementation
npx claude-flow hooks pre-edit --file "api/profile.js" --auto-assign-agents
# ... implement API endpoints ...
npx claude-flow hooks post-edit \
  --file "api/profile.js" \
  --memory-key "profile/backend-api" \
  --format --train-neural

# Frontend implementation (reads backend details from memory)
npx claude-flow hooks pre-edit --file "components/Profile.jsx"
# ... implement UI components ...
npx claude-flow hooks post-edit \
  --file "components/Profile.jsx" \
  --memory-key "profile/frontend-ui" \
  --format --train-neural

# Testing (reads both backend and frontend specs from memory)
npx claude-flow hooks pre-task \
  --description "Create comprehensive tests for profile feature" \
  --load-memory

npx claude-flow hooks post-task \
  --task-id "profile-testing" \
  --analyze-performance --store-decisions

# Session end with full report
npx claude-flow hooks session-end \
  --session-id "user-profile-feature" \
  --export-metrics --generate-summary

# Output:
# ✅ 3 files created (api/profile.js, components/Profile.jsx, profile.test.js)
# ✅ 2 agents coordinated (backend-dev, frontend-dev)
# ✅ 100% test coverage achieved
# ✅ Session duration: 45 minutes
# ✅ Neural patterns trained: 15
# ✅ Memory entries: 23
```

### Example 2: Bug Fix with Memory Coordination

```bash
# Start debugging session
npx claude-flow hooks session-start --session-id "fix-memory-leak"

# Research the issue
npx claude-flow hooks pre-task \
  --description "Debug memory leak in event handlers" \
  --load-memory \
  --estimate-complexity

# Search for problematic patterns
npx claude-flow hooks pre-search --query "EventEmitter memory leak"
# ... search executes ...
npx claude-flow hooks post-search \
  --query "EventEmitter" \
  --cache-results --train-patterns

# Fix the issue
npx claude-flow hooks pre-edit \
  --file "services/events.js" \
  --backup-file --validate-syntax

# ... apply fix ...

npx claude-flow hooks post-edit \
  --file "services/events.js" \
  --memory-key "debug/memory-leak-fix" \
  --format --validate-output --train-neural

# Verify the fix
npx claude-flow hooks post-bash \
  --command "npm test" \
  --track-metrics --store-results

# Complete task with analysis
npx claude-flow hooks post-task \
  --task-id "memory-leak-fix" \
  --analyze-performance \
  --store-decisions \
  --generate-report

# End session
npx claude-flow hooks session-end \
  --session-id "fix-memory-leak" \
  --export-metrics

# Output:
# ✅ Memory leak fixed in services/events.js
# ✅ All tests passing (142 tests, 0 failures)
# ✅ Memory usage reduced by 45%
# ✅ Performance improvement: 2.3x
# ✅ Neural patterns updated with fix pattern
```

### Example 3: Multi-Agent Code Refactoring

```bash
# Initialize refactoring swarm
npx claude-flow hooks pre-task \
  --description "Refactor legacy codebase to modern ES6+ patterns" \
  --complexity enterprise \
  --auto-spawn-agents \
  --optimize-topology

# Agent 1: Code Analyzer
npx claude-flow hooks pre-task \
  --description "Analyze code complexity and identify refactoring candidates"

# ... analysis ...

npx claude-flow hooks post-task \
  --task-id "code-analysis" \
  --store-decisions

# Agent 2: Refactoring Engineer (reads analysis from memory)
npx claude-flow hooks session-restore \
  --session-id "refactoring-swarm" \
  --restore-memory

# Batch refactor files
for file in src/**/*.js; do
  npx claude-flow hooks pre-edit --file "$file" --backup-file
  # ... apply modern patterns ...
  npx claude-flow hooks post-edit \
    --file "$file" \
    --memory-key "refactor/$file" \
    --format --train-neural
done

# Agent 3: Test Engineer (reads refactored code from memory)
npx claude-flow hooks pre-task \
  --description "Generate tests for all refactored code" \
  --load-memory

# ... create tests ...

npx claude-flow hooks post-task \
  --task-id "test-generation" \
  --analyze-performance

# Agent 4: Quality Reviewer
npx claude-flow hooks pre-task \
  --description "Review refactored code quality"

# ... quality checks ...

# Broadcast completion to all agents
npx claude-flow hooks notify \
  --message "Refactoring complete - all tests passing, quality metrics improved" \
  --broadcast --swarm-status

# Output:
# ✅ 127 files refactored
# ✅ 489 tests generated (100% coverage)
# ✅ Cyclomatic complexity reduced by 38%
# ✅ Code maintainability score: 92/100
# ✅ 4 agents coordinated via memory
# ✅ Zero regression bugs
```

### Example 4: MLE-STAR ML Workflow with Hooks

```bash
# Initialize ML engineering workflow
npx claude-flow automation mle-star \
  --dataset "data/housing_prices.csv" \
  --target "price" \
  --claude

# Hooks execute automatically throughout:

# 1. pre-task: Auto-spawn ML agents
# Agent spawned: research-agent
# Agent spawned: foundation-agent
# Agent spawned: refinement-agent
# Agent spawned: validation-agent

# 2. post-edit hooks: Store model code in memory
# Memory key: ml/models/foundation-model-v1
# Memory key: ml/models/refined-model-v2
# Memory key: ml/models/ensemble-model-final

# 3. neural-trained hooks: Learn from successful patterns
# Pattern: feature_engineering_success (confidence: 0.89)
# Pattern: hyperparameter_tuning_optimal (confidence: 0.92)
# Pattern: ensemble_improvement (confidence: 0.87)

# 4. post-task hooks: Export comprehensive metrics
# Model accuracy: 94.3%
# Training time: 12 minutes
# Feature importance scores saved
# Neural patterns trained: 23
# Decisions stored for future reference

# 5. session-end: Generate complete report
# ✅ MLE-STAR workflow completed successfully
# ✅ Best model: Ensemble (RF + XGBoost + LightGBM)
# ✅ R² score: 0.943
# ✅ RMSE: $12,450
# ✅ Models saved to: models/housing-price-prediction/
# ✅ Experiment tracked in memory for reproduction
```

---

## Performance & Monitoring

### Metrics Collection

Hooks automatically collect comprehensive metrics:

```javascript
// Performance metrics
{
  'hooks.executions': 1234,
  'hooks.totalDuration': 45000,
  'hooks.avgDuration': 36.5,
  'hooks.errors': 5,
  'hooks.errorRate': 0.004,

  // Per-hook metrics
  'hooks.pre-edit.executions': 450,
  'hooks.pre-edit.duration': 120,
  'hooks.post-edit.executions': 450,
  'hooks.post-edit.duration': 180,

  // Cache metrics
  'hooks.cacheHits': 890,
  'hooks.cacheMisses': 344,
  'hooks.matcher.cacheHitRate': 0.72,
  'hooks.matcher.cacheSize': 1234,

  // Memory metrics
  'memory.compressions': 23,
  'memory.decompressions': 23,
  'memory.usage.coordination': 4567890,
  'memory.expired': 45,

  // Neural metrics
  'neural.predictions.confidence': 0.89,
  'neural.patterns.detected': 156,
  'neural.adaptations.applied': 34,
  'neural.training.accuracy': 0.91
}
```

### Performance Dashboard

```bash
# View metrics
npx claude-flow metrics show

# Export metrics
npx claude-flow metrics export metrics.json

# Performance report
npx claude-flow metrics report
```

### Bottleneck Detection

The performance hooks automatically detect bottlenecks:

```javascript
// Bottleneck analysis
{
  component: 'file-formatting',
  severity: 'high',
  impact: 0.8,
  suggestions: [
    'Enable caching for frequently formatted files',
    'Run formatting asynchronously',
    'Batch format operations'
  ],
  occurrences: 15,
  avgDuration: 2500  // ms
}
```

### Optimization Suggestions

```javascript
// Auto-generated optimizations
{
  type: 'cache',
  target: 'pre-edit-validation',
  expectedImprovement: 50,  // 50% faster
  implementation: 'Cache syntax validation results for 5 minutes',
  risk: 'low',
  autoApply: true
}
```

---

## Best Practices

### 1. Hook Configuration

✅ **DO:**
- Configure hooks during project initialization
- Use meaningful memory key namespaces
- Enable auto-formatting for consistency
- Set appropriate timeouts
- Use async for heavy operations

❌ **DON'T:**
- Block the main flow with slow hooks
- Store large objects in memory without TTL
- Chain too many hooks sequentially
- Ignore hook execution errors
- Skip validation in production

### 2. Memory Management

✅ **DO:**
- Use clear, hierarchical memory keys: `swarm/agent/task/resource`
- Set appropriate TTLs (3600s for temporary, 0 for permanent)
- Clean up memory in session-end hooks
- Use memory namespaces for organization
- Compress large values automatically

❌ **DON'T:**
- Store duplicate data across namespaces
- Use overly long or complex keys
- Keep temporary data indefinitely
- Store sensitive data without encryption
- Ignore memory quota limits

### 3. Agent Coordination

✅ **DO:**
- Use pre-task hooks for agent spawning
- Store agent decisions in memory
- Broadcast important events to all agents
- Load memory context when needed
- Track agent activity in metrics

❌ **DON'T:**
- Spawn agents without task complexity analysis
- Forget to update agent roster
- Hard-code agent assignments
- Skip memory coordination
- Ignore agent failures

### 4. Neural Training

✅ **DO:**
- Enable neural training on successful operations
- Train patterns incrementally
- Validate training data
- Store high-confidence patterns permanently
- Share learnings across agents

❌ **DON'T:**
- Train on failed operations without analysis
- Store low-confidence patterns
- Ignore pattern significance scores
- Skip data augmentation
- Train without validation

### 5. Session Management

✅ **DO:**
- Use meaningful session IDs
- Export metrics on session end
- Generate summaries for long sessions
- Clean up old sessions regularly
- Restore context when continuing work

❌ **DON'T:**
- Let sessions accumulate indefinitely
- Skip session-end hooks
- Store entire session state without compression
- Use generic session IDs
- Ignore session integrity checks

### 6. Performance Optimization

✅ **DO:**
- Keep hooks lightweight (< 100ms target)
- Use caching aggressively
- Run independent hooks in parallel
- Monitor hook execution times
- Apply auto-suggested optimizations

❌ **DON'T:**
- Make synchronous API calls in hooks
- Process large files without streaming
- Chain many sequential hooks
- Ignore bottleneck warnings
- Skip performance testing

### 7. Error Handling

✅ **DO:**
- Use `continueOnError` for non-critical hooks
- Implement fallback strategies
- Log all errors for debugging
- Retry with exponential backoff
- Notify on critical failures

❌ **DON'T:**
- Silently swallow errors
- Retry indefinitely
- Block operations on hook failures
- Ignore error patterns
- Skip error reporting

---

## Troubleshooting

### Common Issues

#### 1. Hooks Not Executing

**Symptoms:**
- Hooks don't trigger on tool use
- No console output from hooks
- Memory not being updated

**Solutions:**
```bash
# 1. Verify configuration
cat .claude/settings.json | jq '.hooks'

# 2. Check hook matchers
cat .claude/settings.json | jq '.hooks.PreToolUse[].matcher'

# 3. Enable debug mode
export CLAUDE_FLOW_DEBUG=true

# 4. Test individual hook
npx claude-flow hooks pre-edit --file "test.js" --debug

# 5. Check hook logs
cat .claude-flow/logs/hooks-$(date +%Y-%m-%d).log

# 6. Validate configuration
npx claude-flow hooks validate-config
```

#### 2. Hook Timeouts

**Symptoms:**
- Hooks taking too long
- Operations blocked
- Timeout errors in logs

**Solutions:**
```bash
# 1. Increase timeout in settings.json
{
  "hooks": {
    "timeout": 10000  // 10 seconds
  }
}

# 2. Make hooks async
{
  "hooks": [{
    "async": true
  }]
}

# 3. Optimize hook logic
# - Use caching
# - Reduce API calls
# - Process data incrementally

# 4. Check network connectivity
ping claude-flow-api.com
```

#### 3. Memory Issues

**Symptoms:**
- Memory quota exceeded
- Keys not found
- Synchronization failures

**Solutions:**
```bash
# 1. Check memory usage
npx claude-flow memory usage

# 2. List memory keys
npx claude-flow memory list --namespace coordination

# 3. Clean expired entries
npx claude-flow memory clean --expired

# 4. Increase quota
npx claude-flow memory quota --namespace coordination --size 200MB

# 5. Use appropriate TTLs
await store.store(key, value, {
  ttl: 3600  // 1 hour
});
```

#### 4. Performance Problems

**Symptoms:**
- Slow hook execution
- High CPU/memory usage
- Degraded responsiveness

**Solutions:**
```bash
# 1. Profile hook execution
npx claude-flow metrics show --hooks

# 2. Identify bottlenecks
npx claude-flow hooks analyze

# 3. Enable caching
{
  "hooks": [{
    "cache": {
      "enabled": true,
      "ttl": 300
    }
  }]
}

# 4. Use parallel execution
{
  "hooks": [{
    "async": true,
    "parallel": true
  }]
}

# 5. Reduce hook complexity
# - Batch operations
# - Use incremental processing
# - Defer non-critical tasks
```

#### 5. Session Restore Failures

**Symptoms:**
- Session not found
- Incomplete restoration
- Checksum mismatch

**Solutions:**
```bash
# 1. List available sessions
npx claude-flow session list

# 2. Check session integrity
npx claude-flow session info <session-id>

# 3. Export before restore
npx claude-flow session export <session-id> backup.json

# 4. Force restore
npx claude-flow session restore <session-id> --force

# 5. Import from backup
npx claude-flow session import backup.json
```

---

## Conclusion

The Claude Flow hooks system provides comprehensive automation for:

✅ **Pre-operation validation** - Prevent errors before they happen
✅ **Post-operation processing** - Format, analyze, and learn automatically
✅ **Agent coordination** - Seamless multi-agent collaboration
✅ **Memory persistence** - Context across sessions
✅ **Neural training** - Continuous improvement
✅ **Performance monitoring** - Track and optimize operations
✅ **Session management** - Save and restore work
✅ **Git integration** - Quality gates and automation
✅ **MCP coordination** - Swarm tool integration

**Key Benefits:**
- **84.8% SWE-Bench solve rate** - Industry-leading performance
- **32.3% token reduction** - Efficient resource usage
- **2-3x faster execution** - Hook matcher optimization
- **27+ neural models** - Comprehensive learning
- **Zero manual coordination** - Fully automated

**Get Started:**
```bash
# Initialize hooks
npx claude-flow init --hooks

# Run your first hook
npx claude-flow hooks pre-task --description "Start building"
```

For more information:
- [Hooks Automation Skill](/home/user/claude-flow/.claude/skills/hooks-automation/SKILL.md)
- [Session Persistence Guide](/home/user/claude-flow/docs/wiki/session-persistence.md)
- [Automation Examples](/home/user/claude-flow/examples/automation-examples.md)

---

**Last Updated:** November 2024
**Version:** 2.7.15
**Author:** Claude Flow Research Team
