---
name: godot-mesh-optimization
description: Оптимизация геометрии, LOD и glTF. Use when the task requires this capability; mandatory source access every activation.
---
# godot-mesh-optimization
State: candidate; priority P1. Not installed runtime. Proposed owner role: game-technical-director.

## Gate 0 (mandatory)
Read ../MANDATORY_SOURCE_ACCESS.md, SOURCES.json, SOURCE_LOCK.json, SOURCE_MAP.md. For every source open the exact repository revision and read all mapped files and license paths. Verify Godot version against game/project.godot and actual engine, and relevant Elyora canon/checkpoint. If any mandatory material is inaccessible and no validated offline original exists: BLOCKED_SOURCE. Do not silently proceed. No upstream commands without review.

## Method
Сначала сравни нативный импорт LOD Godot с gltfpack на копии GLB. Не меняй Blender master; сохраняй UV, нормали, тангенты, skin, morphs и материалы. Сопоставь размеры, вершины/треугольники, визуальное качество на близкой и дальней дистанции, GPU/CPU frame time и память. Уменьшение вершин не равно приросту FPS.

## Acceptance
Импорт и экспорт без ошибок, сравнение кадров/силуэтов, материал/rig regression, baseline и variant, frame-time p50/p95/p99; пороги согласовать до теста.

## Delivery
Report exact project branch/SHA, source receipts (repo, SHA, path, online/offline), runtime release if selected, license review, diff and actual test outputs. Distinguish proposal/implemented/validated. No unsupported performance or compatibility claim. Independent QA before promotion.
