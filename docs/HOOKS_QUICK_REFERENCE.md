# Claude Flow Hooks - Quick Reference

## Hook Types Overview

| Hook Type | When | Purpose | Example |
|-----------|------|---------|---------|
| **pre-task** | Before tasks | Spawn agents, load memory | `npx claude-flow hooks pre-task --description "Build API"` |
| **pre-edit** | Before file edits | Validate, assign agents | `npx claude-flow hooks pre-edit --file src/auth.js` |
| **pre-bash** | Before commands | Safety checks, resources | `npx claude-flow hooks pre-bash --command "rm -rf /tmp"` |
| **post-task** | After tasks | Metrics, decisions | `npx claude-flow hooks post-task --task-id auth-impl` |
| **post-edit** | After file edits | Format, train, store | `npx claude-flow hooks post-edit --file src/auth.js --format` |
| **post-bash** | After commands | Log, track, store | `npx claude-flow hooks post-bash --command "npm test"` |
| **session-start** | Session begins | Initialize context | `npx claude-flow hooks session-start --session-id dev` |
| **session-restore** | Continue work | Load previous state | `npx claude-flow hooks session-restore --session-id dev` |
| **session-end** | Session ends | Save, export, cleanup | `npx claude-flow hooks session-end --export-metrics` |

## Common Flags

```bash
# Pre-operation flags
--auto-assign-agents      # Auto-assign optimal agents
--load-memory            # Load previous context
--validate-syntax        # Check syntax before edit
--complexity <level>     # Task complexity (low/medium/high/enterprise)

# Post-operation flags
--format                 # Auto-format code
--train-neural           # Train neural patterns
--memory-key <key>       # Store in memory
--analyze-performance    # Generate metrics
--store-decisions        # Save decisions
--export-metrics         # Export session metrics
--generate-summary       # Create summary report
```

## Agent Auto-Assignment

```javascript
// File extension → Agent type
{
  '.js/.ts':    'javascript-developer',
  '.py':        'python-developer',
  '.go':        'golang-developer',
  '.rs':        'rust-developer',
  '.java':      'java-developer',
  '.jsx/.tsx':  'frontend-developer',
  '.css/.html': 'frontend-developer',
  '.md':        'technical-writer',
  '.yml/.yaml': 'devops-engineer',
  '.sql':       'database-expert',
  '.sh':        'system-admin'
}
```

## Auto-Formatters

```javascript
// File extension → Formatter
{
  '.js/.ts':   'prettier',
  '.json':     'prettier',
  '.css/.html':'prettier',
  '.py':       'black',
  '.go':       'gofmt',
  '.rs':       'rustfmt',
  '.java':     'google-java-format',
  '.cpp/.c':   'clang-format'
}
```

## Memory Key Patterns

```bash
# Best practices for memory keys
swarm/<agent-type>/<task>/<resource>     # Agent-specific
task/<task-id>/<detail>                  # Task-specific
edits/<file-path>                        # File edits
decisions/<task-id>/<decision>           # Decisions
neural-pattern:<pattern-id>              # Neural patterns
session:<session-id>/<data>              # Session data
```

## Configuration Snippet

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

## Common Workflows

### Full-Stack Feature

```bash
# 1. Start session
npx claude-flow hooks session-start --session-id feature-auth

# 2. Spawn agents
npx claude-flow hooks pre-task --description "Build auth system" --complexity high

# 3. Backend work
npx claude-flow hooks pre-edit --file api/auth.js
# ... code ...
npx claude-flow hooks post-edit --file api/auth.js --memory-key auth/backend

# 4. Frontend work (reads backend from memory)
npx claude-flow hooks pre-edit --file components/Login.jsx
# ... code ...
npx claude-flow hooks post-edit --file components/Login.jsx --memory-key auth/frontend

# 5. End session
npx claude-flow hooks session-end --session-id feature-auth --export-metrics
```

### Bug Fix

```bash
# 1. Start debugging
npx claude-flow hooks session-start --session-id bug-123

# 2. Research
npx claude-flow hooks pre-task --description "Debug memory leak" --load-memory

# 3. Fix
npx claude-flow hooks pre-edit --file services/events.js --backup-file
# ... fix ...
npx claude-flow hooks post-edit --file services/events.js --memory-key bug-123/fix

# 4. Verify
npx claude-flow hooks post-bash --command "npm test" --track-metrics

# 5. Complete
npx claude-flow hooks post-task --task-id bug-123 --analyze-performance
```

### Refactoring

```bash
# 1. Initialize swarm
npx claude-flow hooks pre-task --description "Refactor legacy code" --complexity enterprise

# 2. Batch refactor
for file in src/**/*.js; do
  npx claude-flow hooks pre-edit --file "$file" --backup-file
  # ... refactor ...
  npx claude-flow hooks post-edit --file "$file" --format --train-neural
done

# 3. Broadcast completion
npx claude-flow hooks notify --message "Refactoring complete" --broadcast
```

## Performance Metrics

```javascript
// Automatically collected
{
  'hooks.executions': 1234,
  'hooks.totalDuration': 45000,
  'hooks.errors': 5,
  'hooks.cacheHits': 890,
  'hooks.matcher.cacheHitRate': 0.72,
  'memory.compressions': 23,
  'neural.predictions.confidence': 0.89
}
```

## Troubleshooting Quick Fixes

```bash
# Hooks not executing
export CLAUDE_FLOW_DEBUG=true
npx claude-flow hooks validate-config

# Memory issues
npx claude-flow memory usage
npx claude-flow memory clean --expired

# Performance problems
npx claude-flow metrics show --hooks
npx claude-flow hooks analyze

# Session restore failure
npx claude-flow session list
npx claude-flow session info <id>
npx claude-flow session restore <id> --force
```

## Git Integration

```bash
# .git/hooks/pre-commit
#!/bin/bash
for FILE in $(git diff --cached --name-only); do
  npx claude-flow hooks pre-edit --file "$FILE" --validate-syntax
  npx claude-flow hooks post-edit --file "$FILE" --format
done
npm test
```

## Key Statistics

- **84.8%** SWE-Bench solve rate
- **32.3%** token reduction
- **2-3x** faster with hook matcher caching
- **27+** neural models available
- **50+** hook types
- **100ms** target hook execution time

## Resources

- [Comprehensive Guide](/home/user/claude-flow/docs/HOOKS_SYSTEM_COMPREHENSIVE_GUIDE.md)
- [Hooks Automation Skill](/home/user/claude-flow/.claude/skills/hooks-automation/SKILL.md)
- [Session Persistence](/home/user/claude-flow/docs/wiki/session-persistence.md)
- [Automation Examples](/home/user/claude-flow/examples/automation-examples.md)

---

**Quick Start:**
```bash
npx claude-flow init --hooks
npx claude-flow hooks pre-task --description "Your task here"
```
