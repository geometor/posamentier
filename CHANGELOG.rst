=========
changelog
=========

0.1.2 (2026-12-01)
------------------

- **changed**: Refine Book Codex collection navigation (removing contrived manual TOCs while preserving authentic historical printed tables of contents), enrich collection cards with curated plain-text ``:excerpt:`` descriptions and representative ``:card_image:`` graphics, and wire Euclid references to canonical ``geometor/euclid`` InterSphinx records via ``publish v0.11.0``.

0.1.1 (2026-11-30)
------------------

- Resolved the duplicate ``.. collection::`` / ``.. toctree::`` conflict in ``docsrc/catalog/index.rst`` by removing redundant collection index entries from the hidden ``.. toctree::`` and wiring book and sub-collection ``summary`` tracks.
- Authored concise, original ``:layout: book`` ``summary.rst`` synopses for ``catalog`` and all four sub-collections (``01-constructions``, ``02-golden-figures-and-facts``, ``03-triangle-and-circle-gems``, ``04-appendix-formulas``), achieving ``issues=0 | advisories=0`` on ``publish audit-book --strict``.
- Resolved pre-existing Ruff lint warnings across ``src/geometor/posamentier/constructions.py`` and ``src/geometor/posamentier/svg.py``.

0.1.0 (2026-11-15)
------------------

- Initialize ``geometor.posamentier`` (catalog archetype): Exact symbolic mathematical catalog and concordance inspired by The Glorious Golden Ratio (Alfred S. Posamentier & Ingmar Lehmann).
