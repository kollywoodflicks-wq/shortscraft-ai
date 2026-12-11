# ShortsCraft AI PWA — API Fix v2

## Fixes
- Changed Gemini default model to `gemini-3.5-flash-lite`.
- Added `gemini-3.8-flash` as a fallback.
- Migrates previously saved `gemini-2.5-flash*` model settings to the current default.
- Removed the retired `gemini-2.5-flash-preview-09-2025` fallback.
- Added readable Gemini API error details instead of only showing the HTTP status.
- Saves the model that successfully answered, avoiding repeated failed model lookups.
- Updated service-worker cache version to v3.

## Checks
- Main inline JavaScript: `node --check` PASS.
- ZIP integrity: PASS.
- Static assertions for new default, migration, fallback, and removed legacy preview: PASS.
- Live API/device testing still requires a valid private API key and browser/network execution.
