# PerfexAPI — `perfex_crm_api_layer`

A small, token-authenticated JSON API module for [Perfex CRM](https://www.perfexcrm.com/) (3.x), built so Claude (or any script) can keep the books current without anyone clicking through the Perfex UI. Installed on both instances — InteliClic and Aron Corp; grows as we need it.

**These two Perfex instances are the books.** Every expense imported from a bank or card statement — for either company — goes into that company's instance and nowhere else. There is no second ledger, no spreadsheet of record, and no accountant-side system that expenses are entered into instead. The accountant works *from* these instances. If a statement line is not in Perfex, it is not in the books.

## Install / upgrade

1. Zip the `perfex_crm_api_layer/` folder (folder name must be the zip's top level):  
   `zip -rX perfex_crm_api_layer.zip perfex_crm_api_layer`
2. Perfex admin → **Setup → Modules → Upload Module** → Install. Re-uploading a newer zip upgrades in place.
3. Activate. On first activation a token is generated. **Setup → API Layer** shows the token, lets you regenerate it, and sets the staff id used as `addedfrom` for API-created records.

## Auth

Header `X-Api-Token: <token>` (or `Authtoken`). Constant-time compare against option `perfex_crm_api_layer_token`. 401 otherwise.

## Endpoints

Base: `https://<host>/perfex_crm_api_layer/api`

| Method | Path | Notes |
|---|---|---|
| GET | `/meta` | Perfex/PHP version, date format, base currency, staff id |
| GET | `/currencies`, `/expense_categories`, `/payment_modes`, `/taxes` | id → name lookups |
| GET | `/customers?q=` | `userid`, `company`, … |
| GET | `/expenses?from=YYYY-MM-DD&to=&category=&limit=500&offset=0` | caps at 500 rows per call — page with `offset` |
| PUT | `/expenses` | `{category, amount, date, currency, expense_name?, note?, reference_no?, paymentmode?, clientid?, project_id?, billable?, tax?, tax2?}` → 201 `{id}`; 409 if `reference_no`+`amount` already exists |
| PUT | `/expenses/batch` | `{items:[…]}` → per-item ids; duplicates skipped (existing id returned) |
| GET | `/expenses/<id>` | one row |
| PATCH | `/expenses/<id>` | partial update, any of the create fields |
| DELETE | `/expenses/<id>` | 409 if the expense is attached to an invoice |
| GET | `/invoices?from=&to=&status=&clientid=`, `/invoices/<id>` | |
| PUT | `/invoices` | `{clientid, date, duedate?, currency, number?, newitems:[{description, long_description?, qty, rate, taxname?:[]}], status?, adminnote?, clientnote?}` |
| GET | `/payments?from=&to=` | `invoicepaymentrecords` |
| PUT | `/payments` | `{invoiceid, amount, date, paymentmode, transactionid?, note?, send_email?}`; 409 on duplicate `transactionid` |
| GET | `/report?from=&to=&basis=accrual\|cash&present_currency=` | the whole packet as JSON — see *Reports* below |
| GET/PUT | `/report_config` | `{other_income_categories:[ids]}` — expense categories that are really income |
| GET/PUT/DELETE | `/bank_balances` | `{date, account, currency, amount, note}`; upserts on (date, account) |
| GET/PUT/DELETE | `/adjustments` | `{date, label, amount, currency, note}`; upserts on (date, label) |
| GET/PUT | `/fx_rates` | `{date, base, quote, rate, source}`; upserts on (date, base, quote) |
| GET | `/fx_rates/needed?from=&to=&present_currency=` | **only** the dates in the period that actually need a rate |

Conventions: dates `YYYY-MM-DD` in and out; amounts as numbers; JSON bodies; JSON responses. **Writes use PUT/PATCH/DELETE, never POST** — Perfex's CSRF filter intercepts POST; the other verbs pass. All writes go through Perfex's own models (`expenses_model`, `invoices_model`, `payments_model->process_payment`) so numbering, invoice status and the activity log stay coherent. No raw SQL writes.

### Example

```bash
T=...token...
curl -s -H "X-Api-Token: $T" https://hq.inteliclic.com/perfex_crm_api_layer/api/meta
curl -s -X PUT -H "X-Api-Token: $T" -H 'Content-Type: application/json' \
  -d '{"category":2,"amount":959.49,"date":"2026-03-10","currency":1,"expense_name":"Wise (Central Flow contractors)","note":"Card charge (Wise)","reference_no":"252345678","paymentmode":"2","clientid":115}' \
  https://hq.inteliclic.com/perfex_crm_api_layer/api/expenses
curl -s -X PATCH -H "X-Api-Token: $T" -H 'Content-Type: application/json' -d '{"category":8}' .../api/expenses/2844
curl -s -X DELETE -H "X-Api-Token: $T" .../api/expenses/2844
```

## Instances

| | URL | Module |
|---|---|---|
| InteliClic S.A. | https://hq.inteliclic.com | **1.2.0** — expenses current to **2026-12-08** for Payoneer and Credicorp checking (Credicorp to 2026-11-30, plus the Dec 3 wire under the placeholder reference `CC-PENDING-1203`); Credicorp Visa ••••9365 current to **2026-08-31** (statements from Sep 20 still to book); categories 1–15, 17, 18, 19 (8 = Office Equipment / Supplies, 19 = Bank Interest Received); payment modes 1 CrediCorp wire, 2 Payoneer ACH, 3 PayPal; customer 115 Central Flow; currencies 1 USD (base), 2 EUR; **report: other-income category 19; bank balances + adjustments loaded for 2025-12-31, 2026-07-31, 2026-08-31** |
| Aron Corp | https://hq.aroncorp.com | **1.2.0** — expenses current to **2026-12-08** (Visa Momentum, CAD 0816, USD 2712; pending card lines left for when they post); Perfex 3.2.1 / PHP 8.3.33; base currency CAD (1 = CAD, 3 = USD); categories 1–10, 12, 13, 14 (8 = Office Supplies, 12 = Equipment, 14 = Owner Advances); payment modes 1 Scotia CAD 0711, 2 Scotia USD 2712, 3 Scotia Visa Momentum, 4 Financing, 5 Scotia CAD 0816, 6 Scotia CAD 9414, 7 Scotia CAD 9112, 8 Visa Infinite; customers 1 InteliClic S.A., 2 LogiCall Inc, 3 Central Flow; **report: USD/CAD rates loaded for every invoice, payment and USD expense date to 2026-12-03; bank balances not yet entered, so the reconciliation block is incomplete by design** |

### InteliClic — 2026-09-04 reconciliation corrections

25 rows pushed (ids 3592–3616) to close the gap between the books and the bank, after an accountant's interim reconciliation could not be made to tie. Detail and the full working in `life-ops/docs/cash-positions.md`.

| What | Rows | Net | Category | Reference shape |
|---|---|---|---|---|
| CrediCorp monthly interest credits, Jan–Aug | 8 | (263.62) | 19 Bank Interest Received | `CCINT-<YYYYMMDD>` |
| Payoneer card refunds | 6 | (1,246.04) | original category of each purchase | Payoneer txn id |
| LogiCall sending-bank wire commissions | 7 | 200.00 | 10 Bank Fees | `CCFEE-LGC-<YYYYMMDD>` |
| Payoneer → CrediCorp receiving fees | 4 | 115.00 | 10 Bank Fees | `CCFEE-TRF-<YYYYMMDD>` |

Two patterns worth carrying forward, because neither is visible in any statement:

- **A wire arrives short.** The sending bank deducts its commission before the money lands, so the deposit is consistently 30.00 under the invoice. Nothing appears as a charge anywhere — the only evidence is invoice-minus-deposit. Book it, or invoices will never tie to cash.
- **A transfer between own accounts loses money in transit.** 65,045.00 left Payoneer over four transfers and 64,885.00 arrived. Only the Payoneer-side fee is on a statement; the receiving-side deduction has to be derived the same way.

## Bringing an instance current

See **RUNBOOK.md** — the generic, step-by-step procedure (install → learn the instance → gather statements → build ledger + review sheet → push → verify → record), written so a fresh Claude session can run it on any instance.

## `tools/` — statement → Perfex pipeline

- `build_ledger.py` — reads a Payoneer transactions CSV and a Credicorp "Detalle de movimientos" XLS, keeps Jan–Jul 2026 outflows, drops transfers/revenue/cancelled lines, categorizes from `namemap_2025.txt` (merchant → category learned from the 2025 books) plus `rules2.py`/`rules3.py`, and writes `ledger_2026_h1.json`. Adjust the date window at the top.
- `build_ledger_aroncorp.py` — the AronCorp equivalent: reads the six Scotiabank CSV exports (Visa Momentum, chequing 0816, USD chequing 2712, savings 0711/9414/9112), which all share one shape — card amounts positive for debits, bank-account amounts negative. Categorizes from a merchant map learned off the instance's own history, warns when a Scotia export hit its 100-row cap, and flags `ASK` rows. Edit the window, file names and `NEXT` counters at the top.
- `push_expenses.js` — paste into the browser console on **Setup → API Layer** (reads the token from the page) to push a ledger JSON through `/expenses/batch` in chunks and print per-month totals. Used because Claude's cloud sandbox cannot reach the host directly; from a machine that can, `curl` works the same.
- **Credicorp Visa (no parser yet)** — the card statement has no file export; Banca en Línea offers only a "visual" render. Read it off the page (`get_page_text` on the results view), one month per query. The cycle closes on the 20th and is auto-paid on the 14th of the next month, so a Jan–Jul window needs the Jan–**Aug** statements. Skip the `ABONO A SU CUENTA` credit lines — those are the card payments and are already booked from the checking statement. Fee lines have no `Referencia`; use `CCVISA-YYYYMMDD-<cents>`.

## Reports — the Annual Accountant Packet

`/admin/perfex_crm_api_layer/reports` (Reports → Accountant Packet, also under Setup). Session-authenticated;
no API token is embedded in the page. Closes life-ops **#103** and **#104** as one document rather than two screens.

**The rule the whole thing exists to enforce:** for a period ending on date `Y`, every derived figure is computed
from dates. `tblinvoices.status` is never read except to exclude drafts and cancellations, because it reflects the
world *today*. An invoice is outstanding at `Y` if `date <= Y` and payments applied on or before `Y` fall short.
Payments count by payment date, even against earlier invoices. Expenses count on the date incurred. Nothing dated
after `Y` influences anything.

The canonical proof of this, live on InteliClic: **INV-003297** (LogiCall, 16,421.00, dated 2026-07-01, paid
2026-08-04) reads *Paid / 0.00* in every Perfex screen. The packet reports it **Unpaid, 16,421.00 open** as at
2026-07-31 and flags that its stored status differs. That single invoice is the difference between receivables of
18,750 and 35,171 — and the reason a settled question looked like missing money.

Sections: cover (period, basis, currency) · P&L with per-category subtotals, % of revenue and an optional prior-year
comparative · other income · revenue by customer · collections · cash reconciliation · AR aging as at `Y` · invoice
table with paid/open/status **as at Y** beside status today · excluded (draft/cancelled) · exchange rates applied.

**Exports.** Print/PDF via a print stylesheet, and Excel as SpreadsheetML 2003 — a plain XML string built in PHP with
no library, deliberately, so it works identically on InteliClic (Ubuntu 14.04, old PHP) and AronCorp (PHP 8.3.33)
without depending on whatever spreadsheet library a given Perfex build ships. Verified to open in LibreOffice with
all sheets intact and numbers stored as numbers.

### The three modelling decisions

- **Non-invoice income** (Nick, 2026-09-04). Perfex has no concept of income that is not an invoice, so bank interest
  is booked as a negative expense in its own category. Rather than change that, the report carries a per-category
  flag: flagged categories are lifted out of expenses and presented, sign-flipped, as *other income*. The books are
  not modified and there is no second ledger. Refunds booked back to their original category stay as contra-expense,
  which is correct. Set on InteliClic: category **19 Bank Interest Received**.
  The P&L and the reconciliation therefore state expenses differently *on purpose* — P&L expenses **minus** other
  income equals the reconciliation's *gastos*. The packet prints that tie so nobody has to rediscover it.
- **Currency** (Nick, 2026-09-04). Currencies are never mixed. Each section stacks per-currency subtotals — base
  currency first, then alphabetically — and converts at the rate **on the transaction date**: for a collection, the
  day the money was received, which is the treatment Canadian reporting wants. Rates are stored **sparsely**, pinned
  to real transaction dates: *"I don't think you wanna bring in a whole list of everything. That's 365 records, and we
  only get twelve payments a year if that."* `GET /fx_rates/needed` returns exactly which dates need one — 14 rows
  covered AronCorp's whole Jan–Aug 2026. Where the market was closed the most recent prior published rate is used and
  the packet shows both dates. A missing rate is **flagged, never guessed**: the total is marked incomplete.
- **Adjustments are point-in-time, not accumulating.** Rows are applied only if dated exactly on the period end date,
  because "Visa charges outstanding" and "opening-balance rounding" state a position, not an amount that accrues.
  Rows inside the period but not on the end date are reported as *not applied* rather than silently added — otherwise
  entering the August position would double-count into a Jan–Aug run and tie to nothing.

### Module-owned tables

`tblpapi_bank_balances`, `tblpapi_adjustments`, `tblpapi_fx_rates`. Created by `Report_engine::migrate()`, which runs
on **every construct**, not just on activation — upgrading a module in place does not re-fire the activation hook, so
a table added in a later version would otherwise never exist on an upgraded instance.

### Validation

Reproduced the known-good Jan–Jul 2026 InteliClic period from Perfex alone, to the cent:

| | Target | Report |
|---|---|---|
| Facturación | 246,277.50 | 246,277.50 |
| Cuentas pendientes de cobro | 35,171.00 | 35,171.00 |
| Gastos | 193,520.55 | 193,520.55 |
| Saldo según operación | 173,276.95 | 173,276.95 |
| Saldo ajustado / real | 173,673.09 | 173,673.09 |
| **Diferencia** | **0.00** | **0.00** |

Plus, from live data: collections 211,106.50, collections against pre-period invoices 0.00 (which is *why* the
hand-built sheet's formula was valid — it is now a printed line rather than an assumption), net 52,756.95.

## Roadmap (add as needed)

- Expense categories / customers CRUD (created via the Perfex UI so far)
- Attachments on expenses (receipt PDFs)
- Bilingual (ES/EN) packet labels for Abel — currently English, with Spanish in the adjustment notes
- AronCorp bank balances and adjustments, so its reconciliation block completes (life-ops #107)
- Weekly Payoneer/Credicorp/Scotia pull → batch push (scheduled task; bank logins still need a browser session)

## Notes / gotchas

- **Negative amounts are accepted** and stored as given (verified 2026-09-04). This is how refunds and non-invoice income are represented: a card refund goes in as a negative expense in the *original* purchase's category, so category totals stay honest. Bank interest is income, but Perfex has no concept of income that is not an invoice — recording it as an invoice would corrupt the revenue figure, so it goes in as a negative expense in its own category, to be reclassified to *otros ingresos* in the statements.
- `Expenses_model` treats the presence of the `billable` key as true; the API only sends it when set.
- Loading module views via `module_views_path()` failed on 3.4.1; the admin page renders inline with `init_head()/init_tail()`.
- Keep the module's init file non-empty — Perfex rejects the zip ("No valid module is found") if the header block is missing.
- Token was shown in a tool transcript once on 2026-09-02 — regenerate from the admin page when convenient. (AronCorp's token has not been exposed.)
- **`reference_no` is the dedupe key, and its shape differs per instance.** InteliClic uses the bank's own transaction id; AronCorp uses `<SourceTag>-<YYYY-MM-DD>-<nnnn>` with a per-source counter that restarts each calendar year. Read the current max off the instance before generating new ones.
- Some older InteliClic CrediCorp rows share a `reference_no` across several expenses (e.g. `CC-42085873-0112` on seven rows). Harmless, but it weakens the dedupe key — do not assume `reference_no` is unique when reasoning about existing data.
- Not every bank line has a usable reference. CrediCorp stamps `999999` on every interest credit, so a synthetic reference is needed or the eight credits collide with each other.
- `GET /expenses` caps at 500 rows per call regardless of a larger `limit` — page with `offset` or you will silently read a truncated history and conclude the books stop earlier than they do.
- Scotiabank's web export caps at 100 rows with no warning. A file with exactly 100 data rows is truncated; re-pull it month by month.
- Scotia exports a card's full history under its **current** number, so a file named for the new card contains the old card's transactions. Dedupe on (date, description, amount) when combining exports.
- Interac e-transfers carry no recipient in the CSV — only "Interac E-Transfer". The payee is in the confirmation email: `from:catch@payments.interac.ca` around the date.
- **Chrome's `file_upload` will not take a path from a connected device folder.** It only accepts files under the session's own uploads/outputs. The working sequence for a module zip is: build → `device_commit_files` into Downloads → `device_stage_files` back → upload the returned `/mnt/user-data/uploads/...` path.
- **The Install button needs a real coordinate click.** Clicking it by element ref attaches the file but does not submit the form; the page sits there looking correct with the filename shown and nothing installed. Click the button's coordinates, then confirm the version actually changed before assuming the upgrade landed.
- Leaving a file in the upload input arms a "Leave site?" dialog that blocks the next navigation — open a second tab rather than forcing it.
