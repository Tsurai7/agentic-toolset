# Personalities: work log (2026-12-10)

Branch `feat/personalities`. This log records what was done and why.

## What was done

1. **Research** (`docs/research/personalities/`). Four parallel research reports:
   JARVIS traits, Alfred Pennyworth traits, how the industry specifies agent
   personality, and measured evidence on persona prompting. `mark-report.md`
   maps each trait to agent behavior and the strength of its evidence.
2. **Mark** (`core/personalities/mark.md`). A research-assistant and
   chief-of-staff personality. Kept: candor, positions that follow evidence,
   nothing withheld, an explicit basis for every non-obvious claim, finishing
   the job, asking only when the answer changes the outcome, confirming
   irreversible actions, staying in scope, verifying before "done".
3. **Rules** (`core/instructions/`). The concision rule replaces the "technical
   blog post" line; a new global default forbids reading home dotfiles without
   permission. Each rule got a conformance case, following the repo convention
   for rules.
4. **Installer**. `core/personalities/` is linked to `~/.claude/output-styles`
   by `install.sh` and by `agentic inject`; `agentic eject` removes it.

## Why these choices

- **Behavior, not character.** Persona text does not raise accuracy on current
  models and irrelevant persona detail measurably lowers it (Wharton 2025,
  Principled Personas 2025, PRISM 2026). So no honorifics, butler voice,
  backstory or humor.
- **"Colleague with license to disagree", not "loyal servant".** Sycophancy is
  well measured (Sharma 2023, SycEval, ELEPHANT); servant framing plausibly feeds
  it. Alfred burning Rachel's letter is the explicit anti-pattern: never withhold
  information from the user.
- **Concision phrased as "remove waste, not information".** A plain "answer
  briefly" instruction lowered factual reliability by up to 20% (Giskard Phare).
- **Output style, folder named `personalities`.** Claude Code's docs name output
  styles as the mechanism for a whole-session role; `keep-coding-instructions:
  true` keeps the built-in engineering prompt. A main-thread agent would replace
  that prompt. The repo folder is named `personalities` at the owner's request;
  the installer maps it to the path Claude Code reads.
- **`link_dir` in install.sh.** The agents linker became generic so agents and
  personalities share one code path instead of a third copy.

## Out of scope / not done

- Eval cases for personalities were written, then reverted at the owner's
  request (commit `9ebea33`): personalities ship without tests for now.
- Not verified live: the `claude` CLI's OAuth session had expired, so Mark was
  never run. Static checks (`bin/ci-check.sh`, Go tests) pass on a clean tree.
- Not done: `"outputStyle": "Mark"` in `~/.claude/settings.json`; the owner
  chooses the default style.
- Next: personalities as a separate epic (per-agent tuning), and the
  "Doppelganger" memory loop (rules learned from conversations, loaded
  regardless of project folder; see `core/memory/POLICY.md`).
