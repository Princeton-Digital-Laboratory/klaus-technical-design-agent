# Design elements

A design element is anything a design reuses, changes, creates or retires. Three levels, named after ISO/IEC/IEEE 12207, cited and never transcribed:

| Level | Examples | Configuration items |
|---|---|---|
| Software unit | Class, table, stored procedure | Not relevant |
| Software component | Library, module, service, data store | Where it has them |
| Software item | A unit with its own build or release | Where it has them |

## Nesting

Software units make software components, and software components make software items. Not every software unit belongs to a component; a unit that stands alone is a design element in its own right.

## Deciding the level

Ask, in order:

1. Does it have its own build or release? Software item.
2. Does it group units behind interfaces it provides to others, and could it be replaced as a whole? Software component.
3. Otherwise: software unit.

When two levels fit, choose the one at which the design acts. A change inside one class of a library is listed as the class (software unit) under section 2, with the library named in its purpose line. A library adopted whole is listed as the library (software component) under section 1.

## Showing nesting in the DTD

List each element once, at the level the design acts on it. Its purpose line names the element that contains it, if any ("in the Orders service"). The overview class diagram shows containment with UML packages or component boundaries.

## Configuration item

A setting a reusable design element needs in a given design. Aligned with ITIL usage at the software design level. It does not mean an item placed under configuration management, the meaning in ISO/IEC/IEEE 24765 and 12207. Every DTD defines it in its Introduction.
