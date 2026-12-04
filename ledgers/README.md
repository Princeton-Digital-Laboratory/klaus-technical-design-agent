# Improvement ledgers

These two files belong to the technical design capability, not to any project. Copy both into the organisation's store once, as children of the technical design practice reference, and put their addresses in `domain_config.md`.

| Ledger | Written by | Read by | Holds |
|---|---|---|---|
| `pending_deviation.md` | Klaus, at the end of every session | the approver (the technical architect) | departures from the practice the work required, awaiting a ruling |
| `approved_deviation.md` | the approver | Klaus, before every session | the departures the approver accepted |

Approval moves an entry from pending to approved; denial deletes it. What Klaus follows is the practice reference plus the approved entries. He never reads the pending ledger.

One ledger pair spans every project, user and session. A deviation that recurs across projects is evidence the practice is wrong, and that recurrence can only be counted in one place.
