---
name: godot-voxel-terrain
description: Объёмный ландшафт и разрушаемость. Use when the task requires this capability; mandatory source access every activation.
---
# godot-voxel-terrain
State: candidate; priority RESERVE. Not installed runtime. Proposed owner role: game-technical-director.

## Gate 0 (mandatory)
Read ../MANDATORY_SOURCE_ACCESS.md, SOURCES.json, SOURCE_LOCK.json, SOURCE_MAP.md. For every source open the exact repository revision and read all mapped files and license paths. Verify Godot version against game/project.godot and actual engine, and relevant Elyora canon/checkpoint. If any mandatory material is inaccessible and no validated offline original exists: BLOCKED_SOURCE. Do not silently proceed. No upstream commands without review.

## Method
Отложено до одобренной игровой потребности. Сравни voxel с authored meshes и заранее подготовленными состояниями. При разрешённом эксперименте проверь модуль/GDExtension, совместимость версии, chunks, streaming, collision и storage. Не меняй основной runtime и сохранения.

## Acceptance
Изолированный тест пещеры, chunk boundaries, memory, latency, сохранение/восстановление редактирования и экспорт; решение GO только после QA и одобрения необходимости.

## Delivery
Report exact project branch/SHA, source receipts (repo, SHA, path, online/offline), runtime release if selected, license review, diff and actual test outputs. Distinguish proposal/implemented/validated. No unsupported performance or compatibility claim. Independent QA before promotion.
