# Unslop Rationale

Reasoning and citations for every rule in `SKILL.md`. Keyed by stable Rule ID. `SKILL.md` stays terse; this file carries the why.

Primary source: `Wikipedia:Signs of AI writing` (WikiProject AI Cleanup), revision `1389877657`. Section shortcuts below are from that revision.

## Calibration note

These patterns are descriptive tells, not proof. A single match means nothing on its own; density and clustering are the signal. Judge the writing, not the checklist.

Tone preservation overrides mechanical scrubbing. If a rule would flatten a writer's voice, drop the rule for that passage. The rules describe what machine text drifts toward, and human writing legitimately lands on some of the same shapes.

## Rule 5: Vague attributions

**Summary:** Name the source or delete. Match the source count; no "several sources" for one citation, no "such as" before a complete list.

**Rationale:** Beyond unattributed authority ("experts believe"), models overgeneralize by inflating one or two sources into plural consensus, and by implying a list has unstated extra items. Both moves make a claim look better sourced than it is.

**Source:** § Vague attributions and overgeneralization of opinions (`WP:AIWEASEL`), rev. 1389877657.

**Caveats:** "Critics" and "observers" are fine when the count is real. Domain writing sometimes cites a body of work collectively; name the body.

## Rule 7: AI vocabulary

**Summary:** Cut the listed words. Cut pseudo-scientific padding when a plain word fits. Watch for clusters of the mid-2026 set rather than banning single uses.

**Rationale:** Corpus studies show these specific words spiked after 2022 and co-occur heavily, so a cluster reads as machine-generated even when each word is defensible. The overused lexicon shifts across model eras (GPT-4 → GPT-4o → GPT-5 → GPT-6) and varies by provider; Grok's output leans pseudo-scientific. Synonyms are not automatically tells, and literal or domain uses stay valid.

**Source:** § High density of "AI vocabulary" words (`WP:AIVOCAB` / `WP:AIWORDS` / `WP:AILEXICON`), rev. 1389877657. Underlying studies: Juzek & Ward (2025, ACL Findings; arXiv:2508.01930), Kobak et al. (2025, *Science Advances*), Reinhart et al. (2025, *PNAS*), Russell et al. (2025, ACL), Geng & Trotta (2025, ACL Findings), Huang et al. (2026, OpenReview), Kousha & Thelwall (2025, ISSI), Kriss (2025, *NYT*), *The Economist* (July 2026), Buchert (Sept 2026, *Intellectual Lead*).

**Caveats:** Wikipedia tags Buchert's GPT-6 word list `[unreliable source?]` as of December 2026; treat that list as a lead, not evidence. "Robust" and "valuable" are standard in statistics, engineering, and finance. "Highlight" is a literal verb in design and code review. The cluster note is deliberately soft: one mid-2026 word proves nothing.

## Rule 8: Basic copulatives

**Summary:** Say "is" or "has". Start definitions with "is", not "refers to".

**Rationale:** Models avoid simple copulas and open definitions with "[Topic] refers to..." as if writing a dictionary entry rather than describing the thing. The same avoidance produces "serves as", "stands as", and "boasts".

**Source:** § Avoidance of basic copulatives (`WP:AINOCOPULA` / `WP:AIREPRESENTS`) and § Leads treating Wikipedia lists or broad article titles as proper nouns, rev. 1389877657. Underlying studies: Geng & Trotta (2024, arXiv:2404.08627), Huang et al. (2026).

**Caveats:** "Refers to" is correct when the referent is genuinely a term rather than a thing. Legal and standards writing sometimes needs the distinction.

## Rule 9: Negative parallelism

**Summary:** No "not just X, but Y", "not X, but Y", "no X, no Y, just Z", or "Y rather than X". State what it is.

**Rationale:** Models lean on myth-busting contrastive frames. Absolute forms ("It's not X, it's Y") and reversed forms ("Y rather than X") are especially frequent in 2026 output, and both smuggle in the correction the sentence never earned.

**Source:** § Negative parallelisms, rev. 1389877657. Underlying studies: Robbins (2025), Russell et al. (2025, ACL), Merrill et al. (2025, *Washington Post*), Kriss (2025, *NYT*), *The Economist* (July 2026).

**Caveats:** A real correction with evidence behind it can use the form. The tell is the unearned reversal.

## Rule 25: Generic conclusions

**Summary:** No "Despite its [praise], X faces challenges... Despite these challenges, [optimism]" arcs. State specific plans or concrete risks.

**Rationale:** Structured drafts end on a rigid "Challenges and Future Prospects" pivot: praise, obstacles, vague optimism. The formula targets the shape, not the content.

**Source:** § Outline-like conclusions about challenges and future prospects (`WP:FACESCHALLENGES`), rev. 1389877657. Underlying study: Russell, Karpinska & Iyyer (2025, ACL).

**Caveats:** A real risk list with named risks and owners is fine. So is a genuine mixed assessment. The tell is the pivot that arrives on schedule and resolves into nothing.

## Rule 34: Direct relationships (new)

**Summary:** State the exact role or action. Cut "associated with", "connected to", "in connection with".

**Rationale:** Top-five October 2026 sign. Models replace direct facts ("was CEO of X", "taught at Y") with vague association wording, which reads as sourced while saying less.

**Source:** § Vague expression of connection or association (`WP:AICONNECT` / `WP:AIASSOCIATION`), rev. 1389877657.

**Caveats:** Epidemiology and network analysis use "associated with" as a term of art. Keep it there.

## Rule 35: No corrective framings (new)

**Summary:** Cut "should be treated as X rather than Y", "does not by itself establish", "should not be confused with". State what the evidence shows.

**Rationale:** Top-five October 2026 sign. Mid-2026 models (roughly GPT-5.6 onward) insert unsolicited epistemic disclaimers that tell the reader how to interpret a claim.

**Source:** § Hedging disclaimers about source availability and recommended usage (Mid-2026-present), rev. 1389877657. Underlying study: Druck, Paredes & Smith (2026, Graphite, "AI Tells").

**Caveats:** Method sections and safety notes need real caveats. The tell is the disclaimer attached to a claim that never needed one.

## Rule 36: No missing-info disclaimers (new)

**Summary:** Cut "while specific details are limited", "not widely documented", "maintains a low profile".

**Rationale:** RAG-enabled chatbots (2024-2025 onward) fill search gaps by asserting details are unavailable or private, which is usually speculation dressed as a finding.

**Source:** § Hedging disclaimers about source availability and recommended usage (2024-2025), rev. 1389877657.

**Caveats:** Archive and records writing sometimes must state a genuine gap. Say what is missing and why it matters, once.

## Rule 37: No significance inflation (new)

**Summary:** Cut "reflects broader trends", "sets the stage for", "marks a shift", "key turning point", "indelible mark", "deeply rooted", "forms part of the wider". Don't concede low importance only to inflate it in the next clause.

**Rationale:** Regression to the mean plus RLHF replaces specific detail with generic legacy statements, often paired with a throwaway hedge ("Though limited in scope, it contributes to the broader history of...").

**Source:** § Undue emphasis on significance, legacy, and broader trends (`WP:AILEGACY` / `WP:AITREND`), rev. 1389877657. Underlying studies: Belcher (2025, *Chronicle of Higher Education*), Sun et al. (2025, arXiv:2502.12150v2), Juzek & Ward (2025, ACL Findings).

**Caveats:** Significance is real sometimes. Show the mechanism that makes it matter instead of asserting the mattering.

## Rule 38: No "shaped discussions" claims (new)

**Summary:** Don't say a topic "shaped discussions", "generated debate", or "prompted broader reflection". Name who argued what, or delete it.

**Rationale:** Chatbots inflate minor subjects by placing them in vague public debate, frequently with a rule-of-three list attached.

**Source:** § Claims that a topic has influenced discussions about related topics (`WP:ITSHAPESDISCUSSIONS`), rev. 1389877657.

**Caveats:** Named, dated reception with real citations is fine.

## Rule 39: Facts over source metadata (new)

**Summary:** State the fact instead of describing the publication. Cut "independent coverage", "trade publications", "regional media", "featured in".

**Rationale:** Mid-2025 to mid-2026 models collapse notability justification into prose by cataloging source classifications instead of stating the underlying facts.

**Source:** § Undue emphasis on notability, attribution, and media coverage (`WP:OVERATTRIBUTION` / `WP:AIATTR`), rev. 1389877657.

**Caveats:** Media studies and bibliometrics need the classification. So does a passage whose actual subject is coverage.

## Rule 40: No primary-source framing (new)

**Summary:** State what happened without crediting the record. Cut "his CV records", "databases identify", "filings list", "is listed in".

**Rationale:** Top-five October 2026 sign. Models over-stress how primary or tertiary records "identify" or "list" basic facts, in stilted phrasing that foregrounds the lookup.

**Source:** § Undue emphasis on identification by primary or tertiary sources (`WP:AIDENTIFY` / `WP:AIIDENTIFY`), rev. 1389877657.

**Caveats:** Provenance matters in archival, legal, and genealogical writing. Cite the record there.

## Rule 41: No online-presence filler (new)

**Summary:** Cut "maintains an active digital presence" and "social media presence". Name the platform or activity only if it adds a real fact.

**Rationale:** Idiosyncratic post-2024 filler in bios and organization profiles that carries no information.

**Source:** § Undue emphasis on online presence, rev. 1389877657.

**Caveats:** A bio whose subject is a public account should name the account.

## Rule 42: No "X and Y" filler headings (new)

**Summary:** Use a single concrete noun for a heading when possible. Avoid "Awards and recognition" and similar paired headings.

**Rationale:** Paired "X and Y" headers, especially "Awards and recognition", appear far more often in model outlines than in human writing.

**Source:** § "Awards and recognition" section, rev. 1389877657.

**Caveats:** Some pairs are genuinely one concept ("Research and development"). The tell is the reflexive pairing.

## Resolved calibration decisions

Both items were open, and both are now applied. The options are kept below so the reasoning stays auditable.

### 1. Late-2026 punctuation uniformity vs. the strict dash ban (Rule 13)

As of September 2026, newer models increasingly suppress em dashes entirely and collapse into flat period-and-comma punctuation with rigid 8-20 word sentences. That uniformity is itself becoming a tell. The old Rule 13 banned dashes and parentheses outright, which pushed writing toward the flat shape.

Sources: § Overuse of em dashes and § AI vocabulary, rev. 1389877657; Edwards (2025, *Ars Technica*), *The Economist* (July 2026), Buchert (Sept 2026), the last flagged `[unreliable source?]`.

Options considered:
- **A. Keep Rule 13 strict.** No dashes, no parentheses. Accept flatter rhythm; lean on Rules 28 and 30 for variation.
- **B. Add a sentence-rhythm rule.** Keep the dash ban but allow semicolons and occasional parentheses, and require varied sentence length.

**Chosen: B.** Rule 13 now bans dashes only and names the semicolon as a legal substitute. New Rule 43 requires varied sentence length and permits semicolons and occasional parentheses. The dash ban is the strongest single tell and stays absolute; the flatness it was producing is now covered.

### 2. Human syntax baseline vs. Rules 23 and 24

Empirical comparisons show human writers naturally use plain verbs ("wrote", "used", "moved"), simple `is`/`has`, occasional qualifiers ("very", "perhaps", "tends to"), and occasional idiomatic wordiness ("in order to", "as a result of", "the fact that"). The old Rule 23 cut the wordiness wholesale and Rule 24 caps hedging at one "may", which together sanded off a personal voice.

Sources: § Signs of human writing, Syntax subsection, rev. 1389877657; Geng & Trotta (2024), Reinhart et al. (2025).

Options considered:
- **A. Keep Rules 23 and 24 as they are.** Tighter default, some voice loss.
- **B. Soften Rule 24** to allow a natural qualifier or two per piece.
- **C. Soften Rule 23** to cut only the empty openers, keeping "as a result of" and "the fact that" where they read naturally.

**Chosen: C.** Rule 23 now targets empty openers only and explicitly keeps "as a result of" and "the fact that". Rule 24 is unchanged, because the one-hedge cap is what suppresses the mid-2026 disclaimer flood that Rules 35 and 36 also target, and loosening it would fight them.

## Rule 13: Punctuation

**Summary:** No em dashes, en dashes, or hyphens used as dashes. Use a period, a comma, or a semicolon.

**Rationale:** The dash is the most reliable single machine tell, so the ban stays absolute. The parenthetical ban was removed because it forced flat two-clause sentences, and flatness is now its own tell.

**Source:** § Overuse of em dashes, rev. 1389877657; Edwards (2025, *Ars Technica*), *The Economist* (July 2026).

**Caveats:** A hyphen in a compound modifier ("well-known", "8-20 word") is a hyphen, not a dash, and stays.

## Rule 23: Filler

**Summary:** Cut empty openers. Delete "it is important to note that". "In order to" becomes "to". Keep "as a result of" and "the fact that" where they read naturally.

**Rationale:** Empty openers add nothing, but "as a result of" and "the fact that" are how people actually write, and cutting them produces the over-tidy voice the rules are meant to avoid.

**Source:** § Signs of human writing, Syntax subsection, rev. 1389877657; Geng & Trotta (2024).

**Caveats:** "In order to" still becomes "to" because the shorter form is the plain one, not because the longer form is inhuman.

## Rule 43: Sentence rhythm (new)

**Summary:** Vary sentence length. Don't let every sentence sit in the same 8 to 20 word band. A semicolon or an occasional parenthesis is fine.

**Rationale:** Uniform mid-length sentences are the late-2026 signature. Models that suppress dashes collapse into a narrow length band, and the regularity reads as machine even when no single sentence is wrong.

**Source:** § Overuse of em dashes and § AI vocabulary, rev. 1389877657; Edwards (2025, *Ars Technica*), *The Economist* (July 2026), Buchert (Sept 2026), flagged `[unreliable source?]`.

**Caveats:** Deliberately uniform prose is a style choice in some house guides. The rule targets unvaried rhythm, not long or short sentences as such.

## Audit notes

- Rule IDs verified against `SKILL.md` before editing. The pre-existing gaps at 1, 2, 4, 6, and 21 were left as gaps; new rules start at 34.
- No skill in `~/.agents/skills`, `~/.pi/agent`, or `C:\code\workbench` cites an `unslop` rule ID. References are to the skill as a whole (`ship-it`, `poteto-mode`, `technical-writing`, `teach`, `recall`, `show-me-your-work`, `blast-radius`, `automate-me`, `poteto-help`).
- `~/.agents/skills/unslop` is a pi-farm link into the pstack submodule at `C:\code\workbench\skills\pstack\plugins\pstack\skills\unslop`, so the fork and the submodule copy are one file. The installed Antigravity plugin copy under `~/.t3/userdata/providers/antigravity/*/config/plugins/t3-pstack/skills/unslop` is a real copy and was synced to match, LF endings.
