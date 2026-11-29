---
name: godot-third-person-exploration
description: Design and safely prototype third-person exploration, inspection camera and companion framing in existing Godot 4 game.
---
# Third-person exploration for Elyora
Third person is an approved design direction; runtime migration is not yet implemented. Inspect existing FirstPersonPlayer, interaction raycasts, input map, camera effects, save serialization, UI and cutscene routing before modifying.

## Prototype contract
CharacterBody3D controller with independent camera yaw and pitch, spring-arm collision avoidance, soft follow, adjustable distance and sensitivity, optional shoulder offset, occlusion fading, pitch clamp, comfortable acceleration and deceleration. Camera should not shake or auto-steer without player consent. Include invert Y, reduced camera motion, FOV options and stable 30/60 fps camera smoothing.

Inspection mode: preserve world state, smoothly frame puzzle, lock only conflicting controls, show interaction cues and allow immediate return. No mandatory free first-person mode. Companion framing should not obscure affordances.

## Migration safety
Keep old controller and scenes available in an isolated feature branch until new slice is accepted. Define input and save compatibility, spawn orientation, collision, cutscene handoff and pause/reload behavior. No direct rewrite of canonical game stages before owner approval and regression tests.

## Acceptance
Test navigation through narrow doors, staircases, moving platforms, high/low ledges, wall collision, occlusion, camera reset, interactable reach and puzzle precision; include keyboard/mouse and controller if supported. Benchmark with representative character rig and animations, not an empty capsule.
