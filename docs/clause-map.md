# Clause-to-phase map

Web Content Accessibility Guidelines (WCAG) 2.1, W3C Recommendation, 6 May 2025. The pinned copy is `references/REC-WCAG21-20250506.html`.

`formalize-everything` tracks that recommendation for `gufo-wcag`. The family members that are not the tracks edition are WCAG 2.0 (11 December 2008) and UAAG 1.0 (17 December 2002). The catalog edge `dependsOn gufo-html` is the HTML row below. It is not an `owl:imports`.

The bibliography in the pinned edition is appendix C.1, titled informative. Section 5.1 says an appendix does not create a conformance requirement. `data/normative-references.ttl` records the same URLs as normative-reference edges under "C. References". This map uses the bibliographic strings printed in the pinned edition. The graph's pointer-events date is a later resolution of an undated TR URL and is not the date in this edition.

## How this ontology refers to others

| Document | Cited edition | Ontology and modeled edition | Test and row |
|---|---|---|---|
| gUFO | — | `http://purl.org/nemo/gufo#` | Import. Not a reference-table row |
| markup | — | `https://hiltonroscoe.com/ns/gufo/markup#` | Import. Not a reference-table row |
| CSS Values and Units Module Level 3 | CRD, 22 March 2024 | `https://hiltonroscoe.com/ns/gufo/css#` models CSS 2.1, 7 June 2011 | T2. Citation. Not an import. Not a subclass. No `alignsWith` |
| HTML Standard | Living Standard, undated | `https://hiltonroscoe.com/ns/gufo/html#` models HTML5, 28 October 2014 | T2. Citation. A web page is not an HTML5 document. Not an import. Not a subclass. No `alignsWith` |
| ISO 9241-391 | undated bibliographic entry for photosensitive-seizure tests | none | T4. Citation |
| Pointer Events | W3C Recommendation 4 April 2019 | none | T4. Citation. Not the 2026 draft stored by the citation graph |
| RFC 2119 | March 1997 | none | T4. Citation. Section 5.1 uses the keyword meanings |
| IEC sRGB | bibliographic URL `https://webstore.iec.ch/publication/6169` | none | T4. Citation. The sRGB arithmetic is not an OWL class expression |
| UAAG 1.0 | 17 December 2002 | none | T4. Citation. A user-agent checkpoint is not a success criterion |
| UNESCO ISCED | 1997 | none | T4. Citation. Education-band tables are not declared here |
| WCAG 1.0 | Proposed Recommendation 5 May 1999 | none | T4. Citation. A priority checkpoint is not a WCAG 2 level |
| WCAG 2.0 | 11 December 2008 | none separate; this ontology restates the criteria | T4. Citation. Not an import |
| WCAG 2.2 | named in the introduction, no dated bibliographic entry | none | T4. Citation. Not the modeled edition |

XDM, the function library, serialization, and the grove are not incorporated. The spine does not import those IRIs.

No owner axiom of HTML5 is true of every WCAG web page, because a web page need not be an HTML document. The sentence for that row is: this owner axiom is false of `wcag:WebPage`: an HTML5 document is an HTML document of the 28 October 2014 recommendation.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. The spine declares no domain class |
| P2 | `ontology/conformance.ttl` | Principles, guidelines, and section 5 |
| P3 | `ontology/criteria.ttl` | The 78 success criteria, as individuals |
| P4 | `ontology/glossary.ttl` | The glossary and the input-purpose list |

Citation records are `ontology/references.ttl`. That module imports `https://hiltonroscoe.com/ns/gufo/citation#`. The spine does not.

## Leaf rules applied

A heading with no child heading is a leaf. A principle, a guideline, and a conformance section whose opening states a requirement is a leaf as well as its children. Introductory sections and appendices are recorded. Section 5.1 classifies that material as not creating a conformance requirement. Success criteria, the conformance requirements, the glossary, and the input-purpose list are encoded.

The contrast thresholds are datatype literals on the criterion individuals. The sRGB formula that computes a ratio is not an OWL class expression. The UNESCO tables are not re-axiomatized.

## Type / token

A success criterion is one abstract individual of `wcag:SuccessCriterion`, not a subclass for each number. The three conformance levels are a closed enumeration. Level AA includes level A. Level AAA includes AA and A. Input purposes are a closed enumeration of purpose individuals. A web page is a functional complex. A set of web pages is a collection. A user activity is an event. A conformance claim is a functional complex and is not the page it describes.
