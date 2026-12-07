# Phase Space Invaders

Interactive **CPK molecular dynamics & enhanced sampling** browser game. Pilot a CPK water molecule ($\text{H}_2\text{O}$) through the 2D phase space $(q, p)$ to sample vibrational, conformational, and reactive states before your CPU budget runs out — without blowing up the integrator!

## Play Online (Direct Language Links)

- 🇨🇿 **Čeština**: https://karelberka.github.io/phase-space-invaders/?lang=cs
- 🇬🇧 **English**: https://karelberka.github.io/phase-space-invaders/?lang=en
- 🇩🇪 **Deutsch**: https://karelberka.github.io/phase-space-invaders/?lang=de
- 🇫🇷 **Français**: https://karelberka.github.io/phase-space-invaders/?lang=fr

You can also deep-link a specific process (`&level=1..55`), **Random System mode** (`&level=random`), **Blind / Fog-of-War Random mode** (`&level=blind`), or Sandbox mode (`&mode=sandbox`), e.g.:
`https://karelberka.github.io/phase-space-invaders/?lang=en&level=blind`

## 55 Molecular Processes (50 Curated + 5 Secret Fog-of-War) + Random & Blind Modes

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
15. **Peptide Bond Isomerization (Proline $\omega$)** — Partial $\text{C–N}$ double-bond rotation (*cis* $\leftrightarrow$ *trans*)
16. **Electrophilic Aromatic Substitution ($\text{S}_\text{E}\text{Ar}$)** — Benzene + $\text{Cl}^+$ $\to$ Wheland $\sigma$-complex $\to$ Chlorobenzene
17. **Enzyme Catalysis (Serine Protease)** — Oxyanion-stabilized tetrahedral $sp^3$ intermediate
18. **Disulfide Bridge Cleavage ($\text{R–S–S–R} \leftrightarrow 2\,\text{R–SH}$)** — Covalent $\text{S–S}$ bond cleavage
19. **$\text{K}^+$ Ion Channel Selectivity Filter** — Periodic 4-well hopping landscape ($\text{S1} \leftrightarrow \text{S2} \leftrightarrow \text{S3} \leftrightarrow \text{S4}$)
20. **DNA Base-Pair Opening (Base Flipping)** — Watson–Crick (3 H-bonds) $\to$ Wobble intermediate $\to$ Flipped base in solvent
21. **ATP Hydrolysis ($\text{ATP} + \text{H}_2\text{O} \to \text{ADP} + \text{P}_i$)** — Exothermic phosphoanhydride $\text{P–O–P}$ cleavage
22. **Aldol Addition** — New $\text{C–C}$ covalent bond formation (enolate + aldehyde)
23. **Cope [3,3]-Sigmatropic Rearrangement** — Symmetric pericyclic 6-membered aromatic $\text{TS}^\ddagger$
24. **Heme $\text{O}_2$ Binding (Myoglobin $\text{Fe}^{2+}$)** — Domed deoxy-heme $\leftrightarrow$ planar oxy-heme
25. **Benzene $\pi$–$\pi$ Stacking** — Parallel sandwich $\leftrightarrow$ T-shaped minimum $\leftrightarrow$ dissociated
26. **Marcus Electron Transfer ($\text{Fe}^{2+}/\text{Fe}^{3+}$)** — Avoided crossing of two Marcus parabolas & shell reorganization
27. **Epoxide Ring Opening (Oxirane)** — Massive exothermic payoff from 3-membered ring strain release
28. **Host–Guest Complexation (18-Crown-6 + $\text{K}^+$)** — Supramolecular capture in a 6-oxygen coordination cage
29. **Crystal Nucleation (Gas $\to$ Critical Nucleus $\to$ Crystal)** — Classical nucleation barrier
30. **Allosteric Protein Switch ($\text{T} \leftrightarrow \text{R}$)** — 5-well allosteric landscape
31. **Unimolecular E1 Elimination ($t$-BuCl)** — $t$-BuCl $\to$ planar $t$-$\text{Bu}^+$ carbocation $\to$ isobutene + HCl
32. **Michael 1,4-Conjugate Addition** — Enolate + $\alpha,\beta$-unsaturated ketone $\to$ 1,5-dicarbonyl
33. **Wittig Olefination (Oxaphosphetane)** — Phosphorus ylide + aldehyde $\to$ 4-membered ring $\to$ alkene + $\text{Ph}_3\text{P=O}$
34. **Grignard Addition ($\text{CH}_3\text{MgBr} + \text{C=O}$)** — $\text{Mg}^{2+}$-coordinated nucleophilic methyl addition
35. **Fischer Esterification ($\text{RCOOH} + \text{ROH}$)** — Symmetric 3-well equilibrium via tetrahedral $sp^3$ intermediate
36. **Claisen [3,3]-Sigmatropic Rearrangement** — Allyl vinyl ether $\to$ chair $\text{TS}^\ddagger$ $\to$ $\gamma,\delta$-unsaturated carbonyl
37. **Electrocyclization (1,3,5-Hexatriene)** — Woodward–Hoffmann 6 $\pi$-electron disrotatory ring closure
38. **Curtius Rearrangement (Acyl Azide $\to$ Isocyanate)** — Exergonic $\text{N}_2$ departure driving alkyl migration
39. **Radical Chlorination of Methane ($\text{Cl}\cdot + \text{CH}_4$)** — Linear H-abstraction $\text{TS}^\ddagger$ to planar $\cdot\text{CH}_3$
40. **Alkene Ozonolysis (Criegee Mechanism)** — 3-well alkene + $\text{O}_3$ $\to$ molozonide $\to$ final ozonide
41. **Urea Hydrolysis (Urease)** — Enzymatic 3-well cleavage to carbamate $\to$ $2\,\text{NH}_3 + \text{CO}_2$
42. **PLP Transamination (Schiff Base)** — Aldimine $\leftrightarrow$ resonance-stabilized quinonoid $\leftrightarrow$ ketimine
43. **Carbonic Anhydrase ($\text{Zn}^{2+}\text{–OH}^- + \text{CO}_2$)** — Metalloenzyme bending linear $\text{CO}_2$ into bicarbonate
44. **Grotthuss Proton Wire ($3\times\text{H}_2\text{O}$)** — Ultrafast 3-well proton relay along hydrogen bonds
45. **Ion Hydration Shell Exchange ($\text{K}^+$)** — Associative water ligand exchange around $[\text{K}(\text{H}_2\text{O})_4]^+$
46. **$\alpha$-Helix–Coil Zipping** — Cooperative 4-well hydrogen-bond zipping
47. **RNA Hairpin Stem-Loop Folding** — Rugged 4-well landscape with kinetic mispairing traps
48. **Adatom Surface Diffusion on $\text{Pt}(111)$** — Periodic 5-well crystal lattice hopping
49. **Catalytic $\text{CO}$ Oxidation on Platinum** — Langmuir–Hinshelwood $\text{CO}^* + \text{O}^* \to \text{CO}_2(\text{g})$
50. **Molecular Motor (5-State Ratchet)** — Level 50 Master 5-well asymmetric Brownian enzyme cascade
51. **🔒 Secret System #1** *(Fog of War)* — Unknown free-energy landscape $V(q)$ & hidden phase space; identity revealed upon 100% sampling!
52. **🔒 Secret System #2** *(Fog of War)* — Hidden multi-well landscape; progressively uncovered by walkers & hot replica
53. **🔒 Secret System #3** *(Fog of War)* — Hidden symmetric barrier; discover the mirror basin through metadynamics
54. **🔒 Secret System #4** *(Fog of War)* — Hidden deep cryptic pocket behind an unexpected barrier
55. **🔒 Secret System #5** *(Fog of War Master)* — Rugged 4-well unknown landscape; full Fog-of-War challenge
- **🎲 Random System (`?level=random`)** — Procedurally generates a fresh 2–5 well free-energy landscape with 1–2 barriers and a randomized 3D CPK molecular cluster
- **🕵️ Blind Random System (`?level=blind`)** — Procedural Random System with **Free-Energy Fog of War**: $V(q)$, phase-space contours, and distant target states start hidden and reveal themselves only where your walkers explore!

## Features

- **3D-shaded CPK molecular graphics** rendered on HTML5 Canvas with zero external dependencies
- **Live free-energy landscape $V(q)$ + Metadynamics bias** and real-time molecular conformation preview
- **Realistic MD failure modes**: `LINCS WARNING`, `Energy Drift`, `Steered MD Bond Rupture`, `Thermal Runaway`, and `Steric Clash` explosions
- **GROMACS & Gaussian-style termination quotes** at the end of every run
- **Multilingual UI (`CS` / `EN` / `DE` / `FR`)** with one-click shareable language URLs and Light/Dark theme toggle

## Acknowledgements

- This work was supported in part by complimentary access to [Google Antigravity](https://antigravity.google/) and Gemini 4 Argon, Carbon, Neon and Hydrogen to accelerate scientific workflows.
- Inspired by the **[Phase Space Invaders (ψ)](https://phasespaceinvaders.buzzsprout.com/)** podcast by Miłosz Wieczór.

## License

MIT
