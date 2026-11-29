---
name: godot-gtx1060-visual-performance
description: Build beautiful Godot 4 Forward+ environments with measurable 1080p High performance on GTX 1060 3/6GB hardware.
---
# Visual fidelity and performance gate
Target: 1920x1080 High, 60 fps on actual GTX 1060, unknown VRAM variant until confirmed. This is a design target, never a verified claim.

## Visual-first method
Choose one representative 30-60 second traversable benchmark with vegetation, hero structure, water/glass, particles, character and dynamic lighting. Establish visual target in an approved concept sheet. Profile early blockout, first art pass and final art pass on the real target GPU.

## Measurement
Record Godot version, build, GPU model/VRAM, CPU/RAM, display resolution, quality preset, render scale, camera path, capture tool and run duration. Collect frame-time distribution (median, p95, p99), stutter, draw calls, triangle counts, texture/VRAM usage and CPU/GPU bottleneck if tooling permits. State what could not be measured. 60 fps implies 16.67 ms/frame; averages alone are insufficient.

## Optimization levers
Prefer authored lighting and baked GI where suitable, selective dynamic shadows, limited transparent overdraw, aggressive foliage instancing and LOD, occlusion, sensible shadow cascades, compressed textures and mipmaps, fog tuned to scene scale. Do not default to expensive screen-space effects, huge volumetrics or 4K maps everywhere. Separate 3GB and 6GB texture budgets when hardware confirmed.

## Acceptance
Quality must resemble approved target from gameplay camera, not only photo-mode still. Document visual compromises and screenshots at identical camera positions. Do not assert high/60 until physically tested. Preserve fallback Medium preset without degrading High unnecessarily.
