# Phase Space Invaders

Interactive **CPK molecular dynamics & enhanced sampling** browser game. Pilot a CPK water molecule ($\text{H}_2\text{O}$) through the 2D phase space $(q, p)$ to sample vibrational, conformational, and reactive states before your CPU budget runs out — without blowing up the integrator!

## Play Online (Direct Language Links)

- 🇨🇿 **Čeština**: https://karelberka.github.io/phase-space-invaders/?lang=cs
- 🇬🇧 **English**: https://karelberka.github.io/phase-space-invaders/?lang=en
- 🇩🇪 **Deutsch**: https://karelberka.github.io/phase-space-invaders/?lang=de
- 🇫🇷 **Français**: https://karelberka.github.io/phase-space-invaders/?lang=fr

You can also deep-link a specific process (`&level=1..14`) or Sandbox mode (`&mode=sandbox`), e.g.:
`https://karelberka.github.io/phase-space-invaders/?lang=en&level=14&mode=sandbox`

## 14 Molecular Processes & Progressive Unlocks

1. **Water Bending ($\text{H}_2\text{O}$)** — Velocity Verlet ($\Delta t$) + momentum kicks ($\pm\Delta p$)
2. **Ammonia Umbrella Inversion ($\text{NH}_3$)** — *Unlocks:* Langevin Thermostat ($T$)
3. **Butane Dihedral Rotation ($\text{C}_4\text{H}_{10}$)** — *Unlocks:* Metropolis Monte Carlo Jumps (`M`)
4. **Proton Transfer (Zundel Cation $\text{H}_5\text{O}_2^+$)** — *Unlocks:* Steered MD Spring (drag) + Replica Exchange MD (`R`)
5. **$\text{S}_\text{N}2$ Walden Inversion ($\text{F}^- + \text{CH}_3\text{Cl}$)** — *Unlocks:* Metadynamics Gaussian Hills (`Click` / `Space`)
6. **$\text{S}_\text{N}1$ Carbocation Substitution ($\text{R}_3\text{C–Cl}$)** — *Unlocks:* Multiple Walkers (`V`, up to 3 $\text{H}_2\text{O}$ ships sharing bias) + Auto-Metadynamics
7. **Diels–Alder Cycloaddition (Butadiene + Ethene $\to$ Cyclohexene)** — Exothermic pericyclic challenge
8. **Chlorocyclohexane Ring Flip** — Chair (axial) $\leftrightarrow$ Half-Chair $\text{TS}^\ddagger$ $\leftrightarrow$ Twist-Boat $\leftrightarrow$ Chair (equatorial)
9. **Cis–Trans Isomerization (1,2-Dichloroethene)** — High $\text{C=C}$ $\pi$-bond rotation barrier ($90^\circ$ twist $\text{TS}^\ddagger$)
10. **Membrane Permeation (Lipid Bilayer)** — Bulk water $\to$ headgroup interface $\to$ hydrophobic core desolvation barrier $\to$ bulk water
11. **Keto–Enol Tautomerism (Acetaldehyde)** — Asymmetric proton & $\pi$-bond shift ($\text{CH}_3\text{–CH=O} \leftrightarrow \text{CH}_2\text{=CH–OH}$)
12. **E2 Anti-Periplanar Elimination** — Concerted $\text{C–H}$ / $\text{C–Cl}$ cleavage & $\text{C=C}$ formation ($\text{HO}^- + \text{CH}_3\text{CH}_2\text{Cl}$)
13. **Ligand Unbinding (Protein Pocket)** — Deep narrow binding pocket $\to$ entry gate $\text{TS}^\ddagger$ $\to$ flat bulk solvent
14. **Peptide Folding Funnel** — Rugged 4-well folding landscape (unfolded coil $\leftrightarrow$ kinetic misfold traps $\leftrightarrow$ H-bonded native fold)

## Features

- **3D-shaded CPK molecular graphics** rendered on HTML5 Canvas with zero external dependencies
- **Live free-energy landscape $V(q)$ + Metadynamics bias** and real-time molecular conformation preview
- **Realistic MD failure modes**: `LINCS WARNING`, `Energy Drift`, `Steered MD Bond Rupture`, `Thermal Runaway`, and `Steric Clash` explosions
- **GROMACS & Gaussian-style termination quotes** at the end of every run
- **Multilingual UI (`CS` / `EN` / `DE` / `FR`)** with one-click shareable language URLs and Light/Dark theme toggle

## Acknowledgements

- This work was supported in part by complimentary access to [Google Antigravity](https://antigravity.google/) and Gemini 4 Argon, Carbon, Neon and Hydrogen to accelerate scientific workflows.
- Inspired by the **[Phase Space Invaders](https://phasespaceinvaders.com)** podcast.

## License

MIT
