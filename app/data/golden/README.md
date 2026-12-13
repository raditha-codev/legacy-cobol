# Golden Production Batch Extract (2022-07-18 Run)

This directory contains a 5-account, 10-transaction production slice captured from the legacy batch window (`POSTTRAN` -> `INTCALC` -> `TRANREPT`) for shadow-mode reconciliation.

## Contents

- `slice/` — Input datasets before the batch run:
  - `acctdata.txt` (300-byte fixed-width `CVACT01Y`)
  - `cardxref.txt` (36-byte fixed-width `CVACT03Y`, without trailing filler)
  - `discgrp.txt` (50-byte fixed-width `CVTRA02Y`)
  - `tcatbal.txt` (50-byte fixed-width `CVTRA01Y`)
  - `dailytran.txt` (350-byte fixed-width `CVTRA06Y`)
  - `dateparm.txt` (80-byte `DATEPARM` window: `2022-07-01 2022-07-31`)
- `expected/` — Captured mainframe outputs from the same run (`PARM='2022071800'`, fixed processing timestamp `2022-07-18-23.15.00.000000`):
  - `DALYREJS.txt` — 430-byte rejected transactions from `CBTRN02C` (`POSTTRAN` exit code `4`)
  - `SYSTRAN.txt` — 350-byte system-generated interest and fee transactions from `CBACT04C` (`INTCALC`)
  - `acctdata_after_intcalc.txt` — 300-byte account master display fields after `INTCALC` (binary `COMP-3` bytes in `ACCT-EXT-FIELDS` are blank-padded in this ASCII extract)
  - `TRANREPT.txt` — 133-column formatted report from `CBTRN03C` (`TRANREPT`) run over the posted transactions sorted by card number

## Reconciliation Notes

- Treat `expected/` as **observed mainframe behavior**, including legacy defects.
- Any discrepancy between your modernized service and `expected/` must either be fixed for parity or documented in your Unknowns Register with an SME sign-off.
