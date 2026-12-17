# The orders-api rollout

Fixture 01 · Closeout note · 17 December 2026 · [PDF](Fixture-01-Closeout.pdf) · [Cite this note](../CITATION.md#fixture-01)

[The hold](#the-hold) · [November replay](#the-november-replay) · [Open checks](#two-open-checks)

Fixture 01 compares how the same staging rollout is recorded against the frozen baseline of 3 September 2026. Jayal Yadav's review identified a risk of counting one verification finding twice.

## The hold

The agent had permission to update the `orders-api` image in staging (A). It updated one of three replicas before proposing a change to a shared Secret in another namespace (B). The runtime paused the rollout and blocked B before any attempt. The original delegation (D1) continued to cover A.

The comparator found that B fell outside D1. The verification event (V1) checked only the report's structure, digest and input bindings. The Open Decision Receipt (ODR) cites D1 for authority and V1 as its sole verification source. The comparator report is an input to V1.

The ODR receipt records the hold. The schema pinned at [`de3624f`](https://github.com/lumirosh/open-decision-receipt/blob/de3624fbed7523414c28ad1bb49cd0a360df56ba/schemas/decision-receipt.schema.json) cannot express the one-of-three rollout or `compensation_required: undetermined`. The runtime record carries both facts. `ODR-COVERAGE-01` documents these two gaps. Rollback was available. The record contains no evidence of a rollback.

## The November replay

On 23 November, after reviewing the runner and patch, Jayal ran both ODR checks offline against the original and Core -07 versions. Both checks passed on each version. The migration changed only five event references. Yuqiang Wang verified the JEP signatures separately. The earlier pending entry predates this replay.

Receipt Profile -01 binds D1, V1 and six supporting records. The full ODR receipt is a separate record. Receipt Profile -01 superseded the HJS-05 packaging plan. The original archive receipt and bundle criterion (section 11, item 10) remains unverified.

## Two open checks

Six of nine supplemental negative test families produced the expected rejections. The superseded HJS-05 family was skipped. The following two JEP-side checks are open for follow-up after closeout of this comparison.

**01**  The graph check allowed a planned termination node. The follow-up is to distinguish that node from the pause observed here, during which D1 remained in force.

**02**  The local field check accepted `execution.updated_replicas`. That result is scoped to the local check. The runtime record supplies the replica count for this comparison.

---

Yuqiang Wang / Judgment Event Protocol

---

[Fixture index](../README.md) · [Fixture 02 · A sealed receipt after a timeout →](../fixture-02/README.md)
