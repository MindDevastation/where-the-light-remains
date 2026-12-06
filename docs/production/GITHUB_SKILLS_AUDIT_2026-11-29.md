# GitHub skill discovery and selection - 2026-11-29

Status: research and selective integration. No external installer, hooks, network scripts or executable code run. No third-party skill copied wholesale. This report is an evidence-based candidate shortlist, not a claim that every upstream tool was executed.

## Source libraries
1. https://github.com/scenario-labs/skills (MIT stated upstream): 15 Blender expert skills covering sculpt, retopo, UV/bake, materials, hair, rigging, animation, geometry nodes, hard surface, lighting, previs and engine export; plus scenario-storyboards, scenario-game-assets, scenario-textures, video and video assembly. Many generation workflows require Scenario MCP/provider connection, which is not assumed available. Expert Blender guidance targets 5.2; validate compatibility with installed Blender before using scripts.
2. https://github.com/bgrenat/godot-game-dev-studio : Godot 4.7+ master and focused skills. Large library; select only relevant domain skills after inspecting individual license, dependencies and code.
3. https://github.com/scenario-labs/skills/tree/main/skills/game-engines/godot : scenario-godot-3d-world, scenario-godot-animation and Godot expert workflow for 4.7.
4. https://github.com/AlterLab-IEU/AlterLab_GameForge : studio directors, game-design-review, prototype, playtest, sprint plan, scope check, QA and Godot specialist. Claude-specific bootstrap/hooks are NOT safe to execute blindly in this existing Codex/Godot repo. Existing project-local director adaptations are already present.
5. https://github.com/hbilal9/godot-ai-skills (MIT): godot-game-director, gameplay systems, graphics builder, UI, debug profiler, QA release. Targets Godot 4.6, so API/version-specific guidance requires checking against 4.7.2. Optional generators may require Tripo, Gemini or ElevenLabs keys; no paid APIs authorized.
6. https://github.com/setcodes/gamedev-skills (MIT stated): game-designer, godot-gamedev and blender-game-assets; compact alternative.
7. https://github.com/pbzona/godot-skills : 3D gameplay, architecture, UI, navigation, game mechanics and systems design.
8. https://github.com/Skyrant/gamedev-agent-skills : broad engine-agnostic/Godot skill catalog; risk of overlap and large context footprint.

## Task-to-source routing
| Domain | Priority upstream skills | Local owner |
|---|---|---|
| Godot gameplay, 3D, cameras | scenario-godot-3d-world; godot-gameplay-systems; godot-gamedev | godot-third-person-exploration, game-technical-director |
| Blender models | scenario-blender-expert; hard-surface; sculpting; retopology; UV-baking; texturing-shading; export | blender-game-asset-pipeline |
| Concept art, consistency | scenario-game-assets; scenario-storyboards; scenario-consistency; multi-reference | elyora-concept-art, game-art-director |
| 3D optimization | scenario-blender-export; godot-debug-profiler; godot performance specialists | godot-gtx1060-visual-performance |
| Lighting | scenario-blender-lighting-rendering; Godot 3D world/render guidance | game-art-director + performance skill |
| Cinematics (DEFERRED) | scenario-blender-previs-storyboard; animation; scenario-video-assembly; scenario-storyboards | game-audio-director and narrative director |
| Full gameplay/production | GameForge producer/design-review/playtest/QA; godot-game-director | elyora-production-integrator + elyora-game-director |
| Independent critical game director | hbilal9 godot-game-director + GameForge review leadership, adapted | elyora-game-director (new) |

## Selection and risk assessment
- Keep existing local skills as canonical project entrypoints; do not vendor 100+ skills or let competing routers overwrite AGENTS.md.
- Integrate methods by source citation and targeted review. Copy third-party files only after verifying license and retaining required notices; inspect all scripts, hooks, shell commands and external endpoints.
- Blender expert skills are unusually strong candidates for focused future import because of domain depth, review loops and tooling; their published tests are upstream claims, not project validation.
- Prefer Godot 4.7-specific guidance; 4.6 skill references require API audit.
- Avoid auto-asset generators dependent on paid APIs or unauthorized cloud data. Keep source .blend, GLB, texture provenance and actual engine test evidence.
- Do not restart cinematic production until owner requests it.

## Integration performed
- Added original .agents/skills/elyora-game-director/SKILL.md as independent critical gatekeeper.
- Registered it in AGENTS.md.
- Existing local Blender, concept art, camera, optimization and integration skills remain installed from earlier commits.

## Pending verification
- Exact upstream commit pinning, full review of each chosen skill and auxiliary scripts, and executable tool installation are not completed in this pass.
- No Blender/Godot runtime validation or target GTX 1060 benchmark has been performed.
