---
name: godot-terrain3d-worldbuilding
description: Ландшафт, растительность, heightmap. Use when the task requires this capability; mandatory source access every activation.
---
# godot-terrain3d-worldbuilding
State: candidate; priority P1. Not installed runtime. Proposed owner role: game-art-director.

## Gate 0 (mandatory)
Read ../MANDATORY_SOURCE_ACCESS.md, SOURCES.json, SOURCE_LOCK.json, SOURCE_MAP.md. For every source open the exact repository revision and read all mapped files and license paths. Verify Godot version against game/project.godot and actual engine, and relevant Elyora canon/checkpoint. If any mandatory material is inaccessible and no validated offline original exists: BLOCKED_SOURCE. Do not silently proceed. No upstream commands without review.

## Method
Сначала определи границы локации и художественный brief; выбери совместимый стабильный релиз Terrain3D, проверь GDExtension/ABI Windows и Forward+. Создай изолированную тестовую сцену: heightmap, материалы, foliage LOD, коллизия, переходы и дальние виды. Сравни с нативной геометрией. Избегай объёмных пещер на heightmap.

## Acceptance
Фиксированные camera paths, проверка коллизий и traversal, VRAM, p50/p95/p99, FPS на GTX 1060 3/6GB отдельно; сохранения и экспорт. Без фактического оборудования NOT TESTED.

## Delivery
Report exact project branch/SHA, source receipts (repo, SHA, path, online/offline), runtime release if selected, license review, diff and actual test outputs. Distinguish proposal/implemented/validated. No unsupported performance or compatibility claim. Independent QA before promotion.
