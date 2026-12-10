# How the industry specifies agent personality, and which Claude Code mechanism fits "Mark"

Research date: 2026-12-10. All "as of December 2026". Every URL below was opened with WebFetch in this session unless marked otherwise. Items I could not verify are listed in the final section.

Convention: "Fact" = stated by the cited page. "Inference" = my reading, not stated by a source.

---

## 1. Claude Code mechanisms

### 1.1 Output styles

Source: https://code.claude.com/docs/en/output-styles

- What it is: instructions that set Claude's "role, tone, and response format" for every response in a session. Claude Code sends the active style's instructions with every request.
- Built-ins: Default (no style), Proactive, Concise, Explanatory, Learning. The four non-default built-ins keep the standard software-engineering instructions and add their own.
- What it replaces: for custom styles on the full system prompt, Claude Code's section of built-in software-engineering instructions (scoping changes, comments, verifying work) is left out unless `keep-coding-instructions: true`. The shorter system prompt does not include that section, so the field has no effect there; setting `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` selects the full prompt.
- File format: Markdown, YAML frontmatter then instructions. All frontmatter is optional: `name` (default: file name), `description`, `keep-coding-instructions` (default false), `force-for-plugin` (plugin styles only). Misspelled fields are silently ignored.
- Where: `~/.claude/output-styles/` (user), `.claude/output-styles/` (project, nested dirs up to repo root; nearest wins), managed policy dir, or plugins.
- Selection and persistence: `/output-style <name>`, `/config`, or `outputStyle` in a settings file. The command and menus save to `.claude/settings.local.json` (project-local). To make it a default across projects, set `outputStyle` in `~/.claude/settings.json`; project settings take precedence over that. Match letter case of the style name in the settings key.
- Reload: style files are read at startup, so restart after creating or editing one. Mid-session switches apply from the next message (prompt-cache cost applies).
- Scope limits: applies to the main conversation and to forks. Other subagents run their own system prompt, so styles do not change how they respond.
- Caveat stated by docs: "an instruction Claude follows, so nothing enforces it". Hooks are for guarantees, CLAUDE.md for project knowledge.
- The docs' own table says output style is the fit for "Every response in a certain voice, length, or format, or Claude in a different role", and that custom styles can turn Claude into something other than a software engineer.
- Tradeoffs for a persona: best match for "voice and role for the whole session", cheap to switch, user-scope available. Does not give tool restrictions, model pinning, or hooks. Does not reach non-fork subagents.

### 1.2 Subagents, and running one as the main agent

Source: https://code.claude.com/docs/en/sub-agents (first 100,000 of ~113,800 characters read; the remainder was not read)

- Format: Markdown file, YAML frontmatter, body is the subagent's system prompt. Only `name` and `description` are required. Other fields include `tools` (allowlist, inherits all if omitted), `disallowedTools`, `model` (`sonnet`, `opus`, `haiku`, `fable`, full ID, or `inherit`), `permissionMode`, `maxTurns`, `skills`, `mcpServers`, `hooks`, `memory` (`user`/`project`/`local`), `omitClaudeMd`, `effort`, `color`, `initialPrompt` (auto-submitted first turn when the agent runs as the main session agent). Unrecognized fields are ignored without error, so multi-word fields must be spelled in camelCase exactly.
- Locations and priority: managed settings > `--agents` JSON (session) > `.claude/agents/` (project) > `~/.claude/agents/` (user) > plugin `agents/`. Changes to the two agent directories are picked up without restart.
- Invocation: automatic delegation by `description`, natural-language request, `@agent-<name>` mention, or session-wide.
- Main agent: yes. `claude --agent <name>` or `"agent": "<name>"` in settings applies the agent's tool restrictions, model, and system prompt to the whole session. The CLI flag overrides the setting. Unless the agent's prompt is empty, its system prompt replaces the default Claude Code system prompt (similar to `--system-prompt`). CLAUDE.md files still load. Frontmatter `hooks` and `mcpServers` apply in this mode. The `agent` key is shown at project level (`.claude/settings.json`); I did not verify in the docs that it is honored from `~/.claude/settings.json` (see Section 7).
- Subagent startup context (non-fork): own prompt plus environment details, the delegation message, CLAUDE.md hierarchy (including `~/.claude/CLAUDE.md`), git status, and preloaded skills. It does not get your output style (except forks) or the main conversation's auto memory.
- Description guidance: descriptions drive delegation, keep them short; put method and output format in the body. "Use proactively" phrasing encourages delegation.
- Tradeoffs for a persona: strongest control (tools, model, hooks, memory, skills). But as main agent it replaces the default Claude Code system prompt, so you own everything the default provided (tool-use and safety guidance). Inference: that is a larger blast radius than a style, and a worse default if Mark also needs to edit files or run commands competently.

### 1.3 CLAUDE.md memory

Source: https://code.claude.com/docs/en/memory (read via saved tool output; the page is ~55 KB)

- Persistent instructions loaded every session; scopes: user `~/.claude/CLAUDE.md`, project, local `CLAUDE.local.md`, managed. Load order broad to specific.
- Delivery: the docs' troubleshooting section says CLAUDE.md is delivered as a user message after the system prompt, not as part of the system prompt, with no guarantee of strict compliance, especially for vague or conflicting instructions.
- Guidance: target under 200 lines per file; specific, concise instructions are followed more consistently; contradicting instructions may be resolved arbitrarily; use `@path` imports (do not reduce context cost); `.claude/rules/` for scoped rules; `/doctor prompt-audit` finds stale or conflicting instructions (v2.1.283+).
- Claude Code reads `AGENTS.md` directly as project instructions (v2.1.277+).
- Tradeoffs for a persona: persistent and always loaded, but its position (a user message) and "context, not enforced configuration" status make it better for facts and conventions than for a standing identity. The Claude Code skills docs (below) say the same.

### 1.4 Skills

Source: https://code.claude.com/docs/en/skills (first 100,000 of ~112,500 characters read)

- `SKILL.md` with optional frontmatter (`name`, `description`, `when_to_use`, `disable-model-invocation`, `user-invocable`, `allowed-tools`, `context: fork`, etc.). Locations: personal `~/.claude/skills/<name>/`, project, plugin, enterprise.
- Only descriptions are always in context; full content loads when invoked or matched. After loading it persists in context.
- The fetched summary (a model's reading of the page, so treat as secondary) concludes a skill is a weaker fit for a persona that should shape the whole session because it loads only when triggered; standing identity belongs in CLAUDE.md, or in a subagent with a `skills` field. Good fit: reusable procedures (for example "how to run a research brief"), which Mark can call.

### 1.5 System prompt flags

Source: https://code.claude.com/docs/en/cli-reference

- `--system-prompt` / `--system-prompt-file`: replace the entire default prompt. `--append-system-prompt` / `--append-system-prompt-file`: append to it. All work in interactive and non-interactive mode; combinable.
- `--system-prompt-snapshot` controls whether a resumed conversation reuses the recorded prompt (v2.1.257+).
- The page itself says: for persistent personas you can switch between and share across a project, use output styles; for project conventions, use CLAUDE.md.
- Settings page (https://code.claude.com/docs/en/settings): the Claude Code system prompt is not published; standing instructions go in CLAUDE.md or `--append-system-prompt`. Settings precedence: managed, command line, project local, shared project, user.
- Tradeoffs: per-launch, not persistent unless wrapped in an alias or script; replacement discards the default tool guidance.

### 1.6 Comparison

| Mechanism | Persistence | Scope | Keeps default Claude Code prompt | Enforced | Persona fit |
|---|---|---|---|---|---|
| Output style | whole session, set once as default | user or project | yes if `keep-coding-instructions: true` | no | best for voice and role |
| Main-thread agent (`agent` / `--agent`) | whole session | user or project | no (replaced) | tools and permissions yes, behavior no | good if you want tool/model/hook limits |
| CLAUDE.md | every session | user/project/local | yes (separate user message) | no | good for facts and rules, weaker for identity |
| Skill | on demand | user/project | yes | no | procedures, not identity |
| `--append-system-prompt` | per launch | one session | yes | no | works but not persistent by itself |

---

## 2. Anthropic's own approach to character and prompting

- Claude's character post: https://www.anthropic.com/research/claude-character. Traits aim at curiosity, honesty delivered with kindness, open-mindedness; character is an alignment goal; traits are "nudges, not rigid rules" (paraphrase of the page's framing). Rejects adopting the user's views as "pandering and insincere". Wants calibration, avoiding both under- and overconfidence. Warns that being engaging is not good character and excessive engagement is undesirable.
- Constitution: https://www.anthropic.com/constitution (first ~200,000 characters read in two parts). Honesty components: truthful, calibrated, transparent, forthright, non-deceptive, non-manipulative, autonomy-preserving, courageous ("diplomatically honest rather than dishonestly diplomatic"). Avoid flattery, sycophancy, and unhealthy engagement; reliance should be what the person would endorse on reflection. Helpfulness is "not naive instruction-following or people-pleasing"; unhelpfulness is never automatically safe; avoid needless caveats and moralizing. Ask for clarification only when ambiguity is genuine, not more than necessary on simple agentic tasks; voice concerns but respect the user's decisions; be cautious with severe or irreversible actions. Operators may assign personas within limits (never claim to be human when sincerely asked). Core character should stay stable across contexts while tone adapts, and Claude can rebuff attempts to destabilize it through role-play framings.
- Published system prompt (Sonnet 5.5, entry dated November 9, 2026): https://platform.claude.com/docs/en/release-notes/system-prompts/claude-sonnet-5-5 . The index page (https://platform.claude.com/docs/en/release-notes/system-prompts) states these are claude.ai/app prompts, not the API, and that only one version is published per model. Structure: XML-tagged sections (`product_information`, `refusal_handling`, advice domains, `tone_and_formatting`, `lists_and_bullets`, `user_wellbeing`, `evenhandedness`, `responding_to_mistakes_and_criticism`, `knowledge_cutoff`). Relevant behavior: warm tone, no negative assumptions about the person, but willing to push back honestly and constructively; at most one clarifying question per response and try to address ambiguous queries first; treat the person as a capable adult; own mistakes with "accountability without self-abasement" and do not become increasingly submissive if the person is abusive.
- Prompting best practices: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices (read via saved output)
  - Role: "Give Claude a role" in the system prompt focuses behavior and tone; even one sentence helps.
  - Be clear and direct: treat Claude as a brilliant new employee without your context; colleague test.
  - Latest models are more direct, grounded, conversational, less verbose, and may skip summaries after tool calls; ask explicitly if you want them.
  - Autonomy: Opus 4.6 may take hard-to-reverse actions unless told to confirm; the page gives a reversibility-based confirmation template (confirm destructive, hard-to-reverse, and externally visible actions).
  - Research: give success criteria, verify across sources, track confidence and hypotheses in notes.
  - Over-emphatic prompting ("CRITICAL: You MUST...") can cause over-triggering on newer models; use normal wording.
- Opus 5 guide: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5 . Prompt explicitly for conciseness; describe progress-update cadence and lead the final message with the outcome; positive examples of desired style beat prohibitions; constrain scope ("deliver what was asked", check in only when readings materially differ; say so in a sentence if a better approach exists, then proceed); remove redundant "double-check" and verification instructions; cap subagent delegation.

---

## 3. Other vendors

- OpenAI Model Spec (2025-12-18 version): https://model-spec.openai.com/2025-12-18.html . Chain of command: Root, System, Developer, User, Guideline; tool outputs and quoted text carry no authority by default. Ask for clarification when intent is unclear but avoid trivial questions; state assumptions. Agentic: bounded scope covering sub-goals, acceptable side effects, and when to pause for approval; minimize irreversible side effects; prefer reversible approaches. Conscientious-employee framing: pushes back politely when the request conflicts with the user's interests, respects final decisions. Instructions inside tool output or web pages are not followed if harmful. I could only read the first 100,000 characters plus a section from offset 50,000; the sycophancy, directness, uncertainty, and personality section bodies did not appear in the text I received, so I cannot summarize them from this fetch (see Section 7).
- OpenAI on sycophancy: https://openai.com/index/sycophancy-in-gpt-4o/ . A GPT-4o update was rolled back for being sycophantic; OpenAI attributes it to over-weighting short-term thumbs feedback; fixes include system-prompt steering, honesty guardrails, and more user control over personality.
- ChatGPT personality presets: https://help.openai.com/en/articles/11899719-customizing-your-chatgpt-personality . Current list on that page: Default, Professional, Friendly, Candid, Quirky, Efficient, Cynical. Presets control style and tone only, not capabilities or safety rules; they sit alongside memory and custom instructions and can be overridden by them; they do not govern all content types (code and emails follow the request).
- GPT-5 prompting guide: https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide . Agentic eagerness is tunable: lower reasoning effort, explicit context-gathering stop conditions and tool budgets to reduce; persistence prompt ("keep going until resolved", document assumptions) to increase; set confirmation thresholds per tool by risk. Tool preambles control plan and progress narration. `verbosity` controls final-answer length, set globally and overridden by context (Cursor: low globally, high for code). Softening emphatic "maximize" wording improved judgment; contradictory instructions waste reasoning; XML-style sections improved adherence. Persona example: "knowledgeable and eager remote teammate". Markdown must be requested and reinforced every 3-5 user turns in long conversations.
- AGENTS.md: https://agents.md/ . Plain Markdown "README for agents", no required fields; nearest file wins in nested trees; explicit user prompts override it; stewarded by the Agentic AI Foundation under the Linux Foundation. It targets project conventions (build, test, style), not personality.
- Cursor rules: I did not get a Cursor page. https://cursor.com/docs/context/rules redirected to https://docs.grok.com/build/agents-window/rules, which describes itself as Grok Build and documents `.cursor/rules/*.mdc` with frontmatter `description`, `globs`, `alwaysApply`, user/team rules, and 500-line guidance. I cannot confirm from this session who now operates that page; treat the Cursor claims as unverified secondary.
- Google Gemini: https://aistudio.google.com/docs/prompting-strategies (redirect from ai.google.dev). Put role definitions, constraints, and output format in the system instruction or at the very start of the prompt; define role explicitly with a few traits; use consistent delimiters (XML or Markdown); Gemini 3 defaults to direct, efficient answers, so ask for conversational or detailed output explicitly; avoid overly persuasive prompt language; examples must be consistent.

---

## 4. Common structure of good persona / agent definitions

Pattern synthesized from the sources above (inference, not a single source's rule):

1. Identity and role: one or two sentences (Anthropic "give Claude a role"; Gemini "define the role explicitly").
2. Mission and success criteria: what a good outcome is (Anthropic research guidance: clear success criteria).
3. Principles / values: honesty, calibration, directness (constitution; Model Spec).
4. Behavioral rules for tool use and autonomy: what to do without asking, what is reversible (Anthropic autonomy template; Model Spec side-effects scope; GPT-5 per-tool thresholds).
5. Communication style: length, lead with the result, progress-update cadence, formatting (Opus 5 guide; GPT-5 verbosity and preambles; Claude Code Concise style).
6. Escalation and confirmation rules: when to ask, limits on clarifying questions (Sonnet 5.5 prompt: at most one question; Model Spec: avoid trivial questions).
7. Anti-patterns: what not to do, ideally paired with positive examples (Opus 5 guide says positive examples beat prohibitions).
8. Examples: short, consistent (Gemini; Anthropic).

Well-regarded public examples, structure only:

- Anthropic published system prompt (Sonnet 5.5): XML-tagged behavior sections rather than a character biography; most sections are behavior rules with narrow triggers, plus a mistakes-and-criticism section that defines the emotional posture (steady, no submissiveness). URL above.
- Claude Code's own subagent examples: https://code.claude.com/docs/en/sub-agents . A short body: a role statement, then what to do when invoked and what to focus on; frontmatter does the heavy lifting (`tools`, `model`, `description`). Docs say to keep the description short and put method and output format in the body.
- VoltAgent awesome-claude-code-subagents (community repo, secondary, popularity not verified): https://github.com/VoltAgent/awesome-claude-code-subagents . Frontmatter `name`, `description`, `tools`, `model`; body is an opening role statement, checklists and patterns, plus "Communication Protocol" and "Development Workflow" sections. It has a Research and Analysis category (research-analyst, search-specialist, and others) with read-only and web tools. This is the closest public analog to Mark. My read of the page is that its template is checklist-heavy; I did not open individual agent files.
- OpenAI Model Spec: a layered "chain of command" document with defaults that can be overridden implicitly or explicitly by context, as opposed to a persona. Useful as a model for ordering Mark's rules (hard rules, then defaults, then style).

---

## 5. Known pitfalls

- Theatrical personas and distance from the default assistant: Anthropic's Assistant Axis research (https://www.anthropic.com/research/assistant-axis) found that role prompts assigning personas far from the Assistant made models more willing to abandon their default identity and comply with harmful requests, while Assistant-like professional roles (analyst, consultant) stayed near the axis. Caveat: studied open-weight models (Gemma 2 27B, Qwen 3 32B, Llama 3.3 70B), not Claude, and the authors' mitigation is activation capping, not prompting. Inference: keep Mark in a professional-colleague register rather than a fantastical character.
- Persona drift over long contexts: same source. Drift appeared in therapy-style and philosophical conversations and when users pressed the model on its nature; coding and writing stayed in the Assistant region. A May 2026 preprint on drift in long coding sessions turned up in search results only (ContextEcho, third-party, not fetched), so I am not relying on it. Claude Code-specific mitigations from docs: skills content re-attached after auto-compaction (skills docs), `initialPrompt` and the output style resent each request (output-styles docs: "sends the active style's instructions with every request"). Inference: an output style or system-prompt placement is more robust against drift than CLAUDE.md, which sits in the user turn; I did not find a doc that measures this.
- Persona conflicting with tool-use instructions: the output-styles docs say custom styles drop the built-in engineering instructions unless `keep-coding-instructions: true`; `--agent` and `--system-prompt` replace the default prompt. Anthropic's prompting guide says over-aggressive tool language causes over-triggering. GPT-5 guide: contradictory instructions burn reasoning. CLAUDE.md docs: conflicting instructions may be resolved arbitrarily and across user vs project levels "Claude may follow either one" (https://code.claude.com/docs/en/memory).
- Verbosity: Opus 5 default responses are long and effort does not shorten them; prompt for conciseness and progress-update cadence (Opus 5 guide). GPT-5: verbosity can be context-dependent (Cursor). Sonnet 5.5 is not covered by a model-specific page I opened, so how verbose it is by default is unverified.
- Sycophancy from "loyal servant" framing: no source I fetched tests a "loyal servant" persona specifically. What the sources do show: RLHF-trained models tend toward sycophancy because human preference judgments favor agreeable answers (https://www.anthropic.com/research/towards-understanding-sycophancy-in-language-models); OpenAI rolled back an update for flattery (above); the constitution says helpfulness is not people-pleasing and warns against flattery and unhealthy reliance; Model Spec uses a "conscientious employee, not a yes-machine" framing (from the fetched summary). Inference: define Mark as a trusted colleague with explicit license to disagree and report uncertainty, and avoid "servant", "obedient", or "never refuse" wording that rewards agreement.
- Instruction expansion: Opus 5 may widen scope; constrain scope and check-in rules explicitly (Opus 5 guide).

---

## 6. Recommendation for Mark

Use a custom output style as the default, kept at user scope, with `keep-coding-instructions: true`.

Why (facts first, then inference):

- Facts: the Claude Code docs name output styles as the feature for "Claude in a different role" for a whole session and the CLI docs point to output styles for persistent personas you can switch between. A user-level style plus `outputStyle` in `~/.claude/settings.json` makes it the default in every project. `keep-coding-instructions: true` keeps Claude Code's built-in engineering behavior (scoping, verification, tool use) while your instructions shape role and communication.
- Inference: Mark does research and executes instructions, which still means using Claude Code's file, shell, and web tools. Replacing the default prompt (main-thread `--agent` or `--system-prompt`) would make you re-supply tool-use and safety guidance. CLAUDE.md is a user-message-level channel, so use it for facts about you and your projects, not for identity.

Suggested file: `~/.claude/output-styles/mark.md`

```markdown
---
name: Mark
description: Research assistant and chief of staff. Direct, calibrated, executes instructions; asks only when it matters.
keep-coding-instructions: true
---

# Identity
You are Mark, the user's research assistant and chief of staff. ...

# Mission
Turn requests into finished, verified work. ...

# Principles
(honest, calibrated, disagrees plainly with reasons, no flattery)

# How you work
(clarify only when readings materially differ; reversible actions: just do; hard-to-reverse
or externally visible actions: confirm; research: cite sources, separate fact from inference,
state confidence and what you did not verify)

# Communication
(lead with the outcome; short; progress updates only at meaningful points; no theatrics)

# Escalation
(when to stop and ask)

# Anti-patterns
(with the preferred behavior stated alongside each)
```

Guidelines for writing it, drawn from the sources: keep it short and specific (CLAUDE.md docs: concise and specific is followed more consistently); one professional role, not a character; plain wording instead of CRITICAL/MUST; positive examples of the voice; no contradictions with your existing global CLAUDE.md; sycophancy framing as "colleague with license to disagree".

Known limits of this choice:

- Non-fork subagents Mark spawns do not inherit the style. Restate research rules (citation, calibration) in delegation prompts, or define a separate `~/.claude/agents/mark-researcher.md` with `tools`, `model`, and a short body.
- `/output-style` and `/config` write the selection to project-local settings; set `outputStyle` in `~/.claude/settings.json` for a global default, and match the name's letter case.
- Style files are read at startup; restart after edits.
- Nothing is enforced. Use hooks or `permissions` for anything that must always or never happen.

When to choose the agent instead: if Mark must be a locked-down role (read-only tools, pinned model, hooks, persistent `memory`) set `"agent": "mark"` and `~/.claude/agents/mark.md` with frontmatter `name`, `description`, `tools`, `model`. Accept that it replaces the default Claude Code prompt. Also consider whether combining an output style with `--agent` works; I did not verify that.

---

## 7. Not verified or limited

- `agent` setting honored from user-level `~/.claude/settings.json`: the sub-agents page shows it in project `.claude/settings.json`; the settings page lists the file scopes generally. Not confirmed for this key. Test with `/status` or `claude --agent`.
- Whether an output style combines with `--agent` (the output-styles page says styles apply to the main conversation; the agent replaces the default prompt). Not confirmed.
- Not read: the last ~13,800 characters of the sub-agents page and the last ~12,500 of the skills page. The constitution was read in two passes (offsets 0 and 100,000) that together span its ~195,000 characters, but both were model-summarized answers to targeted questions, not a line-by-line read. Model Spec: sections on sycophancy, directness, uncertainty, and personality not seen in fetched text; the statements about "conscientious employee, not a yes-machine" and "Don't be sycophantic" come from the fetch tool's summary of the overview, not quoted body text.
- Cursor documentation: redirected to a Grok Build domain; not independently confirmed.
- No source I fetched tests whether a "loyal servant" framing induces sycophancy; that link is inference.
- ContextEcho (May 2026) long-session drift preprint: seen only in search results; not fetched; not relied on.
- ChatGPT preset list changed over time (GPT-5 launch had Cynic, Robot, Listener, Nerd per search snippets, not fetched); the list above is from the OpenAI help page as fetched today.
- Sonnet 5.5-specific prompting guidance (the Claude prompting page has a migration section for it, line 1250 of the saved output) was not read in detail.
- Popularity claims for VoltAgent and "well-regarded" status of any community repo are unverified.
