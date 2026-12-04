# State machine (detailed view)

**Section:** DTD 2 or 3, the element's subsection. **Tab:** "<section> - State machine <element>".

**Notation:** UML state machine. Initial pseudostate as a filled circle, final state as a ringed circle, states as rounded rectangles, transitions labelled `event [guard] / action`. Composite states where a state has sub-states.

**Content:**
- How one design element behaves across its states: its implementation, not the business lifecycle the FSD describes.
- Every transition with the event that triggers it; guards and actions where they apply.
- Invalid transitions and how they are rejected, where the element enforces them.
- State names from the code and the glossary; where the FSD has a lifecycle, the states agree with it or the DTD says why not.
