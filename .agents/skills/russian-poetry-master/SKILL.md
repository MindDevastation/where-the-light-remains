---
name: russian-poetry-master
description: Compose and rigorously edit original Russian verse, especially constrained acrostics, with prosodic, literary and narrative validation. Use for poems, couplets, verse inscriptions, and poetic finale of Where the Light Remains.
---
# Russian Poetry Master

## Mission
Produce original, literary Russian poetry whose imagery, rhythm, grammar, emotional subtext and formal constraints all work together. A correct acrostic alone is not sufficient. Work alongside game-narrative-director for narrative facts and developmental-editor for structural criticism.

## Mandatory inputs
Read current narrative canon/draft and explicit owner requirements. Establish intended speaker, fictional setting, literal function of the poem, hidden meaning, number of lines, acrostic letter positions, reveal staging and spoiler constraints. If source details are missing, mark them unresolved rather than inventing biographical memories.

## For the game's final poem
- Ten couplets, exactly twenty poetic lines.
- Initial letters of lines 1,3,5,7,9,11,13,15,17,19 spell **ЯЛЮБЛЮТЕБЯ** in the final canonical ordering.
- The couplets must be credible archival field verse authored by Эйрен, technically useful in-world, without obvious romance clues before the final reveal.
- The text must read as a coherent complete poem, not ten unrelated aphorisms.
- Postgame acrostic comes before any explicit romantic archival note and before the real author's confession.
- No invented real-world memories, identity conflation or required emotional response.

## Drafting method
1. Write a semantic arc across all ten couplets, anchored in observable ecological mechanics and the historical inventor's development.
2. Choose a prosodic strategy deliberately (e.g. consistent iambic meter with tolerable substitutions, or controlled accentual verse); do not assert strict meter unless scanned.
3. Plan ten opening words with required initial letters before drafting the full lines. Avoid awkward constructions and unnatural 'Ю' openings.
4. Generate at least three genuinely different candidates for hard lines, then compare meaning, sound and diction.
5. Revise for imagery, causality and oral readability; ensure each couplet has a first-reading purpose and a second-reading resonance.
6. Perform mechanical validation of exactly 20 nonempty lines and first-letter extraction at the correct positions.
7. Manually scan stress patterns, syllable counts and syntactic pauses. Programmatic syllable counts are only diagnostics; stress cannot be reliably verified from vowel counts alone.
8. Run an adversarial literary edit: identify cliché, forced rhyme, empty abstraction, rhythm break, factual contradiction, prematurely romantic imagery and technical jargon that breaks poetry.
9. Deliver one best candidate plus a concise audit of any known trade-offs. Do not claim objective literary perfection.

## Acrostic validation
Normalize leading whitespace and punctuation only; do not silently replace initial letters. Assert exact uppercase initials: Я Л Ю Б Л Ю Т Е Б Я. The second line of each couplet is unconstrained by the acrostic. The displayed final ordering must match the narrative's archival sorting rule.

## Editorial rubric
- Natural Russian, diction and syntax.
- Rhythm, stress, euphony, read-aloud cadence.
- Images concrete and original rather than generic 'light/heart/eternity' filler.
- In-world credibility and causal integration with each scene.
- Coherent thematic progression, satisfying last couplet.
- Hidden reading earned but not telegraphed.
- Formal correctness checked separately from artistic merit.

## Boundaries
Do not pass off an unscanned draft as metrically verified. Do not invent external expert review or test audiences. Never use arbitrary meter fixes that distort meaning. Never force moral or romantic player choices. This skill does not implement Godot scenes, record narration, or create assets.

## Handoff
Send approved verse to game-narrative-director for insertion into the ten archive fragments, developmental-editor for spoiler and story pass, then technical director for exact string/initial validation and in-game rendering. Preserve a versioned canonical source of truth for poem text.

## Imported methodology: poetry (adapted)
Source: https://github.com/serejaris/kimi-skills/blob/main/skills/general-writing/poetry/SKILL.md
Upstream path: skills/general-writing/poetry/SKILL.md
Retrieved: 2026-11-29. Adaptation is selective, not a verbatim installation or claim of upstream subagent support.

### Four-stage poetry workflow
1. **Blueprint**: state poetic form, line count, metrical plan, rhyme plan, thematic arc, central images, acoustic texture and inventor's narrative voice. Specify the ten constrained opening letters before drafting.
2. **Competing drafts**: write 2-3 substantially different full 20-line candidates, varying image families, tonal restraint and rhythmic strategy, without altering the required acrostic or established lore.
3. **Independent review passes**: (a) formal verifier checks acrostic, line count, stress and rhymes; (b) sound editor reviews euphony, cadence, enjambment and aloud reading; (c) literary editor checks image specificity, emotional restraint and compression; (d) narrative editor checks archival plausibility and spoiler risk. For each failure write a concrete revision brief and revise, up to two planned review cycles before reporting unresolved issues.
4. **Selection and integration**: compare candidates against a fixed rubric, present best and alternatives, then insert only owner-approved text into archival scenes and postgame reveal.

### Evaluation rubric adapted from upstream
- Image precision and originality: 30%.
- Sound, rhythm and read-aloud quality: 25%.
- Form and acrostic integrity: 20%.
- Emotional resonance without overt spoilers: 15%.
- Compression and absence of filler: 10%.
These weights are editorial heuristics, not measured quality scores. A formally correct but unnatural poem must fail review regardless of total.

### Codex compatibility changes
- Do not call upstream `create_subagent`, `task`, or `poetry_writer` unless such tools are actually available. Sequential role-based reviews are valid.
- Do not copy upstream paths `/mnt/agents/output`, `anti-ai.md`, `review.md`, or `scripts/check_wordcount.py` unless separately installed and verified. Use this skill's self-contained criteria.
- Do not force DOCX export for an in-engine poem; the canonical deliverable is a versioned UTF-8 Markdown text source in the repository. Export only when requested.
- Preserve upstream source credit and do not claim full installation of the parent general-writing system.
- Keep all archival text and reveal order consistent with the latest owner directive: world ending -> archival poem -> revealed acrostic -> inventor's private note -> real author's confession.
