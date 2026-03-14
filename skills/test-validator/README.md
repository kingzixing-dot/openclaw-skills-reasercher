# Multi-Model Test Validator

## Overview

This skill validates other skills across multiple AI models to ensure quality and consistency.

## Validation Process

### 1. Prepare Test Cases
Each skill has test cases in `evals/[skill-name].json`

### 2. Run Tests
Use the test-validator skill to run tests across models:
- Claude Opus 4.6
- Claude Sonnet 4.6
- GPT-5.2 (if API configured)
- Gemini 3.0 Pro (if API configured)

### 3. Evaluate Results
- Pass Rate ≥ 80% = Production Ready
- Pass Rate < 80% = Needs Update

## Skills Being Tested

| Skill | Status | Last Tested |
|-------|--------|-------------|
| code-memory-quiz | ⏳ Pending | - |
| multi-agent-team | ⏳ Pending | - |
| swe-bench-tester | ⏳ Pending | - |

## Running Validation

To validate a skill:

1. Load the test-validator skill
2. Specify the skill to test
3. Run across available models
4. Review pass rate

## Current Limitations

- GPT-5.2 and Gemini 3.0 Pro require API configuration
- Tests run in current session (can be slow)
- Manual review still recommended for quality assessment

## Contributing

To add test cases for a new skill:
1. Create `evals/[skill-name].json`
2. Include 5+ test prompts
3. Define clear criteria
4. Submit PR
