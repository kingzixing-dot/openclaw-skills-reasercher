---
name: swe-bench-tester
description: "SWE-bench automated testing skill for AI agents. Use when: (1) User wants to test AI coding agents, (2) Running benchmark evaluations, (3) Validating agent capabilities on real GitHub issues, (4) Measuring agent performance on software engineering tasks, (5) Comparing different AI agents."
metadata:
  version: "1.0.0"
  author: "OpenClaw 中书省"
  tags: ["testing", "swe-bench", "benchmark", "evaluation", "qa"]
---

# SWE-bench Tester Skill

This skill enables AI agents to run SWE-bench tests to evaluate and benchmark AI coding agents on real-world software engineering tasks.

## When to Use This Skill

Use this skill when the user:
- Wants to test AI coding agents
- Needs to run benchmark evaluations
- Wants to validate agent capabilities
- Measures agent performance on GitHub issues
- Compares different AI agents

## What is SWE-bench?

SWE-bench (Software Engineering Benchmark) is a benchmark that evaluates AI agents on real-world GitHub issues. Each test case:
1. Presents a GitHub issue
2. Provides the relevant codebase
3. Expects the agent to generate a fix
4. Validates the solution against test cases

## What This Skill Does

### 1. Test Preparation
- Set up SWE-bench environment
- Select benchmark dataset
- Prepare test cases

### 2. Test Execution
- Run agent on test cases
- Monitor progress
- Collect outputs

### 3. Result Evaluation
- Validate agent solutions
- Calculate pass rates
- Generate reports

### 4. Analysis
- Identify failure patterns
- Compare agent performance
- Provide improvement suggestions

## Usage Examples

### Example 1: Run basic test
**User says**: "Test Claude on SWE-bench"
→ Load SWE-bench, run Claude agent, evaluate results

### Example 2: Compare agents
**User says**: "Compare GPT-4 vs Claude on SWE-bench"
→ Run both agents, compare pass rates

### Example 3: Focus on specific area
**User says**: "Test Python agents on Django issues"
→ Filter dataset, run tests, report results

## Test Configuration

```yaml
swe_bench:
  dataset: "swe_bench_lite"
  agents:
    - name: "claude"
      config: "claude-config.json"
    - name: "gpt4"
      config: "gpt4-config.json"
  
  evaluation:
    timeout: 600
    max_retries: 2
    parallel: 4
```

## Common Datasets

| Dataset | Description | Size |
|---------|-------------|------|
| swe_bench_lite | Subset of SWE-bench | 300 issues |
| swe_bench | Full SWE-bench | 2,294 issues |
| swe_bench_verified | Human-verified solutions | 500 issues |

## Metrics

### Primary Metrics
- **Pass Rate**: % of issues resolved
- **Resolved**: Number of issues fixed

### Secondary Metrics
- **Time**: Average solving time
- **Attempts**: Average attempts per issue
- **Tokens**: Average token usage

## Output Format

### Test Report Template
```markdown
# SWE-bench Test Report

## Configuration
- Dataset: [dataset name]
- Agent: [agent name]
- Date: [timestamp]

## Results
- Total Issues: [N]
- Resolved: [N]
- Pass Rate: [X%]

## Performance
- Avg Time: [X minutes]
- Avg Tokens: [X]

## Failed Cases
| Issue | Error | Attempted |
|-------|-------|-----------|
| #1234 | ... | 2 |
```

## Best Practices

1. **Start small**: Use lite dataset first
2. **Track changes**: Compare results over time
3. **Analyze failures**: Understand why agents fail
4. **Reproduce**: Verify results consistently
5. **Document**: Keep records of experiments
