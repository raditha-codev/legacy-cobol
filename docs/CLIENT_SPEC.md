# CardDemo Core Ledger & Billing — Functional Specification

**Document ID:** CD-SPEC-2021-04  
**Version:** 2.3  
**Last Updated:** 2021-09-14  
**Owner:** Mainframe Card Operations (archived handover copy)

---

## 1. System Overview

CardDemo processes retail credit-card accounts across an online CICS subsystem and an overnight z/OS batch window. Core ledger data is stored in VSAM KSDS datasets (`ACCTDATA`, `CARDXREF`, `TRANSACT`, `TCATBALF`, `DISCGRP`, `TRANTYPE`, `TRANCATG`).

Before any batch job updates VSAM files shared with CICS, the scheduler runs `CLOSEFIL` to close the CICS file handles (`CEMT SET FIL(...) CLO`). Once batch processing completes and `WAITSTEP` drains in-flight work, `OPENFIL` reopens them for online traffic.

---

## 2. Daily Transaction Posting (`POSTTRAN` / `CBTRN02C`)

1. Reads incoming fixed-width transactions (350 bytes) from `AWS.M2.CARDDEMO.DALYTRAN.PS`.
2. Looks up the 16-digit card number in `CARDXREF` to resolve the 11-digit `ACCT-ID`. Missing cards are rejected with code `100`.
3. Reads the account master record from `ACCTDATA`. Missing accounts are rejected with code `101`.
4. **Validation rules:**
   - **Credit limit:** Rejects the transaction (`102`) if `ACCT-CURR-BAL + DALYTRAN-AMT > ACCT-CREDIT-LIMIT`.
   - **Expiration:** Rejects the transaction (`103`) if `DALYTRAN-ORIG-TS` is after the account expiration date.
   - **Account status:** Rejects all transactions on inactive accounts (`ACCT-ACTIVE-STATUS <> 'Y'`) with code `104`.
5. Valid transactions are posted to `TRANSACT`, added to the category balance in `TCATBALF` (creating a new record if needed), and reflected in `ACCT-CURR-BAL` and the cycle debit/credit counters.
6. Rejected transactions are written to `DALYREJS(+1)` (430 bytes: 350-byte original record + 80-byte trailer). If any record is rejected, the job exits with return code `4`.

---

## 3. Monthly Interest & Billing (`INTCALC` / `CBACT04C` + `COMBTRAN`)

1. Runs at month-end after `TRANBKP` backs up and recreates `TRANSACT.VSAM.KSDS`.
2. Reads `TCATBALF` sequentially in account-ID order and looks up the interest rate in `DISCGRP` by `(ACCT-GROUP-ID, TRAN-TYPE-CD, TRAN-CAT-CD)`, falling back to `ACCT-GROUP-ID = 'DEFAULT'` if not found.
3. **Interest calculation:** For each category balance with a non-zero rate, monthly interest is computed as:
   ```
   monthly_interest = round_half_up((TRAN-CAT-BAL * DIS-INT-RATE) / 1200, 2)
   ```
   Interest transactions are written to `SYSTRAN(+1)` with `TRAN-TYPE-CD = '01'`, `TRAN-CAT-CD = '05'`, and `TRAN-SOURCE = 'System'`.
4. **Account fees:** Batch fee calculation (`1400-COMPUTE-FEES`) was scoped for Phase 2 and is currently disabled (no-op).
5. On each account boundary, total accrued interest is added to `ACCT-CURR-BAL` and both `ACCT-CURR-CYC-CREDIT` and `ACCT-CURR-CYC-DEBIT` are reset to `0.00`.
6. `COMBTRAN` merges `TRANSACT.BKUP(0)` and `SYSTRAN(0)` sorted by `TRAN-ID` and reloads `TRANSACT.VSAM.KSDS`.

---

## 4. Transaction Reporting (`TRANREPT` / `CBTRN03C`)

1. Triggered automatically by CA-7 immediately after `POSTTRAN` completes.
2. Unloads `TRANSACT`, sorts by card number, and filters to the reporting window supplied in `AWS.M2.CARDDEMO.DATEPARM` (`YYYY-MM-DD YYYY-MM-DD`).
3. Produces a 133-column report (`TRANREPT(+1)`) with 20-line pages, per-account subtotals, per-page totals, and a grand total.

---

## 5. Online Bill Payment (`CB00` / `COBIL00C`)

1. Allows a customer or CSR to pay the full current balance (`ACCT-CURR-BAL`) of an account when `ACCT-CURR-BAL > 0`.
2. Generates the next sequential 16-digit `TRAN-ID`, writes a payment transaction to `TRANSACT` (`TRAN-TYPE-CD = '02'`, `TRAN-CAT-CD = 2`, `TRAN-SOURCE = 'POS TERM'`), zeroes out `ACCT-CURR-BAL`, and clears the account's category balances in `TCATBALF`.

---

## 6. Branch Migration Export / Import (`CBEXPORT` / `CBIMPORT`)

1. `CBEXPORT` reads `CUSTFILE`, `ACCTFILE`, `XREFFILE`, `TRANSACT`, and `CARDFILE` and produces a 500-byte multi-record sequential file (`CVEXPORT.cpy`) using `COMP` and `COMP-3` fields for storage efficiency.
2. `CBIMPORT` splits the 500-byte export file back into normalized fixed-width target datasets and logs invalid records to `ERROUT`.
