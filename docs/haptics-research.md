# Haptics Research

The Lua references show:
- `haptic_trigger_effects_allowed = true`
- `InputManager` methods that update haptic trigger states only when `IS_PLAYSTATION` is true.

Unknowns:
- Actual API for specifying resistance curve / vibration granularity not surfaced.
- Whether PC build exposes the same methods safely.

Approach:
1. Detect DualSense.
2. Hook `_event_player_authenticated` and re-run haptic update callbacks when the mod setting is enabled.
3. Log success/failure to ensure stability.

Fallback:
- Provide conventional rumble only if advanced triggers unreachable (the base game likely already handles standard rumble when identifying a generic gamepad device).

Open Questions:
- Can `IS_PLAYSTATION` be influenced at runtime? (Likely not safely.)
- Are there hidden per-trigger strength functions beyond those update callbacks?