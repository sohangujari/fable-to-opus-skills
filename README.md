# Fable → Opus Skill Bridge

Capture Claude Fable 5's reasoning and verification workflow as a reusable 
**Claude Skill**, so cheaper models (like Claude Opus 4.8) can inherit its 
behavior - without paying Fable's usage-based pricing every time.

## Why this exists

Fable 5 moved to usage-based pricing, at $10 per million input tokens and 
$50 per million output tokens - the most expensive pricing tier Anthropic 
has released for a generally available model. Rather than paying that rate 
repeatedly for planning/verification behavior that's largely procedural, 
you can extract Fable's *process* once and encode it as a Skill that Opus 
4.8 (or any model) can load for free on every future session.

This isn't fine-tuning. It uses Anthropic's native **Agent Skills** feature - 
filesystem-based instruction packages that Claude loads on-demand.

## What's in this repo

Two prompts, meant to be used together:

1. **`prompts/01-global-skill-prompt.md`** - Run this once in a *fresh* 
   Fable 5 session on [claude.ai/new](https://claude.ai/new). It extracts 
   Fable's general planning/verification workflow into a portable SKILL.md 
   that works on *any* codebase.

2. **`prompts/02-project-skill-prompt.md`** - Run this in Claude Code (VS 
   Code extension or terminal) *inside a specific project*. It extracts 
   only what's specific to that repo (test commands, conventions, gotchas), 
   complementing the global skill instead of duplicating it.

## Setup

### 1. Global skill (works in every project)

Run prompt 1 in a new chat, then save the resulting SKILL.md to:

```text
~/.claude/skills/fable-workflow/SKILL.md
```

### 2. Project-specific skill (one repo only)

Run prompt 2 with Claude Code open inside your project. It will save directly to:

```text
.claude/skills/repo-specific-conventions/SKILL.md
```

### How Claude loads them

A skill is a directory containing a SKILL.md file that must start with 
YAML frontmatter (name + description), followed by markdown instructions. 
Claude loads skills on-demand and automatically invokes them when relevant 
- you don't need to reference them manually in your prompts.

### Scope reference

| Skill location | Scope |
| --- | --- |
| `~/.claude/skills/` | Every session, every project (global) |
| `.claude/skills/` (inside repo) | Only that project |

> ⚠️ Naming note: if a global and project skill share the same name, the 
> personal/global one takes precedence per Anthropic's docs. Use distinct 
> names (as done here) so both load together instead of one overriding 
> the other.

## examples/

- `phased-coding-workflow-SKILL.md` - a real output from running 
  `prompts/01-global-skill-prompt.md` against Fable 5. Shown as-is, 
  unedited, so you can see what a completed global skill looks like 
  before generating your own.

## Notes / honesty check

- This does **not** make Opus 4.8 as capable as Fable 5 at raw long-horizon 
  reasoning. It captures Fable's *process* (decomposition, self-verification 
  habits) - often a large chunk of what made its outputs better, but not 
  a full substitute for the underlying model capability.
- Security/vulnerability-adjacent extraction sessions may get flagged and 
  rerouted by Fable's built-in safety classifiers - that's expected 
  behavior, not a bug in these prompts.
- Skills load automatically based on relevance - you don't need to invoke 
  them by name in every prompt once installed.

## Contributing

PRs welcome for: better prompts, example SKILL.md files for specific 
languages/stacks, or corrections to the scope/precedence behavior above.

## License

MIT
