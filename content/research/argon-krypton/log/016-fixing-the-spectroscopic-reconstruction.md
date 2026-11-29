---
title: Finalizing the Five-Element Historical Reconstruction
date: 23 November 2026
phase: Historical reconstruction and reproducibility
summary: Correcting krypton's excited-state input, verifying rounded tables and testing model sensitivity.
---

# Finalizing the Five-Element Historical Reconstruction

I prepared draft v0.6 and then revised RN-002 to **v0.7**, recording inputs, calculations and source checks. Krypton provided the clearest worked example because Rb, Sr⁺ and Y²⁺ have 37 electrons in the proposed sequence.

Following the same outer **5s** configuration requires the **Y²⁺ excitation correction**. Subtracting the excitation energy from its ground-state ionization threshold changes the input from **20.52 eV** to **19.59433 eV**. Without that adjustment, the extrapolation changes the orbital removed at the third point.

Converting the reconstructed affinities *directly* gives approximately **+96.11 kJ/mol for argon** and **+93.08 kJ/mol for krypton**. But rounding the estimated affinities **first** to the published common **−1.0 eV** and then converting gives **+96.49 kJ/mol** for both, or **+96 kJ/mol** at whole-number precision.

A separate 298.15 K check reproduced the five 1986 formation-enthalpy entries using **printed** affinities. A four-point comparison reversed the ordering of the unrounded Ar and Kr estimates, demonstrating the sensitivity of that difference to the fitting choice.

These checks support a numerical reconstruction at printed precision, **not** a claim to precise, independently observed affinities.

[RN-002 note](/research/argon-krypton/research-notes/rn-002) · [Reproducibility archive](/research/argon-krypton/RN-002-reconstruction.zip) · [Source audit](/research/argon-krypton/source-audit)
