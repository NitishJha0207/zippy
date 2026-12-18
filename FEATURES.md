# Invoice Generator — Complete Feature Documentation

A GST invoicing app for Indian small businesses, built for the web (works on phones, tablets, and desktops). Businesses sign up, set up their company profile, add customers, and create, share, and track GST invoices.

This document lists every feature in the app, including small details, background behavior, and known limitations.

---

## 1. Accounts & Sign In

| Feature | Details |
|---|---|
| Sign up | Email + password with confirm-password field. Checks that passwords match and are at least 6 characters. Error messages shown inline. |
| Sign in | Email + password. Browser autofill supported (proper autocomplete hints). Loading state while signing in. |
| Split auth page | One page with "Sign In" / "Sign Up" tabs, plus a marketing panel on large screens (feature highlights, testimonial, "no credit card required" note, Terms/Privacy footer line). |
| Session handling | The app remembers you across refreshes and tabs. Signed-in users opening the landing page are sent straight to the dashboard. |
| Protected routes | Dashboard, Profile, Analytics, Onboarding, and Admin pages can only be opened when signed in; a loading spinner shows while the session is checked, and anonymous visitors are redirected to the sign-in page. |
| Unknown URLs | Any unrecognized address redirects to the home page. |
| Sign out | Available in two places: the sidebar and the top header. Both return you to the sign-in page. |
| Not included | Password reset ("forgot password") flow, email verification screens, and social/Google sign-in are not present. |

---

## 2. First-Time Onboarding

| Feature | Details |
|---|---|
| Welcome page | "Welcome to AvinyaInvoice" screen shown after signup, before the dashboard. |
| Company profile form | Captures: your full name, mobile number, secondary mobile number, email, company name, company address, pincode, GSTIN, logo, bank name, bank account number, IFSC code, and default terms & conditions. |
| Default terms pre-filled | Ships with 3 ready-made lines ("Payment due within 30 days…" etc.) that can be edited. |
| Validation | GSTIN and Indian mobile numbers are validated against official formats (GSTIN pattern and 10-digit numbers starting 6–9). Optional fields left blank are saved as empty rather than blank text. |
| Logo upload | Uploads to secure cloud storage under your own private folder. Limits: max 2 MB, images only (JPEG/PNG/GIF/WebP). Live preview shown with a remove button; clear error toasts for oversized or wrong-type files. |
| Invoice numbering setup | Creating your profile also sets up your invoice counter so numbering works from the first invoice. |
| Dashboard nudge | If you somehow reach the dashboard without a profile, you're automatically sent to onboarding. |

---

## 3. Dashboard (Home)

| Feature | Details |
|---|---|
| Welcome header | "Welcome back, {your name}" with your company name underneath. |
| Monthly invoice quota pill | Shows "Monthly invoices: X / Y" with a small progress bar; the bar turns red when you hit your plan's limit (only shown on plans that have a limit). |
| Upgrade banner | A gradient "Unlock Pro features" card for free-tier users, linking to the subscription tab in settings. |
| Four stat cards | Total Revenue (all invoices), Collected (paid invoices), Total Invoices (count), Pending (sent + overdue count). Each with an icon and colored gradient. |
| Tabbed panel | "Invoices" and "Customers" tabs with live count badges. |
| New Invoice button guard | Checks your plan limit first (blocks with an "Invoice limit reached. Upgrade to Pro." message); if you have no customers yet, it tells you to add one and opens the customer form automatically. |
| Customer cards | Auto-fitting grid of cards showing an initial-avatar, name, email, phone, and GSTIN — with an inline Edit button that opens the form pre-filled. |
| Empty states | Friendly "No customers yet — add your first customer to start billing" and "No invoices yet" screens with icons and call-to-action buttons. |

---

## 4. Customers

| Feature | Details |
|---|---|
| Add & edit customers | One form serves both: fields are name (required), email (required), phone (required, 10-digit Indian format), address (required), state (required, auto-uppercased), state code (optional, 2 letters), and GSTIN (optional, 15 characters, uppercased and format-validated). |
| Customer list | Shown on the dashboard, sorted by name. |
| Delete customer | Exists behind the scenes in the app's data layer, but there is no delete button in the interface currently. |
| Known quirk | When a new customer is saved, the state and state-code fields are currently saved as empty in the database even if you filled them in — the place-of-supply on new invoices may therefore need manual entry. (Flagged for a future fix.) |

---

## 5. Invoices

### 5.1 Creating an invoice

| Feature | Details |
|---|---|
| Invoice form | A large "Create GST Invoice" form. |
| Customer & date | Customer picker (required) and invoice date (required, defaults to today). |
| Transport details | Transport Mode dropdown (Road / Rail / Air / Ship, default Road) and Vehicle Number field — useful for e-way bill style records. |
| Place of supply | Required; auto-filled from the selected customer's state when possible. |
| Reverse charge | Yes/No checkbox, printed on the invoice. |
| Ship To party | A "Ship To same as Bill To" checkbox. Unchecking it reveals separate Ship-To fields: name, address, GSTIN, state, and state code. |
| Terms & conditions | Text area pre-filled from your saved default terms. |
| Item table | Each row: Product/Service description, HSN code, Quantity (decimals allowed), Rate, computed Amount, GST % (0–100, defaults to 18), and live-computed CGST, SGST, and row Total. Add Item button; rows can be removed (minimum one row kept). |
| GST split | GST is always split equally: CGST = SGST = half of the GST rate. Example: 5% GST → 2.5% CGST + 2.5% SGST. This works for every rate (18% → 9% + 9%, etc.). |
| Live totals | Subtotal, CGST total, SGST total, Total Tax, and Grand Total recalculate on every keystroke. |
| Validation | Customer, date, and place of supply are required; at least one item needs a description, quantity above 0, and rate above 0. A clear toast tells you what to fix. |
| Invoice numbering | Sequential numbers starting at 101 (older accounts were migrated up to this). Unique per business, enforced in the database. |
| Saved snapshot | Customer name/address/GSTIN/state and your bank details are copied onto the invoice at creation, so later customer or bank edits don't change old invoices. |

### 5.2 Invoice statuses & tracking

| Feature | Details |
|---|---|
| Statuses | Draft, Sent, Paid, Overdue (stored as a proper database enum). |
| Mark as Paid | From the invoice preview. Sets status to Paid and records the payment date. Button hides once paid. Confirmation toast. |
| Mark as Sent | Automatically set when you share an invoice via WhatsApp or email; records the sent date. |
| Delete invoice | Trash icon in the invoice list with a confirmation dialog, then removed with a toast. |
| Database tracking fields | Due date, payment date, payment method, payment link, payment ID, sent date, and notes columns exist on every invoice. |

### 5.3 Invoice list

| Feature | Details |
|---|---|
| Status filter chips | All / Draft / Sent / Paid / Overdue pill buttons. |
| Summary cards | Total Invoiced, Total Paid, Total Outstanding above the table. |
| Table columns | Invoice number, customer, date (e.g. "Jan 05, 2026"), colored status badge, amount (currency-formatted), and actions (eye = preview, trash = delete). |
| Sorting | Newest first. (No search box or column sorting yet.) |
| Responsiveness | Table scrolls horizontally on small screens. |

### 5.4 Invoice preview (the full tax invoice)

The preview modal renders a complete, black-bordered "Original Tax Invoice" in official GST layout:

| Feature | Details |
|---|---|
| Company header | Your logo, company name, address + pincode, "GSTN:" number, mobile (including secondary mobile), and email. |
| Invoice meta | Invoice number, date (dd/MM/yyyy), Reverse Charge Y/N, your state code (derived from the first 2 characters of your GSTIN), transport mode, vehicle number, and place of supply. |
| Bill To / Ship To | Side-by-side panels with name, address, GSTIN, state, and state code. |
| Items table | S.No, product description, qty, rate, amount, HSN code, taxable value, GST rate + combined GST amount, and row total — with a bold totals row. |
| Amount in words | Converted to words using the Indian system (Crore / Lakh / Thousand), ending in "ONLY". |
| Tax summary | Amount before tax, CGST and SGST each labeled with the real half-rate (e.g. "CGST 9%" for 18% GST — labels show no percentage if items have mixed rates), Total Tax, Amount after tax, and a "GST on Reverse Charge" line. |
| UPI QR "Scan to Pay" | If you saved a UPI ID, a QR code is generated automatically (via a cloud function) so customers can scan and pay. The QR encodes a UPI payment link with your ID, name, amount, and invoice number. |
| Bank details | Bank name, account number, and IFSC (as saved on the invoice), plus the terms & conditions block. |
| Signature block | "For {your company}" and "Authorised signatory". |
| Action toolbar | Mark as Paid, Share, Print, and Download PDF buttons. |

### 5.5 Printing & PDF

| Feature | Details |
|---|---|
| Print | Opens a print-ready window with the invoice laid out for A4 paper (10 mm margins). Print-specific styling hides the app around the invoice so only the document prints. |
| Download PDF | Generates a polished PDF on the server (cloud function) — including your logo image embedded and the UPI QR drawn in — and downloads it as "Invoice-{number}.pdf". If generation fails, a toast suggests using Print instead. |
| Shareable PDF | When sharing, a separate PDF is rendered in the browser, uploaded to cloud storage in your folder, and a public link is produced for the customer. |

### 5.6 Sharing an invoice

| Feature | Details |
|---|---|
| Auto PDF on open | The share modal generates and uploads the shareable PDF automatically; a status card shows "Generating PDF…" then "Ready to share" with a download link. |
| Pre-written message | An editable message is composed for you: greeting with the customer's name, invoice number and amount, a **public invoice link**, the **PDF download link**, and your **UPI ID** for direct payment. |
| WhatsApp share | Channel toggle between WhatsApp and Email. The customer's phone is pre-filled (editable, digits only). On phones it opens the WhatsApp app; on computers it opens WhatsApp Web. Sending marks the invoice as Sent. |
| Email share | A styled HTML email is sent via a cloud function, with a read-only subject ("Invoice {number}"). Marks the invoice as Sent. (See limitations: the email sender is currently a stub — §15.) |
| UPI hint | A banner explains that the invoice includes your UPI ID and that customers can scan the QR code. |
| Public invoice link | Every invoice gets a unique, unguessable share token. Anyone with the link can view it without signing in. |

### 5.7 Public invoice page (what your customer sees)

| Feature | Details |
|---|---|
| Token-based access | A dedicated page (invoice links like `/invoice/{token}`) that works for anyone, no login needed. Invalid links show "Invoice Not Found — this link is invalid or has expired." |
| Pay Now block (unpaid only) | Shows the amount with a "Pay with Card/UPI" button when a payment link is attached, and/or a "Pay via UPI App" button that deep-links into any UPI app with the amount and invoice number pre-filled. Hidden once paid. |
| Paid banner | A green "This invoice has been paid" box. |
| Simplified tax invoice | Logo, company details + GSTIN, invoice number/date/status, Bill To, an items table (item + HSN, rate, qty, amount, GST), bank details + UPI ID, and Subtotal / CGST / SGST / Total. |
| Contact seller | A strip with tap-to-call and email links. |
| Print / Save as PDF | A print button with dedicated print styling isolates just the invoice document. |
| Security | The public page can only read the invoice's own data and a limited set of profile fields (name, address, GSTIN, contacts, UPI) — enforced by database rules, and only when that profile has at least one shared invoice. |

---

## 6. Recurring Invoices

| Feature | Details |
|---|---|
| Templates | Save an invoice as a repeating template: template name, customer, frequency (daily / weekly / monthly / quarterly / yearly, default monthly), start date, optional end date, plus the full invoice content (transport, vehicle, reverse charge, place of supply, ship-to, terms, items with GST). |
| Scheduling | The next generation date is calculated automatically from the frequency; last-generated date is tracked. |
| Activation | Templates can be activated or paused with a toggle (with confirmation toasts). |
| Linkage | Invoices generated from a template are linked back to it in the database. |
| Database | Full tables with per-user security rules exist for templates and their items. |
| Limitation | The recurring form is built but not yet reachable from any screen, and there is no automatic scheduler that generates the invoices on their due date — this is a prepared-but-not-launched feature. |

---

## 7. Export & Reports

| Feature | Details |
|---|---|
| Export modal | Choose **CSV** or **Summary Report (text)**, with optional From/To date filters. A live counter shows "N invoices will be exported" and blocks empty ranges with a toast. |
| CSV export | One row per invoice: number, date (dd/MM/yyyy), customer, amount, status, payment date. Fields are properly quoted; filenames include the date range. |
| Summary report | A plain-text report with a generated timestamp, overview (total / paid / outstanding), a breakdown by status (draft, sent, paid, overdue), and a detailed per-invoice list. |

---

## 8. Analytics

| Feature | Details |
|---|---|
| Date ranges | This Month / This Year / All Time pill switcher. |
| KPI cards | Total Revenue (with invoice count), Paid (with % collected), Pending, and Overdue. |
| Revenue trend | A 12-month bar chart of revenue with per-month invoice counts. |
| Top customers | Top 5 by spend with rank badges, invoice counts, and totals. |
| Stat panels | Invoice stats (count, average value, draft/sent counts), customer stats (total, active, average revenue), and performance rates (collection / pending / overdue percentages). |
| Plan gating | On the Free plan this page is blurred with an upgrade card on top. |

---

## 9. Profile & Settings

Five tabs, each directly linkable (for example, the sidebar's Subscription link opens the subscription tab directly).

### 9.1 Profile tab
All onboarding fields can be edited later: personal info, secondary mobile, company details, pincode, GSTIN (validated, uppercased), logo (re-uploadable), UPI ID (with a "Recommended for Small Business" explainer), bank name / account / IFSC (IFSC uppercased, 11 characters), and default terms.

### 9.2 Currency tab
A dropdown of 18 currencies (INR, USD, EUR, GBP, AED, SAR, CAD, AUD, SGD, JPY, CNY, MYR, BDT, NPR, LKR, ZAR, NGN, KES). Converted amounts are display-only — dashboards, lists, analytics, and plan prices. Invoice documents and exports always stay in ₹, and the tab says so explicitly. Saved to your profile.

### 9.3 Reminders tab (Pro feature)
| Feature | Details |
|---|---|
| Master toggle | An iOS-style switch to enable payment reminders. |
| Schedule | Days before the due date, an optional remind-on-due-date checkbox, and days after the due date (defaults to 3 and 7 days after). |
| Channels | WhatsApp and Email toggles (email on by default). |
| Message template | Editable with placeholders: customer name, invoice number, amount, due date. A sensible default template is provided. |
| Storage | Settings are saved per user in the database. |
| Limitation | Reminders are stored but nothing sends them yet — there is no scheduler or delivery (a delivery-log table also exists, unused). |

### 9.4 e-Invoice Compliance tab (Business plan)
An informational guide: what e-invoicing is, the ₹5 crore turnover threshold, the upcoming ₹10 crore / 30-day requirement (April 2025), mandatory fields, the JSON INV-1 format, 2FA on the government portal, benefits, three resource links, and an explicit disclaimer that the app does not yet integrate with the Invoice Registration Portal.

### 9.5 Razorpay settings
Fields to enter a Razorpay Key ID and Key Secret (secret shown masked), with Save/Update and Clear Configuration buttons, plus the ability to create Razorpay payment links (which feed the "Pay with Card/UPI" button on the public invoice page). Limitations: keys are stored only in this browser (not the database), and the payment-link feature is not currently connected to any screen.

---

## 10. Subscriptions & Plan Limits

| Feature | Details |
|---|---|
| Plans | Free (10 invoices/month), Pro (₹249 — unlimited invoices, reminders, recurring invoices, analytics, templates), Business (₹679 — everything in Pro plus multi-user, API access, e-invoicing tools, custom branding). Prices convert to your display currency. |
| Monthly quota | Your monthly invoice count resets automatically on the 1st of each month (checked on app load, tracked in the database, incremented on every invoice creation). The dashboard and subscription panel show usage with a progress bar, "Limit reached," and reset date. |
| Expiry handling | Paid plans run for 30 days. The app automatically expires them (checked every time your profile loads) and downgrades you to Free. A "days until expiry" countdown warns you in the last 7 days. |
| Expiry banners | A yellow "expires in N days — Renew Now" banner, or a red "moved to Free plan" banner after expiry — both dismissible and linking to the subscription tab. Hidden for free users. |
| Subscription panel | A dark current-plan card (tier badge, Active/Expired status, billing dates, usage bar), expiry alerts, a "How to upgrade" explainer, and three plan cards with full feature checklists (Pro marked "Most popular"). |
| Upgrading | No in-app payment: a contact modal offers Email (pre-filled), WhatsApp (pre-filled), and a phone number; plans are activated manually within 24 hours. |
| Feature gating | Analytics, Reminders, and e-Invoice tabs are locked with a blur-and-lock card for ineligible plans, with a link to upgrade. |
| Admin activation | Admins can activate Pro or Business for any user for 30 days (see §11). |

---

## 11. Admin Dashboard

| Feature | Details |
|---|---|
| Admin-only access | Visible in the sidebar only for admin accounts; everyone else gets an "Access Denied" screen. |
| Overview tab | Stat cards: total users (with new-this-month), revenue tracked (formatted in ₹L/K), total invoices, paid users + free count. Two mini bar charts: signups and invoice activity over the last 14 days. Recent signups list with tier chips, and a ranked "Top Active Users" panel. |
| Users tab | Search by name/email/company; a full user table (avatar, contact, company, tier chip, active/expired chip, monthly invoice count, join date) with **Activate Plan** buttons for Pro and Business (confirmation dialog, per-row loading, disabled if already on that tier). |

---

## 12. Behind the Scenes (Database & Security)

| Feature | Details |
|---|---|
| Tables | Profiles, Customers, Invoices, Invoice Items, Invoice Sequences, Recurring Invoices (+ items), Reminder Settings, Payment Reminder logs. |
| Data isolation | Every table has row-level security: users can only ever see and change their own data (enforced in the database, not just the app). Invoice items are protected through their parent invoice. |
| Public access rules | Exactly two carefully scoped exceptions: invoices with a valid share token are publicly readable, and a business's basic profile is readable only if they have at least one shared invoice (needed for the public invoice page header). |
| Storage buckets | `company-logos` (public read, 2 MB, image types only, per-user folders) and `invoice-pdfs` (public read, upload/delete only within your own folder). |
| Uniqueness | Invoice numbers are unique per business at the database level; share tokens are unique UUIDs with an index. |
| Performance | Indexes on user IDs, invoice numbers, and invoice dates for fast lists. |
| Subscription functions | Database functions handle automatic expiry, monthly count reset, and admin plan activation, running with elevated privileges and validating plan names. |
| Historical migrations | Fields were progressively made optional (GSTIN, states, invoice/item fields), statuses & payment tracking added, UPI & sharing added, pincode, invoice numbers reset to start at 101, secondary mobile added, a barcode field added and later removed, a products catalog removed by design, subscription lifecycle added, and currency added. |

---

## 13. PDF, QR & Email Services (Cloud Functions)

| Function | What it does |
|---|---|
| `generate-invoice-pdf` | Builds the downloadable PDF on the server: full GST layout, embedded company logo (with image-type detection), UPI QR drawn inside, A4 format. Requires sign-in. |
| `generate-qr-code` | Validates UPI ID, name, amount, and invoice number; builds a UPI deep link (`upi://pay?…`) and returns a black-and-white QR image. |
| `send-invoice-email` | Accepts recipient, subject, and HTML content and validates them. **Limitation:** it currently logs the email and reports success without actually sending — no email provider is connected yet. |

Three PDF paths exist by design: browser printing (client), server-generated download PDFs, and browser-rendered shareable PDFs uploaded to storage.

---

## 14. Design & Experience Details

| Feature | Details |
|---|---|
| Toasts | Global notification popups (top-right) for every success and error across the app. |
| Loading states | Full-page spinners on boot and protected routes, inline "Loading…" states, and per-button loading indicators. |
| Validation library | Official-format GSTIN validation, Indian mobile validation, Indian currency formatting (₹ with proper grouping), dd/MM/yyyy dates. |
| Responsive design | Sidebar collapses into a hamburger + slide-in drawer below 1024px with an overlay; grids auto-fit; tables scroll horizontally; header labels hide on small screens; the auth page's marketing panel hides on mobile. |
| Print styling | Three separate print stylesheets (global, invoice preview modal, public page) each isolate just the invoice for clean A4 printing. |
| Light theme only | No dark mode. |
| SEO & sharing | Page title, description, and social media (Open Graph / Twitter) tags set. |
| Hosting | Configured for Netlify with single-page-app routing so deep links like `/invoice/{token}` work. |
| Indian-business touches | State code derived from GSTIN, UPI deep links, WhatsApp app-vs-web detection, crore/lakh number-to-words, dd/MM/yyyy dates, ₹L/K formatting in admin. |

---

## 15. Known Gaps & Limitations (honest list)

1. **Email sending is a stub** — the email share flow completes and marks the invoice Sent, but no actual email is delivered yet.
2. **Reminders are not sent** — settings are saved, but no scheduler delivers WhatsApp/email reminders.
3. **Recurring invoices are not reachable** — the form, data, and scheduling exist, but no screen opens the form and nothing auto-generates invoices.
4. **Razorpay settings are browser-only** — keys never reach the database, and the payment-link creation isn't wired to any screen. The public page's "Pay with Card/UPI" button only works if a payment link was already attached to the invoice.
5. **Customer state is dropped on save** — the add-customer form collects state but the save currently stores it as empty, so place-of-supply auto-fill may not work for new customers.
6. **No password reset / email verification UI**, no social login.
7. **Invoice list has no search or column sorting** (status filters and date-sorted newest-first only).
8. **Customer deletion and payment-method recording exist in the data layer but have no buttons in the UI.**
9. **Currency is display-only** — invoice documents and exports are always in ₹.
10. **Subscription upgrades are manual** — via email/WhatsApp/phone contact, activated by an admin within 24 hours; no in-app checkout.
11. **Minor leftovers**: a vestigial barcode field in one component, an unused invoice-item field, three separate copies of the number-to-words logic, and console logging on the public invoice page.

---

*Document generated December 2026, reflecting the full codebase as of that date.*
