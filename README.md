# LedgerOps

LedgerOps records purchases, reversals and payouts in PostgreSQL. It compares the journal with a simulated payment provider’s records and reports missing or conflicting entries. Operators can investigate a mismatch in the console with a read-only [assistant](assistant/README.md) that cites the operating guides.

The demo follows a payout through a worker crash. The provider has already paid when the worker stops. On restart, the worker looks up the original payment key and records the settlement without sending a second payment.

![The payment worker recovers a simulated payout after a crash](docs/assets/payout-crash.gif)

## Run the crash test

With Docker, Python 3.12 and [uv](https://docs.astral.sh/uv/) installed:

```sh
make demo-payout-crash
# Include the assistant API restart and draft-resume acceptance:
make verify-release
```

The test starts isolated services, waits for the provider to record the payment and stops the worker. After recovery it resubmits the request and runs another worker scan to check that neither action duplicates the payment. The test removes its resources on exit. [Follow the recovery step by step](articles/provider-paid-worker-died.md).

For purchase, reversal and projection-drift examples, run `make demo`.

## Correct totals can hide a race

Two concurrent purchases of 30 from 100 can end at the correct balances: customer
40, merchant 60. That does not prove each purchase checked a current balance.
The [client-history checker](tests/history/README.md) records the versions each
transaction read and wrote, then looks for dependency cycles and stale reads.
Run the locked control and a test-only variant with the balance row lock removed:

```sh
make demo-lost-update
```

Both runs pass the independent balance fold. The locked history passes; the
unlocked history reports `lost-update`, `non-adjacent-rmw` and `G-single`.
This is a narrow, Elle-style check of recorded balance operations, not a proof
of every database interaction. The command prints both offline checker reports.

![Real locked and unlocked history checks](docs/assets/lost-update.gif)

The [terminal recording](docs/assets/lost-update.cast) keeps the original timing;
the GIF holds the final output for five seconds so it can be read.

## Core and extensions

The tests exercise five parts of the ledger.

| Core | Read | What it checks |
|---|---|---|
| Ledger | [Admission](src/ledgerops/db/admission.py), [schema](src/ledgerops/db/sql/001_foundation.sql) | Identity, available funds and balanced entries |
| Payments | [Admission](src/ledgerops/db/payout_admission.py), [resolution](src/ledgerops/db/payout_resolution.py) | Reserve first; settle only from provider evidence |
| Recovery | [Dispatch](src/ledgerops/db/payout_dispatch.py), [worker](src/ledgerops/worker.py) | Durable intent, stable keys and uncertain outcomes |
| Independent verification | [Verifier](src/ledgerops/verification.py), [journal fold](reference/journal_fold.py) | Recompute financial facts rather than trust stored totals |
| Concurrent histories | [Recorder](tests/history/recorder.py), [checker](tests/history/checker.py) | Detect bad executions even when final totals agree |

The HTTP service, authentication, operator console, reconciliation, export,
backup and maintenance are extensions around that core. The [assistant](assistant/)
and [deployment examples](deploy/) are separate integrations. Follow their guides
when exploring those workflows; the two demonstrations above are the shortest
route through the core.

## Try the operator assistant

```sh
python3 assistant/scripts/compose.py up
```

Open <http://127.0.0.1:8088> and choose **Try synthetic demo**. The panel streams
the response, cites sources and shows the operator a draft before submission.
The local demo simulates answer generation and downloads a pinned embedding model on first start. It runs without a model API key.
Stop it with `python3 assistant/scripts/compose.py down`.

The [assistant guide](assistant/README.md) covers caller tokens, providers, MCP and
the API. Its tools use the caller's identity and fixed read-only endpoints. The
assistant never submits a payout, releases money or approves its own draft.

## How it works

1. Admission reserves funds and stores a business-stable provider key.
2. A worker claims the payout and commits `MAY_HAVE_SENT` **before** network I/O.
3. The provider may commit even if the worker never receives its response.
4. After the claim lease expires, recovery asks the provider what happened with
   `LOOKUP`, using the same key. It keeps the hold while the outcome is uncertain.
5. An authoritative observation resolves the hold and journal in one database
   transaction. Repeated observations do not settle the payout again.

The [payout guide](docs/PAYOUTS.md) shows the states and recovery rules. PostgreSQL
constraints, stable keys and independent verification each enforce part of the
contract; an application retry loop alone cannot provide it. The provider must
support the documented idempotency, lookup and closure semantics.

For documentation questions, the assistant defaults to PostgreSQL full-text plus
pgvector, fused with RRF. A frozen comparison supports that choice for section
Recall@5; pure vector search remains selectable and has higher exact-quote coverage.
Before retrieval, a coverage check refuses questions whose terms the corpus never
uses. The [evaluation report](assistant/docs/RETRIEVAL-QUALITY-V2.md) shows the results.
The assistant provides bounded source context to a model.
References are checked against the supplied passages. LangGraph persists draft
review checkpoints in PostgreSQL and rechecks identity and evidence on resume.
These checks constrain behavior; citations alone do not prove an answer is correct.

## Read and verify

Start with the [six operating guides](docs/README.md). Detailed protocols, database
invariants, deployment recipes and decisions live in [internals](docs/internals/README.md).

```sh
make bootstrap
make check
make test
# Predict the failures, then remove protections in disposable copies:
make mutant NAME=all
```

Tests use disposable PostgreSQL/provider services, real process crashes, exact
financial expectations and independent invariant checks. The assistant has its own
fake-model tests, authentication and recovery tests, and a real-embedding development
retrieval gate. Current-corpus results and limitations are in the
[retrieval report](assistant/docs/RETRIEVAL-QUALITY-V2.md) and
[performance report](assistant/docs/PERFORMANCE.md).

## Test environment

The integration tests use PostgreSQL and a simulated provider with a defined payment protocol. The [assistant evaluation](assistant/docs/RETRIEVAL-QUALITY-V2.md) covers retrieval and question routing in this local setup. The benchmark excludes this README from the search index. Changes to the indexed guides require a matching evaluation baseline.
