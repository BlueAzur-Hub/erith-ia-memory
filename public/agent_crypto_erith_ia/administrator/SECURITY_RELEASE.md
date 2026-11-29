# Administrator · Security Release

## Current reference

- Administrator: **40.6.720**
- Market Core: **38.15.11**
- Aether Trust: **R32 RC3**
- Bridge: **1.9.26**
- Backend: **1.4.6**
- Runtime policy: **READ ONLY · no real order**

This file records the current release truth. Version history remains in Git.

## Security result

The 40.6.720 browser hardening is terrain-verified on Firefox / Windows.

- Administrator password is used for explicit authentication and is not retained for automatic replay.
- Bridge bearer state is browser-RAM-only in the active page.
- Page reload / F5 requires Aether Trust reauthentication before protected Atlas / Bridge actions.
- A real Bridge restart requires Aether Trust reauthentication.
- Browser Owner bootstrap is disabled; privileged profile creation remains local to Aether Trust / Control Center.
- The active Aether Trust browser owner is `js/aether-trust-dual-role.js`.
- The superseded `js/aether-trust-r28-dual-role.js` is not part of the current runtime.
- OKX private access remains read-only. No Buy / Sell / Cancel / Withdraw / Wallet route is enabled by this release.

## Terrain verification · 2026-11-29

Validated on the real Administrator / Ryzen environment:

- Administrator 40.6.720 loads normally.
- Aether Trust authentication works with RC3.
- OKX candles and order book remain available through the local Backend.
- Trader reads the real OKX account in read-only mode.
- Atlas completes its current analysis path with Bridge / Auth / Ollama available.
- F5 invalidates the browser-side Bridge trust and opens Aether Trust on the next protected action.
- Restarting the Bridge invalidates the server-side session and opens Aether Trust on the next protected action.

## Human operating model

Normal use is intentionally simple:

1. Start Aether Trust.
2. Authenticate once when protected Administrator / Atlas access is needed.
3. Work normally while the browser page and Bridge session remain active.
4. At the end of use, exit Aether Trust cleanly rather than assuming that closing or hiding its window necessarily stops the background services.

This model keeps the daily workflow usable without retaining the Administrator password for unattended replay.

## Supply-chain / browser state

Chart.js is currently pinned to **4.4.9** with a verified SRI hash. It is still loaded from jsDelivr in 40.6.720.

Deferred intentionally:

- vendoring the exact Chart.js artifact locally;
- progressively tightening CSP after the existing inline-script architecture is mapped;
- further capability-scoping such as a dedicated Atlas runtime token.

These are future hardening tasks, not claims about 40.6.720.

## Change discipline

40.6.720 is the validated security baseline.

Do not change its runtime bytes casually. Any further browser/runtime security change should use a new Administrator build and receive a new Firefox terrain validation.

Historical guards or manifest sections describing password replay / renewal are retained only as history and are superseded by the current `aether_trust_security` truth in `build.json`.
