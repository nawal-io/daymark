# DAYMARK V5.4 — Night Shift / Stable Sync

## Update (no new Google Cloud or Apps Script setup)
1. In the current dashboard, wait for Cloud · tersinkron, then Pengaturan & backup → Export JSON. Close old DAYMARK tabs.
2. Extract this ZIP and upload all five files to the root of the existing nawal-io/daymark repository; commit replacements. Keep the existing GitHub Pages setup.
3. After deployment, open https://nawal-io.github.io/daymark/ and hard-refresh (Ctrl+Shift+R). Choose your authorized Google account once. The current cloud history is read automatically. Check the Daily tab once the indicator shows Cloud · tersinkron.

## Storage and session
- Short-lived OAuth access token is retained in sessionStorage, not localStorage, to survive reload in the same tab. No client secret, refresh token, API key or Apps Script token is embedded. Logout clears this app's session cache and token. Do not use shared/untrusted browsers; sessionStorage is not encrypted and scripts on the same origin can access it. Reconnect after expiry (typically about one hour), revocation, or opening a new tab/device without the session. Google GIS browser token flow does not provide permanent silent refresh. Do not close a tab with unsynced changes; export JSON first.
- DAYMARK_Log is authoritative append-only history. Existing V5 rows remain compatible; legacy Snapshot is read if no V5 history exists. Daily, Coding, Content, Freelance, Clothing, Workspace, Finance and DAYMARK_Summary are generated report tables. The app rewrites their managed columns; do not edit those tables manually or use the old Apps Script dashboard concurrently. Snapshot and conflict backup tabs are not deleted or rewritten.
- A single Sheets batchUpdate writes each new log revision and its reports together. On a clean first connection, old reports are rebuilt from the latest cloud snapshot without adding a redundant log row. The report cells use typed values, including literal strings rather than user-supplied formulas.
- The app debounces rapid edits, serializes saves in a tab and detects competing revisions. Cross-device compare-and-swap is not atomic with the browser-only Sheets API; simultaneous changes can still conflict. Both log branches remain in history. Settings offers explicit local/cloud resolution with backup. A permanent login or strictly serialized cross-device writes would require a trusted backend.
- Google OAuth is still Testing and uses the Sheets scope already configured (access to spreadsheets available to the account). Keep spreadsheet sharing Restricted, the OAuth test user list limited, GitHub 2FA enabled and previously exposed secrets revoked. Do not upload credential JSON or host untrusted scripts on the same GitHub Pages origin. CSP is retained. No verification/publication change is required.

## Test status
Node syntax validation and Chromium DOM tests with simulated Google OAuth, session storage and Sheets API: rapid quest changes and 115 XP, simulated reload/session recovery, navigation, create/edit/delete, reflections, finance, all module report writes, stale Daily repair from legacy V5 log, day switching, API rejection/retry, conflict detection and explicit resolution, expired token/reconnect, mobile menu, logout. No browser JavaScript errors in the harness. The environment blocked real website navigation; the harness injects HTML/CSS/JS into Chromium and mocks external services, so live OAuth, actual Sheets batch behavior, browser CSP and true reload remain to be verified after deployment. No live user data was accessed or modified during packaging.

## Changelog
- Optimasi performa sinkronisasi data dengan database spreadsheet untuk mengurangi *latency*.
