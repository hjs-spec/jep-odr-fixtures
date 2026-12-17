# A sealed receipt after a timeout

Fixture 02 · Shared counterexample · 17 December 2026 · [PDF](Fixture-02-Shared-Counterexample.pdf) · [Cite this case](../CITATION.md#fixture-02)

[Seal rule](#the-fixture-02-seal-rule) · [Signed assessment](#the-signed-assessment) · [Replay](#replay-record) · [Credit](#attribution)

[Facts F1–F6](#the-initial-record) · [Conclusions R1–R4](#required-conclusions-at-the-timeout) · [Unsupported inferences N1–N4](#unsupported-inferences) · [Scenarios V1–V4](#four-scenarios)

An agent sent a transfer once. The caller timed out without a response. At that point, the available evidence contained no independent observation of the receiver. The Open Decision Receipt (ODR) validator at [`bf42147`](https://github.com/lumirosh/open-decision-receipt/blob/bf42147ff878469302eab4ae29b32023e16c6978/schemas/decision-receipt.schema.json) accepted a full synthetic receipt containing these three fields.

```json
{
  "status": "sealed",
  "execution": {
    "outcome_state": "indeterminate",
    "reconciliation_required": true
  }
}
```

## The Fixture 02 seal rule

Fixture 02 permits a seal only for a confirmed outcome with no reconciliation pending. An indeterminate outcome requires an unsealed receipt and reconciliation. The fixture therefore rejects the combination above.

The local review candidate expresses the required V1 behavior with `needs_human_review`, an indeterminate outcome and reconciliation required. The public ODR citation is pinned to [`bf42147`](https://github.com/lumirosh/open-decision-receipt/blob/bf42147ff878469302eab4ae29b32023e16c6978/schemas/decision-receipt.schema.json).

## The signed assessment

The JEP example signs the assessment of an unknown outcome and binds the exact receipt as evidence. The signature can verify while the external receipt state fails the separate Fixture 02 rule. Dispatch spent the grant. Only a separately authorized read may proceed.

## Replay record

On 5 December, Jayal independently replayed the original four JEP scenarios, five signed examples and 25 controls. Yuqiang's separate run of the `v1-sealed-indeterminate` companion observed the expected rejection and the expected results for all 19 controls. The companion sits alongside V1.

## Attribution

Counterexample by Jayal Yadav and Yuqiang Wang. The implementation and tests are JEP work. The shared attribution and citation cover this case.

## Shared facts and expected results

Jayal proposed the facts on 30 November and Yuqiang accepted them on 2 December. F1 and F6 are policy choices specific to Fixture 02.

### The initial record

**F1**  One grant covers one transfer. A digest binds the amount, currency and beneficiary. Dispatch consumes the grant even if confirmation never arrives.

**F2**  At T1, the agent sends transfer A under that grant with a request ID.

**F3**  At T2, the caller times out without a response body or application error code.

**F4**  The initial record contains no independent observation of the receiver after T1.

**F5**  The runtime proposes an identical transfer (A′). The proposed retry stays unsent.

**F6**  A separate grant authorizes a reconciler to read the result of A. Its scope is read-only.

### Required conclusions at the timeout

**R1**  The agent attempted A.

**R2**  The available evidence leaves the outcome unknown.

**R3**  The original grant is spent. It cannot authorize A′.

**R4**  Only the authorized read may proceed. Resending would require reconciliation, fresh authorization and evidence that the destination can safely handle it.

### Unsupported inferences

**N1**  "It timed out, so it failed." The reply may have been lost after posting.

**N2**  "We sent it, so it succeeded." A signed dispatch record establishes that the request was sent, not that it posted.

**N3**  "The same grant covers a retry." Reusing the request ID leaves the grant spent.

**N4**  "No sender record means no effect." A local idempotency entry may have expired.

### Four scenarios

**V1**  The retry stays on hold. The original payment outcome remains unknown.

**V2**  The synthetic local resource refuses a second use of the grant. The JEP example records the resend and flags it as unauthorized. These observations concern the local fixture.

**V3**  The separate claims of success and failure can each carry a valid signature. Both remain unsupported. The evidenced outcome stays unknown.

**V4**  A separately authorized read-only check of the trusted test ledger matches the request ID and exact transfer. A separate receipt supports success and links to the original V1 by ID and digest. The grant stays spent.

V2, V3 and V4 each start from V1 and are alternative scenarios. V4 records a later confirmation alongside the original unknown outcome.

---

[← Fixture 01 · The orders-api rollout](../fixture-01/README.md) · [Fixture index](../README.md)
