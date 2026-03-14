---
name: code-memory-quiz
description: "Codebase memory and quiz skill for AI agents. Use when: (1) User asks to understand a codebase, (2) User wants to learn or memorize code, (3) User requests quiz or flashcard mode, (4) User wants to test code knowledge, (5) Analyzing code for documentation or teaching purposes."
metadata:
  version: "1.0.0"
  author: "OpenClaw 中书省"
  tags: ["memory", "quiz", "learning", "codebase", "education"]
---

# Code Memory Quiz Skill

This skill enables AI agents to help users understand, memorize, and test their knowledge of codebases through interactive learning modes.

## When to Use This Skill

Use this skill when the user:
- Asks to understand a codebase or specific files
- Wants to learn or memorize code functionality
- Requests a quiz or flashcard mode for code review
- Wants to test their code knowledge
- Needs code documentation for teaching purposes

## What This Skill Does

### 1. Code Analysis Mode
- Parse and understand codebase structure
- Extract key functions, classes, and patterns
- Generate code summaries with explanations

### 2. Memory Mode
- Store learned code concepts in memory
- Create structured notes about code functionality
- Enable retrieval of code knowledge on demand

### 3. Quiz Mode
- Generate questions about the codebase
- Create flashcards for key concepts
- Test user understanding through interactive Q&A

### 4. Documentation Mode
- Auto-generate code documentation
- Create learning materials from code
- Produce teaching guides

## Usage Examples

### Example 1: Understand a codebase
**User says**: "Help me understand this project"
→ Analyze file structure, summarize key components, identify patterns

### Example 2: Start a quiz
**User says**: "Quiz me on this code"
→ Generate questions about the codebase, test understanding

### Example 3: Flashcard mode
**User says**: "Create flashcards for this module"
→ Extract key concepts, create memorize-friendly cards

## Output Format

### Code Summary Template
```markdown
## [File/Function Name]

### Purpose
Brief description of what this code does

### Key Points
- Point 1
- Point 2
- Point 3

### Related Files
- file1.js
- file2.py
```

### Quiz Question Template
```markdown
## Question [N]

### Question
[Question text]

### Options
A. [Option A]
B. [Option B]
C. [Option C]
D. [Option D]

### Answer
[B]

### Explanation
[Why this is the answer]
```

## Configuration

This skill works best with:
- Codebases with clear structure
- Files that have meaningful names
- Projects with documentation

## Tips

1. **Start with analysis**: Always analyze the codebase first before quiz
2. **Build memory incrementally**: Store key concepts as you learn
3. **Adapt difficulty**: Adjust quiz difficulty based on user level
4. **Include examples**: Show code snippets in explanations
