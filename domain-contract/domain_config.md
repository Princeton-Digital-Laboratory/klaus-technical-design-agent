# Domain config · technical design agent

## Organisation configuration

```yaml
organisation_configuration: «»   # address of the organisation configuration page (storage, codebase platform, catalogue);
                                 # created by the agent on first use if empty, from organisation_config.md
```

## Project configuration

```yaml
codebase_repository: «»        # this project's repository
```

## Practice

```yaml
practice_reference:   { address: «», version: «» }
terminology_glossary: { address: «» }    # one shared page, never forked
```

## Template

```yaml
templates:
  dtd: { address: «», version: «» }      # none set: the DTD is written to the content model, unrendered, and says so
```

## Improvement ledgers and approver

```yaml
ledgers:
  pending:  «»
  approved: «»
approver: «»                    # the technical architect
```

## Publishing and diagrams

```yaml
publishing_destination: «»      # none set: the DTD is delivered in the session
diagram_notation: drawio        # default; one file per DTD, one tab per diagram
```
