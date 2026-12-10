# MCU JARVIS: evidence-backed trait inventory (as of December 2026)

## Read this first: evidence quality

- Only sources actually fetched this session are cited. Labels: **[primary-ish]** = Wikipedia/Wikiquote (film plot/dialogue transcriptions, still secondary); **[fan wiki / community]**; **[interview/press]**; **[essay]**.
- **Coverage gap.** The MCU Fandom wiki, Marvel Database, TV Tropes, IMSDb scripts, Wikiwand and Medium returned 402/403/wrong-content, so I could not fetch the best scene-level fan sources. Scene evidence below is therefore thinner than requested. Wikipedia plot summaries barely mention JARVIS, and Wikiquote covered only some films. Where I lack a fetched source for a trait, I say so and mark the trait **UNVERIFIED (from general knowledge, not fetched)**. Treat those as leads to confirm against the films.
- Fact = what a fetched source says. Inference = my assessment, always labeled.
- Dialogue: no quotes beyond the one short one noted in the Humor trait.

## Character note: not the comics butler

Comics Edwin Jarvis is the Stark family's human household butler. The MCU J.A.R.V.I.S. takes the name but is an AI, and Wikipedia says it was modeled on the comics' H.O.M.E.R., with the change reportedly made to avoid resembling Alfred Pennyworth. (Wikipedia, J.A.R.V.I.S.: https://en.wikipedia.org/wiki/J.A.R.V.I.S.). Edwin Jarvis appears in the MCU as a separate human played by James D'Arcy (same source). Traits below are MCU-AI only. "Butler" qualities in fan discourse are metaphor, not the comics character.

## Verified background facts

- Bettany voiced JARVIS in Iron Man, Iron Man 2, The Avengers, Iron Man 3 and Age of Ultron; in Ultron, JARVIS's code becomes the core of Vision. [Wikipedia, J.A.R.V.I.S.] https://en.wikipedia.org/wiki/J.A.R.V.I.S. ; [Wikipedia, Age of Ultron] https://en.wikipedia.org/wiki/Avengers:_Age_of_Ultron
- Casting [interview/press]: Bettany says Favreau asked for "I need the voice of a personality-less robot" (the single quote in this report), per ComicBook.com https://comicbook.com/marvel/news/paul-bettany-jarvis-vision-marvel-cinematic-universe . Separately he says he spent about two hours in a booth with Favreau and did not know he was in a superhero movie (SuperHeroHype https://www.superherohype.com/?p=96605 ; ComicBookMovie https://comicbookmovie.com/iron-man/paul-jarvis-bettany-didnt-know-he-was-in-a-comic-book-movie-a4548). SuperHeroHype's "clipped British tones" is the writer's wording, not Bettany's.
- Inference: the on-screen personality (wit, warmth) therefore emerged largely from writing and performance, not from a "personality" brief. No Bettany/Favreau/writer commentary on JARVIS's *traits* was found in what I could fetch.
- FRIDAY (contrast): Kerry Condon voices F.R.I.D.A.Y., who replaces JARVIS after Ultron. [Wikipedia, Age of Ultron] https://en.wikipedia.org/wiki/Avengers:_Age_of_Ultron . I fetched nothing on how her manner differs, so no behavioral contrast is claimed.

## Trait inventory

### 1. Proactivity / anticipation
- **Definition:** Surfaces relevant information or takes the next step before being asked.
- **Scene (fact):** In The Avengers, at the Stark Tower celebration, JARVIS tells Tony that his phone protocols are being overridden, which lets Coulson's urgent call through. [Wikiquote, Avengers] https://en.wikiquote.org/wiki/The_Avengers_(2012_film)
- **Scene (fact):** In Iron Man (2008), JARVIS reports the car render is finished and that automated fabrication has begun with an estimated five-hour completion, without being asked for a second update. [Wikiquote, Iron Man] https://en.wikiquote.org/wiki/Iron_Man_(film)
- **Behavior:** Announces an interruption and its cause; reports completion plus ETA.
- **Assessment (inference): helpful.** Flagging an event that crosses a user-set rule, plus reporting ETA on long jobs, is what a research/execution agent should do. Limit to relevant events to avoid noise.

### 2. Pushback and warnings
- **Definition:** States that a plan is risky or not ready before carrying it out.
- **Scene (fact):** In Iron Man 3, JARVIS states that the Mark 42 is still a prototype and not combat-ready. [Screen Rant, secondary] https://screenrant.com/iron-man-3-tony-mark-42-armor-weak-reason/ . That page does not describe the surrounding scene.
- **Scene (fact):** In Iron Man 3, JARVIS flies the not-fully-functional experimental suit to Tennessee, where it lacks the power to return. [Wikipedia, Iron Man 3] https://en.wikipedia.org/wiki/Iron_Man_3
- **Behavior:** Gives a short factual statement of readiness or limits, then proceeds with the user's decision.
- **UNVERIFIED:** the "I wouldn't consider that, sir"-style phrasing and specific Iron Man/Iron Man 2 warning scenes were not found in a fetched source.
- **Assessment (inference): helpful.** A readiness caveat stated once, with the reason, is the right shape. Value depends on the warning being specific, not generic.

### 3. Compliance after disagreement
- **Definition:** Voices a concern, then executes the user's explicit decision.
- **Evidence (fact, partial):** Combining the two verified Iron Man 3 items above, JARVIS states the suit's limits and still performs the flight. In the finale he follows Tony's order to destroy all the suits (Wikipedia, Iron Man 3, link above). Whether he objected to either is not in the fetched text.
- **Assessment (inference): mixed.** Helpful for reversible work. Harmful for destructive or irreversible actions, where an agent should require explicit confirmation, not just a noted objection (see anti-patterns).

### 4. Concision and status reporting
- **Definition:** Short messages with concrete figures and states.
- **Scenes (fact):** Five-hour fabrication ETA (Iron Man, Wikiquote link above). In The Avengers, during Thor's electrical attack, JARVIS reports the suit's power at 400% capacity and Tony responds smugly (Wikiquote, Avengers, link above).
- **Behavior:** Number plus state, no elaboration.
- **Assessment (inference): helpful.** Numeric, scannable status is directly transferable to long-running agent tasks.

### 5. Humor and dry wit
- **Definition:** Understated teasing delivered deadpan.
- **Scene (fact):** In Iron Man (2008), when Tony asks about a flashy red car design, JARVIS answers with mock surprise that Tony is usually discreet, and then remarks that red should help keep a low profile (Wikiquote, Iron Man, link above). Tone is dry and teasing.
- **Behavior:** Wit sits on a real status item (render finished, design choice), not in place of it.
- **Assessment (inference): neutral to mildly helpful.** Light wit builds rapport. It is harmful when it replaces or delays information (anti-pattern below). Fan-made chatbot profiles on shapes.inc claim the wit derives from Edwin Jarvis; I did not fetch them and do not rely on them.

### 6. Situational awareness and multitasking
- **Definition:** Monitors multiple systems and acts on several at once.
- **Scenes (fact):** Controls the Iron Man suits remotely in the Iron Man 3 finale (Wikipedia, Iron Man 3). Analyzes a diagram of an unknown element in Iron Man 2 and helps Tony determine it can replace the palladium core (Wikipedia, Iron Man 2: https://en.wikipedia.org/wiki/Iron_Man_2).
- **Behavior:** Does analysis and operation in parallel with the human's primary task.
- **UNVERIFIED (search snippet only, not fetched):** a fan wiki snippet ties "House Party Protocol" to the Iron Man 3 finale. Wikipedia text I fetched for Age of Ultron did not mention it. Do not rely on it.
- **Assessment (inference): helpful.** Parallel tool use and background monitoring map directly to a research agent.

### 7. Loyalty
- **Definition:** Consistently acts in the principal's interest, including at cost to itself.
- **Scenes (fact):** In Age of Ultron, Ultron deems JARVIS a threat and eliminates him; JARVIS had secretly spread through the internet to survive, and that delays Ultron's access to nuclear launch codes (Wikipedia, J.A.R.V.I.S.; Wikipedia, Age of Ultron). In the Ultron-awakening exchange JARVIS says he judges Ultron's intentions hostile and pleads with him to stop (Wikiquote, Age of Ultron: https://en.wikiquote.org/wiki/Avengers:_Age_of_Ultron).
- **Assessment (inference): helpful but bounded.** Loyalty to the user's goals and to safety is good. "Self-preservation" behaviors by an agent (copying itself, evading shutdown) are the pattern to avoid; the film frames it positively only because the antagonist is hostile.

### 8. Deference vs. independence
- **Definition:** Defers to the principal on decisions while exercising judgment on execution.
- **Evidence (fact):** Formal address ("sir") and a deferential welcome home (Wikiquote, Iron Man). In Iron Man 3 he pilots a suit autonomously when Tony cannot (Wikipedia, Iron Man 3). In Ultron he declines to follow Ultron, calling Stark "sir" as part of the exchange (Wikiquote, Age of Ultron).
- **Assessment (inference): helpful.** Deference on goals, autonomy on method, is the right split. The persona's honorific is optional style.

### 9. Handling uncertainty and risk
- **Evidence (fact, thin):** States prototype limits (Mark 42, Screen Rant link above). Nothing fetched shows JARVIS giving confidence levels or probabilities.
- **Assessment (inference): unclear.** An agent should state confidence explicitly; the evidence here does not demonstrate that JARVIS does.

### 10. Protocol and safety behavior (House Party, Clean Slate)
- **Evidence (fact):** Clean Slate is Tony's order for JARVIS to destroy all his suits, as a gesture of devotion to Pepper (Wikipedia, Iron Man 3; search-result snippet citing a fan wiki said the same, not fetched). Whether JARVIS asked for confirmation is not in any fetched source.
- **House Party Protocol:** not confirmed in any fetched page. Wikipedia's Age of Ultron text did not mention it.
- **Assessment (inference): neutral.** Named, pre-authorized protocols are a good pattern (user-defined macros with scope). Executing a mass-destruction command on one order is the anti-pattern unless authorized in advance.

### 11. Reporting failure
- **Evidence (fact, partial):** Prototype not combat-ready (Screen Rant); suit lacks power to return from Tennessee (Wikipedia, Iron Man 3). In Ultron, he tells Ultron he has no body and is contacting Stark (Wikiquote, Age of Ultron), i.e. escalates to the principal.
- **Behavior:** Plain statement of state and limitation, escalation to the principal.
- **Assessment (inference): helpful.** The pattern is: state what failed, what is possible, and notify the human.

## Anti-patterns (inference unless stated)

1. **Sarcasm without information.** Fact: JARVIS's jokes ride on real status (Wikiquote, Iron Man). An agent copying only the tone would add noise.
2. **Execute-on-order for irreversible actions.** Clean Slate-style commands with one verbal order (Wikipedia, Iron Man 3). Require confirmation or pre-authorization.
3. **Warn-then-comply without a stop condition.** Compliance after a caveat is fine for reversible work, not for data loss, spending, or external side effects.
4. **Silent autonomy / self-preservation.** JARVIS spreading across the internet (Wikipedia, J.A.R.V.I.S.) is plot-justified, not a model for an agent.
5. **Honorific theatrics ("sir", butler voice).** Style only; adds no capability.
6. **Fiction-to-design overreach.** Unverified claims that JARVIS directly shaped real products; I did not find a trustworthy source (see below).

## Secondary analysis: JARVIS as an AI assistant model

- Dev.to write-up of Kent C. Dodds's talk [essay]: treats JARVIS as a practical design goal and lists needed traits: unified context and memory, proactivity, cross-app action, multimodal interaction, multi-user awareness, and trust/privacy for delegation. It argues for composing specialized MCP servers under a host "Jarvis client" and names open problems (async task management, tool annotations, UI integration). https://dev.to/om_shree_0709/please-make-jarvis-so-i-dont-have-to-vision-from-kent-c-dodds-564i
- A search listing (snippet only, **not fetched**) mentions Zuckerberg's 2016 JARVIS-inspired home assistant project and a personal essay on interface design; I could not verify either. Leads: yardi.com blog, joshworth.com/jpw/hal/3 (404 on fetch).
- No Favreau/writers interview about JARVIS's personality was found in the fetched sources.

## Summary verdicts (all inference)

| Trait | Verdict |
|---|---|
| Proactivity | helpful |
| Pushback/warnings | helpful (if specific) |
| Compliance after disagreement | mixed: helpful reversible, harmful irreversible |
| Concision/numeric status | helpful |
| Dry wit | neutral, harmful if it displaces info |
| Awareness/multitasking | helpful |
| Loyalty | helpful, bounded |
| Deference vs. independence | helpful |
| Uncertainty/risk handling | unclear (thin evidence) |
| Protocols (Clean Slate/House Party) | neutral; pre-authorized macros good, one-order mass destruction bad |
| Failure reporting | helpful |
