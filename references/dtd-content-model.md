# Detailed Technical Design: content model

What a DTD must contain for the deliverable to be complete. The organisation's technical design practice reference governs where it speaks; this content model is what the package carries when it is silent or unavailable. The rendered form is the organisation's DTD template, resolved from `domain_config.md`.

## Fixed headings

Two readers rely on the DTD: the technical architect, in peer review, and the implementing developer, often generating code with AI. Every template keeps these sections, under these headings, in this order. A template may add sections after them; it may not rename, reorder or omit them.

| Section | Appears |
|---|---|
| Table of contents | Always |
| Introduction | Always |
| Overview | Always; each diagram only when there is something to illustrate |
| 1. Reused design elements | When there is reuse |
| 2. Changed design elements | When something changes |
| 3. New design elements | When something is new |
| 4. Retired design elements | When something is retired |

At least one of sections 1 to 4 is present. A section that does not apply is left out with no reason needed.

Each of sections 1 to 4 opens with a list of its design elements, one row each, in this column order:

| Design element | Level | Purpose |
|---|---|---|

Level is one of: software unit, software component, software item (`design-elements.md`). The design element name links to its subsection. Subsections are numbered within their section (1.1, 1.2, 2.1 ...) and titled with the element's name, so a reader or a code generator reaches an element by section number and name alone.

## Introduction

**Purpose.** Tells the reader what they are holding before they read any element.

**Contains, in this order:**

1. **What this DTD is and is not.** It is the technical design of a named FSD (or ticket or brief), at interface level. It is not the code and does not restate requirements. For an as-built DTD, it says it was reverse engineered.
2. **Definitions**, configuration item always among them (`design-elements.md`).
3. **Scope:** a table mapping each FSD requirement in scope to the design element that delivers it.

   | FSD requirement | Design element | Section |
   |---|---|---|

   Then **beyond the FSD's scope:** each design element included to factor in a known extension, with the separate request raised for confirmation, or "None".
4. **Context:** from the BRD, from the technical architecture and any longer-term design.
5. **Missing inputs:** every input that was not available (no FSD, no BRD, no codebase access, no technical architecture, no practice reference, no template), or "All inputs available".

**Complete when:** every FSD requirement in scope appears in the scope table; anything beyond scope is listed with its request; every missing input is named.

## Overview

**Purpose.** Shows the whole change at a glance.

**Contains:** a class diagram and an ERD for the whole design, colour-coded new, changed, retired and unchanged. Each is drawn only when there is something to illustrate: no data touched, no ERD; no classes touched, no class diagram.

**Complete when:** every design element in sections 1 to 4 that the diagram's kind covers appears in it, in its state colour.

## 1. Reused design elements

**Per element:**

- Level.
- What this design uses it for.
- Configuration items, as a table, with the value this design needs. None for a software unit.

  | Configuration item | Value in this design | Notes |
  |---|---|---|

- The catalogue entry it was taken from, or "not in the catalogue".

**Complete when:** every reused element has its purpose, and every element above software unit level lists its configuration items or states it has none.

## 2. Changed design elements

**Per element, in this order:**

1. **Impact analysis.** Everything that already uses the element, what the change does to it, and how any adverse effect is handled. Technical impact only. At minimum, the list of design elements impacted.

   | Impacted design element | Effect of the change | How it is handled |
   |---|---|---|

2. **Design decisions and trade-offs**, the non-functional requirements included.

   | Decided | Rejected | Why, including the non-functional requirements weighed |
   |---|---|---|

3. **Interfaces** added or changed, internal APIs included: name, inputs and outputs with types, errors; then sample input and sample output, nominal case and at least one error case.
4. **Algorithm**, only where the logic is not trivial.
5. **Detailed views:** the diagrams the element needs, sequence diagrams included.

**Complete when:** the impact analysis lists at least the elements impacted; every decision names a rejected alternative and the non-functional requirements weighed; every interface has samples.

## 3. New design elements

**Per element, in this order:**

1. **Design decisions and trade-offs**, as in section 2.
2. **Fit with the overall architecture**, and with any longer-term design.
3. **Interfaces**, as in section 2.
4. **Algorithm**, only where the logic is not trivial.
5. **Detailed views**, as in section 2.

**Complete when:** as section 2, plus the fit statement.

## 4. Retired design elements

**Per element:**

- **Purpose it served**, or the explicit statement that it is no longer known.
- **Impact of removing it** on everything that still uses it.
- **What takes the purpose over**, or "Nothing".

**Complete when:** every retired element states its purpose or that its purpose is unknown.

## As-built DTD

Table of contents, Introduction, Overview and section 1 only. Rules in `../skills/reverse-engineer/references/as-built-rules.md`.

## Version record

Every DTD records, in its Introduction or document control, the version of the practice reference and the template it was written against.
