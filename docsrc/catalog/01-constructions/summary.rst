:layout: book
:type: summary
:breadcrumb_title: Summary
:order: 1

.. _posamentier-constructions-summary:

I. Sixteen Golden Ratio Constructions — Summary
===============================================

.. rubric:: Taxonomy, Equivalence Triage & Underlying Euclidean Mechanisms (POS-1.01–POS-1.16)

This collection brings together sixteen exact constructions of the golden ratio :math:`\phi = \frac{1 + \sqrt{5}}{2}` modeled in :mod:`geometor.posamentier.constructions` with ``Model(..., auto_intersect=False)`` and verified symbolically by :func:`~geometor.posamentier.constructions.verify_golden_ratio`. Every construction operates without floating-point rounding and exports an interactive ``.euclid-graphic`` SVG plate.

Constructive Families
---------------------

1. **Right-Triangle & Square-Midpoint Loci (POS-1.01, POS-1.02, POS-1.04, POS-1.05, POS-1.15)**: Exploit the :math:`1 : 2 : \sqrt{5}` right triangle formed from a square side and its midpoint, reproducing or varying :ref:`Euclid II.11 <elements:ii.11>` and :ref:`Euclid VI.30 <elements:vi.30>` via direct arc transfers, double-square diagonals, and Thales semicircles.
2. **Grid & Angle-Bisector Mechanisms (POS-1.03, POS-1.07, POS-1.10)**: Generate :math:`\sqrt{5}` and :math:`1/\phi` through angle bisectors (:ref:`Euclid VI.3 <elements:vi.3>`) and half-angle tangents on :math:`1 \times 3` grids, :math:`2 : \sqrt{5} : \sqrt{5}` isosceles incircles, and Huntley's ``3–4–5`` right triangle.
3. **Chord, Tangent–Secant & Circle-Packing Configurations (POS-1.06, POS-1.08, POS-1.09, POS-1.11–POS-1.14)**: Derive :math:`\phi` from George Odom's equilateral-midline chord (:ref:`Euclid III.35 <elements:iii.35>`), tangent–secant power (:ref:`Euclid III.36 <elements:iii.36>`), concentric and adjacent unit-circle transversals, three mutually tangent circles in a semicircle, and Hans Walser's coordinate-grid radical intersection.
4. **Compass-Only Mascheroni Construction (POS-1.16)**: Implements Kurt Hofstetter's five-circle compass-only locus over :math:`\mathbb{Q}(\phi)`, demonstrating that straightedge operations are dispensable for constructing the golden section.
