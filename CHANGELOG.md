# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-07-03

Initial release.

### Added
- `WaypointPath` component with `NavMeshAgent`-based movement; a `NavMeshAgent` is added automatically.
- `WayPoint` component with per-waypoint wait time (plus variance), speed override, and Random-mode weight.
- `Paths` data structure supporting multiple named routes per agent, switchable at runtime.
- Four traversal modes: `OneShot`, `Loop`, `PingPong`, and weighted `Random`.
- Path smoothing: `CatmullRom` (tension-controlled) and `Bezier` with draggable in/out tangent handles in the Scene View.
- NavMesh snapping for smoothed curve points so curved paths stay walkable.
- Custom UI Toolkit inspector: header dashboard with live path/waypoint/missing-reference counts, per-path foldouts, inline rename, and undo-safe path/waypoint editing.
- Interactive click-to-place waypoint placement in the Scene View, with a live HUD and keyboard-shortcut tips bar.
- Per-path color-coded gizmos and optional waypoint index labels.
- Priority-based path interruption (`InterruptWithPath`) with resume (`ResumeInterruptedPath`).
- Runtime speed scaling (`SetSpeedMultiplier` / `ResetSpeedMultiplier`) and configurable per-agent speed variance.
- Save and restore runtime progress (`SaveState` / `LoadState`).
- Configurable avoidance priority and optional randomized starting waypoint.
- Animator synchronization via configurable speed / walking / idle parameters.
- Runtime path & waypoint management API (`AddPath`, `RemovePath`, `ClearAllPath`, `RebuildPath`, `AddWaypoint`, `InsertWaypoint`, `RemoveWaypoint`, `ClearWaypoints`).
- UnityEvents: `OnPathStart`, `OnPathCompleted`, `OnWaitStarted`, `OnWaitEnded`, `OnWaypointReached`, `OnPathInterrupted`, `OnPathResumed`.
- Assembly definitions for Runtime and Editor, and a UPM package manifest.
- Importable samples: Basic Setup and Demo Scene.
- Documentation: Getting Started and API Reference (`Documentation~/`), XML doc comments across the public API, and inspector tooltips on all configurable fields.

### Requirements
- Unity 2022.3 LTS or newer.
- A baked NavMesh in the scene.
- No third-party dependencies. Render-pipeline agnostic (Built-in, URP, HDRP).
