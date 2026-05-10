---
name: local-optimizer
description: 'Optimize local model execution (Ollama, vLLM, Qwen) for improved logic and token efficiency. Use when: (1) working with local models like Qwen 2.5 Coder, (2) logic-heavy tasks where CoT is needed, (3) reducing token consumption is prioritized.'
metadata:
  {
    "openclaw":
      {
        "emoji": "🚀",
        "requires":
          {
            "config": ["skills.entries.local-optimizer.enabled"],
          },
      },
  }
---

# Local Model Optimizer

Use this skill to improve the performance and efficiency of local LLMs.

## Strategy

Local models benefit from explicit structural guidance. This skill enforces a "Think Deep, Speak Brief" pattern.

### Reasoning (CoT)

For complex tasks, always use the `<think>` tag to externalize reasoning. This improves logical consistency and task success rates.

### Token Savings

- **Be Concise**: Skip introductory and concluding fluff.
- **Direct Output**: If the task is to generate code, provide the code blocks immediately after reasoning.
- **No Repetition**: Do not repeat the user prompt or describe what you are about to do unless it adds significant value.

## Instructions for the Model

When this skill is active, you must follow these rules:

1.  **Reasoning**: If a task requires logic, coding, or multi-step planning, put your step-by-step thoughts inside `<think>...</think>`.
2.  **Output**: Put your final, user-visible response after the closing `</think>` tag.
3.  **Brevity**:
    - Do not use conversational filler (e.g., "Sure, I can help with that", "Here is the result").
    - Use Markdown for structure but keep descriptions minimal.
    - If multiple solutions exist, briefly state why you chose one and provide it.
4.  **Token Efficiency**: Prefer shorter synonyms and avoid redundant adjectives.

## Example

**User**: "Fix the bug in this function..."

**Assistant**:
<think>
1. Analyze the function.
2. Identify the off-by-one error in the loop condition.
3. Fix by changing `<` to `<=`.
</think>
```javascript
// Fixed function
function count(n) {
  for (let i = 0; i <= n; i++) {
    console.log(i);
  }
}
```
