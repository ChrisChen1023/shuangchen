# Publication and activity verification - 30 November 2026

Started from main `d16f706`, preserving the 29 November citation refresh, 23 publications and nine activity records.

## Confirmed proceedings publication

HSTGFormer changes from accepted to published. Its primary paper link now opens the official proceedings page; the arXiv version remains linked, and the publisher DOI is added. A bilingual November news item describes the proceedings availability, without inferring an exact publication day or claiming personal attendance.

Primary sources read directly:

- Official proceedings page: https://bmvc2026.bmva.org/proceedings/papers/paper_01448/
- Proceedings PDF: https://www.bmva-archive.org.uk/bmvc/2026/assets/papers/01448.pdf
- Publisher-deposited metadata: https://api.crossref.org/works/10.5244/C.40.338
- DOI: https://doi.org/10.5244/C.40.338

The proceedings page and Crossref agree on the full title and all five authors: Ruochen Li, Shuang Chen, Wenke E, Farshad Arvin and Amir Atapour-Abarghouei. The actual PDF confirms their Durham Computer Science affiliation. Crossref identifies a proceedings article in Proceedings of the British Machine Vision Conference 2026. The official page supplies the PDF and DOI. Publication is established by these records, not by the conference date or a search summary.

The MFM4Health news item retains its verified acceptance announcement but drops the now-outdated future presentation clause. The workshop organiser's page still confirms the acceptance and lists the paper in its 26 November programme: https://sites.google.com/utwente.nl/mfm4health/home . The conference programme still labels workshop proceedings as to be added. This paper therefore remains accepted; no presentation or proceedings publication is inferred.

## Checks without changes

- The actual Scholar profile was read with `scripts/update-citations.mjs --dry-run`: 325 citations, h-index 8, i10-index 8; 19 entries and 18 matches; `CHANGED=0`. The 29 November snapshot and per-paper counts remain unchanged.
- LinkedIn activity is unavailable to signed-out requests (HTTP 999). No new original post with a verified canonical link and timestamp was found; the queue is empty. Existing records and photos are preserved.
- The owner's public repository search found only the homepage pushed since 23 November; no new research release was verified.
- Checkup2Action (https://arxiv.org/abs/2605.11533) and MDTD-ArtIR (https://arxiv.org/abs/2608.00736) are public preprints with matching collaborators. The primary records establish no newly accepted or published venue. They are not added to the current accepted/published publications collection or promoted to acceptance news.
- No private application material, referee contact or unverified funding outcome is published.

Publication rendering, existing browser tests, desktop/mobile and reduced-motion checks, and a focused diff review precede publication. The Pages build and production page are verified after merging.

Validation: all 49 existing tests passed, including mobile layouts, bilingual content, reduced-motion changes and carousel behaviour. Targeted desktop/mobile browser checks confirmed the proceedings and DOI links, retained workshop acceptance, no horizontal overflow and no page errors. The final diff preserves all other publication records, citation statistics and activity data.
