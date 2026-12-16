# Many-Body Localization and Quantum Thermalization (ETH-MBL): Ergodicity Breaking, the Eigenstate Thermalization Hypothesis and the Non-Thermalizing Interacting Disordered Quantum System

- **Date**: 2026-12-16 21:07 (Asia/Shanghai)
- **Field**: Physics (quantum statistical mechanics; quantum thermalization; ergodicity; disordered interacting many-body systems; cold-atom quantum simulation)
- **Status**: Open - formal statement, NOT proved
- **License**: Apache-2.0

> This repository is a research archive for a Nobel Prize-in-potential candidate topic for the year. It is not a prize prediction and does not claim original research. See the Honesty Boundary section at the end.

## 1. Research Background

Classical statistical physics grounds the relaxation of an isolated many-body system toward thermal equilibrium in ergodicity: the system explores phase space exhaustively, local degrees of freedom entangle fully with the rest of the system, and slow observables relax through an effectively classical hydrodynamic evolution, from which local thermodynamic equilibrium emerges. In quantum mechanics an isolated system evolves linearly with a discrete spectrum, and there is no dynamical chaos in the classical sense. Why then does a quantum many-body system thermalize, and under what conditions does it fail to thermalize, are long-standing foundational questions in quantum statistical physics.

The Eigenstate Thermalization Hypothesis (ETH) gives the quantum version of thermalization: in a thermalizing ergodic system, a single many-body eigenstate already yields the microcanonical statistical average, and the expectation values of local observables on different eigenstates within an energy window agree with one another. Against ETH, Many-Body Localization (MBL) describes a class of interacting quantum systems constrained by strong disorder: even with interactions present, the system does not thermalize and retains long-lived memory of its initial state, showing nonergodic time evolution. MBL is thus one of the few known robust mechanisms that avoids thermalization in a closed system.

## 2. Milestone Contributions (verified, with attribution boundaries)

1. **ETH and the mechanism of thermalization in isolated systems (1991/1994/2008)**: Deutsch (1991, Phys. Rev. A 43:2046) and Srednicki (1994, Phys. Rev. E 50:888-901) proposed the eigenstate thermalization hypothesis; Rigol, Dunjko and Olshanii published *Thermalization and its mechanism for generic isolated quantum systems* in *Nature* (Nature 452(7189):854-858, DOI 10.1038/nature06838), numerically demonstrating that a generic isolated quantum many-body system relaxes to a thermal state described by standard statistical mechanics, and that thermalization occurs at the level of individual eigenstates, with one many-body eigenstate sufficient to compute thermal averages.
2. **Theory of many-body localization in interacting systems (2005/2006/2007)**: Gornyi, Mirlin and Polyakov (2005, Phys. Rev. Lett. 95:206603) and Basko, Aleiner and Altshuler (2006, Annals of Physics 321:1126-1205, DOI 10.1016/j.aop.2005.11.014) argued independently that in a disordered system whose single-particle states are already localized, localization remains stable in high-energy many-body states after moderate interactions are added; below a critical temperature the conductance vanishes and the system cannot establish thermal equilibrium through electron-electron interactions alone. Oganesyan and Huse (2007, Phys. Rev. B 75:155116) characterized this transition through localization of interacting fermions at high temperature.
3. **Emergent quasi-local integrals of motion (l-bit / LIOM) phenomenology (2013/2014)**: Serbyn, Papic and Abanin (2013, Phys. Rev. Lett. 111:120601) and Huse, Nandkishore, Serbyn and Papic (2014, Phys. Rev. B 90:174202) proposed that the MBL phase is characterized by an extensive set of quasi-local integrals of motion (LIOMs, or l-bits); interactions are constrained between these degrees of freedom, explaining why the system fails to thermalize, why the entanglement entropy grows logarithmically, and why local observables relax to non-thermal values set by the initial state.
4. **Cold-atom observation of one-dimensional MBL (2015, Science)**: Schreiber, Hodgman, Bordia, Luschen, Fischer, Vosk, Altman, Schneider and Bloch published *Observation of many-body localization of interacting fermions in a quasirandom optical lattice* in *Science* (Science 349(6250):842-845, DOI 10.1126/science.aaa7432; arXiv:1501.05661). The experiment was carried out at Ludwig-Maximilians-Universitat Munchen and the Max Planck Institute of Quantum Optics in Garching. A charge-density-wave initial state was prepared in a one-dimensional quasi-random optical lattice, with the imbalance between even- and odd-site occupancy as the order parameter: under weak disorder the system is ergodic and thermalizing and the initial order is erased, whereas above a critical disorder strength the initial order persists substantially, mapping the boundary between the ergodic and nonergodic MBL phases.
5. **Systematic reviews and theoretical integration (2015/2019)**: Nandkishore and Huse (2015, Annu. Rev. Condens. Matter Phys. 6:15-38, DOI 10.1146/annurev-conmatphys-031214-014726) reviewed thermalization, ETH and the MBL phenomenology in isolated quantum systems; Abanin, Altman, Bloch and Serbyn (2019, Rev. Mod. Phys. 91:021001) integrated MBL, thermalization and entanglement structure in a Colloquium, covering LIOMs, logarithmic entanglement growth, localization-protected order and the MBL-ergodic transition.

**Key figures (verified)**:
- **Boris L. Altshuler**, **Igor L. Aleiner** and **David A. Huse** received the 2022 American Physical Society Lars Onsager Prize for foundational work on many-body localization, the associated phase transition, and its implications for thermalization and ergodicity. Aleiner is a professor at Columbia University (later also affiliated with Google Quantum AI); Huse is a professor of theoretical condensed-matter physics at Princeton University.
- **Ehud Altman**: professor at the Department of Condensed Matter Physics, Weizmann Institute of Science, Israel (later affiliated with UC Berkeley), a central theorist in MBL theory and cold-atom experiments.
- **Immanuel Bloch**: professor at Ludwig-Maximilians-Universitat Munchen and the Max Planck Institute of Quantum Optics, a leading figure in cold-atom quantum simulation and optical-lattice experiments, and a corresponding author of the 2015 MBL experiment.
- **Marcos Rigol**: professor at Pennsylvania State University, a leading figure in numerical studies of ETH and thermalization in isolated systems.

**Attribution and boundary with already awarded work**: This archive records the MBL and quantum thermalization research direction; it does not claim that any scholar has won a Nobel Prize. A check of the official NobelPrize.org physics list shows that the scholars above are not yet listed; this direction has not received the Nobel Prize in Physics. Adjacent already-awarded directions to avoid (recent physics laureates): 2026 Francis Halzen (IceCube Neutrino Observatory and high-energy neutrinos of astrophysical origin), 2025 John Clarke, Michel H. Devoret and John M. Martinis (macroscopic quantum tunnelling and energy quantisation in an electric circuit), 2024 John J. Hopfield and Geoffrey Hinton (foundational discoveries and inventions that enable machine learning with artificial neural networks), 2023 Pierre Agostini, Ferenc Krausz and Anne L'Huillier (experimental methods that generate attosecond pulses of light for the study of electron dynamics in matter), 2022 Alain Aspect, John Clauser and Anton Zeilinger (entangled-photon experiments and tests of Bell inequalities). This entry is distinguished from previously recorded physics topics: other entries focus on topological states, quantum computing and quantum simulation, gravity and cosmology, precision measurement, and condensed-matter transport, whereas the present topic centres on the foundational statistical-physics question of quantum thermalization and ergodicity breaking, with ETH and MBL as the contrasting pair and their experimental observation. Note that the previously recorded entry on Bose/Fermi Hubbard-model quantum simulation and quantum-gas microscopy in optical lattices centres on strongly correlated quantum simulation; it differs from the present thermalization-ergodicity theme and overlaps only in the cold-atom experimental platform.

## 3. Open Proposition (NOT proved)

The `Topic.lean` file places only the placeholder proposition `candidateStatement : Prop := True`, closed with `sorry` as an open goal. The MBL/ETH problem involves formalisable spectral, eigenstate and entanglement-structure questions, but this repository has not built the corresponding models or proofs in Lean/Mathlib. Open questions include: under what disorder strength, interaction and dimension do many-body states remain stably localized and fail to thermalize; in which models ETH is strictly satisfied and in which it is violated; whether the LIOM description and logarithmic entanglement growth of the MBL phase can be characterized rigorously in larger systems and higher dimensions; and how experiments distinguish very slow relaxation from a genuinely nonergodic stationary state.

Note: the `Topic.lean` in this repository is a placeholder stub retained only for consistency with this repository series. The `sorry` marks a no-proof-object state, not a mathematical proof left unfinished. Model parameters, dimension, disorder type and numerical results follow the original papers and reviews; this archive does not invent unverified system sizes, transition thresholds or measurement precision.

## 4. Expected Contribution

- Trace the origins, core concepts (ergodicity, eigenstate thermalization, LIOMs, entanglement growth, nonergodic phase) and milestone literature of the ETH and MBL route as a verifiable factual base for evaluating a physics-prize candidate.
- Record its application directions: the thermalization boundary of closed quantum systems, quantum-information protection and localization-protected order, the thermodynamic stability of non-equilibrium phases such as driven systems and time crystals, and thermalization platforms based on synthetic quantum systems such as cold atoms, trapped ions and superconducting qubits.
- Offer a structured reference for comparing other statistical-physics, condensed-matter and quantum-information candidates and their theoretical arguments and experimental evidence.

## 5. Limitations and Risks

- Physics prizes are subjective and uncertain; regional balance, historical timing, committee preference and issue prominence can all affect the outcome, and this archive does not predict the result.
- The stability of MBL in two and higher dimensions, at finite temperature and in open systems remains an active debate; some early small-system numerical evidence has been questioned at larger sizes, and conclusions depend on the model, disorder type and observable chosen.
- Thermalization and ergodicity criteria depend on whether the system is truly isolated, on residual environmental coupling and on the measurement definition; observable signatures are not fully equivalent across experimental platforms.
- Summaries of its methods, contributions and scope are organised from public papers and reviews and do not constitute an original statistical-physics conclusion.
- This topic does not predict the Nobel Prize in Physics and does not represent original research.
- Being viewed as a potential laureate reflects a selection judgment based on public influence, historical standing and disciplinary reputation; the scholars above have not yet received the Nobel Prize in Physics, and this archive is not a prize prediction.

## 6. References

1. Schreiber, M., Hodgman, S. S., Bordia, P., Luschen, H. P., Fischer, M. H., Vosk, R., Altman, E., Schneider, U., & Bloch, I. (2015). *Observation of many-body localization of interacting fermions in a quasirandom optical lattice*. Science 349(6250):842-845. DOI: 10.1126/science.aaa7432: https://www.science.org/doi/10.1126/science.aaa7432 (arXiv mirror: https://arxiv.org/html/1501.05661v1 )
2. Rigol, M., Dunjko, V., & Olshanii, M. (2008). *Thermalization and its mechanism for generic isolated quantum systems*. Nature 452(7189):854-858. DOI: 10.1038/nature06838: https://www.nature.com/articles/nature06838
3. Basko, D. M., Aleiner, I. L., & Altshuler, B. L. (2006). *Metal-insulator transition in a weakly interacting many-electron system with localized single-particle states*. Annals of Physics 321:1126-1205. DOI: 10.1016/j.aop.2005.11.014 (arXiv mirror: https://arxiv.org/pdf/cond-mat/0506617.pdf )
4. Nandkishore, R., & Huse, D. A. (2015). *Many-body localization and thermalization in quantum statistical mechanics*. Annual Review of Condensed Matter Physics 6:15-38. DOI: 10.1146/annurev-conmatphys-031214-014726: https://inspirehep.net/literature/1288518
5. Abanin, D. A., Altman, E., Bloch, I., & Serbyn, M. (2019). *Colloquium: Many-body localization, thermalization, and entanglement*. Reviews of Modern Physics 91:021001: https://research-explorer.ista.ac.at/download/6477/6478/RevModPhys.91.021001.pdf (arXiv: https://arxiv.org/pdf/1804.11065 )
6. NobelPrize.org - all Nobel Prizes in Physics (avoidance check of recent laureates; the MBL/ETH scholars above are not listed): https://www.nobelprize.org/prizes/lists/all-nobel-prizes-in-physics/all/

## 7. Repository Structure

```
doubao-nobel-many-body-localization-eth-skill/
├── README.md          # Chinese summary (this file's counterpart)
├── README.en.md       # English summary, section-by-section aligned with the Chinese README
├── Topic.lean         # Lean 4 open proposition placeholder (namespace NobelDaily; sorry, not proved)
├── lakefile.toml      # Lake config; defaultTargets and lean_lib named NobelDaily
├── lean-toolchain     # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # Ignore /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md       # 0.1.0 initial entry, bilingual
```

## 8. Honesty Boundary

- Being viewed as a potential laureate is a selection judgment based on public visibility and influence; it **is not a prize prediction and does not claim original research**. The central scholars of this direction have not yet received a Nobel Prize in Physics, nominations are confidential, and no publicly verifiable formal nomination exists.
- The cloud runtime has no Lean toolchain or Mathlib cache; `lake build` is not guaranteed. The `sorry` in `Topic.lean` does not mean a completed proof, `candidateStatement : Prop := True` is only a placeholder, and this repository has not implemented the spectral, eigenstate and entanglement models in Lean.
- This archive records public papers, reviews and institutional material objectively and does not take a position on any individual, institution or prize.

## License

Apache-2.0 License.
