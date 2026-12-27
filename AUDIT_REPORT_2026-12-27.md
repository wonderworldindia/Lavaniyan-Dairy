# Lavaniyan Dairy — Technical Audit (2026-12-27)

## Repository and safety baseline
- Repository: wonderworldindia/Lavaniyan-Dairy
- Production/default branch inspected: main
- Entry point: index.html
- Latest inspected commit: 9e065963d114c094a97c4be16df89e22a94ce7d3
- Entry file: 1,030,299 characters / 2,581 lines; HTML, CSS, JavaScript and embedded image data are bundled into one file.
- Pre-upgrade backup branch created: backup/pre-upgrade-2026-12-27 (branched from main).
- Isolated audit/upgrade branch created: audit-upgrade/2026-12-27 (branched from main).
- No files, branches, repositories, or deployments were deleted. The main branch was not modified.

## Confirmed existing capabilities
- Hindi/English interface and multiple themes.
- Product catalogue with variants, prices, availability/featured flags and product-image management.
- Cart, coupon logic, delivery areas/time slots, local order history and order status updates.
- WhatsApp order hand-off, printable invoices, CSV exports and JSON import/export.
- Local owner PIN panel for catalogue/rate edits and local backup.
- Product image prompt/export helpers and a share/highlights UI.
- PWA manifest is embedded as a data URL; the application is presented as an offline single-file catalogue.

## Findings and risks

### Critical — admin access is not production authentication
- If no PIN hash is stored, verifyPin() accepts the hard-coded PIN 1234.
- The UI itself explicitly describes this PIN as a local convenience lock, not server-side authentication.
- A client-side PIN cannot protect data or privileged actions from a user who can inspect/edit the HTML or browser storage.
- Recommendation: keep the current offline mode clearly labelled as local-only; implement real server-side authentication and role-based authorization before exposing sensitive admin operations or customer data online. Never embed service secrets in the HTML.

### High — browser-local data is device/browser scoped
- Products, custom images, cart, orders, PIN record and preferences are persisted through localStorage.
- Data does not automatically synchronize between phones, browsers, or admin devices.
- Clearing browser data or changing devices can lose the local order/customer history unless a JSON backup is exported and safely retained.
- Recommendation: add tested backup/restore, versioned schema migration, validation before import, and a secured cloud data layer if multi-device operation is required.

### High — catalogue scale target is not demonstrated
- The HTML metadata describes a 30-product catalogue. No verified 4,000-item pagination/indexing or performance strategy was found in the inspected code.
- Recommendation: move catalogue records into structured data/storage, add pagination/virtualized rendering, indexed search, category filters, and load/performance tests at 4,000+ records.

### High — inventory is only a basic availability flag
- Existing product data and admin UI use inStock / stock toggles.
- No confirmed purchase receiving, stock ledger, supplier purchase workflow, batch/expiry tracking, or stock movement reconciliation was found in the inspected sections.
- Recommendation: add quantity-based inventory, stock movement ledger, purchase entries, low-stock alerts, batch/expiry fields, and audit history. Do not represent these as complete until tested.

### Medium — backup/import correctness and data integrity
- JSON export currently uses the filename kamal-doodh-bhandar-backup.json, despite this being Lavaniyan Dairy.
- Prompt export also uses a Kamal Doodh Bhandar filename.
- JSON import accepts a non-empty products array and writes it to localStorage; stronger schema checks, duplicate-ID/SKU checks, safe rollback and preview are needed before replacing existing local data.
- Recommendation: rename export files for Lavaniyan Dairy and validate imports before applying; retain a pre-import rollback snapshot.

### Medium — maintainability and performance
- The single HTML entry file is approximately 1.03 MB and embeds CSS, JavaScript and large base64 images.
- This makes review, targeted fixes, caching and future maintenance harder; large embedded images increase transfer and memory costs.
- Recommendation: modularize CSS/JS/assets on an isolated branch, preserve a standalone build output, and run regression checks before deployment.

### Medium — customer order workflow is local-first
- Orders are saved in the current browser and WhatsApp is used as a hand-off.
- This does not establish a shared central order queue or guaranteed server receipt.
- Recommendation: add a server-side order API/database, idempotency keys, server timestamps, admin order queue and delivery status audit trail if centralized operations are required.

### Medium — stale product naming
- UI export actions still produce Kamal Doodh Bhandar filenames. These are branding leftovers and should be corrected without changing user data.

## Upgrade plan — isolated branch only
1. Preserve main and the backup branch; work only on audit-upgrade/2026-12-27.
2. Fix Lavaniyan-specific export/backup filenames and metadata consistency.
3. Add validated JSON import with preview, duplicate checks, schema versioning and rollback.
4. Add robust local backup/restore and clear offline/local-only security warnings.
5. Design and implement 4,000+ item catalogue support with pagination and search benchmarks.
6. Add quantity-based inventory, purchases, suppliers, batch/expiry and stock ledger.
7. Add secured cloud authentication, role-based access, central products/orders and server-side validation only after backend configuration is explicitly available.
8. Test mobile layouts, cart totals, coupons, WhatsApp hand-off, invoices, import/export, storage failure, offline behavior and 4,000-item performance.
9. Review the diff and test results before any production merge/deployment.

## Audit limitations
- This is a static source review of the default-branch entry file and README. No live browser execution, backend configuration, Firebase/Cloudflare deployment state, payment gateway, or real-world order delivery was verified.
- No secrets or credentials were requested or changed.
- No production changes have been made.
