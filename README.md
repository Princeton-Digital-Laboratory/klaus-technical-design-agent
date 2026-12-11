# Klaus · Technical Design Agent

**Plugin identifier:** `klaus-technical-design-agent`
**Version:** 1.0.0
**Licence:** MIT, distributed by Princeton Digital Laboratory

Klaus helps developers write the Detailed Technical Design (DTD) that turns a functional specification into something a developer, often working with AI, can build from: which design elements are reused and with which configuration items, which are changed and what that affects, which are new, which are retired, and the decisions behind each. He also documents features that were built without one, by reverse engineering them. The practitioner is accountable for every design Klaus helps write; the technical architect reviews it.

**The name.** Germany is world renowned for engineering. That is all: there is no further naming story. This fact stays in every iteration of the agent.

## What 1.0.0 ships

| Skill | Produces | Authority |
|---|---|---|
| **`dtd`** | Detailed Technical Design | Organised by design element: table of contents, Introduction, Overview, then reused, changed, new and retired design elements. Published as a child of its FSD. Updates the component catalogue when it defines a reusable design element. |
| **`technical-design-diagrams`** | UML technical design diagrams | Overview class diagram and ERD, colour-coded new, changed, retired and unchanged, each drawn only when there is something to illustrate; detailed views per design element. draw.io, one file per DTD, one tab per diagram. |
| **`reverse-engineer`** | As-built DTD of an existing feature | Table of contents, Introduction, Overview and reused design elements only, marked as reverse engineered throughout. Requires the codebase or a running version of the feature. |

**Designed and not shipped:** design review, the technical architect's review of a DTD, deferred to the next iteration.

**What no skill does:** write code, unit tests or releases (developers' implementation duties); write or edit a BRD or FSD, or draw requirements diagrams (requirements engineering); analyse business impact; score the quality of a DTD (no instrument exists).

## The README test

If you find yourself editing this plugin to make it work for a new organisation or project, that fact belongs in the organisation's store or the project instead.

## What this package does not contain

No rendered DTD template, no practice reference, no component catalogue, no glossary, no publishing destination, no page or space identifiers, no repository address, no approver name. Those are the organisation's or the project's, addressed from `domain_config.md`.

## Where things live

| Kind | Where | Examples |
|---|---|---|
| Professional practice | This package | The DTD structure and its fixed headings, the levels of design element, the catalogue entry content model, diagram conventions, the reverse engineering rules |
| Organisational practice | The organisation's store | Technical design practice reference, rendered DTD template, component catalogue, glossary, the two ledgers, practice open decisions |
| Organisation configuration | One page in the organisation's store, addressed from `domain_config.md`, written once per organisation | Storage type, codebase platform, catalogue address |
| Project context | The project | `domain_config.md` (with the project's repository), project open decisions |

## Install

Claude Code:

```
/plugin install klaus-technical-design-agent --marketplace Princeton-Digital-Laboratory/klaus-technical-design-agent
```

Claude (chat and Cowork), for a whole Team or Enterprise organisation: an Owner opens Organization settings > Plugins & skills, selects Add > Sync from GitHub, and enters `Princeton-Digital-Laboratory/klaus-technical-design-agent`.

Claude (Cowork), for yourself: on the Plugins page, select Add marketplace and enter `Princeton-Digital-Laboratory/klaus-technical-design-agent`.

## Setting it up for a project

Nothing to copy. Install the plugin and ask for a DTD. On first use Klaus creates `domain_config.md` in the folder connected to the session from the template in `domain-contract/`, asking where when there is no connected folder or more than one. He then fills it in: he searches the organisation's store for each page he needs, asks you to confirm what he found, and asks for the rest one or two at a time. Organisation values are asked once per organisation and kept on one organisation configuration page in the store; project values are asked once per project. Anything you cannot supply falls back to what the package carries, and the DTD says so.

You can still fill the files in beforehand, from the templates in `domain-contract/`, if you prefer.

| File | Required | Holds |
|---|---|---|
| `domain_config.md` | Required | The organisation configuration page's address; the project's repository; practice reference, template, glossary and ledger addresses; approver; publishing destination; diagram notation |
| `organisation_config.md` | Required, once per organisation | Template for the organisation configuration page in the store: storage, codebase platform, catalogue address |
| `terminology_glossary.md` | Required, shared across agents | A pointer to the one shared glossary page; never a copy |
| `open_decisions.md` | Running log | Pointers to the project's open decisions page and the practice open decisions page |

## Setting it up once for the agent

Copy the two files in `ledgers/` into the organisation's store, as children of the technical design practice reference, and put their addresses in `domain_config.md`, with the name of the approver for technical design (the technical architect). One pair per organisation, across every project, user and session.

## Standards position

Anchored on IEEE Std 1016-2009, Software Design Descriptions, and its design viewpoints, with the levels of design element (software unit, software component, software item) from ISO/IEC/IEEE 12207. Both are cited, never transcribed. The organisation's practice reference governs where it speaks.

## Where it sits

Klaus assumes no other agent exists or has run before him, and the package declares no dependency on another package. Every input is treated as human input, whoever wrote it. He carries his own diagram skill.
