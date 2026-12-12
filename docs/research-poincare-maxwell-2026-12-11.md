# Poincaré homology sphere and null Maxwell fields
**Research intake — 2026-12-11.** Agent-assisted transcription and mathematical scope audit. Not a novelty claim, particle identification, experimental validation, or Lean-certified theorem.

## Source provenance
Two user-supplied images in the 2026-12-11 discussion:
- "The Intrinsic Geometry of Electromagnetism Is the Poincaré Homology Sphere", screenshot PNG, SHA-256 2eb6caffc3717274540573174d18503d6980be7775d638fc991bd39e91e81a6b.
- "The Number Theoretic to Electromagnetic Examination Table", JPEG, SHA-256 f708a6150368dcb94ff8ca65fdea5edec3dba3765f7b7a61fdf31dcb6a0cb981.
The original images are not embedded in this commit. The second image is insufficiently resolved for a reliable row-by-row transcription; preserve its stated intent (integer structure, geometric/field scales, nearest PDG central masses and quantum numbers), not invented cells. Authorship and publication status are unverified.

## Source construction (reconstructed notation)
For integer n >= 2, let E_* = 120 m_e c^2/(alpha pi^2), E_n = E_* n/(n-1), and take the norm shell {lambda in C^2 : lambda^dagger lambda = 2 E_n}. The supplied source interprets lambda as a massless spinor with P = lambda lambda^dagger. The binary icosahedral group I* of order 120 acts freely on the left. Put R = 2 hbar c/E_n, g_n = R^2/(2 E_n) g_shell and ds^2 = -c^2 dt^2 + g_n. Then M = S^3/I* = Sigma(2,3,5), pi_1(M) = I*, and H_*(M;Z) = H_*(S^3;Z). The metric has V = 2 pi^2 R^3/120, scalar curvature 6/R^2, and 2 R^3/V = 120/pi^2. Thus E_* = (m_e c^2/alpha)(2 R^3/V).

With quaternionic units e_1=i, e_2=j, e_3=k, define X_a(lambda)=lambda e_a/R. The oriented orthonormal frame descends under left multiplication. Let A^2=E_n/(epsilon_0 V), omega=2c/R=E_n/hbar, tau=omega t. Set
    E = A(cos(tau) X_1 + sin(tau) X_2)
    c B = A(sin(tau) X_1 - cos(tau) X_2).
The proposed conclusion is a smooth nowhere-zero null vacuum Maxwell field with total energy E_n and Poynting flow along closed Seifert fibers.

## Scope-corrected theorem and derivation (analytic, not kernel-checked)
On the static product R_t x (S^3_R/Gamma), for ANY finite subgroup Gamma of unit quaternions acting by left multiplication, and arbitrary R>0, A>0, the same fields solve source-free Maxwell. Let theta^a be the dual coframe. The bracket [X_a,X_b]=(2/R) epsilon_abc X_c gives d theta^1=-(2/R)theta^2 wedge theta^3 and its cyclic partners. With the stated orientation, curl X_a=-(2/R) X_a and div X_a=0 (d star theta^a=0). Write F=cB. Then curl E=-(2/R) E, curl F=-(2/R) F; d_t E=-omega F and d_t F=omega E. Consequently d_t E=c curl F and d_t F=-c curl E; both divergences vanish.

Pointwise E dot B=0, |E|=c|B|=A. Energy density u=epsilon_0 A^2 is constant, total U=epsilon_0 A^2 V, and S=epsilon_0 c^2 E cross B=-cu X_3. This is an exact test-field result on a prescribed ultrastatic background, not a solution of the coupled Einstein-Maxwell system. The unit-speed X_3 orbit lifts to lambda exp(k s/R); on I* the central element -1 identifies s=pi R with s=0, so the projected orbit closes with positive minimal length <=pi R (exceptional fibers may be shorter). It is the negative orbit direction that carries energy. For the trivial group the period is 2 pi R.

## Selection and non-selection
- Maxwell alone does NOT select I*: Gamma={1}, cyclic subgroups, and other finite subgroups also admit the same fields. This is an explicit counterexample to uniqueness from Maxwell compatibility.
- With the additional independent requirement of a nontrivial spherical space form of the displayed left-action type that is an integral homology sphere, H_1 = Gamma_ab must vanish. The standard finite-subgroup classification of SU(2) (cyclic, binary dihedral, binary tetrahedral, octahedral, icosahedral) then selects I* among nontrivial groups. This is a conditional topology selection, not a physical derivation of that extra requirement. The classification and abelianization step should be cited and independently checked before claiming a formal proof.
- The energy scale is imposed through R and A. At fixed R the continuous amplitude allows arbitrary positive U. E_n=hbar omega follows from the chosen radius; classical Maxwell does not impose this quantization or the n/(n-1) rule.
- The compact boundaryless source-free system has zero electric charge (Gauss law); identifying a charged proton/electron requires a different charge mechanism. The model has not derived half-integer spin, particle rest mass, confinement in external spacetime, gravity/backreaction, or lifetimes.

## Reproducible arithmetic check
Use m_e c^2=0.51099895 MeV and alpha^-1=137.035999177 as explicitly fixed approximate numerical inputs, not fitted constants. Python 3:
    import math
    k = 120 * 0.51099895 * 137.035999177 / math.pi**2
    assert abs(k - 851.4049663500452) < 1e-9
    assert abs(k*11/10 - 936.5454629850498) < 1e-9
    values = [k*n/(n-1) for n in range(2,61)]
    assert all(a>b>k for a,b in zip(values,values[1:]))
    print(k, k*11/10)
The spectrum decreases strictly, E_n-E_*=E_*/(n-1), E_n-E_(n+1)=E_*/(n(n-1)); its accumulation point is E_* and all values lie in (E_*,2E_*]. The n=11 prediction is about 936.545 MeV, not an identification with either nucleon. Any mass outside that interval cannot match this unmodified rule. Numerical coincidence is not evidence of a physical particle model without a prespecified mapping, uncertainty model and controls.

## Next evidence gates
1. Obtain original theorem and machine-readable examination table, including all mass sources, matching rules, multiplicities and units. No table rows have been certified.
2. Freeze the rule before looking at held-out particle data; specify selection, matching tolerance, treatment of unstable states and quantum numbers, compare against a smooth-spectrum/nearest-neighbor null and correct for multiple comparisons. PDG data portal: https://pdg.lbl.gov/ ; constants reference: https://physics.nist.gov/cuu/Constants/ .
3. Formalize the coframe/curl identities, Maxwell equivalence, energy integral and quotient descent separately. Then prove the topology selection conditional on integral homology and nontriviality, with explicit classification provenance.
4. Seek an independently motivated integer quantization law, particle observables and a self-consistent physical model. Record negative results as first-class evidence.
5. Keep proof status separate from model correspondence. Do not promote this intake to solved conjecture or experimentally established physics.

Verification in this intake: algebraic sign and dimensional consistency reviewed by the same agent; numerical values independently recalculable using the snippet. Independent reviewer, external literature comparison, repository CI and Lean kernel certification are not established.
