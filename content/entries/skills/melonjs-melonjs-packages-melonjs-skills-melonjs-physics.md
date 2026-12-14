---
slug: melonjs-melonjs-packages-melonjs-skills-melonjs-physics
name: physics
tagline: "Use this skill for collision, physics bodies, movement, and spatial
  queries in melonJS: the built-in SAT world and the planck, matter, Rapier and
  Rapi"
summary: "Start with the built-in. It is the default for a reason: no
  dependency, the smallest bundle, and its position-based model is what most 2D
  games actually want — a platformer's jump arc is a designed curve, not a
  simula..."
categories:
  - media-creative
tags:
  - 2d
  - 3d
  - agent-skills
  - canvas
status: active
quality_percentile: 57
selection_reason: quality_percentile
first_seen: 2026-10-26
last_updated: 2026-12-14T17:05:36.877Z
source:
  kind: github_repo
  repo: melonjs/melonJS
  subpath: packages/melonjs/skills/melonjs-physics
  official_vendor: false
  license: MIT
signals:
  stars: 6562
  last_commit: 2026-12-14T10:17:36Z
  stars_delta_7d: 17
  stars_growth_pct: 0.3
  trending_score: 17.04
  velocity_source: snapshot_delta
  sparkline_4w:
    - 6517
    - 6536
    - 6545
    - 6562
language: en
needs_keys: false
prerequisites: []
readme_source:
  repo: melonjs/melonJS
  path: packages/melonjs/skills/melonjs-physics/SKILL.md
  branch: master
  fetched_at: 2026-12-14T17:04:58.751Z
  truncated: true
type: agent_skill
skill:
  skill_name: physics
  description: "Use this skill for collision, physics bodies, movement, and
    spatial queries in melonJS: the built-in SAT world and the planck, matter,
    Rapier and Rapier 3D adapters. Covers bodyDef vs Body, collision types and
    masks, the collision callback family and their firing rules,
    raycast/queryAABB/querySphere, how the adapters differ, and which one to
    pick for a given game. Triggers on: which physics engine, choosing an
    adapter, switching adapters, setAdapter, PhysicsAdapterClass, create,
    rotation collision, rotating body, torque, joints, addJoint, removeJoint,
    hinge, rope, weld, slider, stacking, Body, bodyDef, collision,
    collisionType, collisionMask, onCollision, onCollisionStart,
    onCollisionActive, raycast, queryAABB, querySphere, raycast3d,
    PlanckAdapter, MatterAdapter, RapierAdapter, Rapier3dAdapter, enableCcd,
    gravity, velocity, applyForce, isGrounded, isSleeping, isSensor, isTrigger,
    onShapeCollisionStart, kinematic, subSteps, pixelsPerMeter, Box3d, Sphere,
    getBodyShapes, Capsule3d, TriangleMesh3d, slope, SAT."
  folder_path: packages/melonjs/skills/melonjs-physics
  extra_files: []
  pack_total_skills: 25
  is_pack_primary: false
  clients:
    - claude-code
    - codex
    - antigravity
  pack_slug: melonjs-melonjs
---

# Physics and collision
> melonJS has a built-in SAT collision world and three optional rigid-body
> adapters. Movement, collision callbacks and spatial queries all behave
> differently depending on which is active — and several of the differences fail
> silently.

## Choosing a world

| | when | joints (`world.addJoint()`) |
|---|---|---|
| **built-in** (default) | Arcade-style: platformers, top-down games. Fast, position-based, not Newtonian. | ❌ throws |
| **`@melonjs/planck-adapter`** | Full rigid-body dynamics: stacking, realistic restitution. | ✅ hinge, rope, weld, slider |
| **`@melonjs/matter-adapter`** | Same class of thing, backed by matter-js. | ❌ throws (matter's own constraints, through `adapter.matter`) |
| **`@melonjs/rapier2d-adapter`** | Same again, backed by Rapier compiled to WebAssembly: many bodies, per-body continuous collision, a character controller. Loaded asynchronously. | ✅ hinge, rope, weld, slider |
| **`@melonjs/rapier3d-adapter`** | A `Camera3d` game whose bodies move, tumble and stack in 3D, written back onto a `Mesh` or `GLTFModel`. 3D shapes only. Loaded asynchronously. | ✅ the same four, with 3D anchors and axes |

### Picking one

Start with the built-in. It is the default for a reason: no dependency, the
smallest bundle, and its position-based model is what most 2D games actually
want — a platformer's jump arc is a designed curve, not a simulated one, and
tuning gravity against a solver you are fighting is a bad afternoon.

**Move to an adapter when the game needs something the builtin cannot express**,
and these are the usual triggers:

- **Rotation that collides.** The clearest signal. The builtin's SAT never reads
  `body.angle`, so a spinning shape collides as though it never turned. See
  the note in *Built-in world quirks* below.
- **Torque, angular velocity, or spin from an impact.** Anything that should
  start turning *because* it was hit.
- **Joints and constraints** — ragdolls, chains, ropes, vehicles, hinged doors.
  The builtin has no concept of them.
- **Stacking and resting contacts.** Boxes that pile up and stay put need an
  iterative solver. The builtin resolves each contact once per step with no
  iteration pass, which splits three ways. A dynamic body resting on STATIC
  geometry is exact, to the pixel, which is the platformer case it exists for.
  A body squeezed between a dynamic body and static geometry is exact too: the
  immovable side gets the casting vote and the other body absorbs the whole
  correction, so a crate shoved against a wall stops at the wall. But a body
  squeezed between two DYNAMIC bodies has no immovable side to defer to, so
  those per-pair corrections still compete and it comes to rest slightly
  overlapping. Three stacked 44px boxes rest flush on the floor with about 2px
  of overlap inside the pile, and stay there: a stable equilibrium, not jitter
  you can wait out or tune away.
- **Believable restitution and friction**, where a ball's bounce height and roll
  should follow from its material rather than from code you wrote per case.

**Stay on the built-in when** the game is grid or tile based, movement is
authored rather than simulated, collision is "did these two boxes touch" plus a
push-out, or you are shipping to a tight bundle budget. Tiled maps, `Trigger`
and `Collectable` all work on every backend, so this is not a fork in the road
for level content.

**planck, matter or Rapier?** All three are real rigid-body engines and any
will do; the adapters expose the same portable API, so a game can switch with
an import change and a gravity re-tune.

- **planck** (a Box2D port) is the more accurate and the more predictable under
  stress: better stacking, better joint behaviour, continuous collision for
  fast movers. Box2D's `bullet` mode is not a `bodyDef` field: set it on the
  native body with `(this.body as PlanckAdapter.Body).setBullet(true)`. It
  works in **metres**, so it has a `pixelsPerMeter` scale to think about, and
  its tuning vocabulary is Box2D's.
- **matter-js** works directly in **pixels**, which makes it the gentler
  introduction, and its compound bodies and constraints are pleasant to author.
  It is the softer solver: stacks settle less crisply, and it has no continuous
  collision, so fast bodies need `subSteps`.
- **Rapier** (`@melonjs/rapier2d-adapter`) is a Rust engine compiled to
  WebAssembly. It handles many bodies at once, has continuous collision per
  body for fast projectiles (`(this.body as RapierAdapter.Body).enableCcd(true)`),
  a kinematic character controller, and simulates a concave polygon exactly.
  It works in **metres** like planck, with the same `pixelsPerMeter`. The cost
  is the download: about 3 MB of WebAssembly, fetched and compiled on demand,
  so the adapter must be made with `await RapierAdapter.create()`.

**By game type**, the same choice from the other end:

| game | adapter | why |
|---|---|---|
| tile platformer, jumps authored as curves | built-in | movement is designed, not simulated; a body resting on flat static ground is exact to the pixel |
| platformer with slopes the player stands still on | any rigid-body adapter | the built-in has no surface friction, so a body on an incline slides down it. Walking up one is your own code on matter and planck (the `platformer-matter` example snaps its player onto sensor slopes); Rapier's character controller does it, through Rapier's own API, not the portable one |
| platformer with moving platforms that carry the player | planck or Rapier | true kinematic bodies, moved by their velocity; the built-in and matter build a dynamic body for `kinematic` |
| top-down RPG or adventure, grid or tile puzzle | built-in | collision is "did these touch" plus a push-out; no dependency, smallest bundle |
| shoot-'em-up, bullet hell | built-in | bullets need detection, not a physical response |
| 2.5D with height: isometric, beat-'em-up lanes | built-in | `Box3d`, `Sphere` and `Capsule3d` that never turn; the 2D engines refuse them |
| 3D platformer or adventure under `Camera3d`: a character that walks, jumps and collects on a level made of models | built-in | a `Capsule3d` or a `Sphere` is exact on a `TriangleMesh3d` since 20.19: it lands, climbs slopes up to 45°, stands still on them and stops at walls, with nothing to download. See `melonjs-3d`, "A character on a level" |
| 3D under `Camera3d`: props that tumble, towers that topple, a ball rolling over terrain | Rapier 3D | bodies turn in 3D and collide as turned; exact capsules, convex hulls and triangle-mesh terrain, continuous collision. The built-in never turns a body, and has no convex hulls |
| fighting game or brawler, hitboxes and hurtboxes on one body | built-in, planck or Rapier | matter ignores a shape's own `collisionType`, `collisionMask` and `isTrigger` |
| stacking, towers, catapult and destruction puzzles | planck, or Rapier for many pieces | an iterative solver keeps a pile crisp; Rapier is built for many bodies at once |
| pool, billiards, mini-golf: few bodies, a capped top speed | any rigid-body adapter, matter included | give matter enough `subSteps` that a ball moves less than its radius per sub-step: the `pool-matter` example's break, about 30 px a frame on 16 px balls, runs on 2 |
| pinball, physical bullets: bodies much faster than their own size, with no useful cap | planck or Rapier | continuous collision (planck's `setBullet`, Rapier's `enableCcd`); matter has none, and each sub-step is a full extra solve |
| vehicles, ragdolls, ropes, chains, doors, lifts | planck or Rapier | `world.addJoint()` makes hinge, rope, weld and slider joints the same way on both; matter has only its own constraints, through `adapter.matter` |
| casual physics toy, prototype, game jam | matter | it works in pixels, so there is nothing to convert; its softer stacking does not show |
| sandbox with lots of debris | Rapier | many bodies at once, concave pieces simulated exactly |
| playable ad, size-capped portal, instant load | built-in, not Rapier | Rapier downloads and compiles about 3 MB of WebAssembly |

One game can use more than one: `world.setAdapter()` swaps the backend between
screens, so a platformer on the built-in can run a physics mini-game on planck
(see [Switching adapters while the game runs](#switching-adapters-while-the-game-runs)).

An adapter is an `Application` setting, not a plugin:

```js
import { PlanckAdapter } from "@melonjs/planck-adapter";

const app = new Application(800, 600, {
    parent: "screen",
    physic: await PlanckAdapter.create({
        gravity: { x: 0, y: 320 },   // pixels/s², default {x: 0, y: 320}
        pixelsPerMeter: 32,          // default 32
        subSteps: 2,                 // default 1
    }),
});
await app.init();
```

**Make an adapter with `await X.create(options)`.** Every adapter class has
the same static pair (`PhysicsAdapterClass`): `load()` resolves once the
adapter can be built, and `create()` waits for it, then constructs. The
builtin, matter and planck adapters are plain JavaScript, so their `load()`
resolves at once and `new X(options)` is equivalent and still supported; an
adapter whose engine is WebAssembly downloads and compiles it in `load()`, and
only `create()` works for it without a prior `load()`. Write `create()` and
the code is the same for every adapter.

The Rapier adapter is that case. `new RapierAdapter()` before its `load()` has
finished throws "Rapier is not loaded yet"; `RapierAdapter.loaded` says
whether it has. `load()` returns one shared promise, so start it early and the
download runs alongside the game's own assets:

```js
const rapierReady = RapierAdapter.load();   // starts the download now
await loader.preload(assets);
await rapierReady;
app.world.setAdapter(new RapierAdapter());
```

**Better: load it behind the loading screen.** Rapier (about 3 MB for 2D,
4.3 MB for 3D) is usually the largest thing a game downloads, and the loading
screen only counts what goes through the loader. Teach the loader an asset
type for it, list it with the other assets, and switch once they are in. The
same works for the 2D and 3D adapters:

```js
// once per page: registering the same type twice logs a warning
loader.setParser("rapier", (_asset, onload, onerror) => {
    RapierAdapter.load().then(() => onload(), onerror); // or Rapier3dAdapter
    return 1; // one asset, for the progress bar
});

// no `physic` option: the built-in physics runs until the switch
const app = new Application(800, 600, { parent: "screen" });
await app.init();
await loader.preload([{ name: "rapier", type: "rapier", src: "" }, ...assets]);
app.world.setAdapter(new RapierAdapter({ gravity: { x: 0, y: 900 } }));
// build the scene here
```

`setAdapter()` rebuilds any body made before it from its `bodyDef`, turned as
it stood (a body a 3D adapter tilted keeps its whole rotation on an adapter
with `setRotation`, since 20.16), so the order is safe either way; building the scene after the switch skips that
rebuild. Do not `await X.create()` inside the `Application` settings for a
WebAssembly adapter: the page stays blank, with no loading screen, while
it downloads.

`PlanckAdapter` also takes `velocityIterations` (default `8`) and
`positionIterations` (default `3`). `MatterAdapter` takes a different set —
`gravity` (default `{x: 0, y: 1}`, matter's own convention), `subSteps` and
`matterEngineOptions`; it has no `pixelsPerMeter` because it already works in
pixels. `RapierAdapter` takes `gravity` (pixels/s², default `{x: 0, y: 320}`),
`pixelsPerMeter` (default `32`) and `subSteps` (default `1`); Rapier's own
solver settings stay writable on `adapter.world.integrationParameters`.

`subSteps` is the anti-tunnelling knob when per-frame motion exceeds a body
radius. matter and planck clear forces after every sub-step, so a force applied
once per frame acts on the first sub-step only: raising `subSteps` weakens
every `applyForce`, and forces need re-tuning after it changes. Rapier keeps a
force for the whole frame, across every sub-step, so its forces do not change.

Pick **one** adapter per game (it can be switched later, see
[Switching adapters while the game runs](#switching-adapters-while-the-game-runs));
`physic: "none"` disables physics entirely — `world.step` skips the simulation
and the world behaves as a pure scene graph.

**Gravity is a different unit in every backend, and the defaults are NOT the
same speed.** Each is "Earth-like" in its own convention, but measured against
each other by timing a 200px free fall in one scene:

| backend | default | unit | measured fall |
|---|---|---|---|
| built-in | `0.98` | pixels per STEP², 60 steps a second | **~3600 px/s²** |
| matter | `{x: 0, y: 1}` | matter's own, after its internal `gravity.scale` | **~900 px/s²** |
| planck | `320` | pixels per second² | **~330 px/s²** |
| rapier | `320` | pixels per second², as planck | **~320 px/s²** |

That is a roughly **elevenfold spread**, so swapping the built-in world for an
adapter and keeping everything else the same makes the whole game feel
different. It is not a bug in either one: they simply do not share a unit.

To match a backend you are porting FROM, pick a target in px/s² and convert,
scaling each default by its measured fall: planck and Rapier take it directly;
matter takes `target / 900`; the built-in takes `0.98 * target / 3600`,
because it applies gravity per step, 60 steps a second, rather than per
second. Passing one number to two of them compares nothing:
hand planck matter's `{x: 0, y: 1}` and it runs at a three-hundredth of Earth
gravity.

That mistake is quiet and it does not look like a gravity problem. Bodies fall
slowly enough that a spawner keeping a fixed interval starts constructing them
inside each other, and **a body born overlapping another is outside what a
solver promises to fix**: the contact normals of an interlocked pair can cancel
out, leaving the position solver with nowhere to push. The symptom is two
shapes permanently fused at rest, which reads as a broken collision shape
rather than as a bad gravity constant. Spawn clear of anything already there.

`world.physic` carries the active adapter's label (`"builtin"`, `"planck"`,
`"matter"`, `"rapier"`, `"rapier3d"`, `"none"`), so game code can branch without importing
the class.

### Switching adapters while the game runs

`world.adapter` is read-only. `app.world.setAdapter(adapter)` replaces it, for
example to move from planck to matter between two screens:

```ts
import { MatterAdapter } from "@melonjs/matter-adapter";

app.world.setAdapter(await MatterAdapter.create({ gravity: { x: 0, y: 1 } }));
```

The old adapter is destroyed, and the new one builds every body in the world
again from its renderable's `bodyDef`, where the renderable stands and at
the angle its body had.
`world.physic` takes the new adapter's label.

- The joints `world.addJoint()` made are built again too, after the bodies,
  and the handles keep working (see [Joints](#joints-hinges-ropes-welds-and-sliders)).
  Switching to an adapter without joints (built-in, matter) drops them, and
  `setAdapter()` throws once the switch is complete; remove them first with
  `world.removeJoint()` when the switch is meant.
- Nothing else carries over: velocities, forces and contacts start from rest,
  and gravity is the new adapter's own, in its own unit (see the table
  above).
- A body added with a direct `adapter.addBody()` call rather than a `bodyDef`
  is not built again. A legacy `Body` without a `bodyDef` works on the
  built-in adapter only.
- Called from a collision handler, the swap waits for the end of the physics
  step, so `world.adapter` is still the old adapter for the rest of that
  handler.
- Code that kept the old adapter in a field (`this.adapter = app.world.adapter`)
  must read `app.world.adapter` again after the swap.

## Two ways to declare a body

**`bodyDef`** — declarative, portable, works on every adapter. Prefer it.

```js
class Player extends Sprite {
    constructor(x, y, settings) {
        super(x, y, settings);
        this.bodyDef = {
            type: "dynamic",
            shapes: [ /* … */ ],
            collisionType: collision.types.PLAYER_OBJECT,
            collisionMask: collision.types.WORLD_SHAPE | collision.types.ENEMY_OBJECT,
            restitution: 0.2,
        };
    }
}
```

The engine forwards it to the active adapter when the renderable is added with
`Container.addChild`, and only if that container is already attached to the root
world; the broadphase picks the renderable up on the next `world.update()`.
Nesting is fine: adding a container registers the body of every renderable
below it, at any depth, and removing it — destroyed, pooled or kept alive —
takes them all out again, so moving a whole group with `other.addChild(group)`
keeps each body simulated, once. A persistent container's children keep their
bodies through `world.reset()` (a state change or `level.load`).
Calling `adapter.addBody()` yourself registers the body but leaves the
renderable out of the scene graph. On the built-in adapter that body is then
outside the broadphase, so it never collides, and it does not move either
unless the renderable has `alwaysUpdate` set. On matter, planck and Rapier the
body is in the engine's world and collides, but its renderable is never drawn.

`type` is `"static"`, `"dynamic"` or `"kinematic"`, but only planck and Rapier
have a kinematic body: moved by its velocity (`setVelocity`), not by gravity.
The built-in and matter adapters build `"kinematic"` as a dynamic body, which
falls under gravity. For a moving platform that works on every backend, use
`type: "static"` and move it with `app.world.adapter.setPosition()`.

**`fixedRotation` follows the engine, so bodies rotate.** matter, planck and
Rapier all default it to `false`, and so do their adapters (from matter-adapter
1.4.0 and planck-adapter 1.5.0). Pass `fixedRotation: true` for anything that must
stay upright, such as a platformer actor. Earlier adapter versions locked
rotation unless told otherwise, which inverted the engine they wrap: bodies
landed holding whatever angle they were given and no collision could turn them,
while `setAngle()` still worked, so a body could look rotated while being
unable to rotate.

`frictionAir` damps **rotation as well as translation** on matter, planck and
Rapier, so
it is also what settles a spin. Left at `0` a body that starts turning never
stops, which only became visible once rotation stopped being locked. The same
holds for `adapter.setFrictionAir()` at runtime (on planck, from
planck-adapter 1.7.0).

Other portable `bodyDef` fields: `density`, `frictionAir` (number or `{x, y}`),
`friction`, `restitution`, `gravityScale`, `maxVelocity`, `fixedRotation`,
`isSensor`, `userData`. Not every adapter honours every one. The built-in
adapter ignores `friction` and `fixedRotation`, and no adapter reads
`userData`. The built-in maps `frictionAir` onto its per-axis `body.friction`
vector, a per-step deceleration in pixels rather than the damping the adapters
use (a fraction per step on matter, a rate per second on planck and Rapier), so
the same number is not the same drag. The adapters average an `{x, y}` value
into one.

**`new Body(this, shape)`** — the built-in-native API. Fine, but ties the entity
to the built-in world.

### Per-shape filtering and triggers

A shape in `shapes` may carry its own `collisionType`, `collisionMask`,
`isTrigger` (default `false`) and `isActive` (default `true`). On the built-in
adapter a shape can only **narrow** what its body allows: the body's type/mask
are checked first. On planck and Rapier a shape's own `collisionType` /
`collisionMask` replace the body's for that shape, so they can widen it too.
matter filters per body and ignores them.

```js
const feet = new Rect(0, 24, 32, 8);
feet.collisionMask = collision.types.WORLD_SHAPE;
const torso = new Rect(0, 0, 32, 24);
torso.collisionMask = collision.types.ENEMY_OBJECT;
torso.isTrigger = true;      // detects hits, never gets pushed by them
```

`isActive: false` removes the shape from the narrow phase *and* from raycasts
without shrinking the body's bounds, on every backend. matter, planck and
Rapier read it only when the body is built, so after changing it call
`app.world.adapter.updateShape(renderable, renderable.bodyDef.shapes)`, which
works on every adapter. On those three `updateShape()` builds a new body: its
velocity carries over, and on planck and Rapier its angle and the joints
`world.addJoint()` made too; on matter the angle does not. On planck, called
from a collision handler, it takes effect when the step ends. The Rapier 3D
adapter keeps the body and replaces its colliders, so everything set on it at
run time, its joints and the handle on `renderable.body` stay. The built-in also
reads `isActive` live, from the shapes the body holds; those are not always
the ones you authored, since a `Rect` is stored as a converted `Polygon`, so
toggle `body.getShape(i)` there.

`isTrigger` works on the built-in, planck and Rapier; matter ignores it, as it
does the per-shape filter. Under planck and Rapier the body-wide setters
(`setCollisionType` / `setCollisionMask` / `setSensor`) write every shape and
so overwrite per-shape values.

For contacts reported per *shape pair* rather than per body pair, define
`onShapeCollisionStart` / `onShapeCollisionActive` / `onShapeCollisionEnd`.
Declaring at least one of them opts into shape-pair enumeration; declaring none
costs nothing.

### Shapes drawn in a physics-shape editor

A visual collision-shape editor exports a JSON file holding a map of body name
to the fixtures authored for it. Preload it like any other JSON, then name it
from `bodyDef.shapes` with `id` naming the body to read:

```js
// in the preloader
{ name: "shapes", type: "json", src: "data/physics/shapes.json" }

// then, on the renderable
this.bodyDef = { type: "dynamic", shapes: "shapes", id: "hotdog" };
```

This works identically on every adapter — the file is
resolved into real shapes before any adapter is handed the definition. Circles
and polygons both load, and a concave outline (exported already decomposed into
convex pieces) becomes one `Polygon` per piece.

The density, friction and bounce the shapes were authored with are carried onto
the body definition too, each honoured by whichever backends support it — the
built-in adapter ignores contact `friction`, as it does for a hand-written
definition. The format carries these per fixture, but the built-in and matter
cannot honour that, so they reduce onto the body and a file whose fixtures
disagree warns. An
explicit field on the definition always wins:

```js
// bounces at 0.9 whatever the file says
this.bodyDef = { type: "dynamic", shapes: "shapes", id: "hotdog", restitution: 0.9 };
```

The exporting tool's own filter block is **not** read, in any spelling. Its
category and mask bits are numbers in that tool's namespace rather than
{@link collision.types}, and a template writes its defaults for every fixture
whether or not you set anything — importing them would silently tag a shape as
something it is not and stop it colliding. Set `collisionType` / `collisionMask`
on the body definition instead. A file written by hand may carry those two names
per fixture, and `isSensor`, which mean the same thing here as there.

Authored shapes and imported ones can sit in the same list.

Two bodies must never share one `shapes` array: a body **owns** its shapes and
rotating it mutates them in place. Naming the file sidesteps this — every body
resolved from it mints its own shapes.

`Body#fromJSON()` and passing an exported list to `addShape()` are the old,
built-in-only spelling of this and are deprecated since 20.7.0.

### Which shapes each backend can actually simulate

| shape | builtin | matter | planck | rapier |
|---|---|---|---|---|
| `Rect` | exact | exact | exact | exact |
| convex `Polygon` | exact | exact | exact, up to 12 vertices | exact, all its points |
| concave `Polygon` | **wrong**: SAT is convex-only | exact, split into convex parts | its convex hull | exact, as triangles |
| `RoundRect` | exact | exact | sampled down to 12 vertices | exact, all its points |
| `Ellipse` | exact | circle of the average radius | circle of the average radius | circle of the average radius |
| `Line` | exact | thin quad along the segment | thin quad along the segment | exact segment on a static or kinematic body, thin quad on a dynamic one |
| `Box3d`, `Sphere` | exact, and in 3D | **throws** | **throws** | **throws** |
| `Capsule3d` | exact, upright, against a capsule, a sphere, a box and a triangle mesh (20.19; its bounding `Box3d` before); its bounding rectangle against a 2D shape | **throws** | **throws** | **throws** |
| `TriangleMesh3d` | exact against a `Sphere` and a `Capsule3d`, from its triangles' fronts (20.19); **its bounding `Box3d`** against anything else, and before | **throws** | **throws** | **throws** |
| `ConvexHull3d` | **its bounding `Box3d`** | **throws** | **throws** | **throws** |
| `Point` | supported | **throws** | **throws** | **throws** |

`@melonjs/rapier3d-adapter` is the other way round: it builds every 3D shape
exactly (a capsule, a convex polyhedron, a triangle mesh) and refuses every 2D
one, which has no depth. See [3D bodies](#3d-bodies-the-vector3d-api).

Two of those are worth knowing before you author geometry. Box2D caps a
polygon's vertex count and says nothing when you go over: measured, a
16-point outline comes back with 12 vertices and a 36-point one collapses
from 70x36 to 47x18. A `RoundRect` carries 36 points, four corners of nine
arc segments each, so it is the usual way to meet that cap; the adapter now
samples it down and keeps the extent. Rapier has no such cap. Anything the 2D
backends cannot express is refused loudly on each of them, rather than leaving a
body with no collision geometry that silently never collides.

A concave polygon is a third. A Tiled map is safe: the loader splits a
concave collision polygon into convex triangles before any backend sees it,
and a shape editor exports one already split. A concave `Polygon` you build
yourself is simulated exactly by matter (split into convex parts) and Rapier
(as triangles); the built-in tests it as if it were convex and planck fills it
in to its hull, so on those two split it into convex pieces yourself.

A polygon may be wound either way: its edge normals are oriented outward from
its signed area. Before 20.13 they pointed inward on a counter-clockwise
polygon — a Tiled polygon drawn that way, anything mirrored with
`scale(-1, 1)` or a `Rect` of negative width — and the built-in circle test
then collided a circle with it from tens of pixels away, as soon as their
bounding boxes met. Polygon against polygon was never affected.

Whatever a backend really simulates is what `getBodyShapes()` reports, so the
debug panel is the fastest way to see an approximation for what it is.

### `Line` shapes, and why slopes need a rigid-body adapter

A `Line` is two points and no area, and it is what Tiled emits for every
polyline, so it is the natural way to author a slope or a strip of ground.
matter and planck have no segment primitive, so both simulate one as a
thin quad following the segment (2px), which is what `getBodyShapes()` reports
back. Before 20.7 each substituted something of its own instead: matter the
line's bounding box, planck a one-metre square wherever the body happened to
be. Neither logged anything. Rapier has a segment, and uses it on a static or
kinematic body, which is what Tiled terrain is; on a dynamic body, where a
segment would carry no mass, it uses the same 2px quad.

The builtin solver resolves a sloped segment too, and correctly: a body lands
on it and SLIDES down it, holding a constant distance from the surface while
its x advances. What it has no notion of is SURFACE friction. `def.friction`
is ignored entirely and `body.friction` is a per-step velocity damping vector
fed from `def.frictionAir`, so nothing removes the tangential component of
gravity. A body on an incline therefore accelerates down it forever and leaves
at the end, and in a valley of segments it swings from arm to arm for a while
before coming to rest on the flat. (It used to escape through an arm instead;
that was a separate defect in how a body was separated from a shape list, fixed
in 20.7.)

matter, planck and Rapier all have real surface friction, so the same valley
holds a body still.

**Several shapes on one body.** A Tiled polyline arrives as ONE body carrying
one shape per segment, and until 20.7 a body resting on such a ground could
sink through one of the segments and drop out. The narrowphase reports the
FIRST overlapping shape pair it finds, and the compound resolution pass
re-ran that same first-hit-wins scan, so it kept re-resolving the pair it had
already resolved while a neighbour was penetrated unmeasured. Every pair is
enumerated now. If you are ever diagnosing something similar, the experiment
that localises it is to re-run the same geometry as SEVERAL single-shape
bodies: if that holds and one multi-shape body does not, the fault is in the
compound path rather than in the shape type.

Do not diagnose this by dropping a body and reading its final `y`. A body that
slid off the end of a ramp and a body that fell straight through it both end up
far below, and they look identical in that one number. Track the body against
the surface height at its CURRENT x instead: riding the slope shows a constant
offset while x advances.

So segments collide on every backend. If you need a body to come to REST on a
sloped one, use a rigid-body adapter, or damp it yourself: the builtin will slide
it down the incline indefinitely. The `Line Collision` example draws the
authored segment against the geometry each backend reports, which is the
quickest way to see what a backend is really simulating.

### `anchorPoint` moves the collision shapes with the drawing

`anchorPoint` says where in its own bounds a renderable sits on its `pos`:
`updateBounds()` translates its bounds by `-width * anchorPoint.x, -height *
anchorPoint.y`, and `preDraw` shifts its rendering by the same amount. A
body's collision shapes are measured from that same frame, so a shape of
`new Rect(0, 0, width, height)` covers the sprite whatever the anchor is, and
a shape's own `pos` still offsets it inside that frame (a small hitbox at the
feet, a hurtbox at the head).

**That frame's origin is its TOP-LEFT corner, which is the trap for a small
shape.** `new Rect(0, 0, w, h)` reads naturally because it spans the frame.
A circle or a `Sphere` does not span anything, so `new Sphere(0, 0, 0, r)` on
a centre-anchored sprite sits on the sprite's corner, not on the sprite. Put
it at half the frame:

```js
// centred on a 24x128 sprite whose anchorPoint is (0.5, 0.5)
bolt.bodyDef = { type: "dynamic", shapes: [new Sphere(24 / 2, 128 / 2, 0, r)] };
```

Measured on exactly that sprite: with the shape at `(0, 0, 0)`,
`adapter.getBodyShapes()` reported it at `(-12, -64)` — **64 units up the
screen, four times its own radius** — so the projectile collided well away
from where the player saw it, in a way that still looked like a working game
because the targets were large.

The offset comes from the renderable's own `width` / `height`, NOT from what
it draws at. Scale a sprite through `currentTransform` and those stay the
texture's size, so the half-frame term is half the texture, not half the
drawn quad. The debug overlay is the quickest confirmation: the red shape
should sit on the art.

This was broken until 20.7: shapes were measured from `pos` regardless of the
anchor, so anything not anchored at its top-left corner collided where it was
not drawn, by half a body at the default centred anchor and by a full body
height at the bottom anchor a platformer actor uses. If you compensated by
offsetting your shapes by hand, remove those offsets. `Entity` and Tiled
objects set their own anchor to `(0, 0)`, so nothing built either of those
ways is affected.

The debug panel is the quickest check: green is the renderable's bounds, red
is what actually collides, and the two now agree.

One renderable does not take that offset at all: one that has cleared
`applyAnchorTransform`, the flag `preDraw` reads before shifting anything.
`GLTFModel` sets it `false` outright and `Mesh` clears it under a `Camera3d`,
because both emit world coordinates and pivot about their own model origin
rather than a bounds box, so they draw at `pos` whatever their `anchorPoint`
still holds. Their bodies are built there too, on every backend, and
`raycast3d` reports hits in that same frame. If you clear the flag on a
renderable of your own, the same applies: you place it, and your shapes are
measured from `pos`.

### `autoTransform: false` opts out of rotated bounds

`updateBounds()` only applies `currentTransform` when `autoTransform` is
`true`. Turn it off and the renderable's bounds stay the UNROTATED frame
while the sprite turns inside them, which quietly feeds a wrong box to
frustum culling and to the broadphase. Measured on a 60x20 box at 90
degrees: `20x60` with `autoTransform` on, `60x20` with it off.

That flag means "I place myself", so it is a fair contract, but reach for it
only when you really are drawing in your own frame, and remember the bounds
are yours to keep honest then.

## Move with forces, not by assigning position

```js
// ✗ the adapters overwrite this from the engine body every step
this.pos.x += this.speed;

// ✓ portable — works on every adapter
this.body.applyForce(thrustX, 0);
this.body.setVelocity(vx, vy);

// ✓ built-in only — `force` and `maxVel` are BuiltinAdapter Body fields
this.body.force.x = this.body.maxVel.x;
```

`maxVel` is what turns a force into a speed, so the two are set together. Use
the setters rather than writing the vectors — both take an optional THIRD
argument for the depth axis, left unchanged when omitted, so a 2D call keeps
its behaviour:

```js
this.body.setMaxVelocity(3, 15);   // walk speed, jump speed
this.body.setFriction(0.4, 0);     // ground drag, none vertically
```

`friction` here is per-axis per-step velocity damping, not a surface
coefficient — see the built-in quirks below.

These two are methods of the built-in `Body` and are not functions on matter,
planck or Rapier. The portable forms go through the adapter, or the
`bodyDef`'s `maxVelocity` / `frictionAir`:

```js
app.world.adapter.setMaxVelocity(this, { x: 3, y: 15 });
app.world.adapter.setFrictionAir(this, { x: 0.4, y: 0 }); // the adapters average the axes
```

A velocity cap is in the adapter's velocity unit: pixels per step on the
built-in and matter, pixels per second on planck and Rapier (see *Porting*
below).

### Jumping, and a second jump in the air

`isGrounded()` is the whole test for "may jump", and a second jump is a count
the game keeps. Nothing else is needed, on any adapter that has `isGrounded`
(see *Porting*):

```js
// "jump" is bound with its lock, so that one press is one jump:
// input.bindKey(input.KEY.SPACE, "jump", true);
update(dt) {
    if (app.world.adapter.isGrounded(this)) {
        this.jumpsLeft = 2;                    // on the ground: both are back
    }
    if (input.isKeyPressed("jump") && this.jumpsLeft > 0) {
        const v = this.body.getVelocity();
        this.body.setVelocity(v.x, -JUMP);     // up is -Y
        this.jumpsLeft--;
    }
    return super.update(dt);
}
```

- **Do not set `body.jumping`.** It is a legacy flag of the built-in `Body`
  that the engine never sets and only clears, from when the ground test was
  `!body.jumping && !body.falling`. `isGrounded()` replaced that test; the
  flag is deprecated since 20.19 and read-only in TypeScript.
- **Walking off a ledge keeps both jumps**, so the first one is taken in the
  air. To allow it for a moment only (coyote time), count the steps since
  `isGrounded()` was last true and take a jump away past a few. The
  [3D Platformer](https://github.com/melonjs/melonJS/tree/master/packages/examples/src/examples/platformer3d)'s
  `Jumping` class does that, remembers a press made just before landing, and
  cuts a jump short on a short press.

### Where body settings go

The adapter setters act on the live body, and a renderable has no body until
it is in the world: `addChild()` builds it from the `bodyDef`. So a body's
settings go in one of three places, never the constructor:

- **What the body starts with: the `bodyDef`.** It is applied every time the
  body is built, so a pooled or re-added renderable gets it back.
- **What is set through the adapter from the start: `onActivateEvent()`.** The
  engine calls it once the renderable is in the world, after its body is
  built, and again each time it comes back (pooled, re-added, its container
  added), so the setting comes back with it. Velocities, angles, spins,
  forces and impulses have no `bodyDef` field: this is where they go.
- **What changes in play: wherever it changes**, in `update()`, a collision
  hook, an input handler.

```js
class Rocket extends Sprite {
    constructor(x, y) {
        super(x, y, { image: "rocket" });
        // what the body starts with
        this.bodyDef = {
            type: "dynamic",
            shapes: [new Rect(0, 0, 16, 32)],
            gravityScale: 0,
            maxVelocity: { x: 600, y: 600 },
        };
        // no body here yet: an adapter setter would throw on the built-in
        // adapter, and do nothing on matter, planck and Rapier
    }

    onActivateEvent() {
        // the body exists, every time the rocket enters the world
        app.world.adapter.setVelocity(this, new Vector2d(0, -300));
        app.world.adapter.setAngle?.(this, -Math.PI / 2);
    }
}
```

| a setting the body starts with | in the `bodyDef` |
|---|---|
| `setStatic(r, true)` | `type: "static"` |
| `setGravityScale(r, s)` | `gravityScale` |
| `setSensor(r, true)` | `isSensor` |
| `setFrictionAir(r, f)` | `frictionAir` |
| `setCollisionType(r, t)` / `setCollisionMask(r, m)` | `collisionType` / `collisionMask` |
| `setMaxVelocity(r, v)` | `maxVelocity` |
| `setVelocity`, `setAngle`, `setAngularVelocity`, `applyForce`, `applyImpulse`, `applyTorque` | none: in `onActivateEvent()` |

`setPosition()` works anywhere: with no body it moves `pos`, where the body
will be built. `setMaxVelocity()` called before the body exists is kept by
matter, planck and Rapier for the body `addChild()` builds (the built-in
throws, and a `bodyDef.maxVelocity` wins), but only that once: a re-added
renderable gets its `bodyDef` back, not the earlier call. Use the `bodyDef`.

Under matter, planck and Rapier, `syncFromPhysics()` copies the engine body's position
back onto `renderable.pos` after every step, so a direct write is simply erased
— no error. The built-in world integrates `pos` in place instead, so a write
survives but fights collision resolution and jitters. To teleport, go through
`adapter.setPosition(renderable, p)` so the engine body moves with it.

## 3D bodies: the `Vector3d` API

The portable calls take a `Vector3d` wherever they take a `Vector2d`:
`setVelocity`, `applyForce`, `applyImpulse` (and their `point`),
`setPosition`, `setAngularVelocity`, and the `gravity` option. A 2D call is
unchanged everywhere, and on a 3D-capable adapter it acts in the plane of the
body: a `Vector2d` velocity keeps the depth velocity, a `Vector2d` position
keeps the depth. A 2D adapter reads `x` and `y` of a `Vector3d` and ignores
`z`. On the body handle, `setVelocity(x, y, z?)` and `applyImpulse(x, y, z?)`
take an optional `z`.

The readers are optional members, present when `capabilities.bodies3d` is
`true` (the built-in and Rapier 3D adapters):

```js
const adapter = app.world.adapter;
adapter.getVelocity3d?.(ball);          // Vector3d
adapter.getRotation?.(crate);           // Quaternion, from the pose it was made in
adapter.setRotation?.(crate, q);
adapter.getAngularVelocity3d?.(crate);  // rad/s about each axis
```

The built-in implements them on what it has: `velZ` / `forceZ` along the depth,
and a turn about Z only (`setRotation` keeps the part of a turn about Z). Its
`setPosition` takes a depth only for a body that lives in 3D (one with a
`Box3d`, `Sphere` or other 3D shape): a flat body keeps its depth, its draw
order, so `setPosition(bullet, gun.pos)` does not copy the gun's draw order
across, though a renderable's `pos` is a 3D vector at run time. The
Rapier 3D adapter is a full 3D solver: bodies turn about every axis, and each
frame the body's turn is written onto the renderable's `currentTransform`, on
top of the one it had when its body was made, so a model keeps its rest pose.

```js
import { Rapier3dAdapter } from "@melonjs/rapier3d-adapter";

const app = new Application(800, 600, {
    cameraClass: Camera3d,
    physic: await Rapier3dAdapter.create(),   // gravity {x: 0, y: 320, z: 0} px/s²
});
await app.init();

crate.bodyDef = { type: "dynamic", shapes: [ConvexHull3d.fromMesh(crate)] };
level.bodyDef = { type: "static", shapes: [TriangleMesh3d.fromMesh(level)] };
app.world.addChild(crate, crate.depth);   // the depth, or autoDepth renumbers it
```

- **Shapes are relative to `pos` and `depth`**, where the body sits; the
  engine's 3D convention holds (Y down, +Z into the screen). `Capsule3d`
  stands along Y; build a model's own outline with `fromMesh`, through its
  transform and scale.
- **`TriangleMesh3d` is for static and kinematic bodies**: terrain and level
  geometry. A moving prop is a `ConvexHull3d`, or several shapes.
- **Move a 3D body with `setPosition` and `setRotation`**, never by writing
  `pos` or `currentTransform`: the next step writes them back from the body.
- **Joints take a `z`**: `anchorA`, `anchorB` and `axis` may carry one, and a
  hinge turns about `axis` (default Z, as in 2D), given in `a`'s own space.
  Bodies are joined as they stand, however each is turned. `maxVelocity`
  takes a `z` too; left out, the depth axis has no cap.
- **On the built-in, a character walks on a level** (since 20.19): a `Sphere`
  or a `Capsule3d` against a static `TriangleMesh3d` is exact, triangle by
  triangle. It lands, climbs a slope up to 45° and stands still on it (gravity
  does not slide it down), stays on the ground walking down, and stops against
  walls and at the foot of a bank steeper than 45°, which it does not ride up. That is enough for a 3D platformer with no adapter:

  ```js
  level.bodyDef = { type: "static", shapes: [TriangleMesh3d.fromMesh(level)] };
  hero.bodyDef = { type: "dynamic", shapes: [new Capsule3d(0, 0, 0, 15, 60)] };
  // each frame: adapter.setVelocity(hero, ...), adapter.isGrounded(hero)
  ```

  What it does not do: step up onto a ledge (a rounded foot rides over a rise
  of up to about three quarters of its radius at walking speed, a kerb or a
  pebble (it is how a round foot meets an edge, not a setting); anything taller is a
  wall, so give stairs a ramp), turn a body,
  or resolve a mesh against anything but those two shapes: a `Box3d` or a hull
  against a mesh meets its bounding box, and the console says so once. Use the
  Rapier 3D adapter for those.
- **A triangle stops a body from its front only** on the built-in: the side
  the model is drawn from, which `fromMesh` reads. A level stops a character
  from where it is seen, and one that got behind a wall walks back in. A mesh
  written by hand faces the way its corners run round `(v1 - v0) × (v2 - v0)`;
  set `mesh.backFaceCollision = true` when its triangles do not all face the
  same way, or for a sheet reached from both sides. The Rapier 3D adapter
  stops a body from both sides always.
- **A fast body can still pass a thin mesh.** One that crosses a triangle
  within a step is put back out, but one that crosses and leaves the
  triangle's outline in the same step is not: keep fall speed
  (`maxVelocity.y`) well under two radii a step, or use the Rapier 3D adapter,
  which has continuous collision (`enableCcd`).
- **On the built-in, a `Capsule3d` is exact against another capsule, a `Sphere`
  and a `Box3d`** (since 20.19): a character rounds the corner of a wall and
  two characters touch at their radius, where a box caught and touched early.
  It stays upright. Before 20.19 it was its bounding box.
- **On the built-in, a hull is its bounding box**, which never turns.
- **Ground, between two bodies with depth, is a surface within 45° of level**
  (since 20.19, and on the Rapier 3D adapter since 1.1.0): `isGrounded()` is
  true on a ramp and false against a wall or a steep bank. Before, and still
  for a 2D body, anything short of about 84° across the screen was ground. In a collision
  handler on a mesh, `response.grounded` says whether the body stands on the
  mesh, to the body's handler and to the mesh's alike:
  `response.overlapN` is the direction of the whole push-out, which in
  a corner points between the floor and the walls.

## Joints: hinges, ropes, welds and sliders

`app.world.addJoint(definition)` joins two bodies. Only two adapters have
joints:

| adapter | `world.addJoint()` | `capabilities.constraints` |
|---|---|---|
| planck | ✅ hinge, rope, weld, slider, each a planck joint | `true` |
| Rapier | ✅ the same four, each a Rapier joint | `true` |
| built-in | ❌ throws, naming the adapter | `false` |
| matter | ❌ throws, naming the adapter. matter's own constraints are still there through `adapter.matter`, in matter-only code | `false` |

Code meant to run on any adapter checks `capabilities.constraints` first:

```ts
if (app.world.adapter.capabilities.constraints) {
    app.world.addJoint({ type: "rope", a: hook, b: lantern });
} else {
    // the built-in or matter adapter: hang the lantern some other way
}
```

| `type` | what it does | settings |
|---|---|---|
| `"hinge"` | the bodies share a point and turn about it: chain links, doors, wheels | `limits`: b's angle minus a's, in radians |
| `"rope"` | the anchors stay within `maxLength` of each other, and can come closer | `maxLength` in pixels; default the distance when made |
| `"weld"` | the bodies move as one, in the pose they had when joined | |
| `"slider"` | b slides along `axis`, and the angle between the bodies stays as it was when joined (b turns with a): lifts, pistons | `axis` in a's space; `limits` in pixels along it |

- **Add both renderables first.** The joint needs their bodies, which
  `addChild()` builds; `addJoint()` throws for a renderable not in the world,
  and for an unknown `type`.
- **Anchors are in pixels, in each renderable's own space**: the space its
  `bodyDef` shapes are written in, so `{ x: 0, y: 0 }` is the top-left of its
  drawn frame whatever its `anchorPoint`.
- **Default anchors hold the bodies where they stand.** `anchorB` defaults to
  the centre of b's body and `anchorA` to the point of a under it; a rope
  joins the two centres. A slider's `limits` then count from where b starts.
- **`collideConnected`** defaults to `false`: the two joined bodies pass
  through each other.

```ts
// a chain of 6 x 16 links hanging from a static hook, all with a bodyDef
app.world.addChild(hook);
let previous = hook;
for (let i = 0; i < 8; i++) {
    const link = app.world.addChild(new Link(x, y + 8 + i * 16));
    app.world.addJoint({ type: "hinge", a: previous, b: link, anchorB: { x: 3, y: 0 } });
    previous = link;
}
// a rope from the hook to the last link keeps the chain from stretching
app.world.addJoint({ type: "rope", a: hook, b: previous, anchorB: { x: 3, y: 16 } });

// a door that opens up to 90 degrees, hinged at its top-left corner
app.world.addJoint({
    type: "hinge", a: frame, b: door,
    anchorB: { x: 0, y: 0 }, limits: { min: 0, max: Math.PI / 2 },
});

// a plank glued to a wall, that breaks off
const glue = app.world.addJoint({ type: "weld", a: wall, b: plank });
app.world.removeJoint(glue);
```

A rope that collides is the chain above: each link is an ordinary body, so it
collides with whatever its `collisionMask` allows and fires the usual hooks.
Joined links do not collide with each other; links further apart do, so give
the links a collision type their mask leaves out if the rope should pass
through itself.

The world keeps the joints it made:

- a joint is removed when either body leaves the world, and re-adding the
  body does not bring it back. Moving a body to another container of the
  same world (for its draw order) is not leaving: the body, its motion and
  its joints stay as they are;
- `world.setAdapter()` builds every joint again on the new adapter, after the
  bodies; `updateShape()`, which rebuilds the body on planck and Rapier,
  builds its joints again too;
- the handle (`PhysicsJoint`) stays the same object throughout. Its `native`
  is the engine's joint (a `planck.RevoluteJoint`, a Rapier `ImpulseJoint`),
  replaced on each rebuild, and `null` once the joint is removed.
  `removeJoint()` is safe to call twice, or on a joint its body took with it.

The engines differ at the edges. On planck, a joint made or removed in a
collision handler takes effect when the step ends, as Box2D locks its world
while it steps. On Rapier, limits are soft: a fast body passes a hinge or
slider limit by a few pixels for a frame before it is pushed back.

What `addJoint()` does not wrap (motors, springs, the other Box2D joints) is
the engine's own API, through `joint.native` or `adapter.planck` /
`adapter.rapier`. That code is engine-specific, and a setting made on
`joint.native` is lost when the joint is built again.

## Collision callbacks — which one to use

The lifecycle is `onCollisionStart` (contact begins), `onCollisionActive` (every
step while it persists) and `onCollisionEnd` (contact breaks). None of them are
defined on `Renderable` — you just declare the ones you want and the dispatcher
checks `typeof`. That is also why they cannot be declared on the base class: a
field there would SHADOW the prototype method every subclass that implements
one defines.

**In TypeScript the response is `CollisionResponse`**, exported from `melonjs`:

```ts
import type { CollisionResponse, Renderable } from "melonjs";

class Coin extends Sprite {
    onCollisionStart(response: CollisionResponse, other: Renderable) { … }
}
```

On a renderable you do not subclass, declare the hooks you want as OPTIONAL
members of a local interface and assign through one plain cast — that is the
opt-in, and it needs no `as unknown as`:

```ts
interface Contacts {
    onCollisionStart?: (response: CollisionResponse, other: Renderable) => void;
}
(rock as Contacts).onCollisionStart = (response, other) => { … };
```

How often the lifecycle fires depends on the adapter. The built-in fires each
hook once per body pair, per side, per step. matter, planck and Rapier report
contacts per SHAPE pair, so a body touching through two of its shapes gets two
calls (on Rapier a concave polygon is one shape per triangle), and matter fires
`onCollisionActive` once per sub-step; planck and Rapier fire it once per
frame. Guard a one-shot reaction (a pickup, a landing sound) with a flag of
your own.

The legacy `onCollision` still exists and has a trap:

> On the built-in world, `onCollision` fires **twice per frame** for
> dynamic-dynamic pairs — once per outer-loop visit — and gets the raw SAT
> response with a fixed `a`/`b` per pair. On the adapters it is routed to their
> "still touching" phase and fires once per side. There it receives the same
> response as `onCollisionActive` (`a`, `b`, `normal`, `depth`, `pair`), so
> `overlap`, `overlapN` and `overlapV` are `undefined`.

The legacy dedupe idiom is `if (this !== response.a) return;`. Defining
`onCollisionActive` suppresses the legacy callback on that renderable (the
"supersedes" rule, applied per side so `a` and `b` can migrate independently),
on every adapter.

**Return values only work on the legacy handler.** `return false` from
`onCollision` skips the built-in SAT push-out; the other adapters ignore it, and
what `onCollisionStart` / `onCollisionActive` return is discarded everywhere.
To opt a body out of the physical response, set `bodyDef.isSensor` /
`body.setSensor(true)`, or make the shape a trigger. With no `onCollision`
defined at all, push-out happens by default for dynamic non-sensor bodies.

The two handler families do **not** get the same response object:

| | `onCollision` (legacy) | `onCollisionStart` / `Active` / `End` |
|---|---|---|
| `a` / `b` | fixed per pair | receiver-symmetric: `a === this`, `b === other` |
| overlap magnitude | `response.overlap` | `response.depth` |
| contact axis | `response.overlapN` / `overlapV` | `response.normal` |
| also carries | `aInB`, `bInA`, `indexShapeA/B`, `isTriggerContact` | `pair` (adapter-native, absent on built-in) |

The left-hand column is the built-in's. On matter, planck and Rapier
`onCollision` gets the right-hand one too. On Rapier `pair` is
`{ collider1, collider2 }`, two collider handles for `adapter.world.getCollider()`.

On the modern response `overlap` / `overlapN` / `overlapV` are still present but
`@deprecated` (and `undefined` under every adapter but the built-in) — use
`depth` and `normal`. `depth` is in pixels on every adapter (on planck from
planck-adapter 1.7.0; before, it was always `0`). `normal` is the direction
the receiver must move to separate, in canvas coordinates: `normal.y < -0.7`
means "push me up", i.e. I landed on top of `other`.

One portability wrinkle: the built-in adapter dispatches `onCollisionEnd` with
`undefined` as the response; the other adapters pass a real one. Guard it. On
Rapier a sensor contact, and every `onCollisionEnd`, carries a `normal` of
`(0, 0)` and a `depth` of `0`: Rapier computes no contact for them, so read
only `other` there.

## Never mutate the world during contact dispatch

Collision callbacks are dispatched from inside the physics step on every
adapter, and each engine has its own tolerance for being mutated there. Flag the
work and drain it from your `Stage.update`:

```js
onCollisionStart(response, other) {
    this.pendingRemoval = true;    // don't addChild / removeChildNow here
}
```

What actually happens per adapter:

- **built-in** — callbacks fire inline during `step()`. `Container.removeChild`
  is deferred, so it is safe; `removeChildNow()`, and the internal `destroy()`
  it calls, are immediate,
  and the detector only survives them because it re-checks `body === undefined`
  after every user callback.
- **planck** — `onCollisionStart` / `onCollisionEnd` are dispatched from
  planck's `begin-contact` / `end-contact` events, which fire *while the world
  is locked*. Adding a renderable with a `bodyDef` there makes planck's
  `createBody` return `null` and the adapter then throws on the null handle.
  Removing one there is safe from planck-adapter 1.7.0: the body leaves every
  event and query at once and is destroyed when the step ends. Before that,
  `removeChildNow()` left an invisible body behind that still collided.
  `onCollisionActive` is dispatched after the step and is the safe one.
- **matter** — callbacks come from matter's `collisionStart` / `collisionActive`
  / `collisionEnd` events during `Engine.update`.
- **Rapier**: the adapter reads Rapier's events once its step has returned
  and dispatches them after, so adding and removing bodies in any handler is
  safe. A partner still touching a removed body gets its `onCollisionEnd`.

## Spatial queries

`raycast` and `queryAABB` are implemented by every 2D adapter (the Rapier 3D
adapter has `queryAABB`, at any depth, and `raycast3d` in place of `raycast`):

```js
import { Rect, Vector2d } from "melonjs";

// nearest hit only — returns null when nothing is hit
const hit = app.world.adapter.raycast(new Vector2d(x0, y0), new Vector2d(x1, y1));
// hit → { renderable, point, normal, fraction }

// takes a Rect, not a Bounds
const inArea = app.world.adapter.queryAABB(new Rect(x, y, w, h));
```

`querySphere(centre, radius)` (or `querySphere(sphere)`) and `raycast3d` are
on the built-in and the Rapier 3D adapter, which tests the exact shapes where
the built-in tests bounding volumes. On the built-in they are only active when the world is drawn in depth — i.e. `world.sortOn === "depth"`, which
`Camera3d` sets. So is `raycast3d`. `world.adapter.capabilities.raycasts3d`
says whether the adapter has them at all, and it stays `true` on the built-in
under a 2D camera, where `raycast3d` returns `null` and `querySphere` returns
`[]`: check `world.sortOn === "depth"` as well. Rapier indexes a body for its
queries when its world steps, so it finds a body from the frame after it is
added. `raycast` itself is
capability-gated by `capabilities.raycasts`.

`queryAABB` does not return the same set everywhere. On the built-in it
returns every non-kinematic renderable whose bounds overlap the rectangle, with
a body or without; matter, planck and Rapier query their own world, so they
return only renderables that have a body. On every adapter a ray skips a body
it starts inside, so a body casting from its own centre does not hit itself
(before 20.14 the built-in and matter-adapter < 1.6.0 returned that body); on
Rapier it hits sensors like any other body.

On the built-in adapter a 2D ray measures each shape the way the narrowphase
measures it against a planar shape: polygons, `Rect`, `RoundRect` and `Line`
by their edges, an `Ellipse` with its rotation, a `Box3d` by its XY footprint
and a `Sphere` as a circle of its radius (a 2D ray is unbounded along Z). A
`Point` has no area to cross and is skipped, as is an unknown shape type,
with a one-time console warning. Before 20.13 a body carrying a `Point`,
`Sphere` or `Box3d` made every ray that reached it throw, and a rotated
ellipse was hit where it would have been unrotated.

The legacy `collision.rayCast(line, result)` is a different API: it takes a
`Line`, returns an **array** of every intersecting renderable, and only exists
on the built-in path.

Two prerequisites on the built-in adapter that produce empty results rather
than errors:

- **`isKinematic` must be `false`** for a renderable to be in the broadphase at
  all (a `Body` sets this for you).
- On the **built-in** adapter, the broadphase is brought up to date inside
  `world.update()` (what came into the world is filed, what moved is moved,
  what left is taken out), so a body added this frame is not found before
  the next update.
  Rapier behaves the same: it indexes bodies for queries when its world
  steps, so a body added this frame is found from the next one on.

*(README truncated for display. [Read the full README on GitHub](https://github.com/melonjs/melonJS)).*
