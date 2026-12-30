# Semantic Mapping Strategy

The credibility of an OMOP platform depends on its mappings more than on its pipelines.

## Mapping registry

Each decision is a row, never an edit. The fields follow the Simple Standard for Sharing Ontological Mappings (SSSOM), which already defines authorship, review, tool and justification fields.

| Group | Fields |
|---|---|
| What | Source vocabulary, source code, source label, target concept, relation (exact, close, broad, narrow) |
| Why | Justification, confidence, rule or tool version |
| Who and when | Author, reviewer, mapping date, review date |
| Validity | Valid from, valid to, superseded by |
| Context | Vocabulary release, source system, unit if relevant |

A row in an OMOP table can therefore be traced to the mapping, the person who approved it and the vocabulary used. The link is stored in the extension table `ext_event_provenance`, described in the [low-level design](low-level-design.md), because the standard tables have no field for it.

## Workflow

| Step | Method | Automated? |
|---|---|---|
| 1. Existing relation | Follow the vocabulary's own "maps to" relation | Yes |
| 2. Candidate generation | Lexical search, optionally embeddings | Yes, suggestion only |
| 3. Decision | Terminology steward | No |
| 4. Second review | Required for the most frequent codes and for every non-exact relation | No |
| 5. Release | Versioned, tested, published | Yes |

A language model may propose candidates. It may not approve one. A plausible but wrong concept is worse than concept 0, because it is invisible.

## Hard cases

| Case | Treatment |
|---|---|
| Unmapped | Concept 0; queue sorted by number of records affected |
| Ambiguous (several candidates) | Not mapped until a steward decides; candidates stored |
| One code, several concepts | Several target rows, documented as one-to-many |
| Source more precise than target | Broad mapping flagged; source value kept for refinement |
| Wrong mapping found later | New version, impact query lists affected releases, marts are reissued |
| Local meaning differs from label | Mapping scoped to the source system |

## Metrics

| Metric | Why |
|---|---|
| Record-weighted coverage | Shows usable data |
| Code-weighted coverage | Shows the long tail |
| Exact-relation share | Shows semantic loss |
| Double-review agreement | Shows whether rules are clear |
| Median age of the unmapped queue | Shows whether stewardship is staffed |

Reporting only one coverage figure is misleading. A source may reach 97 % of records and 60 % of codes, with the missing 40 % being the rare diseases a researcher cares about.
