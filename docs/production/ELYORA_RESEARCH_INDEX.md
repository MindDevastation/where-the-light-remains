# Elyora - research and skill index

Reconciled 2026-12-19. Current project name: **Elyora** (historical GitHub repository: `MindDevastation/where-the-light-remains`). These are research and project-local instruction materials, not proof of dependency installation or production readiness.

## Project baseline

- Creative direction: [reboot charter](../narrative/reboot/REBOOT_CHARTER_v0.1.md) and [owner direction](../narrative/reboot/OWNER_DIRECTION_2026-11-29.md).
- Godot 4 + Blender, third-person exploration and visual-first production per [AGENTS.md](../../AGENTS.md); GTX 1060 / 1080p High / 60 FPS remains untested. Historical first-person Archive implementation and recovery evidence are preserved.
- [Prior GitHub skill audit, 2026-11-29](GITHUB_SKILLS_AUDIT_2026-11-29.md).
- [Vendor and token optimization intake plan](../../third_party/skills_vendor/IMPORT_PLAN.md).
- [Deferred local task](ELYORA_ABOS_WORK_TASK_20261209.md). Source review, local environment inventory, acceptance runs and runtime gate enforcement are not completed by this documentation integration.

## Candidate project-local technical skills

| Skill | Priority |
|---|---|
| [godot-mesh-optimization](../../.agents/skills/godot-mesh-optimization/SKILL.md) | P1 |
| [godot-terrain3d-worldbuilding](../../.agents/skills/godot-terrain3d-worldbuilding/SKILL.md) | P1 |
| [godot-jolt-physics](../../.agents/skills/godot-jolt-physics/SKILL.md) | P1 |
| [godot-effekseer-vfx](../../.agents/skills/godot-effekseer-vfx/SKILL.md) | P2 |
| [godot-navigation](../../.agents/skills/godot-navigation/SKILL.md) | P3 |
| [godot-voxel-terrain](../../.agents/skills/godot-voxel-terrain/SKILL.md) | Reserve |

Each package includes `SOURCES.json`, `SOURCE_LOCK.json`, `SOURCE_MAP.md` and a planned acceptance test. [Mandatory source access](../../.agents/skills/MANDATORY_SOURCE_ACCESS.md) applies at each activation; it is procedural, not automated enforcement. No plugin or upstream code is executed by this integration.

## GitHub references

These references were recorded in earlier research. They are not a fresh upstream version or license audit; exact source locks for the six skills are in their packages. 
### Game studio and authoring workflows
- [AlterLab-IEU/AlterLab_GameForge](https://github.com/AlterLab-IEU/AlterLab_GameForge): director roles, production reviews; Claude-specific hooks not authorized.
- [hbilal9/godot-ai-skills](https://github.com/hbilal9/godot-ai-skills): Godot specialists, graphics/gameplay/QA; version and provider compatibility pending.
- [bgrenat/godot-game-dev-studio](https://github.com/bgrenat/godot-game-dev-studio): focused Godot workflow candidates.
- [scenario-labs/skills](https://github.com/scenario-labs/skills): Blender, art and Godot workflow candidates; external providers not assumed.
- [setcodes/gamedev-skills](https://github.com/setcodes/gamedev-skills): compact game design, Godot, Blender workflows.
- [pbzona/godot-skills](https://github.com/pbzona/godot-skills): game mechanics, UI, navigation and systems.
- [Skyrant/gamedev-agent-skills](https://github.com/Skyrant/gamedev-agent-skills): broad agent skill catalog; avoid overlapping roles.

### Game technology references
- [zeux/meshoptimizer](https://github.com/zeux/meshoptimizer): mesh/LOD comparison; native import first.
- [jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics): prefer built-in engine backend.
- [TokisanGames/Terrain3D](https://github.com/TokisanGames/Terrain3D): isolated terrain experiment.
- [effekseer/Effekseer](https://github.com/effekseer/Effekseer): VFX tool reference.
- [effekseer/EffekseerForGodot4](https://github.com/effekseer/EffekseerForGodot4): compatible stable plugin only, if approved.
- [recastnavigation/recastnavigation](https://github.com/recastnavigation/recastnavigation): prefer native navigation.
- [Zylann/godot_voxel](https://github.com/Zylann/godot_voxel): reserve if gameplay needs editable volumes.
- [godotengine/godot](https://github.com/godotengine/godot): engine reference.
- [godotengine/godot-docs](https://github.com/godotengine/godot-docs): version-specific reference.

### Code-to-video research (deferred for Elyora)
- [sarpstar/cinecode](https://github.com/sarpstar/cinecode): candidate pilot, no confirmed local render.
- [kiselas/every-frame-is-code](https://github.com/kiselas/every-frame-is-code): candidate pilot for time-indexed graphics.
- [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft): existing ABOS reference; compare pins before updating.
- [sub-level/marketing-videos](https://github.com/sub-level/marketing-videos): local workflow ideas; external services not authorized.
- [mylxsw/cinematic-video-skill](https://github.com/mylxsw/cinematic-video-skill): existing ABOS reference.
- [vibegameengine/video-motion-craft](https://github.com/vibegameengine/video-motion-craft): existing ABOS reference; overlaps Shotcraft.
- [berlinify/motion-lab](https://github.com/berlinify/motion-lab): research only; BLOCKED_LICENSE for code import.

## ABOS connection

ABOS maintains the [shared game-development Knowledge Library index](https://github.com/MindDevastation/autonomous-business-os/blob/main/knowledge/research/game-development/README.md) and the dated interactive capability atlas, including the video research waves and historical source evidence. It is an access-controlled companion repository, not a new runtime dependency of Elyora. No private research documents, credentials, raw media or personal notes are copied here. Candidate status and license/source gates remain unchanged.

## Verification boundary

The integration checked structure of the 32 files from the December source-skill branch, parsed 12 JSON files, matched each source to its pinned 40-character SHA and confirmed the accompanying source map. The token-intake branch is included as a plan. Godot, Blender, target GPU, full upstream licenses, local installations and actual source-gate enforcement are NOT TESTED during this documentation integration. Historical audio and LFS migration branches remain separate; no gameplay, assets, save schema or canonical narrative changes.
