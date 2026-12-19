---
name: godot-navigation
description: Маршрутизация NPC и navmesh. Use when the task requires this capability; mandatory source access every activation.
---
# godot-navigation
State: candidate; priority P3. Not installed runtime. Proposed owner role: game-designer.

## Gate 0 (mandatory)
Read ../MANDATORY_SOURCE_ACCESS.md, SOURCES.json, SOURCE_LOCK.json, SOURCE_MAP.md. For every source open the exact repository revision and read all mapped files and license paths. Verify Godot version against game/project.godot and actual engine, and relevant Elyora canon/checkpoint. If any mandatory material is inaccessible and no validated offline original exists: BLOCKED_SOURCE. Do not silently proceed. No upstream commands without review.

## Method
Применяй только при реальной потребности NPC. Используй NavigationRegion3D/NavigationAgent3D и сервер Godot, не подключай Recast напрямую без доказанной необходимости. Различай navmesh, pathfinding и avoidance. Учитывай размер агента, links, динамические препятствия, синхронизацию карты.

## Acceptance
Маршруты и недостижимые цели, края и узкие проходы, перестроение маршрута, отсутствие тупиков и коллизий в тестовых сценариях; профиль CPU и воспроизводимость.

## Delivery
Report exact project branch/SHA, source receipts (repo, SHA, path, online/offline), runtime release if selected, license review, diff and actual test outputs. Distinguish proposal/implemented/validated. No unsupported performance or compatibility claim. Independent QA before promotion.
