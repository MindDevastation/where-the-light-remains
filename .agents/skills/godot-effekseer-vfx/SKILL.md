---
name: godot-effekseer-vfx
description: Магические эффекты и частицы. Use when the task requires this capability; mandatory source access every activation.
---
# godot-effekseer-vfx
State: candidate; priority P2. Not installed runtime. Proposed owner role: game-art-director.

## Gate 0 (mandatory)
Read ../MANDATORY_SOURCE_ACCESS.md, SOURCES.json, SOURCE_LOCK.json, SOURCE_MAP.md. For every source open the exact repository revision and read all mapped files and license paths. Verify Godot version against game/project.godot and actual engine, and relevant Elyora canon/checkpoint. If any mandatory material is inaccessible and no validated offline original exists: BLOCKED_SOURCE. Do not silently proceed. No upstream commands without review.

## Method
Начни с нативного GPUParticles3D. Создай одинаковый эффект активации для A/B. Для Effekseer выбери стабильный совместимый релиз плагина и редактора; master upstream запрещён для production. Проверь зависимости, лицензии tool/runtime/DirectX/Vulkan, импорт текстур, масштаб, тайминг и завершение эффекта.

## Acceptance
Сопоставимые камеры и параметры, overdraw, GPU frame time, VRAM, корректность остановки/replay, сохранение, экспорт Windows. Не принимать статичный beauty render вместо in-game.

## Delivery
Report exact project branch/SHA, source receipts (repo, SHA, path, online/offline), runtime release if selected, license review, diff and actual test outputs. Distinguish proposal/implemented/validated. No unsupported performance or compatibility claim. Independent QA before promotion.
