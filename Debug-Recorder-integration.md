# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. If Dxcufgb's Debug Recorder is installed, Scene Transitions adds its state to the recording and leaves a trail of its steps; without it nothing changes. Nothing recorded contains a scene, stairway or user name, a title text, a sound path or a URL. Transitions that other modules register show up as `custom`.

**Snapshot**

- `role`: `isGM`, `responsibleGM`
- `patches`: `canvasDraw`, `sceneActivate`
- `transitions`: `total`, `custom`, `byGroup`
- `integrations`: `stairways` (whether Stairways was detected), `hooksRegistered`, `preTeleportHooked`, `localRunWaiting`, `badgeCount`, `stairwaysPlaced`
- `bindings`: the counts `scenesWithEnter`, `scenesWithAny`, `pair`, `stairway`, `stairwaySameScene`, `withTitle`, `withSound`, `unknownTransition`, `orphanPair`; and `byTransition` (transition id → count)
- `canvas`: `ready`, `hasScene`, `viewingActiveScene`
- `textures`: `total`, `loaded`, `failed`, `tinted`, `loading`
- `activate`: `outgoing`
- `runs`: `started`, `finished`, `cancelled`, `skipped`, `byKind`, `cancelReasons`
- `current`: `kind`, `transition`, `split`, `hold`, `arrived`, `inStarted`, `claimed`, `waitingForClaim`, `cancelled`, `textured`, `ageMs`
- `overlayInDom`
- `pending`: `explicit`, `transition`, `hasSnapshot`, `ageMs`, `forViewedScene`
- `issues`: `counts` (`area.reason` → count), `last`

**Breadcrumbs**

- `canvas.draw`, with the decision `start` / `none` / `disabled` / `gmView` / `claimed` / `cleared`
- `run.start`, `run.in`, `run.end`
- `run.skip`: `hiddenTab` / `unknownTransition` / `hookCancelled` / `hookNone`
- `run.fallback`: `snapshotEmpty` / `snapshotFailed` / `timeout` / `claimTimeout` / `watchdog` / `contextLost` / `failed` / `startFailed`
- `activate.dialog`, `activate.send`, `activate.receive`, `activate.fallback` (`bindFailed`)
- `stairway.teleport`, `stairway.arrive`, `stairway.fallback` (`targetMissing` / `error`)
- `manager.render`, `manager.save`, `manager.fallback` (`saveFailed`)
