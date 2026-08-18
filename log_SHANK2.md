---
type: index
up: "[[Home_SHANK2]]"
created: "2026-08-18"
timestamp: "2026-08-18T12:18:55Z"
---

# Log — SHANK2

Chronological record of wiki activity.

## [2026-08-18] create | Wiki initialized
- by: Mahajabin Mostafa via claude-code
- Created wiki structure with namespaced navigation files
- Ready for first ingest

## [2026-08-18] update | MONDO grounding + OKF timestamp/created fields
- by: Mahajabin Mostafa via claude-code
- Verified MONDO:0013265 ("autism, susceptibility to, 17" / AUTS17) against the Monarch API as the exact, non-deprecated match for OMIM:613436, with a direct HGNC:14295 (SHANK2) gene association
- Added `mondo:` to Home_SHANK2.md frontmatter (single value); added `created:`/`timestamp:` (OKF-conformant, no separate `modified:` field) to all navigation and content pages
- Documented the three fields in SCHEMA_SHANK2.md's Required Fields and the Ingest checklist
- Threaded a `--mondo` flag through wiki/init-wiki.sh and scripts/adopt.sh so future wiki creations can seed this grounding at init time
- Added scripts/kg/local-context.jsonld and a build-graph.py merge step so the KG pipeline resolves `mondo:`/`timestamp:` to typed IRIs/literals

## [2026-08-18] ingest | First ingest: gene/disease entities + 4 literature-theme pages
- by: Mahajabin Mostafa via claude-code
- Read raw sources/publications_shank2.json (196 publications, 1999-2026, all tagged SHANK2, none excluded/flagged)
- Created SHANK2 (gene entity) and SHANK2-Related-Neurodevelopmental-Disorder (disease entity, mondo: "MONDO:0013265")
- Created Publications-Corpus-SHANK2 (source-summary) plus 4 concept pages covering the corpus's highest-citation themes: SHANK2-Human-Genetics-CNV, Shank2-Mutant-Mouse-Models, SHANK-Synaptic-Scaffolding, SHANK-Family-Neuropsychiatric-Spectrum
- Updated index_SHANK2.md and Home_SHANK2.md's Categories section with cross-references to all 6 new pages
- Coverage note: this pass covers ~25 of 196 records (citation-weighted); full-corpus review is a follow-on ingest target

## [2026-08-18] lint | Reciprocity gap, index gap, missing concept page
- by: Mahajabin Mostafa via claude-code
- Ran scripts/wiki-reciprocity.py: found and fixed 1 one-way link (SHANK2-Related-Neurodevelopmental-Disorder -> SHANK-Synaptic-Scaffolding was missing its backlink)
- Checked orphans, dead links, frontmatter completeness, untyped pages, naming convention, special-file integrity: all clean
- index_SHANK2.md was missing a Log entry in its Overview section; added
- Promoted the NMDA-receptor-mediated-rescue mechanism (cited in 3 pages without its own page) to NMDA-Receptor-Mediated-Rescue.md, cross-referenced from SHANK2, Shank2-Mutant-Mouse-Models, SHANK-Synaptic-Scaffolding, SHANK2-Related-Neurodevelopmental-Disorder, and Publications-Corpus-SHANK2
- Fixed a stale "Three recurring lines of evidence" claim on SHANK2.md (already listed four bullets)
- Noted but did not act on: Shank2-Mutant-Mouse-Models.md's mouse-gene-case filename, and a 2-mention Phelan-McDermid syndrome reference (tangential to SHANK2 scope) — deferred per user's scoping choice this pass

## [2026-08-18] ingest | Second ingest pass: 35 more publications, new developmental-regulation page
- by: Mahajabin Mostafa via claude-code
- Reviewed the ~173 corpus records not yet cited after the first ingest pass; grounded 35 more (57 unique DOIs + 1 PMID-only record now cited corpus-wide, up from 23) across the 4 existing theme pages plus a new page, SHANK-Family-Developmental-Regulation (epigenetic/hormonal/prenatal regulation of SHANK expression)
- Expanded Shank2-Mutant-Mouse-Models with cell-type-specific/conditional circuit studies, additional phenotype domains (pain, social dominance, hippocampal spatial memory), a rat model, cross-model reviews, and behavioral-methodology papers
- Expanded NMDA-Receptor-Mediated-Rescue with a 2019 finding that the direction of NMDAR dysfunction reverses across development (early hyperfunction -> late hypofunction) — corrects the page's prior implicit single-direction framing rather than just adding a citation
- Expanded SHANK-Family-Neuropsychiatric-Spectrum with SHANK1 behavioral phenotyping and schizophrenia/bipolar/depression genetic and mouse-model evidence
- Expanded SHANK2-Human-Genetics-CNV with a digenic SHANK2/CHRNA7 case and a Chinese-cohort targeted-resequencing study
- Expanded SHANK-Synaptic-Scaffolding with historical (2001) PSD context, AMPAR subunit switch, zinc-supplementation hypothesis, spine morphology, receptor-expression heterogeneity, and a p-cresol environmental-factor finding
- Excluded one candidate (PTCHD1 deletions paper) after abstract review: mentions SHANK2 only as contextual comparison, not substantive content
- Coverage note: 58 of 196 records (~30%) now cited, up from ~25 (~13%); 2018-2026 records (over half the corpus) remain only partially covered — further ingest passes still needed for full-corpus coverage
