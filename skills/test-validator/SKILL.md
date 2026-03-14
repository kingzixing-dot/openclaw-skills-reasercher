---
name: test-validator
description: "Multi-model skill testing and validation framework. Use when: (1) Testing a skill across multiple AI models, (2) Validating skill quality, (3) Running benchmark evaluations, (4) Comparing skill performance across models, (5) Determining if a skill is production-ready."
metadata:
  version: "1.0.0"
  author: "OpenClaw 中书省"
  tags: ["testing", "validation", "benchmark", "multi-model", "evaluation"]
---

# Test Validator Skill

Multi-model skill testing and validation framework. Tests skills across multiple AI models to ensure quality and consistency.

## When to Use This Skill

Use this skill when:
- Testing a skill across multiple AI models
- Validating skill quality and completeness
- Running benchmark evaluations
- Comparing skill performance across models
- Determining if a skill is production-ready

## What This Skill Does

### 1. Test Design
- Analyze skill purpose and functionality
- Create test prompts (5-10 cases)
- Define success criteria
- Set passing thresholds

### 2. Multi-Model Execution
- Run tests across configured models:
  - Claude Opus 4.6
  - Claude Sonnet 4.6
  - GPT-5.2
  - Gemini 3.0 Pro
- Capture outputs and metrics

### 3. Evaluation
- Score outputs against criteria
- Calculate pass rates
- Identify failure patterns

### 4. Reporting
- Generate test reports
- Flag issues requiring fixes
- Recommend improvements

## Supported Models

| Model | Provider | Status |
|-------|----------|--------|
| opus-4-20250514 | Anthropic | Configured |
| sonnet-4-20250514 | Anthropic | Configured |
| gpt-5.2 | OpenAI | Requires API |
| gemini-2.5-pro | Google | Requires API |

## Test Configuration

### Required Inputs
- Skill path to test
- Test prompts (evals.json)
- Evaluation criteria

### Test Prompts Format (evals.json)
```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "User's test prompt",
      "expected_output": "Description of expected result",
      "criteria": ["criterion1", "criterion2"]
    }
  ]
}
```

## Evaluation Metrics

### Primary Metrics
- **Pass Rate**: % of test cases passing
- **Consistency**: Agreement across models

### Secondary Metrics
- **Token Usage**: Average tokens consumed
- **Latency**: Response time
- **Quality Score**: Manual quality assessment

## Passing Criteria

### For Production Ready
| Metric | Threshold |
|--------|-----------|
| Pass Rate | ≥ 80% |
| Model Agreement | ≥ 70% |
| Critical Errors | 0 |

### For Update Required
- Pass Rate < 80%
- Multiple model failures
- Critical functionality broken

## Output Format

### Test Report Template
```markdown
# Skill Validation Report

## Skill: [skill-name]
## Date: [timestamp]
## Models Tested: [list]

## Results Summary
| Model | Pass Rate | Avg Score |
|-------|-----------|-----------|
| Opus 4.6 | 90% | 4.5/5 |
| Sonnet 4.6 | 85% | 4.2/5 |
| GPT-5.2 | N/A | No API |
| Gemini 3.0 | N/A | No API |

## Overall Status: ✅ PASS / ❌ UPDATE REQUIRED

## Issues Found
- [Issue 1]
- [Issue 2]

## Recommendations
- [Recommendation 1]
```

## Usage Flow

### Step 1: Prepare Test Cases
Create evals.json with test prompts

### Step 2: Run Validation
```
Run test-validator on [skill-name]
```

### Step 3: Review Results
Check pass rates and issues

### Step 4: Decide
- Pass → Mark as "production-ready"
- Fail → Fix issues, retest

## Best Practices

1. **Test early**: Create tests during skill development
2. **Test often**: Run validation after each change
3. **Cover edge cases**: Include boundary conditions
4. **Be specific**: Clear prompts = reliable results
5. **Document failures**: Track why tests fail
