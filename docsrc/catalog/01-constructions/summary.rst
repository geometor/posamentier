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

1. **Right-Triangle & Square-Midpoint Loci (POS-1.01, POS-1.02, POS-1.04, POS-1.05, POS-1.15)**: Exploit the :math:`1 : 2 : \sqrt{5}` right triangle formed from a square side and its midpoint, reproducing or varying :ref:`Euclid II.11 <euclid:ii.11>` and :ref:`Euclid VI.30 <euclid:vi.30>` via direct arc transfers, double-square diagonals, and Thales semicircles.
2. **Grid & Angle-Bisector Mechanisms (POS-1.03, POS-1.07, POS-1.10)**: Generate :math:`\sqrt{5}` and :math:`1/\phi` through angle bisectors (:ref:`Euclid VI.3 <euclid:vi.3>`) and half-angle tangents on :math:`1 \times 3` grids, :math:`2 : \sqrt{5} : \sqrt{5}` isosceles incircles, and Huntley's ``3–4–5`` right triangle.
3. **Chord, Tangent–Secant & Circle-Packing Configurations (POS-1.06, POS-1.08, POS-1.09, POS-1.11–POS-1.14)**: Derive :math:`\phi` from George Odom's equilateral-midline chord (:ref:`Euclid III.35 <euclid:iii.35>`), tangent–secant power (:ref:`Euclid III.36 <euclid:iii.36>`), concentric and adjacent unit-circle transversals, three mutually tangent circles in a semicircle, and Hans Walser's coordinate-grid radical intersection.
4. **Compass-Only Mascheroni Construction (POS-1.16)**: Implements Kurt Hofstetter's five-circle compass-only locus over :math:`\mathbb{Q}(\phi)`, demonstrating that straightedge operations are dispensable for constructing the golden section.

Chapter 1 — 16 Constructions Equivalence Matrix
-----------------------------------------------

.. list-table::
   :header-rows: 1
   :widths: 12 36 16 18 18

   * - ID
     - Construction Locus
     - Relation
     - ``divine`` / ``knott`` / ``huntley``
     - Underlying Identity
   * - :doc:`pos-1-01`
     - Square ``ABCD``, midpoint ``M`` of ``AD``, arc ``MB``
     - **Equivalent**
     - ``GC-01.01`` · ``KNOTT-1.1`` · ``HUNT-02.01``
     - :ref:`Euclid II.11 <euclid:ii.11>` (:math:`1:2:\sqrt{5}` leg extension)
   * - :doc:`pos-1-02`
     - :math:`1:2:\sqrt{5}` right-triangle hypotenuse arc transfer
     - **Equivalent**
     - ``GC-01.02`` · ``KNOTT-1.1`` · ``HUNT-02.02``
     - :ref:`Euclid VI.30 <euclid:vi.30>` secant transfer
   * - :doc:`pos-1-03`
     - :math:`1 \times 3` three-square grid + angle bisector
     - **Net-New**
     - Cousin of ``GC-03.04``
     - :ref:`Euclid VI.3 <euclid:vi.3>` angle-bisector ratio
   * - :doc:`pos-1-04`
     - :math:`1 \times 2` double-square shared-midpoint circle on diagonal
     - **Variant**
     - ``GC-03.01`` · ``KNOTT-1.2``
     - Circle secant on :math:`\sqrt{5}` diagonal
   * - :doc:`pos-1-05`
     - Unit square + semicircle on extended side through vertex
     - **Variant**
     - ``GC-01.01``
     - Thales right-triangle mean proportional
   * - :doc:`pos-1-06`
     - George Odom's inscribed equilateral midline chord
     - **Equivalent**
     - ``GC-02.01``
     - :ref:`Intersecting Chords (III.35) <euclid:iii.35>`
   * - :doc:`pos-1-07`
     - :math:`2:\sqrt{5}:\sqrt{5}` isosceles incircle (:math:`r = 1/\phi`)
     - **Net-New**
     - Cousin of ``GC-03.06``
     - Half-angle tangent :math:`\tan(\theta/2) = 1/\phi`
   * - :doc:`pos-1-08`
     - Unit square :math:`\sqrt{2}`-diagonal circle + equilateral hybrid
     - **Net-New**
     - —
     - Quadratic circle–circle radical locus
   * - :doc:`pos-1-09`
     - Circle unit chord ``AB`` & equal external tangent ``PT``
     - **Net-New**
     - Dual of ``GC-06.01``
     - :ref:`Tangent–Secant Power (III.36) <euclid:iii.36>`
   * - :doc:`pos-1-10`
     - Huntley's ``3–4–5`` right-triangle angle bisector circle
     - **Equivalent**
     - ``GC-04.01`` · ``HUNT-03.01``
     - ``3–4–5`` half-angle tangent :math:`1/2 \implies \sqrt{5}`
   * - :doc:`pos-1-11`
     - Three concentric circles (:math:`r = 1, 2, 4`) secant–tangent
     - **Variant**
     - ``GC-06.02``
     - Power-of-point radial scaling
   * - :doc:`pos-1-12`
     - Three adjacent congruent unit circles outer secant
     - **Variant**
     - ``GC-06.04``
     - :math:`1:2:\sqrt{5}` center-line transversal
   * - :doc:`pos-1-13`
     - Three mutually tangent circles inside a semicircle
     - **Equivalent**
     - ``GC-06.07``
     - Descartes / Soddy Sangaku quadratic
   * - :doc:`pos-1-14`
     - Hans Walser's coordinate-grid circles (:math:`r = 1, 3`)
     - **Net-New**
     - —
     - Radical-axis Cartesian intersection
   * - :doc:`pos-1-15`
     - Right-triangle two-arc radical-leg difference
     - **Variant**
     - ``GC-01.02`` · ``HUNT-02.02``
     - :math:`1:2:\sqrt{5}` difference of arcs
   * - :doc:`pos-1-16`
     - Kurt Hofstetter's 5-circle compass-only construction
     - **Equivalent**
     - ``GC-01.05``
     - Mascheroni symmetric circle locus
