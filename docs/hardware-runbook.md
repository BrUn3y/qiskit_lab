# IBM Quantum hardware runbook

Start with the [credential-free local simulation quickstart](../README.md#quick-start-local-simulation).
Local success verifies the installation and circuit, not IBM connectivity or
hardware behavior. Run the examples from the repository checkout.

## Before submitting

1. [Configure IBM access](#configure-ibm-access) only if hardware is needed.
   Run `scripts/dam/quantum doctor --online` to verify access. Use
   `scripts/dam/quantum backends` and `scripts/dam/quantum backend ibm_BACKEND`
   to inspect available QPUs and their current status. Add `--dashboard` to the
   `backend` command for a topology and health view. These are live IBM queries,
   not executions. `ibm_BACKEND` is a placeholder.
2. Confirm the circuit, shots, IBM instance, and output directory. Keep the
   original output directory (default `artifacts/dam/`) and instance for later
   queries. A named `--backend` requires `--hardware`; without a name the CLI
   chooses an accessible, operational least-busy QPU with enough qubits.
3. Explicitly authorize **one potentially billable job**. Simulation is the
   default; `--hardware` opts into QPU execution. IBM may queue an accepted job,
   and charges depend on the instance plan. `--max-execution-time` (default
   300 seconds) is a [QPU execution-time limit](https://quantum.cloud.ibm.com/docs/en/guides/max-execution-time),
   not a queue timeout, wall-clock deadline, or spending cap.
4. Keep the returned `job_id`, backend, shots, and artifact location. Acceptance
   is not completion. The CLI returns the accepted ID without waiting for
   counts. If the ID is missing or the command was interrupted, use the
   [decision guide](#troubleshooting) before doing anything else.

Only run this example when you intend to submit real work:

```sh
scripts/dam/quantum execute --qasm docs/examples/bell.qasm --hardware --shots 1024
```

## Configure IBM access

The owner opens Qiskit Lab's own DAM **Terminal** and runs the `setup_command`
returned by onboarding. It includes the actual checkout path. From that checkout
the equivalent command is:

```sh
uv run --locked python scripts/dam/configure-quantum.py
```

Only the owner enters the instance CRN and API key from
[IBM Quantum Platform](https://quantum.cloud.ibm.com/) directly in the Terminal;
the key prompt is hidden. After successfully checking for accessible QPUs, the
script saves a private SDK account (`~/.qiskit/qiskit-ibm.json`, permissions `600`).
Do not open, copy, or upload the account file. Reuse a working account, then
verify it with `doctor --online` and note the returned UTC query time.

Environment configuration is optional. To use it instead, have the owner set
these variables privately for the process running the tool, not in a chat or
shell command containing a pasted key. Exporting them in another terminal does
not configure processes already running in the agent. The tools use the
`ibm_quantum_platform` channel.

| Value | Supported variables (preferred name first) |
| --- | --- |
| IBM Quantum API key | `QISKIT_IBM_TOKEN`, `QISKIT_IBM_RUNTIME_APIKEY` |
| IBM instance CRN | `QISKIT_IBM_INSTANCE`, `QISKIT_IBM_RUNTIME_INSTANCE` |

Never put keys, private receipts, account files, or raw SDK exception bodies
in chat, forms (even masked ones), screenshots, logs, issue reports, or Git.
DAM custom-header connections supply placeholders, not the key required by
IBM's authentication flow. For support, share only redacted diagnostics such as
`error_category` and `next_step`, or a public synthetic reproduction.

## Troubleshooting

Use the [safe diagnostic fields](../README.md#safe-error-diagnostics), not exit
status alone. Once a submission might have reached IBM, never rerun `execute`
as recovery. A new hardware submission is a separate owner decision, not
authorized by an interruption, empty query, or failed report.

| Situation | Safe next action |
| --- | --- |
| `needs_credentials` | Choose local simulation, or have the owner use the hidden Terminal setup. |
| `connection_error`, `no_backends`, or named backend inaccessible/nonoperational | Use `doctor --online`, `backends`, or `backend ibm_BACKEND` to check service/network, instance access, and backend status. Choose an accessible operational backend only for a job that has not been attempted. Do not bypass egress or inspect account files. |
| Known `JOB_ID`; queued, running, or polling interrupted | [Query or poll the same ID](#track-and-deliver-an-existing-job). A timeout or a long queue is not a rejection. |
| Lost response or `submission_outcome: "unknown"`; no job ID | [Recover the saved `RUN_ID`](#recover-an-uncertain-submission) in the original directory and IBM instance. A lost response is not proof of rejection. |
| Local write failure with `submission_outcome: "not_attempted"` | Fix output permissions or disk space. The intent was not durably saved and the submit call did not run. Preserve partial tracking files; do not replay the saved intent. |
| Local write failure after IBM returns a job ID | Preserve the returned ID and both tracking files. Fix storage, repair tracking from the journal if needed, and query that same ID. A failed local write does not undo acceptance. |
| `poll_error` or `result_error` (even when `status` is `DONE`) | Use `poll_next_step` or `next_step`, then repeat `job` or `poll-jobs` for the same job, using the original directory. Do not publish an empty success report or submit again. |
| `report_error`, `dashboard_error`, or failed artifact delivery | Follow `report_next_step` or `dashboard_next_step` if present. Preserve counts and artifacts; fix local storage/rendering and query or poll the same job. For an offline HTML copy of a completed receipt use `report --input PUBLIC_RESULT.json` (marked as imported, not live verification). If delivery failed, leave the notification pending. |

## Recover an uncertain submission

Before the single submit call, Qiskit Lab saves `submission-intent.json` (the
journal) and `receipt.json` in the run's artifact directory. The job is tagged
with `qiskit-lab-dam` and a unique `qiskit-lab-run-<submission-uuid>` tag. If you
have no job ID, find `run_id` in the journal or safe CLI response. Replace
`RUN_ID` below. Use the original account/instance and replace `artifacts/dam`
if a custom `--output-dir` was used. Pass the **parent output directory**, not
the individual run's artifact directory.

```sh
uv run --locked qiskit-lab recover-submission RUN_ID --output-dir artifacts/dam
```

The command searches existing IBM jobs by backend and both tags, across job
states. It never submits, cancels, retags, downloads results, or acknowledges a
notification. It can update local tracking. Check `recovery_status`:

| Status | Meaning and next step |
| --- | --- |
| `no_match` | No job is visible yet. Check that the instance is the original one; repeat the read-only lookup later. This is **not proof of rejection**. |
| `recovered` | Exactly one match. The accepted `job_id` is tracked locally; use it with `job` or `poll-jobs`. |
| `ambiguous` | At least two matches; up to two candidate IDs are returned. Inspect those existing jobs individually. None is selected automatically. |
| `already_tracked` | The ID is already recorded. No job-list query is needed; use the existing ID. Recovery leaves completed results and acknowledgement state intact. |
| `query_error` | IBM's lookup did not complete. This is not zero matches. Preserve the intent, check service/instance access, and retry only the read-only lookup (exit code 1). |

Exit code 0 can also mean `no_match` or `ambiguous`. Check the status, any
returned `job_id`, and persistence errors. Keep `submission-intent.json`,
`receipt.json`, and `submission-recovery.json` when available. If one accepted-ID
write failed, the other can retain the ID; recovery can recreate a missing
receipt from a valid journal. If both writes fail, retain any returned `job_id`;
the original unique-tag intent is the fallback. If the run is still active, wait
for it to exit before attempting read-only recovery. Do not edit tags, overwrite
conflicting files, or replay an intent. Local durability depends on the
filesystem; this workflow is not an IBM idempotency guarantee.

Historical runs without an intent or unique tag cannot be recovered uniquely
with `RUN_ID`. Known IDs still work. If you have no ID, manually check existing
jobs tagged `qiskit-lab-dam` in the original instance before considering any
separately authorized submission.

## Track and deliver an existing job

Replace `JOB_ID` with the accepted ID. Use the original output directory and
instance throughout; `--output` (an optional extra JSON copy) is not the tracking
directory. `job … --wait 60` can wait briefly for results; it does not control
execution or start another job.

```sh
uv run --locked qiskit-lab job JOB_ID --output-dir artifacts/dam
uv run --locked qiskit-lab poll-jobs --output-dir artifacts/dam
```

`job` checks one existing job; `poll-jobs` checks tracked IDs and returns
pending `notifications` and any `errors`. Preserve `job-notifications.json`.
Queued/running jobs have no final report. `DONE` requires retrieved counts for a
success report; `ERROR` and `CANCELLED` can produce status reports without counts.
The DAM schedule checks every two minutes when enabled and running. If you use
a custom output directory, configure the schedule to use it too. A scheduled
delivery is not guaranteed to appear in the original chat. If polling or
delivery was interrupted, use the commands above to resume tracking.

Publish the report artifact and present its link first. If delivery fails, keep
the HTML file, disclose the failure, and leave the notification pending. Only
after delivering the report (including manual delivery) acknowledge that ID:

```sh
uv run --locked qiskit-lab poll-jobs --output-dir artifacts/dam --ack JOB_ID
```

The acknowledgement updates the local notification queue; it does not submit or
query a job. For report contents and offline regeneration, see
[Automatic HTML job reports](../README.md#automatic-html-job-reports) and the
[receipt contract](receipts.md).
