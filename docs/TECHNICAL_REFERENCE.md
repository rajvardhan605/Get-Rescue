# Get-Rescue — Technical Reference

For developers who maintain the Get-Rescue Zoho Creator app. It explains how the system is built, where the code lives, which API does what, and how the parts connect. Last updated 14-Dec-2026.

Related files (read these for details this document does not repeat):

| File | What it holds |
|---|---|
| [FIELDS.md](../FIELDS.md) | Every form, report and field link name and type. The source of truth for field names. |
| [ACCESS.md](../ACCESS.md) | Which portal profile needs which form or report permission. |
| [CLAUDE.md](../CLAUDE.md) | Work log, open items, rules and decisions. Updated after every task. |
| [README.md](../README.md) | Short description of each widget project. |
| [GetRescue_APIs.postman_collection.json](../GetRescue_APIs.postman_collection.json) | Ready-made requests for the public `searchTickets` and `createTicket` APIs. |
| `Get-Rescue.ds` | Export of the whole Zoho app (forms, workflows, schedules). Can be out of date against live Zoho. |

**No secrets in this document.** Tokens, client secrets and API keys live only in Zoho (inside Deluge). See [Security](#10-security-rules).

---

## Contents

1. [System overview](#1-system-overview)
2. [Repository structure](#2-repository-structure)
3. [Widgets](#3-widgets)
4. [Custom APIs (server code)](#4-custom-apis-server-code)
5. [Who calls what](#5-who-calls-what)
6. [Outside services](#6-outside-services)
7. [Authentication and tokens](#7-authentication-and-tokens)
8. [Key flows end to end](#8-key-flows-end-to-end)
9. [Zoho limits and known platform issues](#9-zoho-limits-and-known-platform-issues)
10. [Security rules](#10-security-rules)
11. [Build, deploy and test](#11-build-deploy-and-test)
12. [Deluge coding rules](#12-deluge-coding-rules)
13. [Troubleshooting guide](#13-troubleshooting-guide)

---

## 1. System overview

Get-Rescue (getrescued.in) is an Indian roadside-assistance company. **RSR** = on-road repair, **TOW** = towing.

| Item | Value |
|---|---|
| Platform | Zoho Creator, India data centre (`creator.zoho.in`) |
| App | workspace `getrescued`, app `get-rescue` |
| Portal | `getrescued.zohocreatorportal.in` (agents, vendors, technicians, drivers) |
| Public pages | `creatorapp.zohopublic.in/getrescued/get-rescue/...` (customer page, no login) |
| Super Admin | `accounts@getrescued.in` |
| Go-live | 26-Nov-2026, git commit `d1a4e08` (local tag `golive-2026-11-26`) |

```
                 ┌──────────────────────── Zoho Creator app "get-rescue" ───────────────────────┐
 Agents ────────►│ getRescueTicket widget ──┐                                                    │
 Vendors/Tech/   │ vendor/technician/driver │  Zoho JS SDK        ┌───────────────┐              │
 Drivers ───────►│ Ticket widgets           ├─ (getRecords,  ────►│ Forms/Reports │ Create_Case, │
 Ops / Admin ───►│ performance / payment    │   updateRecord,     │  (data)       │ Invites,     │
                 │ widgets                  │   invokeCustomApi)  └───────▲───────┘ Call_Log ... │
 Customers ─────►│ customerPage (public) ───┘                            │                      │
                 │                         Custom APIs (Deluge) ─────────┘                      │
                 └───────────────┬──────────────────────────────────────▲──────────────────────┘
                                 │ invokeurl (counts as external calls)  │ webhooks / public URLs
       Zoho Books · Zoho Payments · WhatsPortal · Airtable · Ozonetel ───┘ (Zoho Payments, Ozonetel, WhatsPortal)
       Google Maps / Routes (from the browser, not from Deluge)
```

Two kinds of code:
- **Widgets** (HTML + JS, run in the user's browser inside Zoho). They read and write records through the Zoho Creator JS SDK, and call Custom APIs for anything that needs a secret or a privileged write.
- **Custom APIs / functions** (Deluge, run on Zoho's server). They hold the secrets, talk to outside services and do privileged writes. Copies of every script are in `*/custom-apis/*.deluge`; the live versions are pasted into Zoho by hand.

---

## 2. Repository structure

```
GetRescued/
├── CLAUDE.md, FIELDS.md, ACCESS.md, README.md     project docs (see table above)
├── Get-Rescue.ds                                  Zoho app export snapshot
├── GetRescue_APIs.postman_collection.json         Postman: searchTickets, createTicket
├── docs/                                          guides, Airtable column lists, this file
├── getRescueTicket/                               MAIN agent app (≈19k lines)
│   ├── app/widget.html                            the whole widget (HTML + CSS + JS in one file)
│   ├── plugin-manifest.json                       Zoho widget manifest (CSP domains)
│   ├── dist/getRescueTicket.zip                   built by `zet pack`, uploaded to Zoho
│   └── custom-apis/*.deluge                       most server scripts (see section 4)
├── vendorTicket/ technicianTicket/ driverTicket/  field apps (share much code: fix bugs in all three)
├── customerPage/                                  public customer page + its 3 Custom APIs
├── serviceRequest/                                website service-request form + its 3 Custom APIs
├── callCenter/ inboundCallPop/                    telephony widgets (Ozonetel)
├── vendorPerformance/ agentPerformance/           read-only dashboards
├── vendorPaymentInfo/                             vendor's own payment view
├── Ticket Kanban/                                 view-only board (left as is)
├── toggleGetRescue/                               retired (kept for reference)
├── zoho_schema_import/                            schema import helpers
└── .scratch_test/harness/                         regression tests (git-ignored)
```

Each widget folder is a standalone Zoho widget: `app/widget.html` + `plugin-manifest.json` (+ a small Express dev server for local preview). Widgets do not share files. Each one is deployed as one self-contained HTML file, so shared code is **copied**, and a fix must be made in every copy.

---

## 3. Widgets

| Widget | Users | Purpose | Lines |
|---|---|---|---|
| `getRescueTicket` | Agents, Ops Manager, Super Admin | Ticket wizard (create → close), Final Closure, Vendor Accounting, Accounts Payable, Ops Map, GST export, reject report, Call Logs / Attendance buttons | ≈19,300 |
| `vendorTicket` | Vendors | Vendor's tickets (RSR + TOW), Individual vs Fleet paths, accept/reject, on-road steps, final payment | ≈6,000 |
| `technicianTicket` | Technicians | RSR on-road flow | ≈4,500 |
| `driverTicket` | Drivers | TOW on-road flow | ≈4,550 |
| `customerPage` | Customers (public, no login) | Booking / remaining fee payment, location sharing, feedback | ≈940 |
| `callCenter` | Agents (Dashboard) | Places and tracks Ozonetel calls; creates the `Call_Log` row | ≈1,160 |
| `inboundCallPop` | Agents | Screen pop for inbound calls (caller lookup, RINGING row) | ≈400 |
| `serviceRequest` | Website visitors | Public service-request form | ≈410 |
| `vendorPerformance` | Vendors | Own aggregate stats (no ticket list) | ≈780 |
| `agentPerformance` | Agents | Own aggregate stats | ≈590 |
| `vendorPaymentInfo` | Vendors | Unaccounted tickets, payment view, GST view | ≈580 |
| `Ticket Kanban` | Ops | Status board (view only) | ≈1,860 |

### Widget building blocks (getRescueTicket and the field apps)

- **`CONFIG`**: app name, report names. The main report is `Agent_Ticket_Report` (form `Create_Case`).
- **Step definitions**: each wizard step is a list of field objects such as `{ n:"Roundtrip_Distance", l:"Label", t:"number", readonly:true }`. Useful flags:
  - `readonly`: `true`/`false` or a function of the state `(s)=>...`. Readonly fields are still sent with their stored value.
  - `when`: show the field only when the function returns true. A hidden field is left out of the save.
  - `closureAlways`, `closureHide`, `wizardHide`, `ephemeral`: control the Final Closure view and the wizard.
- **Switches near the top of the file** (true/false constants) turn features on or off without code changes, for example `AUTO_READY_ON_CUSTOMER_LOCATION`, `CLOSURE_PHOTO_UPLOAD_ALWAYS`, `SHOW_GST_BREAKUP_ON_PAYMENT_LINK`. New behaviour is added behind a switch, so the old behaviour can come back by flipping it.
- **Roles**: `isSuperAdmin()` (accounts@getrescued.in) and `IS_OPS_MANAGER` (from `checkOperationsManagerPermission`). They gate admin screens.
- **Diagnostics are shown on screen** (banners and toasts), because problems are reported by screenshot.

### Manifest CSP (allowed browser hosts)

Field apps, `getRescueTicket` and `customerPage` allow `maps.googleapis.com`, `routes.googleapis.com` (traffic-aware ETA) and OpenStreetMap tiles. `serviceRequest` allows Google Fonts. All other calls to outside services go through Deluge, never from the browser.

---

## 4. Custom APIs (server code)

"Ext. calls" = number of `invokeurl` statements in the script; each one that runs counts against Zoho's daily External Calls limit (see section 9).

### 4.1 Ticket, customer and search

| API | Signature | Ext. calls | What it does |
|---|---|---|---|
| `createTicket` | `(customerName, mobile, email, vehicle, issue, recordId, callerID, ucid, monitorUcid)` | 0 | Public API: creates or updates a ticket (used by telephony/CRM). See Postman collection. |
| `searchTickets` | `(query, limit)` | 0 | Public API: finds tickets by phone, Case ID (RSID…) or UCID. |
| `getCustomerTicketInfo` | `(recordId, mode)` | 0 | Customer page: reads what the page needs (amount, paid or not, location state). Polled every 8 s on the payment page (max 90 times). |
| `submitCustomerLocation` | `(recordId, locationType, lat, lon)` | 3 | Customer page: saves breakdown or drop coordinates. Uses Creator REST (token + PATCH + timestamp PATCH), because a direct write from the public page was refused (Sep 2026). |
| `submitCustomerFeedback` | `(recordId, score, feedbackText)` | 2 | Customer page: saves feedback (same REST pattern). |
| `createServiceRequest` | `(customerName, phone, whatsappNumber, email, vehicleId, vehicleRegNumber, vehicleIssueIds, customerLocation, computedServiceTime, timeOfService)` | 0 | Website form: creates a service request. |
| `getIssueOptions` / `getVehicleOptions` | `()` | 0 / 2 | Website form drop-downs. |

### 4.2 Payments, invoices and accounting

| API | Signature | Ext. calls | What it does |
|---|---|---|---|
| `generateZohoPaymentLink` | `(recordId, amount, email, phoneDigits, referenceId, description, expiresAt, paymentUrlField)` | 2 | Creates a Zoho Payments link (booking or remaining fee) and saves its URL on the ticket. |
| `paymentWebhook` | `(event_type, event_id, event_object, token)` | 3 | **Called by Zoho Payments** after a payment. Finds the ticket, sets Payment_Status PAID, transaction ID, receipt time, and Status → LOCATION PENDING for a booking fee. Writes by REST first, and falls back to a direct write if REST fails. Failed payments only append to Payment_Failure_Log. |
| `onDemandInvoicing` | 25 string parameters (record, customer, GST, amounts, fee refs, vehicle, service) | 17 | **The only script that creates Zoho Books invoices.** Runs at agent closure: creates the invoice, records the collected payments, marks it Sent, saves the PDF and `Invoice_number` on the ticket. |
| `fetchInvoicePdf` | `(recordId, invoiceId)` | 2 | Re-pulls the Books invoice PDF onto a ticket. |
| `backfillInvoiceNumbers` | `()` | 1 | One-time: fills empty `Invoice_number` from Books. Run in Production. |
| `recordVendorPayment` | `(booksVendorId, vendorName, vendorEmail, vendorPhone, caseLabelsCsv, netFeesCsv, tdsPercent, cashCollectedTotal, paymentDate, utrNo)` | 15 | Accounts Payable: creates the Books vendor/bill/payment for paid cases. |
| `getVendorPayments` | `(vendorId)` | 0 | Vendor Payment Info widget data. |

### 4.3 Telephony (Ozonetel)

| API | Signature | Ext. calls | What it does |
|---|---|---|---|
| `recordRingingCall` | `(callerID, ucid, type, agentID)` | 0 | Inserts a `Call_Log` row with status RINGING when a call rings (screen-pop UCID). |
| `getCallbackStatus` | `(data, ucid, callbackId)` | 0 on the native path (6 on the old REST path) | **Called by Ozonetel after each call.** Completes the matching `Call_Log` row (status, durations, agent, recording, history). Match order: UCID → other ids → newest pending row for the phone's last 10 digits → newest row for that phone with blank UCID → else creates a row. Switch `NATIVE_CALLLOG_WRITE = "yes"` (since 12-Dec-2026) writes directly, with no token and no external calls. |
| `getCallbackStatusJson` | `(data)` | 0 | JSON variant of the callback. |
| `getVoiceCallbackDetails` | `(customerId, phoneNumber, callbackMessage, accountId, agentId)` | 1 | Places an outbound call through Ozonetel (`in1-ccaas-api.ozonetel.com`). |
| `getInboundCallerInfo` | `(phone)` | 0 | Caller lookup for the screen pop. |
| `cleanCallLogUcids` | `(commit)` | 0 | Maintenance: cleans bad UCIDs (dry run unless `commit`). |

Note: Ozonetel's after-call UCID (starts 71…) differs from the screen-pop UCID (11…/19…), so completion relies on the phone-number match.

### 4.4 WhatsApp and notifications

| API | Signature | Ext. calls | What it does |
|---|---|---|---|
| `sendWhatsAppMessage` | `(phone, templateName, param1, param2, param3, buttonParam)` | 2 | Sends a WhatsPortal template (`api.whatsportal.io`), with one retry on WhatsPortal's "Bot Verification" page. |
| `whatsappWebhook` | `(token, event, from, data, message, payload, entry)` | 0 | **Called by WhatsPortal** for inbound messages. |
| `notifyVendorNewTicket` | `(ticketId, vendorIds)` | 0 | Push notification to assigned vendors (not yet tested on a real phone). |
| `sendDueSend9Server` / `send9TimerWatchdog` | `()` | 0 | Server-side SEND 9 (5 minutes after accept). Needs the Send9_Timer form + schedules. |

### 4.5 Airtable

| API | Signature | Ext. calls | What it does |
|---|---|---|---|
| `airtableSyncClosedTickets` | `(recordId, dryRun)` | 3 | Sends tickets to Airtable (upsert, batches of 10). `"NC:id1,id2"` sends Not Converted cases to the second base. **Git-excluded: holds the Airtable token.** Generated from `.scratch_test/harness/airtable-template.deluge` by `gen-airtable.js`. |
| `airtableSendApproved` | `(ticketIds)` | 0 (calls the one above) | Runs on Vendor Accounting approval. |
| `airtableNightlyNotConverted` | `()` | 0 (calls the sync) | Nightly: Not Converted cases. |
| `airtableNightlyOtherTables` | `()` | 1 | Nightly: CALL LOGS, REJECT REPORT, ATTENDANCE to base "ZOHO - OTHER TABLES". Settings: `SYNC_FROM`, `LOOKBACK_HOURS` (25 normal, 0 = everything since SYNC_FROM), `MAX_ROWS_PER_TABLE`, `SEND_*` switches, `DRY_RUN`. |

Schedule **"Airtable Nightly Sync"** (daily 01:01) calls the two nightly functions.

### 4.6 Access, masters and maintenance

| API | Signature | Ext. calls | What it does |
|---|---|---|---|
| `checkOperationsManagerPermission` | `()` | 0 | Tells widgets whether the user is an Ops Manager. |
| `getAgentMasterData` | `(dataset)` | 0 | Reads master reports through the admin connection `agent_master_data` (prepared, not yet used by the widget). |
| `getVehicleNames` | `()` | 2 | Vehicle names for field apps (their profiles cannot read Vehicle_Master_Report). |
| `getVendorTickets` / `getTaskRejections` / `getMyInviteOutcomes` | `(vendorId)` / `()` / `(vendorId)` | 2 / 2 / 0 | Vendor Performance data. |
| `rotateRefreshToken` | `(code)` | 1 | Swaps in a new Creator refresh token (see section 7). |
| `testRefreshToken` | `(recordId)` | 2 | Diagnostic, read-only: (1) outside call allowed? (2) token valid? (3) ticket readable? |
| `testCallLogReport` | `()` | 4 | Diagnostic for Call_Log REST access. |

---

## 5. Who calls what

| Caller | Custom APIs it calls |
|---|---|
| `getRescueTicket` | sendWhatsAppMessage, generateZohoPaymentLink, onDemandInvoicing, fetchInvoicePdf, recordVendorPayment, airtableSendApproved, notifyVendorNewTicket, checkOperationsManagerPermission, getCallbackStatus, getVoiceCallbackDetails |
| `vendorTicket` / `technicianTicket` / `driverTicket` | sendWhatsAppMessage, generateZohoPaymentLink, getVehicleNames |
| `customerPage` (public key) | getCustomerTicketInfo, submitCustomerLocation, submitCustomerFeedback |
| `callCenter` | getCallbackStatus, getVoiceCallbackDetails (+ recordRingingCall) |
| `inboundCallPop` | getInboundCallerInfo, recordRingingCall |
| `serviceRequest` | getIssueOptions, getVehicleOptions, createServiceRequest |
| `vendorPerformance` | getVendorTickets, getTaskRejections, getMyInviteOutcomes |
| `vendorPaymentInfo` | getVendorPayments |
| **Zoho Payments** (webhook) | paymentWebhook |
| **Ozonetel** (after-call push) | getCallbackStatus |
| **WhatsPortal** (inbound) | whatsappWebhook |
| **External systems** (public URL) | createTicket, searchTickets |
| **Schedules** | airtableNightlyNotConverted, airtableNightlyOtherTables (01:01 daily); Send9 timer |

### How a widget calls a Custom API

```js
ZOHO.CREATOR.API.invokeCustomApi({
  api_name: "sendWhatsAppMessage",
  workspace_name: "getrescued",      // the workspace, NOT the app name
  http_method: "POST",
  content_type: "application/json",
  payload: { phone: "...", templateName: "..." }   // "payload", not "params"
  // public_key: "..."               // only on public pages (customerPage)
});
```

The public page keeps each API's public key in `CUSTOM_API_PUBLIC_KEYS` in `customerPage/app/widget.html`. A missing or wrong key returns error **9370**.

Public URL form (for outside callers):
`https://www.zohoapis.in/creator/custom/getrescued/<apiName>?publickey=<key>`

---

## 6. Outside services

| Service | Used for | Called from | Notes |
|---|---|---|---|
| Zoho Books (org 60078911104) | Invoices, vendor bills and payments | onDemandInvoicing, recordVendorPayment, fetchInvoicePdf, backfillInvoiceNumbers | `www.zohoapis.in/books/v3`. Books creates invoices as Draft; onDemandInvoicing marks them Sent. |
| Zoho Payments | Payment links, payment webhook | generateZohoPaymentLink, onDemandInvoicing, paymentWebhook | `payments.zoho.in`. |
| Zoho Creator Data API | Privileged writes from public contexts | submitCustomerLocation, submitCustomerFeedback, paymentWebhook, getVehicleNames, getVendorTickets, getTaskRejections, getVehicleOptions | `www.zohoapis.in/creator/v2.1/data/getrescued/get-rescue/report/<Report>/<ID>`. Success code **3000**. |
| WhatsPortal | WhatsApp templates (SEND 1…9) | sendWhatsAppMessage, whatsappWebhook | `api.whatsportal.io/v1/messages`. Sometimes returns a reCAPTCHA page. |
| Ozonetel | Calls, call results | getVoiceCallbackDetails, getCallbackStatus, recordRingingCall | `in1-ccaas-api.ozonetel.com`. |
| Airtable | Reporting copy of tickets and other tables | airtableSyncClosedTickets, airtableNightlyOtherTables | `api.airtable.com`. Upsert with `performUpsert`. Token in Zoho only. |
| Google Maps / Routes API | Maps, ETA with traffic | Widgets (browser) | Falls back to Distance Matrix without traffic. |
| OpenStreetMap | Map tiles, geocoding (customer page) | Widgets (browser) | |

---

## 7. Authentication and tokens

- **Creator / Payments / Books OAuth**: one Zoho Self Client. Its **refresh token is shared** by about ten Deluge scripts (scopes: `ZohoCreator.report.ALL`, `ZohoCreator.form.ALL`, `ZohoPay.payments.ALL`, `ZohoBooks.fullaccess.all`). Each script exchanges it for a 1-hour access token at `accounts.zoho.in/oauth/v2/token` (1 external call per run).
- **Do not generate new Self Client codes casually.** Each new code can evict an older refresh token and break every script that shares it. To rotate on purpose: generate one code, run `rotateRefreshToken(code)`, then paste the new token into every script that has `ZC_REFRESH_TOKEN`.
- **Checking the token**: run `testRefreshToken` in Zoho. Step 1 BLOCKED = Zoho platform limit, not the token. Step 2 FAILED = token problem.
- **Connections**: `zoho_books_connection`, `agent_master_data` (admin, read). In Deluge the connection name must be written literally, never through a variable.
- **Public pages** authenticate with per-API public keys. A public call runs as the anonymous **public** user, who can read `Create_Case` but whose direct writes were refused (Sep 2026). That is why public write APIs use the REST + token pattern.
- **Airtable**: personal access token, only inside the Zoho copies of the Airtable functions. Repo files hold `PASTE_..._IN_ZOHO_ONLY` placeholders, and `airtableSyncClosedTickets.deluge` is git-excluded.

---

## 8. Key flows end to end

### 8.1 Ticket lifecycle (Status values)

```
NEW → SERVICE FEE QUOTE → BOOKING FEE PENDING → LOCATION PENDING → READY FOR ASSIGNMENT (or SCHEDULED)
→ RSP IRA (invite) → RSP ON THE WAY → WORK IN PROGRESS / LOADING → (TOW: TO DROP LOCATION → UNLOADING)
→ REMAINING FEE DUE → RSP CLOSED → agent Final Closure → CLOSED
Exits: RSP CANCELLED, CX REJECT, RSP REJECT
```

After CLOSED: Vendor Accounting approval (Settlement **Pending Approval → Payable**, sent to Airtable) → Accounts Payable "Record Payment" (**Paid**, Books bill and payment) → the vendor sees it in Vendor Payment Info.

### 8.2 Booking-fee payment

1. Agent clicks Send Payment Link → `generateZohoPaymentLink` → Zoho Payments link saved in `Zoho_Payment_URL` and sent by WhatsApp (`sendWhatsAppMessage`).
2. Customer pays on the Zoho Payments page (customer page polls `getCustomerTicketInfo`).
3. Zoho Payments calls `paymentWebhook` (usually 2 events per payment).
4. `paymentWebhook` sets `Payment_Status = PAID`, `Booking_Fee_Transaction_ID`, `Booking_Fee_Receipt_Time`, `Payment_Method = Payment Gateway`, and Status SERVICE FEE QUOTE / BOOKING FEE PENDING → LOCATION PENDING. REST first, direct write as fallback.

### 8.3 Customer location

1. Agent sends the location link. The customer page shows a map.
2. Customer confirms → `submitCustomerLocation` writes `Latitude`/`Longitude` (breakdown) or `DropLocationLat`/`DropLocationLong` (drop) by REST.
3. Since tracker #28 (11-Dec-2026, switch `AUTO_READY_ON_CUSTOMER_LOCATION = false`) the ticket does NOT move to Ready on its own. The agent's Save on the Location page moves it and sends the confirmation messages.

### 8.4 Calls

`inboundCallPop`/`callCenter` → `recordRingingCall` (RINGING row) → after the call Ozonetel → `getCallbackStatus` completes the row → nightly `airtableNightlyOtherTables` copies Call_Log to Airtable (rows changed later are re-sent).

### 8.5 Closure and invoice

Agent Final Closure → `onDemandInvoicing` creates the Books invoice (ON DEMAND clients, BF + RF = TSF), records the payments, marks it Sent, saves the PDF and invoice number → CLOSED.

---

## 9. Zoho limits and known platform issues

Check usage at **creator.zoho.in → Admin → Usage**.

| Limit (current plan) | Value | Main consumers |
|---|---|---|
| External calls (every `invokeurl`) | 500 / day | onDemandInvoicing (up to 17), recordVendorPayment (up to 15), payment links, WhatsApp, customer page writes, token exchanges |
| Custom APIs (calls) | 500 / day | Widgets, customer page polling (up to 90 per open payment page), webhooks |
| Developer APIs | 1,000 / day | REST calls into Creator |
| Schedules | 600 / month | Nightly Airtable, Send9 timer (a 2-minute timer is not possible on this plan) |

**Known issue (13-Dec-2026): "Total number of Webhook call exceeded".** Zoho refused every `invokeurl` from `submitCustomerLocation`, from `testRefreshToken` and from builder Execute, while Usage showed only 92–225 of 500 external calls. The refresh token was proven valid outside Zoho. These Custom APIs show the application tag **"Get-Rescue · DEVELOPMENT"**, and Zoho documents that some limits are shared, and smaller, in the Development/Stage environments. Status: to be raised with Zoho support. The effect is that any function needing an outside call fails while the block lasts:
- customer location and feedback saves fail ("Couldn't save your location");
- `paymentWebhook` can't use REST (it should fall back to the direct write; RSID045018 on 13-Dec was not updated, cause under investigation);
- WhatsApp, payment links and invoices would fail if the block also applies to them.

Ways to reduce external calls: write directly in Deluge instead of the Creator REST API wherever the context allows it (done for `getCallbackStatus`), merge PATCH calls, poll less often from the customer page.

**Builder "Execute" runs on DEVELOPMENT data and limits.** Schedules and the live app run on Production. Test production behaviour in Production.

---

## 10. Security rules

- Never commit or share secrets. Files with live secrets: `onDemandInvoicing.deluge`, `getCallbackStatus.deluge`, and the other scripts with `ZC_CLIENT_SECRET` / `ZC_REFRESH_TOKEN`. Never push them anywhere new.
- `getRescueTicket/custom-apis/airtableSyncClosedTickets.deluge` is listed in `.git/info/exclude` (it holds the Airtable token).
- No tokens or secrets in widget JS or anything under `app/`. (Custom API public keys in `customerPage` are by design. They only allow calling those narrow APIs.)
- Secrets shown in a screenshot must be regenerated (advised for the Airtable token on 9-Dec-2026; confirm it was done).
- Do not share `.scratch_test/`.

---

## 11. Build, deploy and test

### Widgets
1. Edit `<widget>/app/widget.html`.
2. In that widget's folder run `zet pack` (one widget at a time) → `dist/<widget>.zip`.
3. Upload the zip in Zoho Creator (Settings → Widgets → the widget → update) and publish.

### Deluge
1. Edit the `.deluge` copy in the repo (keep secrets as they are; never print them).
2. Paste into the Zoho function / Custom API, save (Zoho checks syntax on save), publish to Production.
3. Check the execution log for the first real run.

### Regression tests
```
SP="$(pwd)/.scratch_test/harness" node .scratch_test/harness/run-all.js
```
- Runs the real widget `<script>` in a Node VM plus translated Deluge checks (≈1,940 checks).
- Also checks every listed `.deluge` file for balanced brackets and forbidden shapes.
- Known: `test-public-photos` (live Zoho file link) and occasionally `test-medium2` (OneDrive file lock in the full run; passes alone).
- "Undo patchers" match exact code text. When an intended change breaks one, update the test to the new intended code.

Deluge, Zoho Books and live data cannot run here. Call such work "partially verified" and give the manual Zoho check.

---

## 12. Deluge coding rules

Zoho rejects, or behaves badly with:
- ternary `a ? b : c`;
- `x = a == b;` (use if/else);
- `containsKey` (it is `containKey`);
- `for each` directly over a function call (assign the list first);
- the same `catch` variable name twice;
- `break` inside `for each`;
- one loop variable used on two forms;
- a connection name passed through a variable (write it literally);
- a function without a final `return` after its try/catch.

Also:
- Native read: `rec = Create_Case[ID == id];` Native update: `rec.Field = value;`. Native create: `insert into Form [ Field=value ... ];`.
- Money, rate, % and distance fields are **Decimal (2 places)**, never Number.
- Record IDs: `.trim().toLong()` before use. Stray spaces have crashed scripts.
- Build JSON replies with `Map()` + `.toString()`, not by joining strings.
- Wrap every outside call in its own try/catch, and log what was sent and what came back with `info`.

---

## 13. Troubleshooting guide

| Symptom | Where to look | Likely cause |
|---|---|---|
| "Couldn't save your location" on the customer page | `submitCustomerLocation` execution log | "Webhook call exceeded" → Zoho limit (section 9); "TOKEN FAILED" → refresh token |
| Payment succeeded but ticket not PAID | Microservices → paymentWebhook → API Hits, then its execution log | Webhook not called; ticket not matched (`resolvedRecordId`); REST blocked and direct write refused |
| Call_Log stays RINGING | getCallbackStatus log for that UCID | No callback from Ozonetel, no match by phone, or a write error |
| Airtable missing rows | Schedule log of "Airtable Nightly Sync" (`rows` per table) | Window rules (SYNC_FROM, LOOKBACK_HOURS), SEND_* switches, MAX_ROWS cut |
| Field not saved from a widget | FIELDS.md, then the report layout | Zoho silently drops report writes for fields not in the live report layout |
| Error 9370 on the public page | `CUSTOM_API_PUBLIC_KEYS` | Wrong or missing public key |
| Error 2898 "Permission denied" | ACCESS.md | Portal profile lacks View on that report |
| Books invoice stuck in Draft | onDemandInvoicing log | The mark-as-sent or payment step failed |
| Is the token OK? | Run `testRefreshToken` | Step 1 BLOCKED = platform limit; Step 2 FAILED = token |
