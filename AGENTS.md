# Codex project instructions - Where the Light Remains

## Scope
This is an existing Godot 4.7.2 game. Codex is the development agent. Do not run Claude Code plugin installation, hooks or bootstrap commands in this repository.

## Canon and recovery
Before modifying story or implementation, read `README.md`, `docs/design/PROJECT_BIBLE_INDEX.md`, its authoritative documents in precedence order, and `docs/production/WORK_RECOVERY.md`. Distinguish approved canon, implemented work and proposals. Preserve newer remote checkpoints and existing saves, Git LFS assets and production gates.

## Skills
Project-local Codex skills live under `.agents/skills/<skill-name>/SKILL.md`. Read a skill's file when the user request matches its scope:
- `creative-ideation`: divergent original story concepts and alternatives.
- `game-narrative-director`: design and integrate narrative proposals with puzzles, world and emotional arc.
- `developmental-editor`: independent structural review after a narrative draft, before canon approval.
- `russian-poetry-master`: specialized Russian verse, formal acrostic verification and poetic revision; incorporates an adapted upstream poetry workflow from serejaris/kimi-skills.

Follow `.agents/skills/STORY_WORKFLOW.md`. These are adapted skill instructions, not automatically launched subagents. Owner has authorized a full narrative-first reboot on this feature branch (2026-11-29). Old canon is historical reference, not a creative constraint. Keep new story drafts in docs/narrative/reboot/ until a new narrative direction is selected; preserve previous files and implementation until a reviewed migration plan.

## Upstream GameForge
https://github.com/AlterLab-IEU/AlterLab_GameForge is a source of techniques, not a directly compatible Codex plugin. Do not execute its Claude-specific commands, hooks, or project initialization. Future full import must pin an upstream revision, inspect licenses and hooks, and adapt skills selectively without overwriting this project's instructions.

## Delivery
Report changed paths, checks actually performed, branch and commit. Never claim tests or installations that did not occur.

## Additional Codex development skills
Read matching files in `.agents/skills/`: `game-creative-director`, `game-designer`, `game-art-director`, `game-audio-director`, `game-technical-director`, and `game-qa-lead`. They are project-local Codex adaptations, not a complete imported GameForge framework. For reboot decisions read `docs/narrative/reboot/REBOOT_CHARTER_v0.1.md` and `STORY_DIRECTIONS_v0.1.md`.

## Elyora visual-first production skills (owner direction 2026-11-29)
New world story replaces legacy Archive narrative as the creative target; old runtime remains intact until reviewed migration. Target camera is third-person exploration with close inspection mode. Engine remains Godot 4; Blender is the source DCC. GTX 1060 at 1080p High/60 is an unverified performance goal. Cinematic animatics, voice recording and soundtrack production are deferred.

Use these project-local skills, as relevant:
- `elyora-concept-art`: approved multi-view designs and concept-to-model handoff.
- `blender-game-asset-pipeline`: modeling, UV/PBR, rig, LOD, GLB and Godot acceptance.
- `godot-third-person-exploration`: camera/controller and inspection prototype.
- `godot-gtx1060-visual-performance`: scene profiling and quality gates.
- `elyora-production-integrator`: safe legacy reuse, state migration and implementation planning.

These are authored local workflows, not downloaded software packages or proof of Blender/Godot runtime installation. Do not silently change approved poem or overwrite historical code.

## Independent critical game direction
Use `elyora-game-director` for cross-discipline reviews, visual milestone acceptance and stop/go decisions. It is intentionally skeptical and must use observed evidence, including NOT TESTED, rather than automatically approving work. GitHub candidate audit: `docs/production/GITHUB_SKILLS_AUDIT_2026-11-29.md`. Third-party libraries are research candidates, not installed executable frameworks; do not run external installers/hooks without inspection.


## Candidate technical source workflows (2026-12-19)

For the following matching tasks, read the named project-local candidate skill and [mandatory source access](.agents/skills/MANDATORY_SOURCE_ACCESS.md) first:
- `godot-mesh-optimization`: geometry/glTF and LOD.
- `godot-terrain3d-worldbuilding`: terrain and vegetation.
- `godot-jolt-physics`: physics and collisions.
- `godot-effekseer-vfx`: effects and particles.
- `godot-navigation`: navigation and NPC routing.
- `godot-voxel-terrain`: reserve; only after a justified requirement.

All six are instruction files with pinned references, not installed engine plugins or validated runtime capabilities. Fail closed on inaccessible mapped source; no third-party installation or runtime change is authorized by this documentation. [Research index](docs/production/ELYORA_RESEARCH_INDEX.md) distinguishes historical evidence and pending work. The repository's current project name is Elyora; the historic slug is retained.
