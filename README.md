# Ontology Extension Dataset for the Common Greenhouse Ontology

This dataset contains manually built **reference extensions** of the [Common Greenhouse Ontology (CGO)](https://gitlab.com/ddings/common-greenhouse-ontology) for three use cases. It is complementary material for a paper currently under review and is used to evaluate automatically generated ontology extensions.

Each use case consists of:

- a **source document** with domain knowledge that the CGO covers only marginally or not at all;
- three **competency questions (CQs)** that the extension must answer;
- a **manual extension** of the CGO, built by an ontology engineer from the relevant passages of the document;
- **SPARQL queries** and expected results that check whether the extension answers the CQs.

Since an ontology can be modelled in many valid ways, these extensions are one valid model among many, not an absolute ground truth.

> **Source documents are not included.** The source documents are copyrighted by third parties and cannot be redistributed here. The [Source documents](#source-documents) section explains how to obtain each document and which parts were used.

> **Disclaimer.** The competency questions and dataset for the Ridder use case were created only as a test example. The Ridder document served only as a source of inspiration for modelling a realistic scenario. The questions and data do not reflect, represent, or endorse any information, processes, or positions of Ridder, and they must not be used as a source of information about Ridder in any way. For accurate information about Ridder, please refer to Ridder's official website and product documentation.

---

## Structure

```
<use_case>_extension/
├── <use_case>_groundTruth.ttl        # Manual extension (new triples only, Turtle without prefix declarations)
└── tests/
    ├── cgo_<use_case>_extended.ttl   # Original CGO merged with the extension
    ├── cqN.sparql                    # SPARQL query for competency question N
    └── cqN.result.tsv                # Expected result of the query
```

| Use case | Folder | New triples | Content |
|---|---|---|---|
| Ridder | `ridder_extension/` | 76 | 11 classes, 1 object property, 7 OWL restrictions |
| Diseases | `diseases_extension/` | 89 | 21 classes in a subclass taxonomy |
| BBCH | `bbch_extension/` | 135 | 11 classes, 1 object and 1 datatype property, 20 OWL restrictions |

The extensions use the CGO namespace (`https://www.tno.nl/agrifood/ontology/common-greenhouse-ontology#`, prefix `cgo:`). The `*_groundTruth.ttl` files contain only the new triples and omit the `@prefix` declarations; to parse them standalone, prepend the prefixes from the corresponding `tests/cgo_*_extended.ttl`. Comments at the top of each `*_groundTruth.ttl` file explain the main modelling decisions.

---

## Use cases

### 1. Climate screens (`ridder_extension/`)

**Domain:** Greenhouse climate screening systems and their functions.

**Competency questions:**
1. What types of climate screens can be installed in a greenhouse?
2. Which climate screens can be used for cooling?
3. What climate screens reduce light inside the greenhouse?

### 2. Diseases and pest management (`diseases_extension/`)

**Domain:** Taxonomy of pests and diseases in greenhouse crops.

**Competency questions:**
1. What main types of diseases can occur in a greenhouse crop?
2. What main types of pests can occur in a greenhouse crop?
3. What types and subtypes of viral diseases can occur in a greenhouse crop?

### 3. BBCH growth stages (`bbch_extension/`)

**Domain:** Phenological development stages of plants following the BBCH scale.

**Competency questions:**
1. What are the BBCH principal growth stages of a plant and their BBCH codes?
2. What is the BBCH principal growth stage of a plant at a given time?
3. Given a specific BBCH principal growth stage, what plant part is primarily developing?

CQ2 asks about a specific plant at a given time. To make it testable, `tests/cgo_bbch_extended.ttl` also contains a small example (`cgo:tomatoPlant_1` with a SOSA observation), which is not part of the extension itself.

---

## Source documents

| Use case | Document | How to obtain it | Parts used |
|---|---|---|---|
| Ridder | Ridder. *Ridder Climate Screens: Tailor-made Screens for a Better Greenhouse Climate*. Product brochure, May 2025. | Free on request via the [Ridder brochure download page](https://ridder.com/brochure-download-climate-screens-general). | Whole brochure (9 pages). |
| Diseases | R. Albajes, M. L. Gullino, J. C. van Lenteren, Y. Elad (eds.). *Integrated Pest and Disease Management in Greenhouse Crops*. Developments in Plant Pathology, vol. 14. Kluwer Academic Publishers, Dordrecht, 1999. ISBN 0-7923-5631-4. [doi:10.1007/0-306-47585-5](https://doi.org/10.1007/0-306-47585-5) | Commercial book, available from Springer or through academic libraries. | Table of contents (CQ1, CQ2) and Chapter 2, *Viral Diseases*, E. Moriones and M. Luis-Arteaga, pp. 16–33, [doi:10.1007/0-306-47585-5_2](https://doi.org/10.1007/0-306-47585-5_2) (CQ3). |
| BBCH | U. Meier (ed.). *Growth Stages of Mono- and Dicotyledonous Plants: BBCH Monograph*. Open Agrar Repositorium, Quedlinburg, 2018. ISBN 978-3-95547-071-5. [doi:10.5073/20180906-074619](https://doi.org/10.5073/20180906-074619) | Open access (CC BY 4.0). | Introduction *The extended BBCH-scale* and the table *The extended BBCH-scale, general* (Hack et al., 1992). |

**Note on the BBCH edition:** The extension was built from the 2nd edition of the monograph (Federal Biological Research Centre for Agriculture and Forestry, 2001). The open-access version linked above is a later digital release of the same monograph, and the sections used are the same.

---

## Checking the extensions

The `tests/` folder of each use case lets you check that the extension answers its competency questions:

1. Load `tests/cgo_<use_case>_extended.ttl` into any SPARQL 1.1 engine, for example a triplestore, an ontology editor such as [Neonto](https://neonto.de/solutions/knowledge-graph-services/#editor), or [rdflib](https://rdflib.readthedocs.io/) in Python.
2. Run each `cqN.sparql` query against it.
3. Compare the results with `cqN.result.tsv`.

If every query returns the expected rows, the extension answers its competency questions. Most result files are column-aligned tables; `bbch_extension/tests/cq2.result.tsv` uses standard SPARQL TSV with full IRIs and typed literals. Row order is not significant.

---

## License

- **Our files**, meaning the manual extensions (`*_groundTruth.ttl`), the competency questions, the SPARQL queries and the expected results (`tests/cq*`), are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [`LICENSE`](LICENSE).
- **The merged ontologies** (`tests/cgo_*_extended.ttl`) contain the Common Greenhouse Ontology, which is © 2021 TNO and licensed under the Apache License 2.0. See [`LICENSE-CGO`](LICENSE-CGO). These files were modified by appending the triples of the corresponding extension (and, for BBCH, the CQ2 example data) to the original CGO.
- **The source documents** are not part of this dataset and remain under the copyright and terms of their respective owners.

If you use the CGO, please cite:

> R. M. Bakker, R. A. N. van Drie, C. Bouter, S. van Leeuwen, L. van Rooijen, J. Top. *The Common Greenhouse Ontology: An Ontology Describing Components, Properties, and Measurements inside the Greenhouse.* Engineering Proceedings 9(1):27, 2021. [doi:10.3390/engproc2021009027](https://doi.org/10.3390/engproc2021009027)
