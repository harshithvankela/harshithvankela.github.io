---
title: Literature
lastUpdated: 29 November 2026
summary: Historical and scattering sources used in the electron-affinity reconstruction, with links to a detailed source audit.
---

# Literature

The investigation separates **what a source prints**, **how its numbers can be reconstructed**, and **whether one publication actually transmitted those numbers to a later table**. Numerical agreement does not, by itself, prove a citation chain.

For detailed claim-by-claim checks, page locators, corrections and caveats, see the [RN-002 historical source audit](/research/argon-krypton/source-audit).

## Historical affinity estimates and methods

### Bratsch & Lagowski (1986)

[Original paper](https://doi.org/10.1016/S0277-5387(00)84854-8) · Table 1, pp. 1764–65, and discussion p. 1769.

The published table gives **−1.0 eV for Ar and Kr**, each marked as an **author estimate**, and outlines a quadratic extrapolation through isoelectronic sequences for He, Ne, Ar, Kr and Xe. This is the central published comparison for RN-002. It gives neither a detailed original worksheet nor a covariance for the Ar/Kr difference. The present calculation reconstructs one three-point implementation consistent with the paper's description and rounded entries.

### Moore's historical spectroscopic tables

- [NBS 34 — Ionization thresholds, Table I](https://nvlpubs.nist.gov/nistpubs/Legacy/NSRDS/nbsnsrds34.pdf)
- [Sc III excited 4s level](https://nvlpubs.nist.gov/nistpubs/Legacy/circ/nbscircular467v1.pdf), p. 263
- [Y III excited 5s level](https://doi.org/10.6028/NBS.NSRDS.35v2), p. 202
- [La III excited 6s level](https://doi.org/10.6028/NBS.NSRDS.35v3), p. 142

These are the tabulated thresholds and orbital-promotion corrections used to reconstruct the noble-gas estimates. For krypton, the Y III correction changes the relevant 5s removal energy from **20.52 eV** to **19.59433 eV**.

### Hotop & Lineberger

[Earlier three-point extrapolation, Eq. 7](https://srd.nist.gov/JPCRD/jpcrd68.pdf), p. 546. This provides an independent historical precedent for the adjacent-point quadratic rule. Their major electron-affinity reviews (1975 and 1985) also distinguish the lack of stable ground-state attachment for argon and krypton from discussions of metastable states. A negative electron affinity in the energy-released convention is not a positive bound-state affinity.

### Glockler (1934)

[Physical Review abstract](https://doi.org/10.1103/PhysRev.46.111). The abstract lists the historical estimates **He −0.5 eV**, **Ne −1.20 eV** and **Ar −1.0 eV** (printed as A). **Krypton is not on that list.** This establishes an earlier printed occurrence of the argon estimate but does not establish the origin of the equal Ar–Kr pair.

### Zollweg (1969)

An earlier source discussed in the historical search. It should not be conflated with the Bratsch–Lagowski estimate or presented as proven to be the immediate source of NCERT's entries.

## Teaching tables

### Wisconsin chemistry appendix

[Moore, Zhou & Garand — Electron Affinity](https://chem.libretexts.org/Bookshelves/General_Chemistry/Interactive_Chemistry_%28Moore_Zhou_and_Garand%29/06%3A_Appendix/6.06%3A_Electron_Affinity)

The table gives **+96.49 kJ/mol** for both Ar and Kr in its electron-addition energy convention and includes Bratsch and Lagowski in the table's reference list. This is a documented citation, though the reference applies at the compilation level.

### NCERT, Class 11 Chemistry

[2024–25 mirrored printing, Table 3.7 and footnote, p. 90](https://ncert24.com/assets/ots/pdf/ncert-books-class-11-chemistry-chapter-3.pdf)

The table prints **+96 kJ/mol** for both atoms at whole-number precision. The investigated printing gives no individual source for these entries and does not specify a temperature for the table. **We have not identified which source NCERT's editors used.**

## Scattering literature and scope

The separate mathematical line of inquiry includes O'Malley, Spruch & Rosenberg (1961–1963), and later work on modified effective-range and quantum-defect methods. [RN-001](/research/argon-krypton/research-notes/rn-001) documents a self-contained **zero-energy** derivation; it makes no claim to discover the established solution or to determine atom-specific affinities.

The November scattering-model checks reproduced selected published real-energy benchmarks after resolving parameter assignments. Complex poles from these models are **not** interchangeable with the historical affinity estimates, and a full uncertainty interpretation would require unavailable parameter covariance information.

## Reproducibility and source tracking

- [RN-002 technical note](/research/argon-krypton/research-notes/rn-002)
- [RN-002 source audit](/research/argon-krypton/source-audit)
- [Historical input tables (PDF)](/research/argon-krypton/tables-and-method/02-Input-tables.pdf)
- [Reconstructed results (PDF)](/research/argon-krypton/tables-and-method/03-Result-tables.pdf)
- [Executable calculation archive (ZIP)](/research/argon-krypton/RN-002-reconstruction.zip)
