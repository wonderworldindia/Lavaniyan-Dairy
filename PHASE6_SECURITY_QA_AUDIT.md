# Lavaniyan Dairy — Phase 6 Static Security & QA Audit
**Audit date:** 28 December 2026  
**Branch:** `compliance-upgrade/2026-12-28`  
**Scope:** Static source inspection of `index.html` and review of the compliance upgrade implementation.  
**Limit:** No real browser session, device runtime, live Pages deployment, or populated customer-data environment was exercised. This is not a penetration test or security certification.

## Executive result
**Release status: HOLD for production/admin use until the critical access-control issue is resolved and runtime tests pass.** The compliance registers and reports are browser-local operational aids, not a secure multi-user business system.

## Findings

### Critical — known default admin PIN
- `verifyPin()` accepts `1234` whenever no saved PIN hash exists.
- The admin screen explicitly discloses the default PIN in its UI and error message.
- A public static HTML app cannot keep this fallback secret. Anyone who can open the app can inspect its source and access the local admin panel on a fresh browser profile.
- **Required fix:** remove the public default credential and introduce a safe first-run owner-PIN enrollment flow, with confirmation and recovery guidance. Preserve an already configured PIN hash and never silently reset it. This change needs owner-approved UX and device testing before release.

### High — client-side PIN is not real authorization
- PIN verification and the `adminUnlocked` state run entirely in the browser.
- Browser storage and JavaScript can be inspected or modified by the device user. The PIN gate is a convenience lock, not protection for confidential customer/supplier data.
- **Required fix:** if the app is used by multiple staff or stores sensitive records, move authentication and authorization to a trusted backend (for example Firebase Authentication with server-side rules). Do not store sensitive supplier/customer documents in public static files or rely on a client-only PIN.

### Medium — weak hash fallback and no throttling
- PIN hashing uses SHA-256 where Web Crypto is available, but falls back to a simple FNV-style hash.
- There is no visible failed-attempt delay or lockout.
- **Required fix:** use a backend identity provider for production. If a local-only PIN remains as a convenience feature, remove the weak hash fallback, add rate limiting/delay, and clearly label it as local-only—not secure authentication.

### Medium — localStorage data is device-bound
- Products, orders, cart, preferences, custom images, PIN metadata and the new compliance registers are stored in localStorage.
- Data is not synchronized or centrally backed up. Clearing browser data, changing device/browser, or storage corruption can cause loss. Anyone with access to the browser profile can inspect local data.
- **Required action:** export and securely store a fresh JSON backup before any future migration; test restore on a separate test profile. Plan a backend migration only after a field-by-field data map and owner approval.

### Medium — compliance registers are separate from live inventory
- Batch/expiry and stock movement ledgers do not update catalogue stock, cart availability, orders or dispatch.
- FEFO is displayed/sorted but not enforced by fulfilment. These records must not be represented as live stock control or statutory traceability assurance.
- **Required action:** maintain manual physical reconciliation and do not rely on the register to prevent an expired item from being sold through the catalogue.

### Medium — import/export is not a complete system backup
- Product JSON import validates product structure, variant prices, duplicate product IDs/SKUs and image URL safety, and attempts to restore old products if saving imported orders fails.
- The standard product/order import path does not restore the new supplier, temperature, batch and stock-movement registers.
- **Required action:** use the dedicated compliance JSON snapshot export for those registers; test each export file before relying on it. A future unified restore tool must validate all sections and stage/rollback the entire restore atomically.

### Low — source-level HTML rendering review
- Dynamic HTML is assembled with `innerHTML`. The inspected product/order/compliance fields generally pass through the `esc()` helper, and no `eval()`, `new Function()`, or `insertAdjacentHTML()` use was found in the static scan.
- This scan is not a proof that every rendering path is XSS-safe. Re-audit any future dynamic HTML or URL feature; continue validating URLs separately from HTML escaping.

## Static checks performed
- Inspected storage wrappers, PIN verification/change flow, JSON import path, admin form handlers, supplier/temperature/batch/stock movement forms, report calculations and export handlers.
- Searched for direct HTML sinks, dynamic code execution, storage access, target-blank links, and compliance storage keys.
- Confirmed WhatsApp external links inspected in the sampled source include `rel="noopener noreferrer"`.
- Confirmed report text distinguishes order value from collected revenue and notes local-only scope.
- Confirmed the batch/stock ledger is explicitly separate from live catalogue stock and checkout.

## Runtime QA — pending, not passed
Run on a disposable test browser profile with no real customer data:
1. First-run admin PIN enrollment and subsequent login/logout.
2. Existing configured PIN remains valid after update; invalid PIN rejected.
3. Supplier, temperature, batch, quarantine and stock movement forms: valid/invalid values, duplicate batch, expired/quarantined batch, negative balance.
4. Save, reload, close/reopen browser; verify local persistence.
5. Export each CSV/JSON; parse JSON and inspect CSV encoding/columns.
6. Import a known-good product/order backup; test malformed JSON, duplicate IDs/SKUs, unsafe image URL, storage quota failure; verify old records remain unchanged on failure.
7. Confirm legacy catalogue, prices, cart and orders are unchanged after all compliance-register operations.
8. Mobile viewport, keyboard navigation, screen reader labels, print invoice and WhatsApp hand-off.
9. Test with browser storage disabled/full and verify clear user-facing error without data loss.
10. Verify live GitHub Pages only after owner authorizes deployment.

## Release gates
- [ ] Replace default PIN with safe first-run setup; no universal fallback.
- [ ] Decide whether this is a single-device convenience app or a multi-user business system.
- [ ] If multi-user/sensitive data: implement backend authentication, authorization, backup and audit trail.
- [ ] Complete runtime QA on a disposable profile and attach evidence.
- [ ] Owner confirms FSSAI KOB/e-commerce classification and required licences before enabling online food order-taking.
- [ ] Owner reviews PR and explicitly approves merge/deployment.

**No changes to existing customer/order data were made by this audit. No legal, security or operational compliance certification is made.**
