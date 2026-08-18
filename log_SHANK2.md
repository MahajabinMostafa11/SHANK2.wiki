---
type: index
up: "[[Home_SHANK2]]"
created: "2026-08-18"
timestamp: "2026-08-18T11:31:15Z"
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
