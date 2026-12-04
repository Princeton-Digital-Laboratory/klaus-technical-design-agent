# As-built DTD: rules

An as-built DTD documents a feature that was built without one. It is marked as reverse engineered in its title, its Introduction and on every diagram, and holds the table of contents, Introduction, Overview and section 1 only.

## Access

Required: the codebase, or a running version of the feature (production, a test environment, even a prototype). Without one, it is not written.

| Source | Can establish | Cannot establish |
|---|---|---|
| Codebase | Structure, types, interfaces, operation signatures, tables, configuration items and their defaults, dependencies | Which paths are used in practice; settings changed at deployment |
| Running version | Behaviour, real inputs and outputs, settings in force | Internal structure not exposed; paths not exercised |
| Existing documents | What someone intended at the time | That the feature does it |

Record in the Introduction which sources were used, the version or commit, and the date examined.

## Three kinds of statement

Every statement in an as-built DTD is one of three kinds, and the reader must be able to tell which.

| Kind | Written as | Example |
|---|---|---|
| **Observed** | Plain statement, with where it was observed | "Retries three times before failing (`OrderClient.Submit`, commit a1b2c3)." |
| **Unknown** | Stated as unknown, with why | "Unknown: whether the nightly purge is still scheduled. No access to the scheduler." |
| **Speculated** | In a block headed **SPECULATION, NOT VERIFIED**, with the evidence it rests on and what would confirm or refute it | "SPECULATION, NOT VERIFIED. The `legacyMode` flag appears to support a client migrated in 2019 (comment in `Config.cs`). Confirm with the product owner." |

Speculated intention may be documented, but only with very explicit caveats. Never in a table cell, a diagram label or a catalogue entry, where the caveat would be lost. Never in plain prose. When in doubt, it is unknown, not speculated.

## Purpose lost in time

Where an element's purpose cannot be established, say so explicitly: "Purpose unknown." It is a finding, not a gap to paper over.

## Configuration items

Record every configuration item found with the value in force where a running version shows it, the default from the code otherwise, and say which.

## The catalogue

At approval, every reusable design element found goes into the component catalogue with `../../../references/catalogue-entry.md`, Source marked as reverse engineered. Observed facts only: an unknown parameter is entered as unknown, and speculation never enters the catalogue.

**Complete when:** the title, the Introduction and every diagram say reverse engineered; the Introduction names sources, version and date; every statement is observed, unknown or in a speculation block; every element has its level and its configuration items or states it has none.
