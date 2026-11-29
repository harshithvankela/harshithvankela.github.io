---
title: Source Audit
lastUpdated: 23 November 2026
summary: Claim-by-claim audit of the historical sources, input data, and numerical reconstruction supporting RN-002.
---

# RN-002 historical source audit

23 November 2026 · Scope covers the claims retained in v0.7. Input and output columns in the CSV files are keyed by element. Thresholds are in eV and excitation wavenumbers in cm⁻¹. All molar columns use kJ/mol. The original tables provide comparison values independently of the code generating the estimates.

| Claim in v0.7 | Source and locator | What was checked and how to interpret it |
|---|---|---|
| The authors print five estimates and corresponding formation enthalpies | [1986 paper](https://doi.org/10.1016/S0277-5387(00)84854-8), pp. 1764–65, Table 1 | Checked both printed page images. Read EA and enthalpy separately. Superscript g means an author estimate. OCR can turn it into an extra decimal digit. Ar and Kr both read −1.0 with footnote g. |
| Five species share the extrapolation, with three excitation corrections | Same paper, p. 1765, method paragraph below Table 1 and references 15–16 | Authors identify He through Xe, quadratic extrapolation, Sc/Y/La promotions and Moore as the source. They list Rn under a different method. |
| The three-point rule is historical and the specific worksheet is reconstructed | [Hotop and Lineberger](https://srd.nist.gov/JPCRD/jpcrd68.pdf), p. 546, Eq. 7 | Verified coefficients 3, −3, 1 and the charge states. This provides independent motivation for choosing adjacent points. The 1986 paragraph supplies no fitted coefficients. |
| Ionization thresholds and conversion factor | [Moore, NBS 34](https://nvlpubs.nist.gov/nistpubs/Legacy/NSRDS/nbsnsrds34.pdf), Table I, pp. 2 and 4, table footnote | Checked all 15 inputs in columns I–III against the element and charge in inputs.csv. Also checked Ti IV 43.266 and Zr IV 34.34 for the alternative fit. Used the historical conversion 0.000123981 eV per inverse centimetre. |
| Sc³⁺ is the ionization endpoint for the Sc²⁺ input | [Moore, Circular 467, vol. I](https://nvlpubs.nist.gov/nistpubs/Legacy/circ/nbscircular467v1.pdf), Sc III level table, p. 263 | The Sc III 4s level lies 25536.7 above the 3d ground level. Checked the earlier Circular edition of Moore’s table. The 1986 citation is to the NBS 35 edition. |
| Y²⁺ and La²⁺ require corresponding corrections | [Moore, vol. II](https://doi.org/10.6028/NBS.NSRDS.35v2), p. 202 and [vol. III](https://doi.org/10.6028/NBS.NSRDS.35v3), p. 142 | Verified the indexed primary table rows, Y III 5s 7466.2 and La III 6s 13590.76. The search index exposed the labeled rows even though the full PDFs exceeded the web reader's size limit. |
| Wisconsin values and reference | [Moore, Zhou and Garand, appendix 6.6](https://chem.libretexts.org/Bookshelves/General_Chemistry/Interactive_Chemistry_%28Moore_Zhou_and_Garand%29/06%3A_Appendix/6.06%3A_Electron_Affinity), element rows and references | Checked all five entries, sign convention and general reference to Bratsch and Lagowski. The reference has table-wide scope. |
| NCERT values and temperature convention | [NCERT textbook, mirrored 2024–25 printing](https://ncert24.com/assets/ots/pdf/ncert-books-class-11-chemistry-chapter-3.pdf), p. 90, Table 3.7 and footnote | Read the five entries and the footnote relation. The table lacks a temperature and an individual source credit. The direct NCERT-hosted URL timed out. The numerical comparison refers to this printing. |
| Printed precision reproduces the enthalpy column | 1986 paper, Eq. 4 and Table 1 | Ground-state noble gases in their elemental gas standard states have zero standard formation enthalpy. Applying Eq. 4 with the two candidate EA inputs tests the consequence of rounding. The agreement supports a calculation path and cannot recover the authors’ unrecorded intermediate digits. |
| Physical ordering depends on the fit | [Moore vol. I, Ti IV](https://nvlpubs.nist.gov/nistpubs/Legacy/circ/nbscircular467v1.pdf) and [Zr IV historical spectroscopy](https://nvlpubs.nist.gov/nistpubs/jres/56/jresv56n4p167_A1b.pdf), 5s term | Checked added wavenumbers 80378.6 and 38258. Zr IV was corroborated against the original spectroscopy. The four-point choice and equal weights are ours. Equal-weight quadratic least squares on charges 0 through 3 gives extrapolation weights (9, −3, −5, 3)/4. |
| General uncertainty and editorial provenance | 1986 paper p. 1769 and both teaching tables | Verified the paper's approximate 0.2 eV assessment for most author estimates. It gives no covariance for the Ar–Kr difference. Numerical agreement leaves the route to NCERT and historical priority open. |

## Verification

From the extracted directory run `python reconstruct.py`. It reads decimal strings, keeps the conversion order explicit, writes results.csv and raises an error for a mismatch to any of four reference columns per species. These twenty comparisons share inputs. They assess agreement at printed precision and do not constitute twenty independent observations. The archive contains the revised draft and the underlying historical calculation only.

The added krypton diagnostic retains the measured ground-state threshold at the third point. Compare EA_omitting_promotion_eV with EA_eV. For historical context, see [Glockler (1934)](https://doi.org/10.1103/PhysRev.46.111), abstract. He, Ne and A (argon) are listed there, while krypton is absent from that list.
