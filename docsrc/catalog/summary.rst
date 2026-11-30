:layout: book
:type: summary
:breadcrumb_title: Summary
:order: 1

.. _posamentier-catalog-summary:

Mathematical Catalog — Summary
==============================

.. rubric:: Analytical Synopsis of the Exact Symbolic Golden-Ratio & Triangle Geometry Catalog

This catalog organizes the mathematical constructions, geometric configurations, classical triangle-and-circle theorems, and exact symbolic identities associated with :person:`Alfred S. Posamentier <posamentier>` and :person:`Ingmar Lehmann's <lehmann>` *The Glorious Golden Ratio* (with Chapter 7 on fractals by :person:`Ana Lúcia Braz Dias <dias>`) and Posamentier's companion geometry monographs. Every theorem is formulated in original GEOMETOR prose and backed by exact ``SymPy`` arithmetic over :math:`\mathbb{Q}(\phi)` and cyclotomic radical fields with zero floating-point approximation.

Architecture of the Four Collections
------------------------------------

1. :doc:`I. Sixteen Golden Ratio Constructions <01-constructions/index>` (**POS-1.01–POS-1.16**): Classifies sixteen compass-and-straightedge and Mascheroni circle constructions of :math:`\phi = \frac{1 + \sqrt{5}}{2}` by equivalence class (*Equivalent*, *Variant*, and *Net-New*) against ``geometor/divine``, ``geometor/knott``, ``geometor/huntley``, and :ref:`Euclid II.11 <elements:ii.11>`, each modeled in :mod:`geometor.posamentier.constructions` and rendered as a calibrated ``.euclid-graphic`` SVG.
2. :doc:`II. Golden Figures, Facts & Appearances <02-golden-figures-and-facts/index>` (**Chs. 2–7**): Traces the algebraic structure of :math:`\mathbb{Q}(\phi)` (:math:`\phi^n = F_n \phi + F_{n-1}`, Binet/Lucas/Cassini laws, continued fractions, and Millin's series) alongside Kepler's :math:`1 : \sqrt{\phi} : \phi` right triangle, whirling-square rectangles, golden triangles and gnomons, the :math:`1 \times \phi \times \phi^2` Golden Cuboid, hexagram chord sections, botanical phyllotaxis, and golden-ratio fractals.
3. :doc:`III. Triangle & Circle Geometry Gems <03-triangle-and-circle-gems/index>`: Formalizes core synthetic triangle and cyclic-quadrilateral theorems—the Euler line, Nine-Point Circle, Feuerbach tangency, Simson–Wallace line, Ceva, Menelaus, Stewart, Ptolemy, Brahmagupta, Parameshvara, and Morley's trisector theorem—cross-linked to ``geometor/elements`` and ``geometor/etc``.
4. :doc:`IV. Appendix of Formulas <04-appendix-formulas/index>`: Consolidates all exact algebraic, sequence, triangle-center, and polyhedral identities verified programmatically by :mod:`geometor.posamentier.formulas`.
