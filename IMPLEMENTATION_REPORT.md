# Implementation Report — Portfolio Readiness

Date: 13 December 2026
Repository: `dphaff/cash-payments-recon`
Source branch inspected: `main`
Source commit inspected: `d031fe71a91616b30ced55cbbcf667ee4600f670`
Working branch: `portfolio/readiness`

## Scope delivered

This was kept as a documentation, verification and publication-safety pass. No reconciliation business logic, database schema or feature scope was expanded.

Changed files:

- `README.md` — replaced the stale portfolio description with an employer-facing explanation, control matrix, Windows and POSIX setup, reproducible valid/mismatch demonstration, expected outputs, limitations, AI-assisted-development disclosure and candidate walkthrough.
- `IMPLEMENTATION_REPORT.md` — this validation and acceptance record.

No generated databases, reports, virtual environments or temporary validation files were added to the repository.

## Baseline inspection

The public `main` branch was freshly cloned and confirmed at the commit above. It contained the Python CLI simulation described in the brief, synthetic examples, source modules, tests and no tracked generated output directories.

The pre-change README claimed `34 passed`, while the current test suite contains 48 passing tests. That stale statement was removed and replaced with a command plus the observed current result.

## Validation performed

### Installation and tests

In a fresh temporary virtual environment:

```text
python -m pip install -e ".[dev]"
python -m pytest -q
48 passed in 0.68s
```

### POSIX command validation

The documented flow was exercised from the repository root using the installed `cash-recon` console command:

- valid source validation for internal events, PSP settlement and bank receipts;
- internal-to-PSP reconciliation;
- PSP-to-bank reconciliation;
- valid CSV, MI and Excel exports;
- mismatch CSV, MI and Excel exports;
- SQLite initialisation;
- mismatch exception persistence; and
- open-exception listing with ageing.

All commands returned successfully and their outputs were read back rather than relying only on exit codes.

### Native Windows command validation

The installed environment was activated with `Scripts\\activate.bat` in native Windows Command Prompt. The following were exercised successfully:

- `cash-recon --version` → `cash-recon 0.1.0`;
- `cash-recon validate-internal --internal examples\\internal_events_valid.csv`;
- `cash-recon export-excel ... --outdir demo-windows\\out`.

The native Windows export created the documented workbook path under the requested run directory.

### Independent expected-result checks

The valid synthetic PSP rows were independently summed from CSV using decimal arithmetic:

```text
Expected payout from PSP net_amount values: GBP 37.05
Valid bank receipt total:                  GBP 37.05
```

Observed valid outputs:

```text
Internal-to-PSP matches: 4
PSP-to-bank matches:     1
Total exceptions:        0
```

Observed mismatch outputs:

```text
Total exceptions:        2
High severity:           1
Medium severity:         1
Exception types:         MISSING_BANK_RECEIPT,
                         UNEXPECTED_BANK_RECEIPT
Expected payout:         GBP 37.05
Bank receipt total:      GBP 99.99
```

### Output read-back

For both `DEMO-VALID` and `DEMO-MISMATCH`, the following files existed and were parsed successfully:

```text
<outdir>/<run_id>/internal_psp_recon.csv
<outdir>/<run_id>/psp_bank_recon.csv
<outdir>/<run_id>/exceptions.csv
<outdir>/<run_id>/mi_summary.csv
<outdir>/<run_id>/reconciliation_report.xlsx
```

The Excel workbook read-back confirmed these sheets:

```text
MI Summary
Internal to PSP
PSP to Bank
Exceptions
```

The valid exception CSV was empty apart from its header. The mismatch exception CSV contained the two expected classified breaks. The mismatch MI CSV reported two exceptions with one high and one medium severity.

### SQLite persistence and ageing

The mismatch run inserted two `OPEN` rows into `exception_queue`. Read-back confirmed both exception types and statuses. After moving the test timestamps back eight days in the disposable validation database, the ageing calculation returned `8+ days` for both rows.

## Publication-safety review

The current tree and reachable Git history were reviewed for the requested categories:

- Credentials, tokens and secrets: no tracked secret-like files or exposed credentials found.
- Personal or employer data: only invented example data was present; no real records were identified.
- Machine-specific paths: none retained in the updated documentation or repository files.
- Generated files: no generated databases, reports or environments were added to the working tree.
- Oversized datasets: the tracked examples are small synthetic CSVs; no oversized dataset was identified.
- Commercial or production claims: the README now explicitly describes a synthetic educational simulation, limitations and AI-assisted development.
- Licence: no licence is declared; this is now stated clearly in the README.
- Historical exposure: no historical sensitive exposure was found, so no history rewrite was attempted.

## Acceptance status

| Criterion | Status | Evidence |
|---|---|---|
| Existing tests pass in a clean temporary environment | PASS | 48 passed |
| README test statement matches current evidence | PASS | Stale `34 passed` statement removed |
| Fresh valid demo writes documented files and files are read back | PASS | Five valid-run outputs read back, including workbook sheets |
| Mismatch demo produces classified exceptions | PASS | Two expected exception types and MI counts observed |
| No sensitive data, machine paths or unnecessary artefacts | PASS | Tree/history review completed; no generated files committed |
| Limitations and synthetic scope explicit | PASS | README notice, scope and limitations sections |
| Final diff limited to readiness documentation/evidence | PASS | README and report only; no application changes |
| No merge or public push without approval | PASS | Branch created locally; no push or merge performed |

## Remaining limitations

- The simulation remains single-merchant, single-PSP, GBP-only and batch-oriented.
- It does not represent production security, access control, operational resilience, data retention, reconciliation policy governance or live provider integrations.
- Exception ageing is calculated from SQLite timestamps and is intended for demonstration, not a production case-management SLA.
- The repository has no declared licence.

## Candidate walkthrough

The shortest review path is:

1. Read the README business scenario and control matrix.
2. Inspect `src/cash_recon/io/` for input controls.
3. Follow `recon/internal_psp.py`, `recon/psp_batches.py` and `recon/psp_bank.py` through the two reconciliation stages.
4. Review `exceptions.py` for operational classification and severity.
5. Review `db.py` for run history, exception persistence and ageing.
6. Review `mi.py`, `outputs.py` and `excel.py` for reporting.
7. Run the README demonstration and compare the generated files with the observed results above.

## Final status

The branch is ready for employer-facing review subject to the owner's approval of the final commit and any later push. No public repository state was changed by this task.
