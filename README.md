# Darktide Controller Support & DualSense Extended Mapping (DMF Mod)

Adds an extended DualSense (PS5) controller layout, runtime input remapping, and (where possible) enhanced haptic trigger activation for Warhammer 40,000: Darktide via the Darktide Mod Framework (DMF).

## Features

- New layout: `dualsense_extended` (injected at runtime)  
- Per-action user remapping (stored in DMF mod settings)  
- Optional adaptive trigger / haptic invocation (if underlying engine paths available)  
- Touchpad action reassignment (e.g. Tactical Overlay / radial menu)  
- Chorded input examples (L2+R2, Touch+FaceButton)  
- Fallback if DualSense not detected  

## Technical Strategy

We hook:
- `scripts/settings/input/gamepad_input_layouts` to clone and extend an existing layout.
- Potentially `InputManager._event_player_authenticated` to force-enable haptic trigger routines when a PS5Pad device is used on PC.

We DO NOT:
- Promise gyro, microphone, speaker, or fine-grained adaptive trigger curves (not exposed in the leaked / decompiled Lua surface).
- Modify base files permanently; all changes are ephemeral during mod load.

## Requirements

- Darktide Mod Framework (DMF) (see https://dmf-docs.darkti.de/)
- A DualSense controller (USB or BT). For best results, run in a mode where raw `PS5Pad*` devices appear.

## Configuration

In the Mod Options:
- Enable Controller Extended Layout
- Enable Haptics (experimental)
- Remap Actions (dynamic list via settings)
- Sensitivity overrides for Look / Aim (future roadmap)
- Swap Cross & Circle (future optional setting)
- Toggle inverted touchpad function (future optional setting)

## Roadmap

| Phase | Goal | Status |
|-------|------|--------|
| 1 | Base layout injection | In Progress |
| 2 | Remap UI + persistence | Planned |
| 3 | Haptics wrapper & detection | Planned |
| 4 | Touchpad chord extensions | Planned |
| 5 | Community feedback & refinements | Pending |

## Contributing

Pull requests welcome once scaffold lands. Please keep code style consistent with DMF mod examples.

## License

MIT (see LICENSE file).

## Disclaimer

This project depends on interfaces that may change. Use at your own risk. Not affiliated with Fatshark.