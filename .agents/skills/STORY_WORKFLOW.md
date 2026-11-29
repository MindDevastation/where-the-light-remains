# Narrative skill workflow for Where the Light Remains

These skills are project-local instructions, not automatically executing software.

1. **Creative Ideation** (`creative-ideation`) - optional divergent concepts before drafting. Generates alternatives only.
2. **Game Narrative Director** (`game-narrative-director`) - builds coherent interactive story proposals from approved canon and selected concepts.
3. **Developmental Editor** (`developmental-editor`) - independent structural review **after each complete narrative draft**. Reports prioritized problems and repair options.
4. **Game Narrative Director** - revises proposals based on accepted review findings.
5. **Owner approval** - required before updating canonical story files or implementing scene changes.

Always consult `docs/design/PROJECT_BIBLE_INDEX.md` and respect its precedence. Current first-person format, five wings, three memories and one canonical ending are not to be silently replaced.

## Upstream framework
AlterLab GameForge: https://github.com/AlterLab-IEU/AlterLab_GameForge

The full upstream framework is a Claude Code plugin with its own commands, agents, hooks, dependencies and templates. It is **not** installed by these project-local files. To use it in Claude Code, install the upstream plugin separately and inspect the effects of `game-start` before applying it to this existing Godot project. Do not run bootstrap commands that overwrite canonical project files, LFS configuration, engine settings or existing production checkpoints.

For a full vendored copy in Git, first review upstream LICENSE and security-sensitive hooks, then import a pinned upstream commit into a separate vendor directory through a checked-out Git environment. Do not describe the current partial adaptation as the complete framework.

## Poetry and hidden acrostic workflow (narrative reboot)
For archival verses and the final confession structure, after narrative outline and before owner approval:
1. Game Narrative Director supplies verse-by-verse world function and spoiler constraints.
2. Russian Poetry Master (adapted from serejaris/kimi-skills poetry methodology) writes 2-3 competing versions and performs form, sound, literary and acrostic review.
3. Developmental Editor checks continuity, naturalness of inventor voice and delayed reveal.
4. Game Narrative Director places approved couplets in ten world fragments and the final archival entry.
5. Owner approves the exact canonical poem before in-engine implementation.
Do not treat the earlier draft couplets as approved final verse. Verify exactly twenty lines and the initials of odd-numbered lines equal ЯЛЮБЛЮТЕБЯ.

## Elyora visual-first implementation handoff
For new production work: (1) `elyora-production-integrator` inventories actual legacy assets and implementation; (2) `game-art-director` plus `elyora-concept-art` lock zone and asset views; (3) `blender-game-asset-pipeline` creates editable sources and verified GLB; (4) `godot-third-person-exploration` prototypes the camera; (5) `godot-gtx1060-visual-performance` benchmarks real gameplay; (6) `game-qa-lead` validates regression and accessibility. Cinematic production deferred. Prior first-person and old-story requirements are historical until the new migration is approved; do not change runtime scenes merely because this workflow exists.
