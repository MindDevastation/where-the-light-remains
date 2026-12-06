---
name: blender-game-asset-pipeline
description: Model, UV, texture, rig and export production-ready Blender assets for Godot 4 on GTX 1060-class targets.
---
# Blender to Godot asset pipeline
Input: owner-approved concept sheet from elyora-concept-art, asset ID, exact scale, pivot, interaction and collision contract. Do not begin final geometry from an unapproved single perspective image.

## Stages
1. Metric blockout with correct scale, origin, local axes and clearance; validate in Godot early.
2. Primary silhouette and modular pieces; no destructive joins for independently animated parts. Keep edit-ready .blend and linked texture sources.
3. Optimized production mesh: avoid hidden faces, excessive subdivision and coplanar z-fighting; plan LOD0/LOD1/LOD2 by screen size, not arbitrary poly counts.
4. UV unwrap with consistent texel density, texture atlases or trim sheets where useful, baked normal/AO where justified, PBR maps (base color, metallic, roughness, normal), controlled alpha/emission.
5. For moving assets, define armature/pivots, animation names, root motion policy and constraints. No deformation if design permits only rigid rotations.
6. Export glTF 2.0 / GLB for Godot, verify transform, tangent/normal, material alpha modes, animation and imported scale. Keep sources and export recipe versioned.
7. Inspect in target Godot scene under actual lighting, collision and LOD conditions; capture side-by-side views with the approved concept.

## QA
Check nonmanifold surfaces when relevant, normals, overlapping UV exceptions, texture packing, missing dependencies, shader compatibility, collider complexity, naming, licenses and asset provenance. Run a clean Godot import; never equate successful Blender render with in-game acceptance. Record measured triangles, materials, textures and VRAM estimate, not invented numbers.

## Constraints
GTX 1060-class 1080p High/60 FPS is an unverified target. Budget per scene from profiling, not universal triangle limits. Prefer instancing, atlases, occlusion, conservative transparent layers and distance-based LOD. Do not upload >2 GB without owner approval; preserve Git LFS and existing checkpoints.
