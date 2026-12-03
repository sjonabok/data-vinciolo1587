# Les Singuliers et Nouveaux Pourtraicts (1587)

The [draft TXT gallery](https://hideftextiles.github.io/sjonabok-data-vinciolo1587/) contains 27 draft grids from 24 pages. The first-pass report covers all 157 scan pages. Candidate grid fit and motif boundaries still need review.

This is the 1587 BnF edition cited in the CEPR concordance. The 1588 Met dataset represents a later edition. Archive leaf numbers identify scan images.

[Scan and copy IDs](books/scans.csv) identify each physical copy and its scan. [Chart source links](books/chart_sources.csv) attach readings to the source page. Future scans of this edition can be added to the same tables using a different scan ID.

We read the [Internet Archive scan](https://archive.org/details/vinciolo1587lessinguliersbnfbtv1b86220548) through its page download endpoint, requesting scale 2 for the Clark readings and scale 1 for the BnF inverted-crop readings. The [coverage ledger](metadata/coverage.json) records actual resolutions, exclusions and reader results. The [Sjónabók woodcut reader](https://github.com/HiDefTextiles/Sjonabok/tree/b01139c3b76e56953350c69b91016346e196ed89/books/woodcut.py) produced counted-grid candidates. The chart ledger identifies the layout per grid. For the BnF scan, the retry cropped the dense plate, inverted its grayscale values using the fifth and 88th percentiles of the crop, then fit horizontal and vertical pitch independently.

[Edition candidates](books/edition_candidates.csv) lists the folios for this copy cited in *Vinciolo—36 Years*. Folio and cell-level matching remain to be reviewed. The [1588 dataset](https://github.com/HiDefTextiles/sjonabok-data-vinciolo1588) covers a different edition of the work.

Public-domain designs. Source scans are linked. Scan terms: https://creativecommons.org/licenses/by-nc-sa/4.0/ [Holding institution record](https://gallica.bnf.fr/ark:/12148/btv1b86220548).

## Complete panels and separately charted motifs

The gallery pairs the complete designs on n120 and n124 with S21 and S22
from *Vinciolo—36 Years*. Their frame and centre references are listed in
[component_references.csv](books/component_references.csv). The overlays
compare the shared area of the complete grids. The component chart IDs
record the reconstruction's editorial segmentation.

The gallery shows 10 visually checked reconstruction pairs. The
[comparison ledger](books/comparisons.csv) links the original scan and
reconstruction. Where available it records the historical concordance folio.
Pairs with uncertain cell alignment appear without a difference overlay.

## Licence

The grids, previews and metadata in this repository are released under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](LICENSE).
Credit: *Helga Ingimundardóttir, Háskóli Íslands (HiDef Textiles)*, and name the
source shown above.

The source manuscript or book is in the public domain. Photographs and scans of it
are not covered by this licence: they keep the terms of the institution that holds
them, as stated above.
