# Session archive

<div class="doc-meta">
  <span class="doc-badge doc-badge--historical">Historical</span>
  <span>Last updated: <time datetime="2026-11-26">2026-11-26</time></span>
</div>

Long-form implementation sessions, design documents and status reports kept for
historical context. These are not tutorials; use the module reference for
current APIs. Every entry below is badged `Historical` in its own doc-meta.

| Date | Document | Summary |
|------|----------|---------|
| 2025-05-15 | [Script Editor Implementation Plan](2025-05-15-script-editor.md) | Add a native Text Script Editor tab to the Caffeine Studio editor for editing .lua scripts directly within the IDE, integrated with the existing ScriptEngine. |
| 2026-05-10 | [Camera 3D Implementation Plan](2026-05-10-camera3d.md) | Implement Camera3D with perspective projection, FPS/Orbital/Follow modes, and frustum culling integration (RF5.5, RF5.6). |
| 2026-05-11 | [Scripting Module — Design Document](2026-05-11-scripting-design.md) | Expose Caffeine Engine to an embedded scripting language (Lua 5.4 + sol2) so designers and scribes can program game behaviors without C++. |
| 2026-05-11 | [Scripting Module Implementation Plan](2026-05-11-scripting-plan.md) | Implement Lua scripting support (Lua 5.4 + sol2) for the Caffeine engine with ScriptEngine, ScriptComponent/ScriptSystem ECS integration, and full caffeine. |
| 2026-05-14 | [Transform Gizmos Design](2026-05-14-transform-gizmos-design.md) | Transform Gizmos Design |
| 2026-05-14 | [Transform Gizmos Implementation Plan](2026-05-14-transform-gizmos-implementation.md) | Implement Transform Gizmos (translate/rotate/scale) with axis-constrained dragging and snapping, supporting both 2D and 3D components. |
| 2026-05-15 | [Asset Pipeline Integration — Design](2026-05-15-asset-pipeline-design.md) | Asset Pipeline Integration — Design |
| 2026-05-15 | [Asset Pipeline Integration — Implementation Plan](2026-05-15-asset-pipeline-plan.md) | Implement automatic conversion of raw assets (PNG/JPG) to optimized .caf format via a FileWatcher-driven pipeline. |
| 2026-05-15 | [Assets Hot-Reload — Design](2026-05-15-hot-reload-design.md) | Assets Hot-Reload — Design |
| 2026-05-15 | [Project Manager — Design](2026-05-15-project-manager-design.md) | Project Manager — Design |
| 2026-05-16 | [Audio Preview & Spatial Placement — Design Document](2026-05-16-audio-preview-spatial-design.md) | Audio Preview & Spatial Placement — Design Document |
| 2026-05-16 | [Audio Preview & Spatial Placement Implementation Plan](2026-05-16-audio-preview-spatial-plan.md) | Add audio asset preview (playback + waveform) and spatial audio gizmos/editor to the Caffeine Studio IDE. |
| 2026-05-16 | [BuildSystem Integration Design Document](2026-05-16-buildsystem-design.md) | BuildSystem Integration Design Document |
| 2026-05-16 | [BuildSystem Implementation Plan](2026-05-16-buildsystem-implementation.md) | BuildSystem Implementation Plan |
| 2026-05-16 | [E2E Testing Infrastructure Design](2026-05-16-e2e-testing-design.md) | E2E Testing Infrastructure Design |
| 2026-05-16 | [E2E Testing Infrastructure Implementation Plan](2026-05-16-e2e-testing-plan.md) | Implement automated E2E testing for the Caffeine editor (ImGui panels) and runtime (ECS, physics, audio). |
| 2026-05-16 | [Material & Shader Editor - Design Document](2026-05-16-material-shader-editor-design.md) | Material & Shader Editor - Design Document |
| 2026-05-16 | [Material & Shader Editor Implementation Plan](2026-05-16-material-shader-editor-plan.md) | Implement a Material & Shader Editor with ImNodes visual graph, text code editor, and real-time RHI preview for the Caffeine Studio IDE. |
| 2026-05-16 | [Project startup dialog](2026-05-16-project-startup-dialog-session.md) | Create/open/browse tabs, file picker, toasts |
| 2026-05-16 | [ProjectStartupDialog - Tab-Based Project Management Design](2026-05-16-project-startup-dialog-tabs-design.md) | ProjectStartupDialog - Tab-Based Project Management Design |
| 2026-05-16 | [ProjectStartupDialog Tabs Implementation Plan](2026-05-16-project-startup-dialog-tabs.md) | Implement a 3-tab ProjectStartupDialog (Create New, Open Recent, Browse) with toast notifications and proper ImGui window management. |
| 2026-05-16 | [ProjectStartupDialog Implementation Plan](2026-05-16-projectstartup-dialog-plan.md) | Create a blocking modal dialog that lets users create new projects or open existing ones before the Doppio editor starts. |
| 2026-05-17 | [Caffeine Unified Ecosystem — Three-Phase Design](2026-05-17-ecosystem-three-phase-design.md) | Extend the unified Caffeine ecosystem with three sequential phases: |
| 2026-05-17 | [Caffeine Ecosystem Three-Phase Implementation Plan](2026-05-17-ecosystem-three-phase-implementation.md) | Implement doppio editor integration (CAP browsing + texture/audio previews + drag-drop), advanced caf-pack features (mesh processor + compression + asset ID... |
| 2026-05-17 | [Scene Viewport Fix & Entity Type System Expansion](2026-05-17-scene-viewport-and-entity-types.md) | Fix empty Scene Viewport by adding grid rendering and expand entity type system with Camera, Light, and Mesh components for professional game editor. |
| 2026-05-17 | [Unified Caffeine Ecosystem Build & caf-pack Implementation](2026-05-17-unified-ecosystem-build.md) | Create unified build system orchestrating caffeine, caf-pack, Convoy, and WaveShaper with integrated data pipeline. |
| 2026-05-18 | [Inspector 2.0 Implementation Plan](2026-05-18-inspector-v2.md) | Upgrade the Inspector with a unified Transform component, typed widget library, asset picker fields, component lifecycle (enable/disable/remove), and a... |
| 2026-05-18 | [Play Mode + Physics + Scripting + Tileset Implementation Plan](2026-05-18-play-mode-physics-scripting-tileset.md) | Wire the already-implemented PhysicsSystem2D and ScriptEngine/Lua into the SceneEditor via a Play Mode, and add texture-based tileset loading to... |
| 2026-05-18 | [Engine status report](2026-05-18-status-report.md) | Build and IDE status snapshot |
| 2026-05-20 | [Viewport 3D/2D/Iso + Gizmos XYZ Implementation Plan](2026-05-20-viewport-3d-iso-gizmos-xyz.md) | Add 3D/2D/Iso view modes to the Scene Viewport with orbit/pan camera navigation, and upgrade all gizmos to show X/Y/Z axes (Z dimmed in 2D mode). |
| 2026-05-23 | [3D Mesh Enhancements Implementation Plan](2026-05-23-3d-mesh-enhancements.md) | Extend 3D mesh rendering with mesh caching, filled geometry rendering, texture support, and LOD (Level of Detail) simplification. |
| 2026-05-23 | [Gizmo Raycasting Performance & Threshold Tuning (Task 6)](2026-05-23-gizmo-raycasting-performance.md) | Gizmo Raycasting Performance & Threshold Tuning (Task 6) |
| 2026-05-23 | [Transform Gizmo Raycasting with VP−1 Implementation Plan](2026-05-23-gizmo-raycasting-vp-inverse.md) | Upgrade gizmo Axis Picking from screen-space distance to 3D raycasting via VP−1 inverse matrix, eliminating forehortening-related picking errors across all... |
| 2026-05-23 | [Mesh & Prefab Asset Pipeline Implementation Plan](2026-05-23-mesh-prefab-asset-pipeline.md) | Complete end-to-end mesh and prefab asset pipeline: |
| 2026-05-23 | [MESH & PREFAB ASSET PIPELINE - COMPLETE ANALYSIS & WIRING PLAN](2026-05-23-mesh-prefab-wiring.md) | MESH & PREFAB ASSET PIPELINE - COMPLETE ANALYSIS & WIRING PLAN |
| 2026-05-23 | [Object Selection via Raycasting Implementation Plan](2026-05-23-object-selection-raycasting.md) | Implement click-to-select for entities in 3D viewport using raycasting against AABB bounding boxes. |
| 2026-05-24 | [Doppio UI Test Framework Implementation Plan](2026-05-24-doppio-ui-test-framework.md) | Implement a JSON-based test framework that allows Python to autonomously test Doppio's UI (clicking, multi-selecting, deleting, focusing camera) without... |
| 2026-09-21 | [🎨 Rendering Roadmap — High Volume 3D](2026-09-21-rendering-roadmap.md) | Rendering roadmap for high-volume 3D: batching, shadows, reflections, PBR materials, texture and mesh LOD. |
| 2026-09-22 | [🏛️ Engine Pillars — Roadmap of Fundamental Systems](2026-09-22-engine-pillars-roadmap.md) | Roadmap for engine-wide fundamental systems (core, ECS, physics, audio, scripting, editor) beyond rendering. |
| 2026-09-22 | [Session 2026-09-22 — Phong GPU, Handles and Shadows](2026-09-22-phong-gpu-handles-session.md) | Session notes: Phong GPU asset handles, gizmo handle system and shadow mapping work. |
| 2026-09-22 | [Session 2026-09-22 — Viewport 3D, Visual Quality and Performance](2026-09-22-viewport-rendering-quality-session.md) | Sphere, torus and capsule showed a vertical line in the illumination — longitudinal seam. |
| 2026-10-02 | [Backlog Editor — Phase B–D (Oct 2026)](2026-10-02-editor-backlog-phase-b.md) | Phase A (materials save, asset previews, ImGui IDs) landed in the same sprint. |
| 2026-10-02 | [2026-10-02 — Forward PBR, reflection, post-processing GPU](2026-10-02-forward-pbr-post-session.md) | Session notes: forward PBR pipeline, reflections and post-processing on the GPU. |
| 2026-10-03 | [Caffeine contra o manual da Unity 5.6](2026-10-03-unity-56-manual-gap.md) | Doppio and runtime inventory in October 2026, read from code in src/ . |
| 2026-10-19 | [Dryad and node scripts](2026-10-19-dryad-node-scripts.md) | Dryad and node scripts |
