# Captured run artifacts

These URLs point at a specific Jenner run and expire when that run is reaped. Re-running the bundle regenerates them with a fresh run id.

This bundle produces no files or datasets — the FizzBuzz recipe writes its results to the SAS log via `PUT` (it is a `data _null_` step), so the full output is in `expected/log.txt`.
