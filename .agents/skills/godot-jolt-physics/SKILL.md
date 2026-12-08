---
name: godot-jolt-physics
description: Физика головоломок и объектов. Use when the task requires this capability; mandatory source access every activation.
---
# godot-jolt-physics
State: candidate; priority P1. Not installed runtime. Proposed owner role: game-technical-director.

## Gate 0 (mandatory)
Read ../MANDATORY_SOURCE_ACCESS.md, SOURCES.json, SOURCE_LOCK.json, SOURCE_MAP.md. For every source open the exact repository revision and read all mapped files and license paths. Verify Godot version against game/project.godot and actual engine, and relevant Elyora canon/checkpoint. If any mandatory material is inaccessible and no validated offline original exists: BLOCKED_SOURCE. Do not silently proceed. No upstream commands without review.

## Method
Проверь реально выбранный backend в проекте и runtime. Предпочитай встроенный Jolt; не добавляй внешний движок поверх него. Изолируй тела, слои/маски, joints, контакты, continuous collision, thresholds. Не меняй save schema без миграции.

## Acceptance
Повторяемый тест коллизий, дверей/механизмов, крайних положений, reload и progression; сравнение baseline, отсутствие новых ошибок, физическое время кадра.

## Delivery
Report exact project branch/SHA, source receipts (repo, SHA, path, online/offline), runtime release if selected, license review, diff and actual test outputs. Distinguish proposal/implemented/validated. No unsupported performance or compatibility claim. Independent QA before promotion.
