<p align="center">
  <img src="docs/images/banner.png" alt="Waypoint Path System — Visual Waypoint Pathing for Unity" width="880">
</p>

<h1 align="center">Waypoint Path System</h1>

<p align="center">
  <strong>Visual, waypoint-based pathing for Unity NPCs — build routes in the Scene View,<br>drive crowds with <code>NavMeshAgent</code>, no boilerplate.</strong>
</p>

<p align="center">
  <img alt="Unity 2022.3+" src="https://img.shields.io/badge/Unity-2022.3%2B-black?logo=unity&logoColor=white">
  <img alt="Version 1.0.0" src="https://img.shields.io/badge/version-1.0.0-blue">
  <img alt="License MIT" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="Core dependencies: none" src="https://img.shields.io/badge/core%20dependencies-none-brightgreen">
</p>

Click to place waypoints directly in the Scene View, draw smooth or straight routes, and send one NPC
or a whole crowd walking along them. Each waypoint can carry its own wait time, speed, and weighting;
each path picks its own traversal mode and curve style. Higher-priority paths can interrupt an agent
mid-route and resume it exactly where it left off — all driven by Unity's built-in `NavMeshAgent`, with
optional `Animator` syncing.

---

## Table of Contents

- [✨ Features](#features)
- [📋 Requirements](#requirements)
- [📦 Installation](#installation)
- [🚀 Quick Start](#quick-start)
- [🧩 Core Components](#core-components)
- [🚶 Movement Modes](#movement-modes)
- [🎨 Path Smoothing](#path-smoothing)
- [🖱️ Scene View Editor](#scene-view-editor)
- [💻 Scripting API](#scripting-api)
- [🎬 Samples](#samples)
- [📖 Documentation](#documentation)
- [🧾 Third-Party Assets](#third-party-assets)
- [💬 Support](#support)
- [⚖️ License](#license)

## Features

**Visual editing**
Lay down waypoints by clicking in the Scene View with a live, draggable HUD. Reorder, insert, and
delete them from a custom inspector with full **Undo** support. Each path gets its own gizmo color and
optional index labels, and every spawned waypoint is filed into a tidy hierarchy folder automatically.

**Four traversal modes**
Choose per path: `OneShot`, `Loop`, `PingPong`, or weighted `Random`. See [Movement Modes](#movement-modes).

**Path smoothing**
Draw routes as straight lines (`None`), a tension-controlled `CatmullRom` spline, or a `Bezier` curve
with draggable per-waypoint tangent handles. See [Path Smoothing](#path-smoothing).

**NavMesh-aware curves**
Smoothed curve points can snap to the baked NavMesh so curved routes stay walkable, and each agent
exposes a NavMeshAgent avoidance priority for crowds.

**Per-waypoint control**
Every waypoint carries its own wait time (with random variance), a speed override for the segment
leading into it, and a selection weight used by `Random` mode.

**Priority interruptions**
Push a higher-priority path (a "flee", "investigate", or "go to dialogue" route) onto an agent, then
resume the previous route exactly where it left off. Interruptions are stacked, so they nest.

**Runtime control**
Start any path, scale an agent's speed on the fly, and capture or restore its full progress with
`SaveState` / `LoadState`.

**UnityEvents everywhere**
Hook gameplay into `OnPathStart`, `OnPathCompleted`, `OnWaitStarted`, `OnWaitEnded`,
`OnWaypointReached`, `OnPathInterrupted`, and `OnPathResumed` — all wired straight from the inspector.

**Animation & crowds**
Optionally push speed, walking, and idle values to an `Animator`, and give each agent a little random
speed variance so a crowd never marches in lockstep.

## Requirements

- **Unity 2022.3 LTS** or newer.
- A **baked NavMesh** in your scene (`Window ▸ AI ▸ Navigation`, or Unity's *AI Navigation* package).
- **No third-party dependencies** for the core runtime and editor — they use only Unity's built-in
  `NavMeshAgent`.

> ⚠️ **Demo Scene only:** the optional Demo Scene sample is built for the **Universal Render Pipeline**
> and uses a few Unity packages for its presentation layer. The **core package does not require any of
> them.** Install these before importing the sample:
>
> - **Universal RP** (`com.unity.render-pipelines.universal`) — the demo's lighting and materials.
> - **Input System** (`com.unity.inputsystem`) — the demo's UI and camera controls.
> - **AI Navigation** (`com.unity.ai.navigation`) — the `NavMeshSurface` that bakes the demo scene.
> - **TextMeshPro** — the on-screen HUD labels.
>
> On a Built-in Render Pipeline project, or without these packages, the Demo Scene may show missing
> components or pink materials.

## Installation

**From the Unity Asset Store**

1. Open `Window ▸ Package Manager ▸ My Assets`.
2. Find *Waypoint Path System*, then **Download** and **Import**.

**From a local package** (`.tgz` tarball or an unzipped folder)

1. Open `Window ▸ Package Manager`.
2. Click **+ ▸ Add package from tarball…** (or **Add package from disk…** and pick the `package.json`).

**Import the Demo Scene**

- In **Package Manager**, select the package, open the **Samples** tab, and click **Import** next to
  *Demo Scene*. (Install its render/input dependencies first — see [Requirements](#requirements).)

## Quick Start

1. **Bake a NavMesh** for your scene.
2. **Create a waypoint prefab** — an empty GameObject with the **WayPoint** component (add a small
   visual so you can see it), saved into your Project.
3. **Add the driver** — select your NPC and choose `Add Component ▸ Waypoint Path`. A `NavMeshAgent`
   is added automatically.
4. **Design a path** — assign your prefab to the **Waypoint Prefab** field, set **Speed**, click
   **+ Add New Path**, pick a color, press **Place**, then click in the Scene View to lay down the
   route. Press **Esc** (or **Stop**) when finished.
5. **Press Play** — the NPC walks the path.

<p align="center">
  <img src="docs/images/scene-overview.png" alt="Four NPCs in the Scene View, each walking a different path mode" width="840">
</p>

> 💡 **Tip:** give each path its own color and drop several `WaypointPath` NPCs into one scene — every
> agent walks independently, so a patrol, a wanderer, and a looping guard can all share the same level.

Drive it from code:

```csharp
using UnityEngine;
using WaypointPathSystem;

public class GuardController : MonoBehaviour
{
    [SerializeField] private WaypointPath npc;

    void Start()
    {
        npc.StartPath(0);            // begin walking the first path
    }

    public void OnAlarm()
    {
        npc.InterruptWithPath(1);    // switch to a higher-priority path...
    }

    public void OnAllClear()
    {
        npc.ResumeInterruptedPath(); // ...then resume exactly where it left off
    }
}
```

> All runtime types live in the `WaypointPathSystem` namespace. The custom editor lives in
> `WaypointPathSystem.Editor` and compiles only inside the Unity Editor.

## Core Components

The system is three pieces: **`WaypointPath`** drives an agent, **`WayPoint`** marks a spot on the
route, and **`Paths`** bundles a route's waypoints with its settings. Full member lists are in the
[API Reference](docs/api-reference.md); the most-used fields are below.

<p align="center">
  <img src="docs/images/inspector.png" alt="The Waypoint Path custom inspector — NPC settings and per-path controls" width="840">
</p>

### WaypointPath

The NPC movement controller. Attach it to a GameObject and a `NavMeshAgent` is added automatically.

| Field | Type | Description |
|---|---|---|
| `Speed` | `float` | Base movement speed in units/second. |
| `Speed Variance` | `float` | Random ± range applied per segment so agents don't move identically. |
| `Arrival Threshold` | `float` | Distance within which a waypoint counts as reached. |
| `Avoidance Priority` | `float` (0–99) | NavMeshAgent avoidance priority (0 = highest, 99 = lowest). |
| `Randomize Starting Point` | `bool` | Start on a random waypoint of the first path. |
| `Animator` + param names | `Animator`, `string` | Optional Animator plus its `Speed` / `IsWalking` / `IsIdle` parameter names. |
| `Snap To NavMesh` | `bool` | Snap smoothed curve points onto the baked NavMesh. |

### WayPoint

Marks a GameObject as a waypoint and holds its per-stop settings. Placed automatically by the editor,
or added by hand.

| Field | Type | Description |
|---|---|---|
| `Wait Time` | `float` | Seconds the agent pauses here on arrival (0 = no pause). |
| `Wait Variance` | `float` | Random ± range added to `Wait Time`. |
| `Speed` | `float` | Speed override for the segment leading here (0 = use base speed). |
| `Weight` | `float` | Selection weight for `Random` mode (higher = more likely). |
| `In / Out Tangent` | `Vector3` | Bézier handle offsets, edited via the path's **Edit Handles** tool. |
| `OnWaypointReached` | `UnityEvent` | Raised when an agent reaches this waypoint. |

### Paths

A single named route: its ordered waypoints plus how the agent walks and draws them.

| Field | Type | Description |
|---|---|---|
| `Path Name` | `string` | Display name; also names the path's hierarchy folder. |
| `Waypoints` | `List<WayPoint>` | Ordered waypoint references that define the route. |
| `Color` | `Color` | Gizmo color for this path in the Scene View. |
| `Priority` | `int` | Interrupt priority — a path can interrupt the active one only if higher. |
| `Path Mode` | `PathMode` | Traversal mode ([see below](#movement-modes)). |
| `Path Smoothing` | `PathSmoothing` | Curve type ([see below](#path-smoothing)). |
| `Resolution` / `Tension` | `float` | Curve samples per segment, and Catmull-Rom tension (0 = round, 1 = flat). |

Per-path events: `OnPathStart`, `OnPathCompleted`, `OnWaitStarted`, `OnWaitEnded`.

## Movement Modes

Set per path via **Path Mode**.

<p align="center">
  <img src="docs/images/path-modes.png" alt="Path Modes — Loop, PingPong, OneShot, and Random" width="840">
</p>

| Mode | Behavior |
|---|---|
| `OneShot` | Walk to the last waypoint once, then stop and go idle. |
| `Loop` | On reaching the end, wrap straight back to the first waypoint and keep going — best for closed/ring routes. |
| `PingPong` | Walk forward to the end, then reverse back to the start, repeating (curves are retraced backward). |
| `Random` | Jump to a weighted-random waypoint each time one is reached, using each waypoint's `Weight`. |

## Path Smoothing

Set per path via **Path Smoothing**.

<p align="center">
  <img src="docs/images/smoothing.png" alt="Path Smoothing — None, Catmull-Rom, and Bézier" width="840">
</p>

| Mode | Behavior |
|---|---|
| `None` | Straight lines between waypoints. |
| `CatmullRom` | Catmull-Rom spline through the waypoints, shaped by **Tension** (0 = round, 1 = flat). |
| `Bezier` | Cubic Bézier using per-waypoint in/out tangent handles you drag in the Scene View. |

## Scene View Editor

The custom editor turns the Scene View into a path-building surface. Enter placement mode from a path
in the inspector, then click to drop waypoints along your route.

<p align="center">
  <img src="docs/images/scene-hud.png" alt="The Scene View placement HUD with live readouts and key hints" width="840">
</p>

**Inspector buttons** (per path)

| Button | Action |
|---|---|
| **Place** / **Stop** | Enter or leave placement mode. |
| **Show Path** / **Hide Path** | Toggle this path's gizmo spheres and connecting lines. |
| **Show Labels** / **Hide Labels** | Toggle waypoint index labels in the Scene View. |
| **Edit Handles** / **Stop Handles** | Show draggable Bézier tangent handles (for `Bezier` smoothing). |
| **Clear Waypoints** | Remove every waypoint from the path. |
| **+ Add New Path** | Append a fresh path and rename it inline. |

**While placing** (Scene View HUD)

| Input | Action |
|---|---|
| **LMB** (click) | Place a waypoint. |
| **Ctrl + Z** | Undo the last placed point. |
| **G** | Toggle grid snap. |
| **Esc** | Stop placing. |

The HUD shows live readouts as you build — points placed, total **distance**, estimated walk **time**,
and total **wait** — and every placed waypoint is parented under an auto-created hierarchy folder
(`WaypointPathTool ▸ <agent> ▸ <path>`). All edits are undoable.

<p align="center">
  <img src="docs/images/smoothing-scene.png" alt="Editing None, Catmull-Rom, and Bézier curves directly in the Scene View" width="840">
</p>

## Scripting API

The full reference — every method, signature, and static curve helper — is in
[`docs/api-reference.md`](docs/api-reference.md). The essentials:

**Movement & selection**

```csharp
void StartPath(int pathIndex, int? waypointIndex = null);  // switch to a path and start walking it
void SetCanWalk(bool canWalk);                             // master movement switch (also halts the agent)
bool GetCanWalk();
List<Paths> GetPaths();
```

**Priority interruption**

```csharp
void InterruptWithPath(int pathIndex);   // switch to a higher-priority path (fires OnPathInterrupted)
void ResumeInterruptedPath();            // resume the interrupted route (fires OnPathResumed)
```

**Speed & state**

```csharp
void SetSpeedMultiplier(float multiplier);   // scale base speed (compounds)
void ResetSpeedMultiplier();
void SaveState();                            // capture progress into a serialized snapshot
void LoadState(WaypointPathState state);     // restore and resume from a snapshot
```

**Runtime path & waypoint management**

```csharp
int  AddPath();                                              // returns the new path index
void RemovePath(int pathIndex);
void AddWaypoint(int pathIndex, WayPoint waypoint);
void InsertWaypoint(int pathIndex, int waypointIndex, WayPoint waypoint);
void RemoveWaypoint(int pathIndex, int waypointIndex);
void RebuildPath(int pathIndex);                            // re-sample a path's smoothed curve
float CalculateDistance(int pathIndex);                    // total route length in world units
```

**Events** — wire them from the inspector or subscribe in code:

<p align="center">
  <img src="docs/images/events.png" alt="Path events — On Waypoint Reached, On Path Interrupted, On Path Completed, On Waypoint Wait, and more" width="840">
</p>

`OnPathStart`, `OnPathCompleted`, `OnWaitStarted`, `OnWaitEnded` (per path),
`OnWaypointReached` (per waypoint), and `OnPathInterrupted`, `OnPathResumed` (per agent).

## Samples

**Demo Scene** — a full showcase of the system: every traversal mode and smoothing type, per-waypoint
waits and speeds, priority interruptions, the UnityEvents, and the custom editor in action. Built for
the Universal Render Pipeline (see [Requirements](#requirements)). Import it from the **Samples** tab
in Package Manager.

## Documentation

- 📕 **Offline Manual (PDF)** — [`docs/WayPoint_Path_SystemDocument.pdf`](docs/WayPoint_Path_SystemDocument.pdf), the complete illustrated guide.
- 🚀 **Getting Started** — [`docs/getting-started.md`](docs/getting-started.md)
- 💻 **API Reference** — [`docs/api-reference.md`](docs/api-reference.md)
- 📝 **Changelog** — [`CHANGELOG.md`](CHANGELOG.md)

## Third-Party Assets

The **Demo Scene** sample uses the *Kenney Prototype Kit* (models and textures), released under
**CC0 / public domain**. See [`Third-Party Notices.txt`](Third-Party%20Notices.txt) for details. No
third-party assets are included in the core Runtime or Editor code.

## Support

Questions, bugs, or feature requests: **yqwzstore@gmail.com**

## License

Released under the **MIT License** — see [`LICENSE`](LICENSE). Third-party demo content is licensed
separately as noted above.
