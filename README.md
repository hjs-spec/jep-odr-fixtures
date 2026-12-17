# JEP and ODR fixtures

What can a reader conclude from a signed record when an operation pauses or a response goes missing? These two notes compare the Judgment Event Protocol (JEP) and Open Decision Receipt (ODR) using synthetic cases.

| Note | What the record establishes | PDF |
| --- | --- | --- |
| [Fixture 01 · The orders-api rollout](fixture-01/) | The rollout paused after one of three replicas changed. The runtime record supplies the count. The original delegation remained in force. | [Closeout](fixture-01/Fixture-01-Closeout.pdf) |
| [Fixture 02 · A sealed receipt after a timeout](fixture-02/) | A signed dispatch record establishes that the request was sent, not that it posted. A later read-only observation can establish the result. | [Counterexample](fixture-02/Fixture-02-Shared-Counterexample.pdf) |

## The shared counterexample

The [Fixture 02 seal rule](fixture-02/#the-fixture-02-seal-rule) rejects a receipt marked `sealed` while the outcome is `indeterminate` and reconciliation is required. The ODR validator at [`bf42147`](https://github.com/lumirosh/open-decision-receipt/blob/bf42147ff878469302eab4ae29b32023e16c6978/schemas/decision-receipt.schema.json) accepted the synthetic receipt. The rule applies to this fixture only.

Counterexample by **Jayal Yadav and Yuqiang Wang**. The implementation and tests are JEP work. These notes make no claim of interoperability between the protocols.

## Scope and references

- [Fixture 01 follow-up checks](fixture-01/#two-open-checks) cover planned termination and the local replica field. The comparison uses the ODR schema at [`de3624f`](https://github.com/lumirosh/open-decision-receipt/blob/de3624fbed7523414c28ad1bb49cd0a360df56ba/schemas/decision-receipt.schema.json).
- [Fixture 02 scenarios](fixture-02/#four-scenarios) distinguish the timeout, an unauthorized retry, unsupported assertions and later reconciliation.

Notes dated 17 December 2026.
