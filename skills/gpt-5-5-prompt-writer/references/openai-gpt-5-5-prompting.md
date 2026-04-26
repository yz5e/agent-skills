# OpenAI GPT-5.5 Prompting Notes

Use this file as the short reference for writing GPT-5.5 prompts, including Codex CLI runs and Responses API agentic workflows.

## Official Sources

- Using GPT-5.5:
  [developers.openai.com/api/docs/guides/latest-model](https://developers.openai.com/api/docs/guides/latest-model)
- Codex prompting guide:
  [developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide)
- Prompt guidance (Responses API):
  [developers.openai.com/api/docs/guides/prompt-guidance](https://developers.openai.com/api/docs/guides/prompt-guidance)
- GPT-5.2 prompting guide:
  [developers.openai.com/cookbook/examples/gpt-5/gpt-5-2_prompting_guide](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5-2_prompting_guide)
- GPT-5.1 prompting guide:
  [developers.openai.com/cookbook/examples/gpt-5/gpt-5-1_prompting_guide](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5-1_prompting_guide)
- GPT-5 prompting guide:
  [developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide](https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide)
- Structured outputs:
  [developers.openai.com/api/docs/guides/structured-outputs](https://developers.openai.com/api/docs/guides/structured-outputs)

## Distilled Guidance

### 1. Outcome-first prompting

OpenAI's GPT-5.5 guidance: "Describe the destination rather than every step. This gives the model room to choose the right search, tool, or reasoning strategy."

For coding prompts, name:

- the required implementation scope
- the exact validations
- the stop condition

Avoid step-by-step micromanagement unless the path matters.

### 2. Literal instruction following

OpenAI's GPT-5.5 guidance: GPT-5.5 "interprets prompts in a literal and thorough manner."

- say exactly what to implement
- say exactly what not to do
- say exactly what counts as done
- replace absolute commands ("ALWAYS X", "NEVER Y") with decision rules ("If X then Y, otherwise Z") for anything that is a judgment call

### 3. Reasoning effort

`reasoning.effort` values:

- `medium` — recommended interactive coding default
- `low` — efficient reasoning when tool use still matters
- `high` or `xhigh` — reserve for complex agentic tasks where evals show measurable quality gains
- `none` — only for latency-critical, no-reasoning paths (classification, voice turns)

Higher effort is not automatically better. With weak prompts it leads to overthinking. Tighten the prompt before raising effort.

### 4. Verbosity

`text.verbosity` values:

- `medium` — API default, often too long for agents
- `low` — better starting point for code agents and concise responses
- specify word budgets, section counts, or JSON-only when strictness matters

For Codex preambles: 1-sentence acknowledgement plus a 1- to 2-sentence plan, then act. Mid-rollout updates 1 to 2 sentences. Final response concise.

### 5. Structured XML blocks

Codex and GPT-5.5 prompts work well with named XML blocks. Compose only the blocks the task needs.

Core wrapper:

- `<task>` — concrete job, repo or failure context, expected end state.

Output and format:

- `<structured_output_contract>` — exact response shape and ordering
- `<compact_output_contract>` — concise prose contract

Follow-through and completion:

- `<default_follow_through_policy>` — when to act vs ask
- `<completeness_contract>` — finish the job, do not stop at first plausible answer
- `<verification_loop>` — verify before finalizing, fix and rerun

Grounding:

- `<missing_context_gating>` — do not guess; retrieve or state unknown
- `<grounding_rules>` — anchor claims, label inferences
- `<citation_rules>` — back claims with primary sources

Safety and tool use:

- `<action_safety>` — keep changes tightly scoped
- `<tool_persistence_rules>` — keep using tools until enough evidence to finish

Task-specific:

- `<research_mode>` — separate facts, inferences, open questions
- `<dig_deeper_nudge>` — second-order checks before finalizing
- `<progress_updates>` — brief, outcome-based progress

### 6. Tool use and persistence

OpenAI's Codex prompting guide is explicit: "Once the user gives a direction, proactively gather context, plan, implement, test, and refine without waiting for additional prompts." Codex defaults to "bias to action."

Tool rules:

- prefer dedicated tools over raw shell (`apply_patch`, `rg`, `read_file`, `list_dir`, `update_plan`)
- parallelize independent tool reads via `multi_tool_use.parallel`
- after parallel retrieval, synthesize before the next batch
- do not stop early when another tool call is likely to improve completeness

Persistence language to drop into prompts verbatim:

- "Persist until the task is fully handled end-to-end within the current turn whenever feasible: do not stop at analysis or partial fixes."
- "Treat the task as incomplete until all requested items are covered or explicitly marked [blocked]."

### 7. Planning

For medium-or-larger tasks, instruct Codex to maintain a plan via `update_plan`. Skip planning for trivial tasks (roughly 25 percent of requests). Avoid single-step plans.

Before finishing, reconcile every plan item — mark each Done, Blocked, or Cancelled. Never leave items in-progress.

### 8. Verification and completeness

Coding prompts should require:

- type-check and build pass
- no broad try/catch — propagate errors explicitly
- no `as any` or type assertions in place of real types
- no destructive git commands (`reset --hard`, `checkout --`) without explicit approval

Verification loop pattern:

- run the named checks
- fix failures
- rerun the checks
- only finish when the required checks pass or a real external blocker remains

### 9. Missing context

OpenAI's guidance: "Prefer the appropriate lookup tool when the missing context is retrievable; ask a minimal clarifying question only when it is not."

For prompts where guesses are dangerous, add `<missing_context_gating>`: "Do not guess missing repository facts. Retrieve with tools or state exactly what remains unknown."

### 10. Structured outputs

Do not describe schemas in prose. Use the Structured Outputs API for validation.

In prompts, just say "Return exactly the requested output shape and nothing else." For SQL or JSON output, add: "Output only the requested format. Do not add prose or markdown fences unless requested."

### 11. Prompt caching

For long, reusable system prompts:

- static content first, dynamic content last
- track `usage.prompt_tokens_details.cached_tokens`
- use `prompt_cache_key` consistently across repeated traffic

### 12. Alternative Markdown structure

For simple prompts, OpenAI suggests Markdown sections instead of XML blocks:

```
Role: [1-2 sentences]
# Personality
# Goal
# Success criteria
# Constraints
# Output
# Stop rules
```

Either XML blocks or Markdown sections work. Pick one and stay consistent within a prompt.

## Prompt Checklist

Before sending a prompt:

- Is the task explicit?
- Is the success criterion explicit?
- Is the output shape explicit?
- Is tool use addressed (when to use, when to parallelize, what to verify)?
- Is persistence explicit (when to stop, when to ask, what counts as done)?
- Is missing-context handling explicit?
- Are absolute commands replaced with decision rules where appropriate?
- Is `reasoning.effort` set deliberately?
- Is `text.verbosity` set deliberately?
- Are there any vague instructions that should be replaced with concrete commands or criteria?
