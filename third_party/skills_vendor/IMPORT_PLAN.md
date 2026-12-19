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

## Additional requested skills - video follow-up, 2026-11-29
- https://github.com/blader/humanizer - text editing skill; verify license, prompts and scope before copying. Editorial assistance only, not a detector-bypass guarantee.
- https://github.com/obra/superpowers - coding workflow and agent skill framework; inspect all hooks, installers, workflow commands, instructions and compatibility with Codex. Do not allow global rules to override AGENTS.md or project production gates.
- https://github.com/headroomlabs-ai/headroom - PRIMARY candidate for context and tool-result compression. Proxy/MCP/library components; inspect network transport, credential handling, cache behavior, retrieval correctness and license. This is not just a passive SKILL.md.
- https://github.com/arjunkshah/token-skill - TokenOp reversible context compression; explicit Codex/Claude Code support. Authors report 23.36% fewer input tokens on 20 Codex tasks; independent project benchmark pending.
- https://github.com/bm629/agent-skills/tree/main/skills/token-optimization - provider-neutral token-budget diagnosis and skill-level tactics; complementary to a compressor.
- https://github.com/HelloWorld668/codex-token-optimizer - Codex skill orchestrating RTK and Headroom MCP; depends on external tools, do not assume installed.
- https://github.com/alilfrances/tokenslim - hook-based tool-result compression; inspect Codex/Claude hook compatibility and lossiness.
- https://github.com/congvmit/awesome-llm-token-reduction - discovery index only, not an installable compression engine.
- https://github.com/T-Celor/token-optimizer - comparative measurements of Headroom/RTK/other stacks; use as methodology, not universal proof of superiority.

### Headroom replacement decision
Retain Headroom as the primary candidate. No alternative has yet demonstrated superior total cost per successfully completed Elyora/ABOS task, fidelity, safety, Codex compatibility and setup burden in an apples-to-apples local test. TokenOp and tokenslim are comparison candidates, not automatic replacements. Token Optimization is complementary and should be evaluated independently.

### Required local A/B benchmark before selection
Use the same representative tasks and exact project revision for each setup: baseline, Headroom, TokenOp, tokenslim, RTK-only and suitable combinations. Include Godot scene/code review, Blender script/log review, GitHub diff/QA review, and long-context narrative/asset audit. Record total input/output/cache tokens, wall time, quality and correctness, lost critical facts, context retrieval success, tool failures, setup overhead, external network traffic, and whether the actual user environment supports the integration. Never claim savings from README benchmarks as locally measured. Prioritize correct completed tasks and safe secret handling over headline compression percentage.

### Scope and state
These entries are IMPORT CANDIDATES ONLY, not installed or activated. Full source trees, licenses, scripts and hashes remain pending bulk transfer and static audit. Do not activate proxy interception or third-party hooks by default.


## Reconciliation note - 2026-12-19

This file is a candidate intake and evaluation plan on the primary documentation line; it is not a completed vendor import. ABOS separately maintains selected local adaptations and research evidence. Game-local bulk transfer, original license/script audit, installation and independent environment testing are still pending. See [Elyora research index](../../docs/production/ELYORA_RESEARCH_INDEX.md). Do not activate proxy/hook behavior based on this plan.
