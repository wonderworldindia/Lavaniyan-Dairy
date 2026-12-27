# Lavaniyan Dairy — Compliance Upgrade Plan
**Prepared:** 28 December 2026  
**Repository:** `wonderworldindia/Lavaniyan-Dairy`  
**Status:** Draft implementation plan; not a legal opinion or proof of licensing.

## 1. Confirmed operating facts supplied by the owner
- Independent retailer and wholesaler; not a manufacturer and no own brand.
- Local supplier/company products are handled as sealed packs.
- Cold storage is available.
- Annual turnover estimate: below ₹12 lakh.
- FSSAI status: not verified.
- No FSSAI number/certificate or GSTIN has been supplied. The website must not invent or imply either.

## 2. FSSAI Kind of Business (KOB) decision — official table check

The FoSCoS **Revised Kind of Business Eligibility** PDF, updated 01-Apr-2026, shows:
- **Retailer:** Registration for annual turnover up to ₹1.5 crore; State License above ₹1.5 crore to ₹50 crore; Central License above ₹50 crore.
- **Wholesaler:** the same turnover bands.
- **Storage (Cold/Refrigerated):** the same turnover bands. The table defines this as refrigerated/frozen food stored in refrigeration/freezing storage facilities for further distribution.
- **Dairy units:** the table separately defines dairy units to include handling and processing milk/milk products, including milk producers and milk vendors. For the revised turnover bands, Registration is listed up to ₹1.5 crore, State License above ₹1.5 crore to ₹50 crore, and Central License above ₹50 crore.
- **E-Commerce:** the table lists Central License without a turnover threshold. FSSAI's 18-Mar-2026 direction further states that e-commerce entities which list food businesses/food products and facilitate orders or transactions on their website require a Central License. This website includes product listings, cart and WhatsApp order hand-off; therefore this is a material Central-License compliance gate to resolve before public order-taking.

For the owner-reported turnover below ₹12 lakh, the retailer and wholesaler rows alone would fall within Registration. But it is **not safe to declare that this is the final required registration** until the following activity questions are resolved in FoSCoS:
1. Does selling milk/dairy goods make this specific shop a “Milk Vendor” / Dairy Unit KOB, or is it treated as retailer/wholesaler only? Confirm using actual sourcing, handling and sale activities.
2. Is the cold storage merely the shop's own refrigerator/display stock, or a separate storage facility holding refrigerated goods for onward distribution? Only the latter clearly matches the separate Storage (Cold/Refrigerated) description.
3. The website includes product listings, cart and WhatsApp order hand-off. FSSAI's 18-Mar-2026 direction says e-commerce entities listing food products and facilitating orders/transactions require Central License. Treat this as a likely E-Commerce KOB requiring urgent official confirmation and Central License assessment before online order-taking.

**Safe preliminary result:** Retailer + Wholesaler fall in the Registration turnover band at the owner's reported turnover. Dairy Unit/Milk Vendor may also apply based on the actual milk sourcing and handling model. Separate Cold Storage KOB applies when refrigerated/frozen food is stored for further distribution. Most importantly, the website's online food listing/order facilitation raises an E-Commerce KOB issue for which the official direction specifies Central License. Do not begin/continue taking orders through the site on the assumption that a low-turnover Retailer Registration alone is sufficient; obtain FoSCoS/authority confirmation and the required licence before operating the online order-facilitation feature.

Official sources:
- FSSAI/FoSCoS eligibility PDF (updated 01-Apr-2026): https://foscos.fssai.gov.in/assets/docs/Revised_2ndApril2026KindofBusinessEligibility.pdf
- FSSAI order dated 13-Mar-2026, effective 01-Apr-2026: https://www.fssai.gov.in/docs/whatsnew/advisories-orders/69b4054bb6cd6Order%20dated%2013thMarch2026_Revised%20Turnover%20threshold.pdf
- FoSCoS portal and current KOB/application workflow: https://foscos.fssai.gov.in/

### E-Commerce operational duties to include before enabling online orders
Because the website is the shop's own product-listing and order-facilitation channel, the FSSAI e-commerce requirements need a dedicated checklist:
- Central License assessment for the e-commerce KOB at the head/registered office; do not treat low turnover as an exemption.
- Display the valid FSSAI licence/registration details of the relevant seller/FBO only after verification.
- Make mandatory food information available to the customer before purchase; retain clear principal-display-panel images for sealed pre-packed goods.
- Apply the applicable e-commerce shelf-life rule at delivery (30% of shelf life or 45 days before expiry, as applicable under the FSSAI direction), and document exceptions/interpretation for relevant fresh food categories with the authority.
- Ensure safe last-mile handling and trained delivery personnel where delivery is undertaken.
- Keep supplier/FBO compliance evidence and traceability records.

**Interim safety recommendation:** Do not activate or promote the site's online order-facilitation feature until the Central E-Commerce KOB requirement and the shop's own seller KOBs have been confirmed and the required valid licence(s) are in place. This is a compliance recommendation, not a code-level checkout shutdown in this PR.

## 3. Website implementation already started on a non-main branch
- Added an admin Compliance Readiness Centre.
- Shows FSSAI status as **Not Verified**.
- Shows only owner-provided business model, turnover band and cold-storage availability.
- Explicitly says no FSSAI number/certificate or GSTIN has been entered.
- Lists the KOB verification gates and recordkeeping reminders.
- Corrected the footer's displayed primary phone number to +91 90456 59912 and retained +91 95367 45719 as secondary.
- No certificate, licence, GST registration, food-safety approval or statutory compliance claim has been fabricated.

## 4. Phase 2 — records and operational controls
Implement after the owner confirms data fields and actual operating process:
- Supplier register: supplier legal name, address/contact, invoice number/date, product, quantity, lot/batch and supplier FSSAI details only where verified.
- Receiving log: product, sealed-pack condition, batch/lot, packed/manufactured date, best-before/use-by, quantity, receiving date and acceptance/rejection.
- Cold-storage log: storage unit ID, date/time, temperature reading, person recording, corrective action and power-failure/maintenance notes. Do not hard-code a temperature limit without product-specific applicable standards/label directions.
- Stock controls: FIFO/FEFO, expired/damaged stock quarantine, recall/withdrawal notes and supplier traceability.
- Product label record: retain clear photos of original sealed packs and their applicable declarations; do not overwrite manufacturer/packer identity or MRP.
- Customer pages: contact, delivery, cancellation/refund, complaint/grievance and privacy notices, with business facts and actual contact details only.
- GST fields remain conditional; no GSTIN or tax claim until the owner verifies registration and applicability.

## 5. Technical safety and data handling
- The app currently uses browser localStorage for local catalogue/order records; it is not a central multi-device compliance database.
- Do not put personal customer data or supplier documents into public repository files.
- Keep sensitive documents local/private until a secure authenticated backend and access controls are implemented.
- Export a fresh JSON backup before any data-model migration. Test imports/exports and preserve existing product/order keys.
- No existing products, prices, orders, or images should be deleted or overwritten as part of compliance work.

## 6. Release gates
1. Owner verifies FoSCoS KOB selection and actual FSSAI certificate/status.
2. Confirm cold-storage scope and e-commerce classification.
3. Owner supplies verified legal details, if any, for display.
4. Implement operational registers and legal pages in a separate branch.
5. Test mobile layout, data persistence, backup/restore, and existing cart/order flows.
6. Open a pull request for review.
7. Merge/deploy to `main` only after explicit owner approval.

**No legal compliance certification is made by this document or the website.**

## Phase 2 — local compliance registers
- Admin now includes a supplier register (supplier, product, invoice/reference and optional FSSAI reference entered only when verified).
- Admin now includes a cold-storage temperature log (storage unit, reading, batch reference, notes and timestamp).
- Both registers use separate browser localStorage keys and can be exported as a JSON file.
- These are operational aids only, not statutory certification or a centrally backed-up record system. Owner must export and securely retain records; never enter unverified FSSAI IDs.
- No temperature threshold is hard-coded; use product-specific applicable requirements and verified procedures.

## Phase 3 — batch, expiry and FEFO register
- Added a separate batch ledger with product, lot/batch code, quantity/unit, received date, expiry date and supplier/invoice reference.
- The ledger sorts records by expiry (FEFO view), flags expired and next-seven-day records, and permits marking a batch as quarantined.
- Already-expired batches can be recorded so they can be identified and quarantined; the register does not itself authorize sale or disposal.
- Batch records are stored in a separate browser-local key and can be exported as JSON.
- This is not live inventory: it does not decrement quantities, block checkout, update catalogue availability, or enforce FEFO dispatch. Existing product/order records are unchanged.

## Phase 4 — stock movement and reconciliation ledger
- Added a separate stock movement register tied to batch IDs: sale/outward, wastage, damaged/loss, and positive/negative corrections.
- Opening balance uses the batch's originally recorded received quantity; current ledger balance is calculated from its movement entries and signed adjustment deltas.
- Negative balances are rejected; expired, quarantined, or disposed batches cannot be recorded as sold/outward. Wastage and damaged write-offs remain recordable for traceability (disposed batches are locked).
- Every movement requires a reason/reference and can be exported with the batch register as JSON.
- This remains browser-local and does not change catalogue stock, checkout, orders, pricing, or dispatch. It is not a multi-device inventory system or accounting reconciliation.


## Phase 5 — read-only business dashboard and exports
- Admin dashboard reads the existing local order list, supplier register, cold-storage logs, batch register and stock movements without mutating them.
- Period order-value summaries: today, trailing seven days and current calendar month. Date basis is `createdAt`, falling back to delivery date if missing. The CSV includes status so cancelled/new/unconfirmed orders can be identified.
- The dashboard labels these figures as **order value**, not collected revenue. Delivered status is not payment confirmation; COD/UPI collection is not inferred.
- Supplier count, expired batch record count, recorded batch balance and wastage/damage quantities are surfaced as operational indicators only. Batch units may differ, so combined quantities are not a comparable physical stock total.
- Purchase totals, stock valuation and gross/net profit remain unavailable until actual purchase cost and expense/payment records exist. The app does not fabricate margin or profit.
- CSV order report and JSON snapshot exports are available. The JSON snapshot includes orders and all current compliance registers.
- All reports remain local to the current browser/device; no cloud aggregation or cross-device reconciliation is provided. Existing catalogue, checkout, prices, stock and order records are not modified by this phase.