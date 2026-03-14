---
name: multi-agent-team
description: "Multi-agent team orchestration skill. Use when: (1) User wants to create a team of specialized AI agents, (2) User needs to manage multiple agents for different tasks, (3) User asks for agency-style automation, (4) User wants to coordinate multiple AI workers, (5) Building agentic workflows with role-based agents."
metadata:
  version: "1.0.0"
  author: "OpenClaw 中书省"
  tags: ["multi-agent", "team", "orchestration", "agency", "coordination"]
---

# Multi-Agent Team Orchestration Skill

This skill enables AI agents to create, manage, and coordinate teams of specialized AI agents for complex workflows.

## When to Use This Skill

Use this skill when the user:
- Wants to create a team of specialized AI agents
- Needs to manage multiple agents for different tasks
- Asks for agency-style automation
- Wants to coordinate multiple AI workers
- Needs role-based agent assignment

## What This Skill Does

### 1. Team Composition
- Define agent roles (e.g., researcher, developer, reviewer)
- Set agent capabilities and limitations
- Configure communication protocols

### 2. Task Distribution
- Break down complex tasks into subtasks
- Assign tasks to appropriate agents
- Balance workload across team

### 3. Coordination
- Manage agent communication
- Handle dependencies between tasks
- Synchronize agent outputs

### 4. Quality Control
- Review agent outputs
- Ensure consistency across team
- Validate results

## Common Agent Roles

| Role | Description | Typical Tasks |
|------|-------------|--------------|
| Researcher | Gathers information | Research, data collection |
| Developer | Writes code | Implementation, debugging |
| Reviewer | Evaluates output | Code review, QA |
| Planner | Organizes workflow | Task breakdown, scheduling |
| Communicator | Handles interaction | User communication, reporting |

## Usage Examples

### Example 1: Create a development team
**User says**: "Create a dev team with 3 agents"
→ Set up: Developer + Reviewer + Researcher

### Example 2: Agency workflow
**User says**: "Help me automate my marketing agency"
→ Create: Content Creator + Social Media Manager + Analytics Agent

### Example 3: Complex project
**User says**: "I need a team to build this app"
→ Assign: Architect + Frontend + Backend + QA + DevOps

## Team Configuration Template

```yaml
team:
  name: "Project Team"
  agents:
    - role: "developer"
      name: "Dev1"
      capabilities: ["coding", "debugging"]
      limit: 3
    
    - role: "reviewer"
      name: "Review1"
      capabilities: ["code_review", "testing"]
```

## Coordination Patterns

### Sequential
Agent A → Agent B → Agent C
- Each agent completes before next starts

### Parallel
Agent A ─┬─→ Agent B
    ────┘    └──→ Agent C
- Multiple agents work simultaneously

### Hybrid
(Agent A + Agent B) → Agent C
- Parallel work, then merge

## Best Practices

1. **Clear roles**: Define distinct responsibilities
2. **Minimal team**: Start small, scale as needed
3. **Communication**: Define how agents share info
4. **Error handling**: Plan for agent failures
5. **Review**: Always validate team outputs
