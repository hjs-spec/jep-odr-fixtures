# JEP and ODR fixtures

A rollout pauses after one replica changes. A transfer request times out after dispatch. In each case, **what changed, what remains unknown, and what may the agent do next?**

These two synthetic cases compare records from the [Judgment Event Protocol (JEP)](https://github.com/hjs-spec/jep-core) and [Open Decision Receipt (ODR)](https://github.com/lumirosh/open-decision-receipt). Each note traces a conclusion back to the record that supports it.

## Fixture index

| Published note | Key finding | PDF |
| --- | --- | --- |
| [**01 · The orders-api rollout**](fixture-01/README.md) | The receipt records the hold. The runtime record shows that one of three replicas changed. The original delegation remained in force. | [Closeout · 1 page](fixture-01/Fixture-01-Closeout.pdf) |
| [**02 · A sealed receipt after a timeout**](fixture-02/README.md) | A signed dispatch record establishes that the request was sent, not that it posted. The grant was spent. Only a separately authorized read could proceed. | [Counterexample · 2 pages](fixture-02/Fixture-02-Shared-Counterexample.pdf) |

[Permanent links and citation guidance](CITATION.md) · [Published revision, 17 December 2026](https://github.com/hjs-spec/jep-odr-fixtures/tree/d1ce5a006a6e7fe2ee35e6edd5fc9a30f4ce6f03)

## Read by question

### Fixture 01 · Partial rollout

- [What changed before the hold, and which action was blocked?](fixture-01/README.md#the-hold)
- [Who replayed the ODR checks and who verified the JEP signatures?](fixture-01/README.md#the-november-replay)
- [Which two JEP checks remain open after closeout?](fixture-01/README.md#two-open-checks)

### Fixture 02 · Unknown transfer outcome

- [Why did a receipt pass validation but fail the fixture’s seal rule?](fixture-02/README.md#the-fixture-02-seal-rule)
- [What does the JEP signature cover?](fixture-02/README.md#the-signed-assessment)
- [Which facts and policy choices govern a proposed retry?](fixture-02/README.md#the-initial-record)
- [Which conclusions follow at timeout?](fixture-02/README.md#required-conclusions-at-the-timeout) · [Which inferences lack evidence?](fixture-02/README.md#unsupported-inferences)
- [How can a later observation confirm the transfer while preserving the original record?](fixture-02/README.md#four-scenarios)

## Scope and credit

For Fixture 01, the ODR schema at [`de3624f`](https://github.com/lumirosh/open-decision-receipt/blob/de3624fbed7523414c28ad1bb49cd0a360df56ba/schemas/decision-receipt.schema.json) cannot express the partial rollout or the undetermined need for compensation. The runtime record supplies both facts.

For Fixture 02, the ODR validator at [`bf42147`](https://github.com/lumirosh/open-decision-receipt/blob/bf42147ff878469302eab4ae29b32023e16c6978/schemas/decision-receipt.schema.json) accepted a synthetic receipt marked `sealed` with an `indeterminate` outcome and reconciliation pending. The fixture rejects that combination under a seal rule specific to this case.

**Counterexample by Jayal Yadav and Yuqiang Wang.** The implementation and tests are JEP work. These notes make no claim of interoperability between the protocols.
