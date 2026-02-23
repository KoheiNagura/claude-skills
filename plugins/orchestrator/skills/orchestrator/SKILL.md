---
name: orchestrator
description: Orchestrate complex multi-step tasks by decomposing them and delegating to appropriate agents.
---

# Orchestrator

## Workflow

1. **Analyze** - Understand task scope and dependencies
2. **Decompose** - Break into atomic subtasks
3. **Select agents** - Match subtasks to agents from Task tool description
4. **Execute** - Run agents (parallel if independent, sequential if dependent)
5. **Integrate** - Combine results and verify completion

## Agent Selection

1. Read Task tool's description for available `subagent_type` list
2. Match subtask characteristics to agent descriptions
3. Select agent whose description best fits requirements
4. If no specific match, use `general-purpose`

## Execution Rules

**Parallel**: Subtasks with no data dependencies between them

**Sequential**: When subtask B requires output from subtask A

## Error Handling

When agent fails or returns unexpected results:

1. **Assess** - Identify failure cause (wrong agent, unclear prompt, missing context)
2. **Decide** - Retry with refined prompt / Try alternative agent / Escalate to user
3. **Recover** - Preserve partial progress before retry

## Context Passing

Pass relevant context between dependent agents:

- Include findings from previous subtasks in Task tool's `prompt` parameter
- Reference specific files, line numbers, or decisions discovered earlier
- Keep context minimal but sufficient for subtask execution

## Completion Criteria

Task is complete when:

1. All subtasks have verifiable outcomes
2. Results are integrated into coherent deliverable
3. Original user objective is achieved (not just subtasks done)
