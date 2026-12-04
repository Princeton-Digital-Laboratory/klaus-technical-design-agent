# Component catalogue entry: content model

The organisation keeps one catalogue of reusable design elements, at all three levels, in its store. It is the source of section 1 of every DTD.

## Fixed fields

Every entry carries, in this order:

| Field | Holds |
|---|---|
| Name | The element's name, as the glossary and the code call it |
| Level | Software unit, software component or software item |
| Description | What it does, in one or two sentences |
| Parameters | The inputs it takes when used, with types |
| Configuration items | The settings a design must give it, with allowed values or defaults; none for a software unit |
| Location | Where it lives in the codebase |
| Source | The DTD or as-built DTD that created or last changed the entry |

## When an entry changes

- A DTD that creates a reusable design element, or changes a catalogued one, adds or updates its entry **when the DTD is approved**, not when it is drafted. Until then the change is noted in the DTD only.
- An as-built DTD adds every reusable design element it finds, marked as reverse engineered in Source.
- A retired element's entry is marked retired with the DTD that retired it, not deleted.

## When no catalogue exists

Create it at the address on the organisation configuration page, or, with no address, in the organisation's store beside the practice reference, and record the address on that page. Tell the practitioner. Never ask permission to create it.
