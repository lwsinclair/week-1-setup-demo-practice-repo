# Jenner compatibility bundles

This directory was added by a pull request from the
[Jenner](https://jenneranalytics.com) project. Jenner is a SAS-compatible
engine that runs SAS code through an API, with support for more than 200
SAS procedures. Each `tNNN_*` subdirectory is a self-contained bundle built
from SAS code in this repository, together with a snapshot of the output
Jenner produced for it.

## What's in here

```
jenner-check/
├── README.md            # this file
├── run_jenner.sh        # mac/linux runner (curl)
├── run_jenner.bat       # Windows runner (curl)
├── run_jenner.sas       # base-SAS runner (PROC HTTP)
└── t001_…/
    ├── script.sas       # the SAS script
    ├── autoexec.sas     # options applied before the script
    ├── expected.json    # the fields pinned from a passing run
    └── expected/        # human-readable log + listing snapshot
```

## How to run it

From inside this directory on mac or Linux:

```bash
./run_jenner.sh --all          # run every bundle
./run_jenner.sh t001_fizz_buzz # run just one
./run_jenner.sh --list         # list bundles
```

On Windows, `run_jenner.bat <script.sas>` submits a single script. From
base SAS (9.4 M5+), `%include 'run_jenner.sas';` then `%jenner_check_all();`.

You can also paste any `script.sas` straight into the collaborative
workspace at [jenneranalytics.com](https://jenneranalytics.com).

## How a bundle is checked

Each runner concatenates `autoexec.sas` and `script.sas`, POSTs the result
to `https://api.jenneranalytics.com/v1/run`, and compares the response
against the fields pinned in `expected.json` (status, exit code, key log
lines, and a clean diagnostics block). A bundle passes when the live run
still matches its snapshot.
