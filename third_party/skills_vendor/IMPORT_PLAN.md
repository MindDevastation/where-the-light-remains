# Full third-party skill package intake

Status: IN PROGRESS / BLOCKED ON BULK TRANSFER. This is an isolated staging branch. NO upstream package has yet been copied in full, and NO third-party script has been executed. Do not treat the sources below as installed.

## Intended full-package sources
- https://github.com/scenario-labs/skills - Blender, concept art, lighting, storyboard, video and Godot.
- https://github.com/bgrenat/godot-game-dev-studio - Godot specialist skills.
- https://github.com/AlterLab-IEU/AlterLab_GameForge - complete game production and director roles.
- https://github.com/hbilal9/godot-ai-skills - Godot game director, gameplay, graphics, profiling, QA.
- https://github.com/setcodes/gamedev-skills - Blender/Godot/game design.
- https://github.com/pbzona/godot-skills - Godot gameplay and systems.
- https://github.com/Skyrant/gamedev-agent-skills - broader agent game development library.

## Staging layout
- third_party/skills_vendor/<repo_slug>/ : unmodified full upstream tree including licenses, scripts, references, templates and metadata.
- third_party/skills_vendor/MANIFEST.lock : exact upstream commit SHAs, paths, content hashes, license, provenance, and audit status.
- .agents/skills/ : project-local adapted and enabled skills only. No auto-loading from third_party.

## Safety audit before enabling
1. Inspect license and redistribution terms for each upstream tree and preserve notices.
2. Pin exact SHA and verify file counts/hashes after transfer; check submodules, LFS and binaries.
3. Search all scripts, workflows, hooks, config and docs for shell execution, remote downloads, network/API endpoints, credential reads, destructive filesystem commands, arbitrary code execution and auto-install behavior.
4. Static review each runnable script; do not execute before approval. Quarantine unknown binaries and installers.
5. Check requirements, Blender/Python API versions, Godot version, OS compatibility, Codex vs Claude-specific semantics and optional paid services.
6. Resolve conflicting skill names, global instructions, agent delegation loops and duplicate director authority.
7. Run isolated non-destructive smoke tests only after the audit; record results, failures and unavailable tooling.
8. Keep owner-approved poem, new Elyora story and GTX 1060 quality gate as project-local precedence. Preserve old runtime and LFS history.

## Current transport limitation
The connected GitHub action can fetch individual text files and create files, but does not expose a recursive upstream tree/archive transfer action. The execution container cannot resolve github.com for git clone. Therefore a full-copy claim is prohibited until an authorized bulk transfer path is available. The manifest must not be marked COMPLETE based on partial files.

## Next action
Use a browser/computer session with GitHub network access to clone/download the pinned upstream trees into a working checkout of this branch, then run static audit and push. Do not invoke install scripts. Re-verify remote branch and source SHAs before commit.
