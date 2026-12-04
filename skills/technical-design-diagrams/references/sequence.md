# Sequence diagram (detailed view)

**Section:** DTD 2 or 3, the element's subsection. Detailed views only, never the Overview. **Tab:** "<section> - Sequence <interaction>", such as "2.3 - Sequence Order submission".

**Notation:** UML sequence diagram. Lifelines named `object : Class`; synchronous messages with filled arrowheads, asynchronous with open arrowheads, returns dashed. Combined fragments (`alt`, `opt`, `loop`, `par`) with their guards.

**Content:**
- One interaction per diagram, from its trigger to its outcome.
- Messages as operation calls with their arguments, matching the class diagram's signatures.
- The nominal path, and the error path the interface's error sample shows, in an `alt` fragment.
- No code: a message, not the logic inside the operation.
