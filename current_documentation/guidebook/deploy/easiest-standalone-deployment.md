<!-- tags: family=guidebook; type=guidebook-module; editorial_status=completed; publication_status=live; topics=guidebook,deploy,standalone,operator -->

> **Last updated:** 2026-12-30
> **Purpose:** deliver the cleanest first deployment endpoint in the guidebook route

# Easiest Standalone Deployment

> [Check your host](../support/troubleshooting-matrix.md#choose-a-compatible-host) before following this route. The remote panel, deployment slot and `set_slot_values` examples apply only to versions providing them. Native `vizij` and the browser page have separate controls.

## Guidebook Context

| Axis | Position |
| --- | --- |
| Bucket chain | Previous: [Integrate](../integrate/README.md)<br>Current: [Deploy](README.md)<br>Next: End of guidebook route |
| Depth ladder in this bucket | Above: none, this is the entry depth in this bucket<br>Current: `Surface`<br>Below: [Operator and Deployment Model](operator-and-deployment-model.md), [Deployment Checks and Recovery](deployment-checks-and-recovery.md), [Hardware, ROS, and Multi-Screen Topologies](hardware-ros-and-multi-screen-topologies.md) |
| Module position in this bucket | Previous in bucket: start at [Deploy](README.md)<br>Current module: `Easiest Standalone Deployment`<br>Next in bucket: [Operator and Deployment Model](operator-and-deployment-model.md) |
| Reference bridges | [Animation, Integration, and Deployment Reference](../reference/animation-integration-and-deployment-reference.md)<br>[Validation Checkpoints](../support/validation-checkpoints.md)<br>[Troubleshooting Matrix](../support/troubleshooting-matrix.md) |
| Module type | walkthrough |
| Bucket overview | [Deploy](README.md) |

## Reader Outcome

After this page, you should be able to launch the maintained standalone runtime surface, load a face into it, confirm that its local control endpoint is alive, and explain why this counts as a deployment-shaped result rather than another local demo.

## Starting State

Use the `vizij-web` workspace root:

```bash
cd path/to/vizij-web
pnpm run dev:vizij-standalone
```

This walkthrough uses `apps/vizij-standalone`, the maintained desktop runtime shell for first deployment work.

## Preflight

Before you run the standalone path, confirm these assumptions:

1. `pnpm install` has already completed successfully in `vizij-web`,
2. your machine can already launch the Tauri dev shell for `vizij-standalone`,
3. you have one known-good bundled GLB available if you do not want to rely on the file picker,
4. if you plan to launch fullscreen on a specific monitor, you can inspect displays first from the app-local README.

If the desktop shell itself does not start, stop here and use [vizij-web/apps/vizij-standalone/README.md](https://github.com/vizij-ai/vizij-web/blob/639804347a960d2afd521ec1b7a5b25b98852832/apps/vizij-standalone/README.md#run) as the implementation authority before debugging runtime behavior.

## What This First Deployment Must Prove

For this route, deployment means more than `a face rendered`.

The standalone surface has to make these things true:

1. a face can be loaded into the runtime endpoint
2. runtime status is visible
3. a local control surface is exposed
4. an operator on the same host can connect and drive the face

That is the bar for a first believable deployment endpoint.

Current deployable floor:

`vizij-standalone` plus one same-host control path.

This page is not yet claiming LAN-first, ROS-first, or multi-device deployment as the maintained baseline.

## Walkthrough

### 1. Launch the standalone app in development

Run:

```bash
pnpm run dev:vizij-standalone
```

If the app starts without a face already loaded, use the file picker to choose a bundled GLB or launch again later with `--glb`.

Expected result:

1. the app opens as a desktop runtime surface rather than a browser-only demo
2. if no model is loaded, the app makes that state explicit
3. once a model is loaded, the runtime transitions into a visible active state

An explicit `no model loaded` state is part of healthy deployment behavior, not a failure in itself.

### 2. Load a face and wait for the runtime to settle

Use one of these paths:

1. interactive file picker in the desktop app
2. a CLI launch with a known GLB path

Example CLI form from the app README:

```bash
pnpm --filter vizij-standalone dev -- -- --glb /path/to/avatar.glb --fullscreen
```

For the full list of CLI options — display selection, port override, web control panel toggle, speech flags, and ROS2 surface options — see the [vizij-standalone README](https://github.com/vizij-ai/vizij-web/blob/639804347a960d2afd521ec1b7a5b25b98852832/apps/vizij-standalone/README.md#run).

Expected result:

1. the face loads without the app hiding its intermediate states
2. runtime health becomes visible in the app UI
3. the surface now looks like an endpoint that can be operated, not only inspected

### 3. Confirm the local control endpoint

The default local control endpoint is:

```text
ws://127.0.0.1:9000
```

Unless disabled, the built-in browser control panel is served on the same port over HTTP:

```text
http://127.0.0.1:9000
```

Start on the same machine. Check the bind address and access rules of your installed version before considering any networked operator. A successful connection establishes transport only.

### 4. Prove that operator control reaches the face

The desktop preview routes mapped inputs to the active face. On web main at `63980434`, the port controls a separate device. Use the page buttons for local expressions on that version. For remote control of a displayed face, use native `vizij` or evaluate the preview separately.

On the preview, try Happy from the page and return to neutral. Send this message through the local WebSocket on a face with a Happy mapping.

```json
{"type":"write_values","values":{"standard/ros4hri/expression/name":{"str":"happy"},"standard/ros4hri/expression/arousal":{"f32":1}}}
```

Check the expression visibly changes. Repeat with the name `neutral`. If the page moves but the port does nothing, confirm the shell version. If neither moves, inspect the rig's expression mapping. For older Hugo or Quori files, use the preview's matching controls only if offered.

### 5. Inspect the code layers that make deployment work

In `vizij-web/apps/vizij-standalone`, `src/App.tsx` owns the page, `src/face.ts` controls the runtime, and `src-tauri/src/lib.rs` starts the endpoint. The preview also includes `src-tauri/src/display.rs` and `src/display.ts` for the channel between the two.

## Optional speech

Leave the microphone off for the first display check. Local expression control needs no speech account. For voice input, use the settings documented by the installed app. Keep credentials out of shared builds and project files. A face responding to an expression does not establish that its audio provider works.

## The Smallest Useful Operator Checklist

Call the deployment healthy only when all of these are true:

1. a face is loaded
2. runtime status is visible and healthy
3. the WebSocket endpoint is available
4. a same-host control client can connect
5. the face responds to control input predictably

If any one of those is missing, keep treating the setup as unfinished.

## Pre-Flight And Post-Flight Checklist

Use this checklist when you want one compact pass/fail loop instead of rereading the whole walkthrough.

| Phase | Check | Pass signal | Fail clue |
| --- | --- | --- | --- |
| pre-flight | start the app with `pnpm run dev:vizij-standalone` or `pnpm --filter vizij-standalone dev -- -- --glb /path/to/avatar.glb --fullscreen` | desktop window opens and stays up | process fails early or the port is already in use |
| pre-flight | load one face | the face becomes visible or the app leaves `No model loaded` | file picker returns but the app stays empty or enters an error state |
| pre-flight | confirm endpoint identity | the app reports the local control port and the default route is still `ws://127.0.0.1:9000` unless you changed `--port` | you are guessing the port or the app still looks like it is starting |
| post-flight | prove one operator control path | same-host client drives a visible expression on the preview | the client connects but no visible change reaches the face |
| post-flight | prove recoverability | reset returns the face toward its defaults and the endpoint stays healthy | the face stays stuck or recovery leaves the endpoint in an unclear state |

## Fast Recovery If It Fails

Use these shortcuts:

1. if the app opens with no face, use the file picker or relaunch with `--glb`
2. if the face loads but control does not connect, verify the port and local endpoint state first
3. if the runtime appears unhealthy, use [Validation Checkpoints](../support/validation-checkpoints.md)
4. if the transport or control path is failing, use [Troubleshooting Matrix](../support/troubleshooting-matrix.md)

## Success Check

You are done with this page when:

1. `vizij-standalone` launches locally
2. you can load a face into it
3. you can name the default local control endpoint
4. you can confirm that a same-host operator path can drive the face
5. you can explain why this is a deployment endpoint instead of another tutorial app

## Implementation Anchors

Use these when you need the current implementation truth:

1. `vizij-web/apps/vizij-standalone/README.md`
2. `vizij-web/apps/vizij-standalone/src/App.tsx`
3. `vizij-web/apps/vizij-standalone/src/face.ts`
4. `vizij-web/apps/vizij-standalone/src-tauri/src/lib.rs`
5. `vizij-web/apps/vizij-standalone/src/hooks/aroraWsProtocol.ts` (app-local protocol types; formerly `@vizij/arora-types`)

## Recommended Next Steps

Continue to [Operator and Deployment Model](operator-and-deployment-model.md) if you want the conceptual model behind this endpoint.

Then continue to [Deployment Checks and Recovery](deployment-checks-and-recovery.md) for the first operational validation loop.
