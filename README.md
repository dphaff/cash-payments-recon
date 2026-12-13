# Cash / Payments Reconciliation and Exceptions System

> **Synthetic educational simulation — not production software.**
>
> This project is an AI-assisted development exercise using invented merchant, PSP and bank data. It does not process real financial records and makes no production-readiness claim.

## What problem does it demonstrate?

A payments operations team must establish that money recorded by the merchant appears in the payment service provider (PSP) settlement file and is then received in the bank account. This repository models that daily control for:

- one merchant;
- one PSP;
- one GBP bank account; and
- synthetic CSV extracts.

The control chain is:

```text
internal payment/refund events
        ↓ match by merchant reference, event type and gross amount
PSP settlement detail
        ↓ sum net amounts by settlement batch
expected PSP payout
        ↓ match batch reference, amount and currency
bank receipt
```

The application validates the three inputs, performs both reconciliation stages, classifies breaks, persists open exceptions in SQLite, calculates ageing, and exports CSV, management information (MI) and Excel outputs.

## Scope and limitations

Included: payments, refunds, PSP fees, daily processing, deterministic matching, amount tolerance handling already implemented by the project, duplicate-quality checks, exception classification, SQLite run history and exception queue, ageing, CSV reports, MI summary and an Excel workbook.

Not included: multiple PSPs, multiple currencies, FX, chargebacks, partial captures, reserves, rolling holds, real-time processing, manual adjustments, case closure workflow, a user interface, a web service, cloud infrastructure or production integrations.

The examples are intentionally small. They demonstrate control mechanics, not the operational complexity, security, resilience, data governance or reconciliation policy required for a live financial system.

## Reconciliation logic

### Stage 1: internal events to PSP settlement detail

The matching key is:

```text
merchant_reference + event_type + gross_amount
```

PSP fee rows are not expected to exist in the internal event ledger, so they are ignored for this stage. Possible results are:

| Result | Meaning |
|---|---|
| `MATCHED` | An internal event has a corresponding PSP row. |
| `INTERNAL_MISSING_IN_PSP` | An internal event is absent from PSP detail. |
| `PSP_MISSING_IN_INTERNAL` | A non-fee PSP row has no corresponding internal event. |

### Stage 2: PSP expected payout to bank receipt

The expected payout is the sum of `net_amount` by `settlement_batch_id`, including PSP fee rows. A bank receipt is matched using the settlement batch identifier in the bank reference, amount and currency. Possible results are:

| Result | Meaning |
|---|---|
| `MATCHED` | The expected payout agrees to a bank receipt. |
| `EXPECTED_PAYOUT_MISSING_IN_BANK` | A PSP payout is not evidenced by a bank receipt. |
| `BANK_RECEIPT_MISSING_EXPECTED_PAYOUT` | A bank receipt is not explained by a PSP expected payout. |

### Exception classification and ageing

Raw breaks become analyst-facing exception types:

| Raw result | Exception type |
|---|---|
| `INTERNAL_MISSING_IN_PSP` | `MISSING_PSP_TRANSACTION` |
| `PSP_MISSING_IN_INTERNAL` | `UNEXPECTED_PSP_TRANSACTION` |
| `EXPECTED_PAYOUT_MISSING_IN_BANK` | `MISSING_BANK_RECEIPT` |
| `BANK_RECEIPT_MISSING_EXPECTED_PAYOUT` | `UNEXPECTED_BANK_RECEIPT` |

Open exceptions are stored in the SQLite `exception_queue` with run ID, source stage, severity, amount, description and creation timestamp. The CLI reports age in these buckets: `0-1 days`, `2-3 days`, `4-7 days` and `8+ days`.

## Control matrix

| Source | Grain | Matching key / control | Exception classes | Output |
|---|---|---|---|---|
| Internal event CSV | One merchant payment or refund event | Merchant reference + event type + gross amount | Missing or unexpected PSP transaction | Internal-to-PSP CSV and workbook sheet |
| PSP settlement CSV | One PSP settlement row | Batch aggregation of net amounts; fee rows retained for payout calculation | Input validation, duplicate-quality checks, missing/unexpected internal event | PSP-to-bank CSV and workbook sheet |
| Bank receipt CSV | One bank receipt | Batch reference + amount + currency | Missing or unexpected bank receipt | PSP-to-bank CSV and workbook sheet |
| Reconciliation run | One execution | Run ID and deterministic source results | Classified exceptions and severity | SQLite history, exception queue, MI CSV and workbook |

## Installation

### POSIX shell (Linux, macOS or Git Bash)

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
```

### Native Windows Command Prompt

```bat
py -3 -m venv .venv
.venv\Scripts\activate.bat
python -m pip install -e ".[dev]"
```

The package requires Python 3.11 or later. The installed console command is `cash-recon`.

## Tests

Run the complete suite from the project root after activating the environment:

```bash
python -m pytest -q
```

The current readiness verification observed **48 passed**. The number may change as tests evolve; the command above is the authoritative check.

## Concise end-to-end demonstration

The repository's `examples/` files are invented data. The following uses one disposable output directory and one disposable SQLite database. Run the successful case first, then the mismatch case.

### POSIX shell

```bash
rm -rf demo-out demo-data
mkdir -p demo-out demo-data

cash-recon export-reports \
  --run-id DEMO-VALID \
  --internal examples/internal_events_valid.csv \
  --psp examples/psp_settlement_valid.csv \
  --bank examples/bank_receipts_valid.csv \
  --outdir demo-out
cash-recon export-mi-summary \
  --run-id DEMO-VALID \
  --internal examples/internal_events_valid.csv \
  --psp examples/psp_settlement_valid.csv \
  --bank examples/bank_receipts_valid.csv \
  --outdir demo-out
cash-recon export-excel \
  --run-id DEMO-VALID \
  --internal examples/internal_events_valid.csv \
  --psp examples/psp_settlement_valid.csv \
  --bank examples/bank_receipts_valid.csv \
  --outdir demo-out

cash-recon export-reports \
  --run-id DEMO-MISMATCH \
  --internal examples/internal_events_valid.csv \
  --psp examples/psp_settlement_valid.csv \
  --bank examples/bank_receipts_mismatch.csv \
  --outdir demo-out
cash-recon export-mi-summary \
  --run-id DEMO-MISMATCH \
  --internal examples/internal_events_valid.csv \
  --psp examples/psp_settlement_valid.csv \
  --bank examples/bank_receipts_mismatch.csv \
  --outdir demo-out
cash-recon export-excel \
  --run-id DEMO-MISMATCH \
  --internal examples/internal_events_valid.csv \
  --psp examples/psp_settlement_valid.csv \
  --bank examples/bank_receipts_mismatch.csv \
  --outdir demo-out

cash-recon persist-exceptions \
  --db demo-data/recon.sqlite3 \
  --run-id DEMO-MISMATCH \
  --internal examples/internal_events_valid.csv \
  --psp examples/psp_settlement_valid.csv \
  --bank examples/bank_receipts_mismatch.csv
cash-recon list-open-exceptions --db demo-data/recon.sqlite3
```

### Native Windows Command Prompt

After activating `.venv` with `.venv\Scripts\activate.bat`, use the same commands with Windows path separators. For example:

```bat
cash-recon export-excel --run-id DEMO-VALID --internal examples\internal_events_valid.csv --psp examples\psp_settlement_valid.csv --bank examples\bank_receipts_valid.csv --outdir demo-out
cash-recon export-excel --run-id DEMO-MISMATCH --internal examples\internal_events_valid.csv --psp examples\psp_settlement_valid.csv --bank examples\bank_receipts_mismatch.csv --outdir demo-out
```

The other commands are identical apart from the path separators.

### Expected demonstration result

The valid run should show four matched internal events, one matched PSP payout and zero exceptions. The synthetic PSP rows independently sum to a net payout of **GBP 37.05**, and the valid bank receipt is **GBP 37.05**.

The mismatch run should produce two identifiable exceptions:

- `MISSING_BANK_RECEIPT` — high severity, expected payout GBP 37.05;
- `UNEXPECTED_BANK_RECEIPT` — medium severity, bank receipt GBP 99.99.

The mismatch MI summary should report two total exceptions, one high-severity exception and one medium-severity exception.

Expected files for each run are:

```text
demo-out/<run_id>/internal_psp_recon.csv
demo-out/<run_id>/psp_bank_recon.csv
demo-out/<run_id>/exceptions.csv
demo-out/<run_id>/mi_summary.csv
demo-out/<run_id>/reconciliation_report.xlsx
demo-data/recon.sqlite3
```

The workbook contains these sheets:

```text
MI Summary
Internal to PSP
PSP to Bank
Exceptions
```

The SQLite command persists the mismatch exceptions and `list-open-exceptions` displays their status and current ageing bucket. Generated demo files are disposable and should not be committed.

## Other CLI controls

Validate each source independently:

```bash
cash-recon validate-internal --internal examples/internal_events_valid.csv
cash-recon validate-psp --psp examples/psp_settlement_valid.csv
cash-recon validate-bank --bank examples/bank_receipts_valid.csv
```

Run the two reconciliation stages without exporting:

```bash
cash-recon reconcile-internal-psp --internal examples/internal_events_valid.csv --psp examples/psp_settlement_valid.csv
cash-recon derive-psp-batches --psp examples/psp_settlement_valid.csv
cash-recon reconcile-psp-bank --psp examples/psp_settlement_valid.csv --bank examples/bank_receipts_valid.csv
```

Initialise a database explicitly when required:

```bash
cash-recon init-db --db demo-data/recon.sqlite3
```

## Candidate walkthrough

A reviewer can follow the implementation in this order:

1. `src/cash_recon/io/` — source-specific CSV validation and loading.
2. `src/cash_recon/recon/internal_psp.py` — event-to-PSP matching.
3. `src/cash_recon/recon/psp_batches.py` — expected payout derivation.
4. `src/cash_recon/recon/psp_bank.py` — payout-to-bank matching.
5. `src/cash_recon/exceptions.py` — exception types, descriptions and severity.
6. `src/cash_recon/db.py` — run history, exception queue and ageing queries.
7. `src/cash_recon/mi.py`, `outputs.py` and `excel.py` — MI and analyst outputs.
8. `src/cash_recon/cli.py` — reproducible command-line entry points.
9. `tests/` — validation, matching, classification, persistence and read-back coverage.

## Project structure

```text
examples/                 Synthetic source files and mismatch cases
src/cash_recon/            Application code
  io/                      Input validation and loading
  recon/                   Reconciliation stages
  db.py                    SQLite persistence and ageing
tests/                     Automated tests and output read-back checks
pyproject.toml             Package, CLI and test configuration
IMPLEMENTATION_REPORT.md   Readiness validation record
```

## AI-assisted development disclosure

This repository was developed with AI assistance and reviewed through automated tests and explicit output read-back. The implementation remains a deliberately bounded educational simulation using synthetic data; AI assistance is not evidence that the design is suitable for production use.

## Licence

No licence has been declared in the repository. Treat the code as all-rights-reserved unless the repository owner adds a licence.
