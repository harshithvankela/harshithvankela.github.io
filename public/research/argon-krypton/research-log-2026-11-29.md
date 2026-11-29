# Why do argon and krypton share a tabulated electron affinity?

Harshith Reddy Vankela · Research log · Updated 29 November 2026

**Project status:** Historical reconstruction complete. Classroom manuscript submitted to *Resonance* on 29 November 2026. Editorial outcome pending.

## Late June 2026 · The question

I started this project to find the electron-affinity values for argon and krypton. NCERT listed the same electron-gain enthalpy for both, +96 kJ/mol, and I wanted to know what value belonged to each atom. At that point I did not know that researchers had already published estimates. The rounding explanation came later.


## August · RN-001, the mathematical investigation

I completed version 1.0 of a note deriving the zero-energy Jost–Volterra integral equation for an attractive inverse-fourth-power polarization potential. Starting from the radial Schrödinger equation, the note obtains an exact solution and checks it against the differential equation and boundary conditions. The calculation gives insight into the long-range interaction. Predicting an atom-specific electron affinity would require additional physics at short range. [Read RN-001](RN-001_v1.0.pdf).

## 17–18 November · Finding and testing a historical explanation

I compared NCERT’s table with a University of Wisconsin chemistry appendix and traced the latter’s references to Bratsch and Lagowski (1986). Finding earlier estimates changed my aim. I could now ask how those estimates had been obtained and whether the precision of the published table explained the equality. Their table prints −1.0 eV for both Ar and Kr and identifies these values as estimates. Using historical spectroscopic data from Moore, I reconstructed a quadratic extrapolation from the three nearest species with the same electron count. It gave −0.9961 eV for Ar and −0.9647 eV for Kr.

I then applied the same rule to He, Ne and Xe. All five estimates rounded to the values printed in 1986. This was a retrospective check: the published answers were visible when the calculation was developed.

## 20 November · Drafting RN-002

Drafts v0.1 through v0.5 brought the historical evidence, worked calculation and five-element comparison together. The distinction that mattered most was one of provenance. Wisconsin cites the 1986 paper. The numerical agreement with NCERT shows how its entries can arise, but identifying the source its editors used requires documentary evidence.

## 21–23 November · Testing a possible scattering connection

1. **Session 1, 21 November.** I checked the earlier model equations, documented parameters and units, and selected a published real-energy scattering result as a numerical test. The first implementation missed the benchmark, so its complex poles could not yet support an interpretation.
2. **Session 2, 21–22 November.** Resolving conflicting parameter assignments between a krypton source and its reprint brought the calculation into agreement with the selected benchmark. Two model poles were numerically stable. A separate positron–krypton comparison still differed by about 2.2%.
3. **Session 3, 22 November.** An additional argon test reproduced the selected angular segment. The fitted models yielded different pole-energy magnitudes for Ar and Kr, about 348 and 176 meV. These magnitudes characterize the scattering model. They supply neither atom’s thermodynamic electron affinity or a unique orbital assignment.
4. **Session 4, 22–23 November.** I examined how uncertainty in the published parameters affected the poles. Without the parameter covariance, the uncertainty analysis remained conditional. I chose the historical reconstruction as the focus of the Classroom manuscript because its argument can be tested directly from the cited tables.

## 23 November · Session 5 and the reproducible reconstruction

I prepared draft v0.6, revised the technical note to v0.7, and recorded the inputs, calculation and source evidence. Krypton provided the clearest worked example. Rb, Sr⁺ and Y²⁺ each have 37 electrons. Following the same outer 5s configuration requires subtracting the Y²⁺ excitation energy from its ground-state ionization threshold. This changes the third input from 20.52 to 19.59433 eV.

Converting the reconstructed affinities directly gives +96.11 kJ/mol for Ar and +93.08 kJ/mol for Kr. Rounding both affinities to −1.0 eV first gives +96.49 kJ/mol for each, or +96 at whole-number precision. A separate 298.15 K check reproduced the five printed formation enthalpies using the printed affinities. A four-point fit reversed the Ar–Kr ordering, illustrating how sensitive the small unrounded difference is to the model choice.

## 24–29 November · Classroom manuscript and submission

I adapted the investigation into a three-page Classroom manuscript. On 24 November I emailed the editorial office and followed up with a formatted reader and reproducibility package. A fresh run of the archived script reproduced the results CSV byte for byte and matched twenty comparison entries across the five elements.

By 25 November the office had directed me to register and submit through the journal portal. On 29 November I finalized the manuscript formatting, references, metadata, supporting archive and AI-use declaration, and submitted “Why argon and krypton share a tabulated electron affinity” to the Classroom section of *Resonance*.

## What remains open

Which compilation did NCERT consult? Can any independently validated scattering state be related to the configurations used in the historical extrapolation? The reconstruction answers how the printed equality arises. These two questions remain open.

## Files and research assistance

[RN-002 technical note, v0.7 (PDF)](RN-002-technical-note-v0.7.pdf) · [Reproduce the tables (ZIP)](RN-002-reconstruction.zip) · [Source audit](source-audit.md)

I used ChatGPT to help locate and interpret historical sources, reconstruct calculations, write and check the Python script, and draft and format the notes and Classroom manuscript.
