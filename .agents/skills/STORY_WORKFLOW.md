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
