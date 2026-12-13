# Project Overview — CardDemo Mainframe Estate

This repository contains the source code, job control, screen maps, scheduler definitions, and sample data for **CardDemo**, a legacy IBM z/OS credit-card management application.

## About the Application

CardDemo models a retail credit-card servicing system built on a classic mainframe architecture. It spans both interactive online operations and overnight batch processing:

* **Online subsystem (CICS + BMS):** Interactive 3270 terminal transactions for user authentication, account and credit-card inquiry/updates, transaction browsing, bill payment, and administration.
* **Batch subsystem (COBOL + JCL + Scheduler):** Scheduled batch jobs that process sequential and VSAM datasets for transaction ingestion, account/balance updates, interest and billing workflows, reporting, backups, and data interchange.
* **Optional extensions:** Self-contained sub-applications demonstrating integration with IMS, DB2, and IBM MQ.

## Repository Layout

| Path | Description |
|---|---|
| `app/cbl/` | COBOL source programs for both batch jobs and CICS online transactions. |
| `app/cpy/` | COBOL copybooks defining shared record layouts, file structures, and working-storage areas. |
| `app/bms/` | Basic Mapping Support (BMS) source definitions for 3270 terminal screens. |
| `app/cpy-bms/` | Generated symbolic map copybooks corresponding to the BMS screen definitions. |
| `app/jcl/` | Job Control Language (JCL) scripts for dataset allocation, data loading, and batch job execution. |
| `app/proc/` | Reusable catalogued JCL procedures (`PROC`s) invoked by job streams. |
| `app/scheduler/` | Batch job schedule definitions in CA-7 and Control-M formats. |
| `app/data/ASCII/` | Sample fixed-width data files encoded in ASCII. |
| `app/data/EBCDIC/` | Sample fixed-width data files encoded in EBCDIC. |
| `app/data/golden/` | Production batch slice inputs and captured mainframe outputs for shadow-mode reconciliation. |
| `docs/CLIENT_SPEC.md` | Legacy functional specification provided by the client (last updated 2021). |
| `app/catlg/` | Mainframe VSAM and dataset catalog definitions. |
| `app/csd/` | CICS System Definition (CSD) files declaring online transactions, programs, and resources. |
| `app/ctl/` | Control files used by batch utilities. |
| `app/asm/`, `app/maclib/` | Assembler helper routines and macro libraries. |
| `app/app-authorization-ims-db2-mq/` | Optional authorization extension using IMS, DB2, and IBM MQ. |
| `app/app-transaction-type-db2/` | Optional transaction-type management extension using DB2. |
| `app/app-vsam-mq/` | Optional VSAM-to-MQ integration extension. |
| `samples/` | Sample JCL and procedure templates. |
| `scripts/` | Original mainframe compile, upload, and submission helper scripts. |

## Artifact Types

* **COBOL programs (`app/cbl/`):** Application logic written in Enterprise COBOL. Online programs use `EXEC CICS` commands to interact with terminal maps and VSAM files; batch programs use standard file I/O against datasets assigned in JCL.
* **Copybooks (`app/cpy/`):** Included into COBOL programs via `COPY` statements to standardize record layouts, field formats, and common data structures across programs.
* **BMS maps (`app/bms/`, `app/cpy-bms/`):** Define the layout and fields of 3270 terminal screens (physical maps) alongside the COBOL data structures used to read and write screen fields (symbolic maps).
* **JCL and PROCs (`app/jcl/`, `app/proc/`):** Define how batch jobs execute on z/OS — binding logical file names (`DD` statements) to physical datasets, invoking COBOL programs or system utilities, and chaining job steps.
* **Scheduler definitions (`app/scheduler/`):** Describe batch job scheduling metadata, predecessors, and execution rules in CA-7 and Control-M formats.
* **Sample data (`app/data/`):** Fixed-width data extracts representing accounts, customers, cards, cross-references, transactions, and reference tables in both ASCII and EBCDIC representations.
* **CICS & catalog definitions (`app/csd/`, `app/catlg/`):** Declare runtime resource mappings for CICS transactions/files and VSAM dataset definitions.

## License

The CardDemo application source is licensed under the Apache License 2.0. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) for details.
