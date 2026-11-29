---
title: Current Status
lastUpdated: 29 November 2026
status: Active
phase: Historical reconstruction complete; Classroom manuscript submitted
summary: The reconstruction explains the printed equality; provenance and scattering interpretation remain open. Submission to Resonance is pending editorial decision.
---

# Current Status

**Updated 29 November 2026**

**Historical reconstruction:** Complete as a reproducible reconstruction of the published estimates.  
**Classroom manuscript:** Submitted to *Resonance* on **29 November 2026**; **editorial outcome pending**.  
**Broader research investigation:** Active, with clearly identified unanswered questions.

## What has been established

### Where the equal estimates occur

Bratsch and Lagowski (1986) print **−1.0 eV** as estimated electron affinities for **both Ar and Kr**. A University of Wisconsin chemistry appendix cites this work and lists the corresponding electron-addition enthalpy at **+96.49 kJ/mol**. NCERT gives **+96 kJ/mol** for both atoms. The numerical match establishes a possible route to the teaching-table entries, **not a proven NCERT citation chain**.

### Reconstruction from the cited inputs

A **three-point quadratic extrapolation** using the historical spectroscopic thresholds gives:

| Quantity | Argon | Krypton |
|---|---:|---:|
| Reconstructed estimate | −0.9961 eV | −0.9647 eV |
| Estimate printed in 1986 | −1.0 eV | −1.0 eV |
| Conversion of the **printed** estimate | +96.49 kJ/mol | +96.49 kJ/mol |
| NCERT whole-number entry | +96 kJ/mol | +96 kJ/mol |

The same input-selection rule reproduces the five rounded estimates printed for **He, Ne, Ar, Kr and Xe**. A separate 298.15 K check also reproduces the five printed formation-enthalpy entries from the **printed** affinities.

Krypton's third interpolation point requires the **excited 5s state of Y²⁺**. Subtracting the historical excitation energy from the threshold changes it from **20.52 eV to 19.59433 eV**. Omitting the correction does not follow the same outer-electron configuration.

### Limits of the result

- These are **historical estimates reconstructed from a chosen extrapolation**, not direct experimental electron affinities.
- The authors' exact original intermediate arithmetic is not available; the printed values were already known during this retrospective reconstruction.
- A four-point fit **reverses the Ar/Kr ordering**. The small difference in the displayed unrounded outputs must not be treated as a robust measured difference.
- The 1986 paper gives an approximate **0.2 eV** uncertainty for most estimated affinities, without a covariance or uncertainty for the **Ar–Kr difference**.
- **Which compilation NCERT consulted remains unknown.**

## Scattering-theory work

[RN-001](/research/argon-krypton/research-notes/rn-001) documents and checks an established zero-energy Jost–Volterra formulation for the $r^{-4}$ polarization potential.

During 21–23 November I tested a separate scattering model against selected published benchmarks. Correcting conflicting parameter assignments made the krypton real-energy test agree with the selected benchmark; an additional argon comparison matched a selected angular segment. The model pole-energy magnitudes were approximately **348 meV for Ar** and **176 meV for Kr**. These belong to the scattering models. They **do not establish either atom's electron affinity**. The parameter-uncertainty assessment remained conditional without the covariance matrix.

The historical reconstruction became the focus of the Classroom manuscript because its claim can be checked directly against the cited tables.

## Submission and reproducibility

Between 24 and 29 November 2026, I prepared a three-page Classroom manuscript and a supporting reproducibility package. A fresh execution reproduced the archived results file byte for byte and matched **twenty tabulated comparison entries** across five elements. These checks share inputs and are not twenty independent measurements.

The journal office directed portal submission, and the Classroom manuscript **“Why argon and krypton share a tabulated electron affinity”** was submitted to *Resonance* on **29 November 2026**. **It has not been reported as accepted or published.**

The work used ChatGPT for source-finding assistance, historical interpretation, reconstruction, Python scripting, and writing/formatting support; the research log discloses this role.

## Available materials

- [RN-002 research note](/research/argon-krypton/research-notes/rn-002) and [three-page technical PDF](/research/argon-krypton/RN-002-technical-note-v0.7.pdf)
- [Reproducibility archive (ZIP)](/research/argon-krypton/RN-002-reconstruction.zip)
- [Claim-by-claim source audit](/research/argon-krypton/source-audit)
- [Input tables](/research/argon-krypton/tables-and-method/02-Input-tables.pdf), [result tables](/research/argon-krypton/tables-and-method/03-Result-tables.pdf), [Python listing](/research/argon-krypton/tables-and-method/04-Python-listing.pdf), [source-audit PDF](/research/argon-krypton/tables-and-method/05-Source-audit.pdf)

## Open research questions

1. Which compilation did NCERT use, and who first published **the equal Ar–Kr pair**?
2. Can any scattering state that has been independently validated be assigned physical meaning consistent with the historical isoelectronic configurations?

The evidence supports an explanation of the **numerical equality at printed precision**. It does not establish the editorial provenance or solve the separate physical-state problem.
