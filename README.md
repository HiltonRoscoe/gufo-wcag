# gUFO-WCAG 2.1

A gUFO specification ontology of Web Content Accessibility Guidelines (WCAG) 2.1, W3C Recommendation, 6 May 2025. Namespace `https://hiltonroscoe.com/ns/gufo/wcag#`. Turtle prefix `wcag`. The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The pinned edition is `references/REC-WCAG21-20250506.html`. Family members that are not this edition, WCAG 2.0 (11 December 2008) and UAAG 1.0 (17 December 2002), are citation records. The reference rows are in `docs/clause-map.md`. The spine imports gUFO and markup only.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`. The spine declares `cov:clauseNumber` and does not import the coverage vocabulary. The citation-record module imports `https://hiltonroscoe.com/ns/gufo/citation#`. The spine does not.

## Edition

WCAG 2.1, W3C Recommendation, 6 May 2025. Appendix C.1 of that edition is an informative bibliography. Section 5.1 says an appendix does not create a conformance requirement. The clause map records each bibliographic entry and the row chosen for it.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` and `cq/conformance-cq.ttl` are the question lists. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `wcag:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Event-B

Read with `skills/eventb-spec-reading/SKILL.md` against WCAG 2.1, W3C Recommendation, 6 May 2025, in `references/REC-WCAG21-20250506.html`.

For a success criterion the closure document is `https://hiltonroscoe.com/ns/gufo/wcag#criteria`. That document imports `https://hiltonroscoe.com/ns/gufo/wcag#conformance`, which imports gUFO and markup. HTML, CSS, and a user-agent ontology are citations, not imports. Markup is not restated. `ci/upstream.lock` stays on `main`. Callers of `gufo-ci` stay on `main`.

Five sentences are transitions. Each development is Camille text: one context, one abstract machine, and one concrete machine. The concrete event adds a flag. The gluing invariant is the link the proof discharges. No Rodin save is committed.

| Directory | Clause | Event | After-value |
|---|---|---|---|
| `eventb/on-focus/` | 3.2.1 | none | `steady` |
| `eventb/on-input/` | 3.2.2 | none | `steady` |
| `eventb/keyboard-release/` | 2.1.2 | none | `released` |
| `eventb/reauthenticate/` | 2.2.5 | `wcag:UserActivity` | `continued` |
| `eventb/hover-remain/` | 1.4.13 hoverable passage | none | `remaining` |

`wcag:UserActivity` is the continuation after a signed-in session ends. Clause 5.2.3 requires every page of a process to conform and does not change that activity's phase. Every other passage is registered in `eventb/behavior-coverage.ttl`. The reasoned modules do not import `https://hiltonroscoe.com/ns/gufo/eventb-coverage#`.

## Layout

```
references/REC-WCAG21-20250506.html   pinned recommendation
ontology/foundational.ttl             spine. Imports gUFO and markup. No domain class
ontology/conformance.ttl              language, content, levels, and requirement classes
ontology/conformance-abox.ttl         the recommendation individual and one level A example
ontology/criteria.ttl                 principles, guidelines, 78 success criteria, section 5
ontology/glossary.ttl                 glossary entries and the section 7 input purposes
ontology/references.ttl               citation records. Not loaded by the reasoned gate
ontology/clauses.ttl                  leaf manifest
ontology/coverage.ttl                 one coverage entry per leaf
docs/clause-map.md                    edition, reference rows, and phases
cq/                                   competency questions the gate executes
```

Upstreams in `ci/upstream.lock` are `main`. Callers of `gufo-ci` use `@main`.
