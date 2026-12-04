# Physical ERD (detailed view)

**Section:** DTD 2 or 3, the element's subsection. **Tab:** "<section> - ERD <element>".

**Notation:** UML class notation, one box per table: columns with data type and nullability, primary key marked `PK`, foreign keys `FK`, unique constraints and indexes listed beneath. Relationship lines with cardinality (1, 0..1, 0..*, 1..*) at each end.

**Content:**
- The physical design: tables, columns, keys, constraints, indexes. Not a conceptual model; that is requirements engineering.
- The tables this element creates or changes, and the tables they reference, shown with key columns only.
- A changed table shows added, changed and dropped columns, each marked.
- Cardinality on every relationship; an unlabelled line is incomplete.
