# ACAS — Recovered Accounting System (Lost-Source Reconstruction)

## What This Is

This repository represents the output of **automated source recovery from compiled COBOL binaries**. The original ACAS (Applewood Computers Accounting System) source code is unavailable; this analysis works only from:

- **263 Ghidra-decompiled C pseudocode files** (from compiled .dylib binaries)
- **22 derived COBOL copybooks** (inferred from binary ISAM `.dat` data files using statistical schema analysis)
- **Enrichment metadata** (string literals, call graphs, file mappings extracted from decompiled code)

This is a proof-of-concept showing how Cognatix Prepare can analyze mainframe codebases when source code is lost — a $400M-$1.2B/year market opportunity.

## What ACAS Is

ACAS is a **double-entry accounting system** for small businesses, originally written in COBOL with 48 years of continuous development. It manages the complete financial cycle across six functional modules:

| Module | Purpose | Program Prefix |
|---|---|---|
| **Sales Ledger** | Customer accounts, invoicing, receipts, statements, aged debt analysis | `sl*` |
| **Purchase Ledger** | Supplier accounts, invoices, payments, BACS/cheque generation, remittance | `pl*` |
| **General Ledger** | Chart of accounts, batch posting, trial balance, P&L, balance sheet | `gl*`, `xl*` |
| **Stock Control** | Inventory items, movements, valuation (FIFO/weighted average), reorder | `st*`, `sc*` |
| **Irish Tax (IRS)** | Tax compliance, period reporting, VAT reconciliation | `irs*` |
| **Common/Shared** | Data access layer, file handlers, utilities, menus | `acas*`, `maps*` |

## Architecture: The Entity Quad Pattern

ACAS follows a consistent **four-program pattern** for each business entity:

| Program Suffix | Purpose | Example |
|---|---|---|
| `MT` | Maintenance (interactive screen CRUD) | `salesMT` |
| `LD` | Load (batch ingest from external) | `salesLD` |
| `RES` | Restore (from sequential backup) | `salesRES` |
| `UNL` | Unload (sequential backup export) | `salesUNL` |

Each entity also has its corresponding **Data Access Layer** module that abstracts ISAM file access, allowing dual-mode storage (ISAM files OR MySQL/MariaDB):

| DAL Module | Data File | Purpose |
|---|---|---|
| `acas004` | `slautogen.dat` | Sales auto-generation templates |
| `acas005` | `ledger.dat` | General ledger nominal accounts |
| `acas006` | `posting.dat` | GL posting transactions |
| `acas007` | `batch.dat` | Batch headers |
| `acas008` | `irspost.dat` | IRS posting records |
| `acas010` | `staudit.dat` | Stock audit trail |
| `acas011` | `stockctl.dat` | Stock items |
| `acas012` | `salesled.dat` | Sales customer master |
| `acas013` | `value.dat` | Product analysis values |
| `acas014` | `delivery.dat` | Delivery addresses/notes |
| `acas015` | `analysis.dat` | Product analysis codes |
| `acas016` | `invoice.dat` | Sales invoice headers |
| `acas017` | `delinvno.dat` | Deleted invoice numbers |
| `acas019` | `openitm5.dat` | Purchase open items (remittance) |
| `acas022` | `purchled.dat` | Purchase supplier master |
| `acas026` | `invoice.dat` | Sales invoice headers (alt) |
| `acas029` | `openitm5.dat` | Purchase open items (alt) |
| `acas030` | `slautogen.dat` | Sales auto-generation (alt) |
| `acas032` | `pay.dat` | Payment records |

## Data Layout

All accounting data is stored in **VBISAM indexed sequential files** with fixed-length records and packed decimal (COMP-3) for monetary amounts. The 22 derived copybooks in `derived-copybooks/` describe these record layouts.

**Each derived copybook now contains rich semantic annotations** including:
- Domain purpose of the file
- Expected logical fields (from ACAS conventions)
- Programs that read/write this file
- Reports produced from this file
- Field name hints extracted from string literals in those programs
- Related error messages providing business rule context
- Inline semantic role annotations on each field

## Business Domain Concepts

### Customer Lifecycle (Sales Ledger)
- Customer creation → MOD-11 check digit validation → 7-char account number
- Status flags: Live (1) / Dead (0), Late charges, Dunning letters, Email preferences
- Aged debt analysis: Current / 30 / 60 / 90+ day buckets
- Statement generation with payment history and outstanding items

### Supplier Lifecycle (Purchase Ledger)
- Supplier creation → MOD-11 check digit validation → 7-char account number
- Payment methods: Cheque (CSV/print) or BACS (electronic transfer)
- Payment terms tracking with prompt-pay discount calculations
- Remittance advice generation with invoice reconciliation

### Stock Lifecycle (Stock Control)
- Stock items with 13-char alphanumeric codes
- Movement types: Receipt (R), Issue (I), Adjustment (A), Transfer (T)
- Valuation methods: Weighted average cost, FIFO cost layers
- Reorder triggers when quantity falls below reorder level
- Back-order processing with arrival flagging

### General Ledger Posting
- Double-entry bookkeeping: total debits = total credits
- Batches: Open (0) → Closed (1) → Cleared (2)
- Account hierarchy: 6-digit account + 2-digit profit center
- Account classification: A-D (income), E-H (direct cost), I-J (sundry income), K-N (indirect cost), O-Q (assets), R-T (liabilities), U-Z (equity/control)

### Tax Processing (IRS)
- Irish tax compliance with monthly/quarterly reporting
- VAT codes: 0 (standard), 1 (reduced), 2 (exempt), 3 (zero)
- Posts from sales/purchase ledgers feed `irspost.dat`

## How to Read the Annotated Copybooks

Each `derived-copybooks/*-derived.cob` file now starts with a comprehensive comment block. Use this hierarchy when interpreting the fields:

1. **Start with the PURPOSE section** — establishes what the file represents
2. **Read the EXPECTED LOGICAL FIELDS** — domain knowledge about what fields should be present
3. **Cross-reference with FIELD NAME HINTS** — actual names extracted from program code
4. **Check PROGRAMS THAT READ/WRITE** — programs that depend on this structure
5. **Read the inline field annotations** — each field has a semantic role inference

## Modernization Considerations

Key business rules and patterns Cognatix should identify:

- **MOD-11 check digit validation** for customer/supplier account numbers
- **COMP-3 packed decimal** for all monetary precision (sign nibble: 0xC=positive, 0xD=negative, 0xF=unsigned)
- **Dual storage architecture** — runtime switching between ISAM files and MySQL via `FS-Cobol-Files-Used` flag
- **Batch processing lifecycle** — open → closed → cleared with separate clearing workflow
- **Aged analysis buckets** — Current / 30 / 60 / 90+ days for both customer (debtor) and supplier (creditor) aging
- **Email integration** — invoice/statement/dunning delivery via SMTP
- **CUPS print spooling** — hardware printer integration for invoices, dispatch notes, tax reports
- **VAT compliance** — UK and Irish tax handling with configurable rate tables

## Source Recovery Quality Notes

The derived copybooks were inferred from binary data files with the following accuracy (per `scoring/scoring-report.md`):
- Record sizes: 13/19 exact (68%)
- Type accuracy: 72.5% weighted
- Byte coverage: 44.2% weighted
- Overall: D grade (46.6%)

**Field names are NOT recovered from binary data** — they are inferred from cross-referencing decompiled program string literals (column headers, error messages, report titles) with the data files those programs access. The `FIELD NAME HINTS` sections in each copybook contain the actual recovered names.

## Files in This Repository

```
acas-recovered/
├── CONTEXT.md                  # This file — read first
├── README.md                   # Repository overview
├── decompiled/                 # 263 Ghidra-decompiled .c files
├── derived-copybooks/          # 22 annotated COBOL copybooks (V3)
├── enrichment/                 # Sidecar metadata (call graphs, hints, mappings)
├── data-analysis/              # Hex dumps, schema inference evidence
└── scoring/                    # Accuracy reports comparing to original copybooks
```
