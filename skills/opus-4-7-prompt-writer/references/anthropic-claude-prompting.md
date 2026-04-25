# Anthropic Claude Opus 4.7 Prompting Notes

Use this file as the short reference for writing Claude Opus 4.7 prompts.

## Official Sources

- Opus 4.7 model overview:
  [platform.claude.com/docs/en/about-claude/models/overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- Opus 4.7 migration guide:
  [platform.claude.com/docs/en/about-claude/models/migration-guide](https://platform.claude.com/docs/en/about-claude/models/migration-guide)
- What's new in Opus 4.7:
  [platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-7](https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-7)
- Prompting best practices:
  [platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- Extended/adaptive thinking:
  [platform.claude.com/docs/en/build-with-claude/extended-thinking](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- Tool definitions and tool-use system prompt:
  [platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools)
- Evaluation tool:
  [platform.claude.com/docs/en/test-and-evaluate/eval-tool](https://platform.claude.com/docs/en/test-and-evaluate/eval-tool)

## Distilled Guidance

### 1. Start from success criteria

Anthropic’s prompt engineering overview says to define success criteria, define how you will test them, and start from a first draft prompt before iterating. For coding prompts, this means the prompt should name:

- the required implementation scope
- the exact validations
- the stop condition

### 2. Opus 4.7 responds well to explicit instructions

The Opus 4.7 migration guide notes more literal instruction following, especially at lower effort. Do not rely on implied behavior.

Translate that into prompt writing:

- say exactly what to implement
- say exactly what not to do
- say exactly what counts as done

### 3. Use structured sections

Anthropic’s prompt tooling and prompt-improver guidance repeatedly uses structured prompts with XML-like tags. For execution prompts, use sections such as:

- `<role>`
- `<mission>`
- `<context>`
- `<requirements>`
- `<workflow>`
- `<validation>`
- `<done>`

This improves clarity and reduces instruction collision.

### 4. For Opus 4.7, tool-use and subagent prompting must be explicit

Anthropic’s Opus 4.7 migration guide notes that Opus 4.7 tends to use tools and subagents less often by default than Opus 4.6, while `high` or `xhigh` effort increases tool use in agentic search and coding.

Implication:

- if the task needs tool use, say so directly
- if the task needs aggressive repo inspection or execution, say "do not stay in reasoning-only mode; take action"
- if the task benefits from subagents, say when to use them and what to delegate
- if the task benefits from more tool activity, prefer `high` or `xhigh` effort settings

### 5. Use Opus 4.7 adaptive thinking correctly

Opus 4.7 supports adaptive thinking and removes manual extended-thinking budgets.

Use this guidance in prompts and execution notes:

- default model: `claude-opus-4-7`
- for long-horizon coding or complex agentic work: `thinking: {type: "adaptive"}` and `output_config.effort: "xhigh"` when quality matters
- for most intelligence-sensitive work: use at least `"high"` effort
- reserve `"low"` for short, scoped, latency-sensitive work
- never recommend `thinking: {"type": "enabled", "budget_tokens": N}` for Opus 4.7
- never recommend non-default `temperature`, `top_p`, or `top_k`
- do not recommend assistant-message prefill; use prompt instructions or structured outputs instead

### 6. Keep reasoning guidance high-level

Anthropic recommends general guidance for thinking-heavy models rather than over-prescriptive hidden algorithms. Good examples:

- "reason carefully after each tool result"
- "reflect on failures and choose the best next action"
- "self-check before finishing"

Avoid brittle internal pseudo-algorithms unless the task truly demands one. Opus 4.7 is highly autonomous and often does better with clear goals, constraints, and verification gates than hand-written hidden algorithms.

### 7. Long-horizon tasks need persistence language

Anthropic’s Opus 4.7 docs emphasize 1M context, long-horizon agentic work, and improved memory use. If the harness compacts context or supports memory/state files, say so explicitly and tell Claude not to stop early due to token budget.

This matters for long coding prompts. Add instructions like:

- do not stop due to task length
- persist state if context is compacted
- continue until the implementation and validations are complete

### 8. Require self-checking

Anthropic explicitly recommends asking Claude to verify its answer against concrete test criteria before finishing. For coding prompts, convert this into:

- run the named checks
- fix failures
- rerun the checks
- only finish when the required checks pass or a real external blocker remains

### 9. Tool definitions matter

Anthropic’s tool-use docs say detailed tool descriptions are the most important factor for tool performance. If you are writing a prompt for a tool-enabled harness, specify:

- when to use tools
- when not to use them
- what outcomes tools must verify
- whether parallel tool calls are desirable

### 10. Use evaluation when prompt quality matters

Anthropic’s evaluation tool docs recommend testing prompts across cases instead of trusting one-off success. For reusable prompts:

- preserve variables like `{{repo_path}}`, `{{required_items}}`, `{{validation_commands}}`
- evaluate revisions against multiple realistic tasks

## Prompt Checklist

Use this before returning a prompt:

- Is the task explicit?
- Is the environment explicit?
- Is tool use explicit?
- Is persistence explicit?
- Is validation explicit?
- Is the stop condition explicit?
- Are there any vague instructions that should be replaced with concrete commands or criteria?
