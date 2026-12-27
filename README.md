# लवानियां डेयरी | Lavaniyan Dairy

**लवानियां डेयरी** एक थोक एवं रिटेल डेयरी और किराना उत्पाद केंद्र है।

## दुकान की जानकारी
- **मालिक / Proprietor:** श्री रामवीर शर्मा (रम्मो) / Shri Ramveer Sharma (Rammo)
- **मुख्य Calling और WhatsApp Order नंबर:** +91 90456 59912
- **दूसरा संपर्क नंबर:** +91 95367 45719
- **पता:** जगनेर रोड, आगरा, उत्तर प्रदेश, भारत / Jagner Road, Agra, Uttar Pradesh, India
- **व्यवसाय:** थोक बिक्री, रिटेल बिक्री और शादी-पार्टी के bulk orders।

## उपलब्ध उत्पाद
खोआ/खोया, खड़ी (बोर्ड पर अंकित), दूध, दही, पनीर, सफेद मटर, मक्खन, मावा, छैना गोली, घी, ब्रेड, पापे (rusk/toast) और बिस्कुट।

## संपर्क और ऑर्डर
- **मुख्य Call:** +91 90456 59912
- **दूसरा Call:** +91 95367 45719
- **WhatsApp Orders:** https://wa.me/919045659912
- शादी एवं पार्टी के बड़े ऑर्डर WhatsApp/फोन पर बुक किए जा सकते हैं।

## वेबसाइट की सुविधाएँ
- Hindi / English interface
- Product catalogue, variants and rate display
- Cart, coupon and delivery information
- WhatsApp order hand-off
- Local order history, printable invoice and CSV export
- JSON backup and validated import
- Owner panel for local catalogue/rate editing

**ध्यान दें:** मौजूदा standalone app में order history और catalogue edits इस browser/device के local storage में सेव होते हैं। यह स्वतः cloud sync या centralized multi-device order database नहीं है। वेबसाइट में कोई भी कीमत/स्टॉक तभी अंतिम माना जाए जब दुकान से पुष्टि हो।

Powered by **Vishwa Tech Group**.

## GitHub Pages
Repository: https://github.com/wonderworldindia/Lavaniyan-Dairy  
Publishing source: **main** branch, **/(root)** folder.  
Entry point: index.html.

## Compliance status (28 Dec 2026)

- Business model recorded as independent retailer + wholesaler; no own brand, manufacturing, repacking or relabelling claim is made.
- Handling recorded as sealed products; cold storage is available; owner-reported annual turnover is below ₹12 lakh.
- **FSSAI status: Not verified.** No FSSAI number, certificate, GSTIN or compliance certification is claimed or displayed.
- The official FoSCoS KOB eligibility table updated 01-Apr-2026 lists Registration up to ₹1.5 crore for Retailer and Wholesaler. However, the final KOB selection must be checked for the actual milk-vendor/dairy-unit activity, any separate cold-storage facility, and whether the online ordering flow falls under E-Commerce (listed as Central License without a turnover threshold).
- See [COMPLIANCE_UPGRADE_PLAN.md](./COMPLIANCE_UPGRADE_PLAN.md) for the official-source-based classification checks and phased implementation plan.
- The website remains a standalone local-storage app. Compliance records added in this phase are readiness information only; they do not replace FoSCoS registration, statutory records, or professional verification.

- Important: FSSAI's 18-Mar-2026 direction states that e-commerce entities listing food products and facilitating orders/transactions require Central License; resolve applicability before accepting online orders.

- Local supplier and cold-storage registers are available in the Admin panel on the compliance-upgrade branch. Records remain in the current browser and require manual JSON export/secure backup.

- Admin also provides a separate local batch/expiry/FEFO register with quarantine marking and JSON export. It does not alter live stock or block orders.

- Admin includes a separate local stock movement/reconciliation ledger for batch-wise outward, wastage, damaged/loss and corrections; it does not mutate live catalogue stock or orders.

- Admin includes a separate local stock movement/reconciliation ledger for batch-wise outward, wastage, damaged/loss and corrections; it does not mutate live catalogue stock or orders.


## Phase 5 — local business dashboard and reports
- Added a read-only Admin dashboard using the orders and compliance registers already stored in this browser.
- Shows order counts and order-value summaries for today, the last seven days and the current calendar month, plus delivered-order count, supplier-register count, batch balance and recorded wastage/damage quantity.
- Exports the saved order list as CSV and a JSON snapshot of orders, supplier records, temperature logs, batches and stock movements.
- **Order value is not collected revenue.** All order statuses are included in period totals; cancelled orders can therefore remain in those totals and must be reviewed by status. A delivered status does not prove payment receipt.
- Purchase cost, stock valuation and profit are shown as unavailable because consistent purchase-cost and expense data are not recorded. No profit is estimated or invented.
- Batch quantities can have different units; the combined quantity display is only a record count/ledger sum and is not a valid single-unit stock valuation.
- Reports are device/browser-local and do not aggregate across devices. This phase does not change catalogue stock, prices, checkout, orders or dispatch.