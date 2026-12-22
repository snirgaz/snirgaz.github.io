---
layout: archive
#title: "Research"
permalink: /portfolio/
author_profile: true
---

{% include base_path %}

## Higgs-confinement multicriticality in Ising gauge theories
![](/images/cks_algo.jpg){: style="width: 350px; float: right; border: 10px"}
Ising (Z<sub>2</sub>) gauge theories coupled to matter fields are the simplest setting in which confinement, Higgs condensation and topological order compete. Along the self-dual line of the Fradkin-Shenker phase diagram, the Higgs and confinement transitions merge at a multicritical point whose universality class has been the subject of an ongoing debate.

Numerically, progress has been limited by severe critical slowing down of local Monte Carlo updates. We have recently put forward a cluster kernel sampling (CKS) algorithm, which recasts the stochastic sampling as a linear algebra problem of computing a matrix kernel in a joint cluster-manifold representation. The dynamical exponent drops from z≈2.48 to z≈0.67, allowing us to simulate lattices of up to L=192 sites per side and to obtain precise estimates of the correlation length exponent and of the scaling dimension of the duality-breaking order parameter. The method also gives reliable access to the Fredenhagen-Marcu order parameter, which is notoriously hard to compute with local updates [O. Paz and S. Gazit, arXiv:2612.02605 (2026)]. In parallel, we use machine learning to identify the operator content of such critical points and to construct improved lattice operators with enhanced overlap with the primary fields of the underlying conformal field theory [L. Oppenheim et al. Phys. Rev. Research (2024); arXiv:2605.28929 (2026)].

In the quantum setting, we studied an "odd" variant of the toric code in a tilted field, in which a uniform background of static e and m charges frustrates the lattice gauge theory. Using large-scale tensor network and exact diagonalization methods we uncovered an exotic multicritical point along the self-dual line, at which confinement, Higgs condensation, translational symmetry breaking and spontaneous breaking of the electric-magnetic duality all set in simultaneously, together with confinement- and Higgs-induced valence bond solids [U. Borla et al. Phys. Rev. B (2026)].

___

## Channel symmetry breaking in multichannel Kondo lattices
![](/images/kondo_2ch.jpg){: style="width: 350px; float: right; border: 10px"}
In the two-channel Kondo lattice, localized moments are screened by two bands of itinerant electrons. The resulting frustration between the channels is a candidate mechanism for non-Fermi liquid behavior and hidden order in several heavy-fermion compounds.

We carried out large-scale, sign-problem-free determinant quantum Monte Carlo simulations of the SU(N)-symmetric two-channel Kondo lattice on the square lattice and mapped out its ground state phase diagram. At weak Kondo coupling, the localized moments order antiferromagnetically. Remarkably, for N ≥ 6 a strong Kondo coupling spontaneously breaks the channel symmetry, forming a stripe pattern in which the Kondo hybridization alternates between the two channels. A complementary large-N analysis identifies the striped hybridization as the energetically preferred state, and the accompanying spatial symmetry breaking reconstructs the Fermi surface anisotropically [E. Y. Cohen et al. Phys. Rev. Lett. (2026)].

___

## Strongly correlated dipolar excitons
![](/images/dipolar_excitons.jpg){: style="width: 350px; float: right; border: 10px"}
Dipolar (interlayer) excitons in semiconductor heterostructures are long-lived bosonic quasiparticles with strong, tunable dipolar interactions, which makes them a promising solid-state platform for correlated quantum phases. Using path-integral quantum Monte Carlo simulations, we study their collective behavior in experimentally relevant settings.

In trilayer transition-metal dichalcogenide heterostructures, charge tunneling between the outer layers makes the exciton dipole orientation fluctuate. We found a rich phase diagram that includes a quadrupolar superfluid, an exciton droplet stabilized by the attraction between antiparallel dipoles, a partially fragmented condensate and a staggered dipolar crystal [M. Zimmerman et al. Phys. Rev. B (2026)]. In bilayers of antiparallel dipoles, we predicted trimer superfluidity of three-exciton bound states [P. P. Belgaonkar et al. Phys. Rev. B (2026)]. Most recently, we showed that correlations in a two-dimensional dipolar fluid lead to an emergent universality, which allowed us to establish a quantitatively validated analytical description of its chemical potential and to provide calibration curves for extracting exciton densities from measured energy shifts [Y. Mazuz-Harpaz et al. arXiv:2611.33289 (2026)].

___

## Monitored quantum circuits and quantum error correction
![](/images/mipt_temporal.jpg){: style="width: 350px; float: right; border: 10px"}
Quantum circuits that combine unitary gates with measurements display measurement-induced phase transitions in their entanglement structure. We study how such transitions respond to randomness. When the measurement rate fluctuates in time, while remaining spatially uniform, the volume-law phase is destabilized and the critical point shows "ultrafast" dynamics, a spacetime-rotated analog of an infinite-randomness critical point. Information spreads quickly despite the locality of the circuit because of measurement-induced quantum teleportation, and temporal Griffiths phases appear on both sides of the transition [G. Shkolnik et al. Phys. Rev. B (2025)].

On the hardware side, we constructed a microscopic noise model for multi-qubit gates in trapped-ion architectures with all-to-all connectivity and used it to assess the scalability of surface-code quantum error correction with realistic error rates [O. Grossman et al. arXiv:2605.28536 (2026)].

___

## Emergent Coulomb interactions and BKT deconfinement
Naive energy-entropy arguments suggest that charges with interactions longer ranged than Coulomb remain confined at all temperatures. Using large-scale Monte Carlo simulations of two-dimensional "super-Coulombic" plasmas, we instead found a charge confinement-deconfinement transition in the Berezinskii-Kosterlitz-Thouless universality class. Using a new test-charge-based method for extracting effective interactions, we showed that dielectric screening generates an emergent Coulomb potential at long distances, which explains the BKT transition and holds across generic interactions and densities [A. De et al. Phys. Rev. E (2025)].
