# API Reference

## Namespace

All runtime types are in the `WaypointPathSystem` namespace. The custom editor lives in
`WaypointPathSystem.Editor` and only compiles in the Unity Editor.

```csharp
using WaypointPathSystem;
```

---

## WaypointPath : MonoBehaviour

The core NPC movement controller. Attach it to a GameObject; a `NavMeshAgent` is added automatically
via `[RequireComponent]`. Drives the NPC along one or more waypoint [`Paths`](#paths-struct),
supporting OneShot / Loop / PingPong / Random modes, optional curve smoothing, per-waypoint speed and
wait times, priority-based interruption, and optional Animator synchronization.

### Required Components

- `NavMeshAgent` (auto-added via `[RequireComponent]`)

### Inspector Fields

| Field | Type | Description |
|---|---|---|
| `paths` | `List<Paths>` | All paths on this NPC (managed from the Paths section). |
| `speed` | `float` | Base movement speed in units/second. |
| `speedVariance` | `float` | Random ± range applied per segment so NPCs don't all move identically (default `0.5`). |
| `arrivalThreshold` | `float` | Distance within which a waypoint counts as reached (default `0.5`). |
| `avoidancePriority` | `float` (0–99) | NavMeshAgent avoidance priority (0 = highest, 99 = lowest). |
| `randomizeStartingPoint` | `bool` | Start at a random waypoint on the first path. |
| `agent` | `NavMeshAgent` | The driving agent (auto-assigned at `Start` if empty). |
| `CanWalk` | `bool` | Master movement switch (default `true`). |
| `animator` | `Animator` | Optional Animator to sync. |
| `speedParam` / `isWalkingParam` / `isIdleParam` | `string` | Animator parameter names (default `"Speed"`, `"IsWalking"`, `"IsIdle"`). |
| `snapToNavMesh` | `bool` | Snap smoothed curve points to the NavMesh (default `true`). |
| `navSampleMaxDistance` | `float` | Max search distance when snapping curve points (default `2`). |
| `gizmoSize` | `float` | Radius of waypoint gizmo spheres (default `0.2`). |
| `waypointSpawnHeight` | `float` | Height above the clicked point at which waypoints spawn (default `0`). |

`OnPathInterrupted` and `OnPathResumed` are `UnityEvent`s exposed under the Events group.

### Public Methods

#### Movement & path selection

```csharp
void StartPath(int pathIndex, int? waypointIndex = null)
```
Switches to a path and begins walking it (optionally from a specific waypoint). Rebuilds smoothed
curves if needed and fires the path's `OnPathStart`.

```csharp
void SetCanWalk(bool canWalk)   // enable/disable movement (also stops the NavMeshAgent)
bool GetCanWalk()               // is the NPC currently allowed to walk?
List<Paths> GetPaths()          // the live list of configured paths
```

#### Path & waypoint management (runtime)

```csharp
int  AddPath()                                              // add an empty path; returns its index
void RemovePath(int pathIndex)
void ClearAllPath()
void ClearWaypoints(int pathIndex)
void AddWaypoint(int pathIndex, WayPoint waypoint)
void InsertWaypoint(int pathIndex, int waypointIndex, WayPoint waypoint)
void RemoveWaypoint(int pathIndex, int waypointIndex)
```

#### Priority interruption

```csharp
void InterruptWithPath(int pathIndex)   // switch to a higher-priority path, pushing current position
void ResumeInterruptedPath()            // pop and resume the previously interrupted path
```
`InterruptWithPath` only switches when the target path's `priority` is higher than the current one;
it fires `OnPathInterrupted`. `ResumeInterruptedPath` fires `OnPathResumed`.

#### Speed scaling

```csharp
void SetSpeedMultiplier(float speedMultiplier)   // multiplies base speed (compounds)
void ResetSpeedMultiplier()                       // restores the speed captured at Start
```

#### State persistence

```csharp
void SaveState()                       // capture progress into the serialized state
void LoadState(WaypointPathState state)     // restore a snapshot and resume from it
```

#### Curve helpers (static)

```csharp
static Vector3 GetPoint(Vector3 p0, Vector3 p1, Vector3 p2, Vector3 p3, float t)
static Vector3 GetPoint(Vector3 p0, Vector3 p1, Vector3 p2, Vector3 p3, float t, float tension)
static Vector3 CubicBezier(Vector3 p0, Vector3 p1, Vector3 p2, Vector3 p3, float t)
static Vector3 OutHandle(List<WayPoint> wps, int i)
static Vector3 InHandle(List<WayPoint> wps, int i)
void RebuildPath()            // re-sample the active path's curve
void RebuildPath(int pathIndex)
float CalculateDistance(int pathIndex)   // total path length in world units
```

> `CalculateDistance` follows the cached curve samples for smoothed paths (call `RebuildPath` first
> if waypoints moved) and straight lines otherwise; null waypoint slots are skipped.

---

## Enums

### PathMode
How the NPC traverses a path's waypoints.

| Value | Behavior |
|---|---|
| `OneShot` | Walk to the last waypoint once, then stop and go idle. |
| `Loop` | On reaching the end, jump back to the first waypoint and repeat. |
| `PingPong` | Walk forward to the end, then reverse back to the start, repeating. |
| `Random` | Jump to a weighted-random waypoint each time one is reached. |

### PathSmoothing
Curve type applied between waypoints.

| Value | Behavior |
|---|---|
| `None` | Straight lines between waypoints. |
| `CatmullRom` | Catmull-Rom spline through the waypoints, controlled by `tension`. |
| `Bezier` | Cubic Bezier using per-waypoint in/out tangent handles (draggable in the Scene View). |

---

## Paths (struct)

Serializable definition of a single named path.

| Field | Type | Description |
|---|---|---|
| `pathName` | `string` | Display name; also used for the path's hierarchy folder. |
| `waypoints` | `List<WayPoint>` | Ordered waypoint references defining the route. |
| `color` | `Color` | Gizmo color for this path. |
| `priority` | `int` | Interrupt priority (see `InterruptWithPath`). |
| `ShowPath` | `bool` | Whether gizmos are drawn for this path. |
| `showLabel` | `bool` | Whether waypoint index labels are shown. |
| `loopPath` / `Loop` | `bool` | Legacy loop flag; movement is governed by `pathMode`. |
| `pathMode` | `PathMode` | Traversal mode. |
| `pathSmoothing` | `PathSmoothing` | Curve smoothing type. |
| `resolution` | `float` | Samples per curve segment when smoothing. |
| `tension` | `float` (0–1) | Catmull-Rom tension (0 = round, 1 = flat). |

### Events (per path)

| Event | Fires when… |
|---|---|
| `OnPathStart` | The NPC starts this path (from `Start` or `StartPath`). |
| `OnPathCompleted` | The NPC reaches the end of the path (every lap for Loop/PingPong). |
| `OnWaitStarted` | The NPC begins waiting at a waypoint with a wait time. |
| `OnWaitEnded` | A waypoint wait finishes and the NPC resumes walking. |

---

## WayPoint : MonoBehaviour

Marks a GameObject as a navigation waypoint. Created automatically when placing waypoints from the
custom editor, or added manually.

| Member | Type | Description |
|---|---|---|
| `waypoint` | `Transform` | This object's transform (auto-assigned in `Awake`). |
| `WaitTime` | `float` | Seconds the NPC pauses here on arrival (0 = no pause). |
| `WaitVariance` | `float` | Random ± range applied to `WaitTime`. |
| `Speed` | `float` | Per-waypoint speed override (0 = use the NPC's base speed). |
| `Weight` | `float` | Selection weight for `Random` mode (higher = more likely). |
| `InTangent` / `OutTangent` | `Vector3` | Bezier handle offsets (local space). |
| `InWorld` / `OutWorld` | `Vector3` | World-space positions of those handles. |
| `TangentsInitialized` | `bool` | Whether tangents have been explicitly set. |
| `Curves` | `List<Vector3>` | Cached smoothed-curve samples to the next waypoint. |

### Events

| Event | Fires when… |
|---|---|
| `OnWaypointReached` | An NPC reaches this waypoint. |

---

## WaypointPathState (struct)

Serializable snapshot of a `WaypointPath`'s runtime progress, produced by `SaveState` and consumed by
`LoadState`.

| Field | Type | Description |
|---|---|---|
| `pathIndex` | `int` | Active path index at save time. |
| `waypointIndex` | `int` | Current target waypoint at save time. |
| `loopDirection` | `bool` | PingPong direction (true = heading back to the start). |
| `interruptStack` | `Vector2Int[]` | Saved interrupt stack as (pathIndex, waypointIndex) pairs. |
| `canWalk` | `bool` | Whether the NPC was allowed to walk at save time. |

---

## WaypointPathEditor (Editor only)

Custom editor for the `WaypointPath` component. Provides:

- A UIElements-based custom inspector (header dashboard, NPC settings, per-path foldouts)
- Interactive Scene View waypoint placement (click-to-place with a live HUD)
- Path and label visualization toggles
- Draggable Bezier tangent handles
- Tidy hierarchy folders for spawned waypoints, with full undo support

This class is in the `WaypointPathSystem.Editor` namespace and only compiles in the Unity Editor.
