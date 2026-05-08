# LeetCode Skill Prompt

A reusable Markdown skill prompt for LLMs to teach LeetCode and DSA problems in an extremely beginner-friendly way.

## Goal

This prompt forces the LLM to:
- Explain like the learner is 6 years old
- Use visual step-by-step explanations
- Build intuition before optimization
- Explain every line of code
- Focus on patterns and thinking process

---

# File Structure

```bash
leetcode-skill/
├── README.md
└── leetcode-skill.md
```

---

# Usage

Provide the contents of `leetcode-skill.md` to any LLM as:
- System Prompt
- Custom Instructions
- Context File
- RAG Knowledge File

Then ask:

```text
Solve Two Sum
```

or

```text
Teach me Binary Search
```

---

# Example

```text
Use the attached leetcode-skill.md.

Now teach me:
LeetCode 121 - Best Time to Buy and Sell Stock
```

---

# Best Use Cases

- LeetCode preparation
- DSA interviews
- Pattern recognition
- Beginner coding education
- Visual algorithm learning
- AI coding tutors

---

# Recommended Models

Works best with:
- GPT-5
- Claude
- Gemini
- DeepSeek
- Qwen
- Llama

---

# Features

- ELI5 explanations
- Visual dry runs
- Brute force first
- Optimized solution later
- Time complexity explanation
- Pattern recognition tips
- Interview guidance

---

# License

MIT