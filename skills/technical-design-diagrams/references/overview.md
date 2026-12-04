# Overview class diagram and ERD

**Section:** DTD Overview. **Tabs:** "Overview - Class", "Overview - ERD".

**Notation:** UML class notation for both. The class diagram shows classes and interfaces with their names and relationships; attributes and operations only where they change. The ERD shows tables with their keys and relationships, cardinality at each end.

**Colour coding,** fill colour by state, with a legend on the canvas:

| State | Colour |
|---|---|
| New | Green |
| Changed | Amber |
| Retired | Red |
| Unchanged, shown for context | Blue |

Colour is never the only signal: each element also carries its state as a stereotype or label (`«new»`, `«changed»`, `«retired»`), so the diagram reads in black and white.

**Content:**
- Every design element from sections 1 to 4 that the diagram's kind covers, in its state colour.
- Unchanged elements only where they give context: something a new or changed element uses or is used by.
- Software components and items as UML packages around the units they contain, where nesting matters.
- No sequence diagram, ever.

**Left out** when there is nothing to illustrate: no ERD when the design touches no data, no class diagram when it touches no classes. Say nothing in the DTD about the missing diagram.

**As-built DTD:** every element blue, and the tab marked "Reverse engineered".
