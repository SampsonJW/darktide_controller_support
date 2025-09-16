# Design Notes

## Injection Points

1. `gamepad_input_layouts`
   - Hook with `mod:hook_require` to copy existing `default` layout → `dualsense_extended`.
   - Add / adjust mappings:
     - `tactical_overlay` to touchpad.
     - Example chord alias: L2+R2 for `quick_wield` or alt ability (future option).

2. Remapping
   - Maintain a `user_overrides` table keyed by action name.
   - On layout build (or on settings changed) apply overrides by replacing first entry in alias array for that action.

3. Haptics
   - Detect DualSense via global `PS5Pad1` presence or scanning `InputUtils.input_device_list`.
   - If found and setting enabled: call (or re-call) `InputManager` haptic update functions after authentication event.
   - Provide fallback no-op if methods unavailable.

4. Settings UI
   - Define widgets (basic text box approach initially). Future improvement: capture binding mode.

## Risks
- Overwriting or mutating shared alias tables used by other mods. Mitigate by deep copying the original layout table.
- Engine updates rename tokens. Mitigate by defensive checks and logging warnings.

## Data Flow
`DualSense Detection` → sets `mod.state.device_present`  
`Layout Injection` → base copy → apply overrides → register  
`User Remap` → update overrides → re-apply layout  
`Haptics Setting Toggle` → triggers haptics re-init hook  

## Future Enhancements
- Smart UI for rebind capture.
- Optional sensitivity curves per axis.
- Dynamic chord creation UI.
- Export/import user mapping profiles.