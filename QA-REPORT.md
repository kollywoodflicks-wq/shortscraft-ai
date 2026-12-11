# ShortsCraft AI PWA — Fixed Build

## Changes made
- Repaired JavaScript source lines where newline escapes had been split and caused syntax errors.
- Replaced the Markdown renderer with a syntax-checked implementation.
- Added safe localStorage parsing and saving so malformed or unavailable storage does not crash startup.
- Deferred JSZip, PDF.js, and MP4 muxer downloads to reduce parser-blocking work during initial page load.
- Configured the PDF.js worker at the point PDF processing is requested.
- Bumped the service-worker cache version so the repaired app shell is fetched instead of the previous cached build.

## Quality checks
- Main inline JavaScript passed `node --check`.
- ZIP archive structure and required PWA files verified.
- Static source checks completed. A real-device/browser performance test and live API-provider tests still require deployment in a browser with network access and valid provider credentials.

## Important
The app calls external AI APIs. Keep API keys private and do not publish a build containing a personal key.
