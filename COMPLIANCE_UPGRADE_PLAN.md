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
- **Dairy units:** the table separately defines dairy processing broadly as handling, processing, manufacturing, packing, storing, distribution and transportation of milk and milk products. It notes registration for petty milkmen/milk vendors and licenses for the rest according to eligibility.
- **E-Commerce:** the same table lists Central License with no turnover threshold.

For the owner-reported turnover below ₹12 lakh, the retailer and wholesaler rows alone would fall within Registration. But it is **not safe to declare that this is the final required registration** until the following activity questions are resolved in FoSCoS:
1. Does selling milk/dairy goods make this specific shop a “Milk Vendor” / Dairy Unit KOB, or is it treated as retailer/wholesaler only? Confirm using actual sourcing, handling and sale activities.
2. Is the cold storage merely the shop's own refrigerator/display stock, or a separate storage facility holding refrigerated goods for onward distribution? Only the latter clearly matches the separate Storage (Cold/Refrigerated) description.
3. Does this website's product catalogue/cart/WhatsApp order hand-off constitute an E-Commerce food business activity for licensing purposes? The official table lists E-Commerce as Central License without a turnover threshold. Obtain a FoSCoS/authority determination before concluding it is not applicable.

**Safe preliminary result:** Retailer + Wholesaler are the evident trade KOBs; Registration is the turnover-based outcome under those two rows. Dairy Unit, separate Cold Storage and E-Commerce applicability remain verification gates. Do not apply or publish a guessed KOB or licence category.

Official sources:
- FSSAI/FoSCoS eligibility PDF (updated 01-Apr-2026): https://foscos.fssai.gov.in/assets/docs/Revised_2ndApril2026KindofBusinessEligibility.pdf
- FSSAI order dated 13-Mar-2026, effective 01-Apr-2026: https://www.fssai.gov.in/docs/whatsnew/advisories-orders/69b4054bb6cd6Order%20dated%2013thMarch2026_Revised%20Turnover%20threshold.pdf
- FoSCoS portal and current KOB/application workflow: https://foscos.fssai.gov.in/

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
