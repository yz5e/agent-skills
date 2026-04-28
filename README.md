# agent-skills

Cross-platform agent skills for Claude Code and Codex.

## Skills

| Skill | Description |
| ----- | ----------- |
| [opus-4-7-prompt-writer](skills/opus-4-7-prompt-writer) | Write or refine prompts for Claude Opus 4.7 for long-horizon coding, debugging, migrations, tool use, and validation-heavy execution. |
| [gpt-5-5-prompt-writer](skills/gpt-5-5-prompt-writer) | Write or refine prompts for GPT-5.5 / Codex CLI: outcome-first task statements, Codex-style XML blocks, completeness contracts, verification loops, and deliberate `reasoning.effort` and `text.verbosity`. |
| [forge](skills/forge) | Interview-driven prompt forging for Claude Opus 4.7 or GPT-5.5 / Codex coding and agentic tasks. Uses AskUserQuestion in Claude Code or a numbered text fallback in Codex, then outputs a polished XML-tagged prompt (per-target) or a `.forge/SPEC.md` handoff. |
| [code-simplifier](skills/code-simplifier) | Simplify recently changed code for clarity, reuse, and efficiency without changing behavior. Primarily for Codex (Claude Code has a built-in `/simplify`). |

## Install (Claude Code)

```bash
/plugin marketplace add yz5e/agent-skills
/plugin install opus-4-7-prompt-writer@yz5e-skills
/plugin install gpt-5-5-prompt-writer@yz5e-skills
/plugin install forge@yz5e-skills
/plugin install code-simplifier@yz5e-skills
```

Refresh later with `/plugin marketplace update yz5e-skills`.

## Install (Codex)

Codex auto-discovers skills in `~/.codex/skills`. Clone the repo once, then symlink each skill you want:

```bash
git clone https://github.com/yz5e/agent-skills ~/src/agent-skills
mkdir -p ~/.codex/skills
ln -s ~/src/agent-skills/skills/opus-4-7-prompt-writer ~/.codex/skills/opus-4-7-prompt-writer
ln -s ~/src/agent-skills/skills/gpt-5-5-prompt-writer ~/.codex/skills/gpt-5-5-prompt-writer
ln -s ~/src/agent-skills/skills/forge ~/.codex/skills/forge
ln -s ~/src/agent-skills/skills/code-simplifier ~/.codex/skills/code-simplifier
```

Pull updates with `git -C ~/src/agent-skills pull`.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with YAML frontmatter `name` and `description`.
2. Add a plugin entry to `.claude-plugin/marketplace.json`.
3. Run `claude plugin validate .` to check the manifest.
4. Add a row to the Skills table above.
5. Commit.

## License

MIT. See [LICENSE](LICENSE).
