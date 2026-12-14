This repository contains the source of the **Fermionic Matter Presentation Note** of the Cosmochrony programme
*The Fermionic Matter Sub-Programme (Presentation Note 6)*.

This note is the synthesis paper of the **fermionic matter sub-programme**.
It states what the fermionic sector requires when fermions are sought in the admissible Weil fibre rather than added to
the Cosmochrony framework as external fields.
On a supplied Heisenberg carrier, given a real metaplectic model and a supplied doublet, the algebra is proved and needs
no metric; its Lorentz reading and its electroweak reading are two distinct hypotheses, supplied by no source.
The carrier is supplied rather than selected by the admissibility axioms, and every result below inherits that
condition.

## Status

Working paper, v3.4. DOI: [10.5281/zenodo.20562665](https://doi.org/10.5281/zenodo.20562665)

Version 3.3 was deposited on 2026-10-27 as [Zenodo record 23678669](https://zenodo.org/record/23678669);
version 3.3.1 is a targeted coherence correction (O31 cascade).
Version 3.4 corrects one false citation and one overstated claim, and completes the non-commutation
hypotheses (see below).

## Central Question

> The bosonic spectral stratification (gravity at $a_2$, Yang–Mills at $a_4$) supplies, from the admissible spectral
> functional, a gauge–gravity architecture for a supplied compact structure group; it does not derive the bosonic
> sector of the Standard Model, whose group is supplied.
> Do fermions, chirality, hypercharge, and three generations also arise as forced consequences of the admissible Weil
> fibre, or must they be introduced as additional postulates?

The sub-programme answers: **stratified, and conditional**.
On a supplied Heisenberg carrier and supplied model data, the algebra
$\mathrm{mp}(2,\mathbb{R})_\mathbb{C} \simeq \mathfrak{sl}_2(\mathbb{C})$, $\mathrm{Sym}^2 = $ adjoint, $\wedge^2 = $
determinant line, is proved.
The Lorentz reading is the hypothesis [H-Spin] (a Lorentzian spin solder); the electroweak reading, including the $V-A$
structure, is the distinct hypothesis [H-Weak] (a rank-two weak factor $E_{\mathrm{weak}}$ with structure group
$\mathrm{U}(2)$).
Lorentz chirality (left-admissibility of $E_\Pi$) and the weak chiral selection are different statements, and the second
is not derived from the first.
The rigidity of the hypercharge weights carries in addition a supplied three-dimensional colour module; selecting the
Standard Model pattern among them carries, beyond that module, the minimal integral normalisation of the determinant
line $L_Y = \wedge^2(E_{\mathrm{weak}})$, holds only up to an overall sign, rescaling and the exchange of $u_R$ and
$d_R$, and rests on a connection Q14 leaves open.
The generation factor carries a supplied rank-three carrier.

## Structural Chain

Read on the supplied Heisenberg carrier, not derived from the axioms: the admissibility axioms give irreducibility
only under a representation-theoretic dictionary and an additional sector reading of A3, not derived, and
non-commutation only when, in addition, the fibre has dimension greater than one and a conjugate pair generates
the acting group; they neither make the commutator central nor select a finite Heisenberg group (an explicit
$\mathfrak{S}_3$ countermodel satisfies the extracted carrier contract).

$$
F_n \overset{\mathrm{model}}{\simeq} \mathcal{H}_c \overset{\text{model}}{\rightsquigarrow} \mathrm{Mp}(2,\mathbb{R}) \Rightarrow
\mathrm{mp}(2,\mathbb{R})_\mathbb{C} \simeq \mathfrak{sl}_2(\mathbb{C}) \overset{[\text{H-Spin}]}{\rightsquigarrow}
\mathrm{Spin}(3,1) \simeq \mathrm{SL}(2,\mathbb{C}) \Rightarrow \mathcal{S}_\Pi.
$$

The arrow marked [H-Spin] is not an implication. Then:

- $\mathrm{Sym}^2(S_L) \simeq \mathrm{ad}(P_\Pi)$ and $\wedge^2(S_L)$ trivial -- the Lorentz sector, under [H-Spin].
- $\mathrm{Sym}^2(E_{\mathrm{weak}}) \supset \mathrm{ad}_\mathbb{C}(\mathfrak{su}(2)_L)$ -- the $\mathrm{SU}(2)_L$
  sector, under [H-Weak].
- $L_Y := \wedge^2(E_{\mathrm{weak}})$ -- the $\mathrm{U}(1)_Y$ sector, under [H-Weak].
- $E_\Pi$ left-admissible -- Lorentz chirality, under [H-Spin], the Born--Infeld datum of O30; left-admissibility is the
  definition of the orientation-compatible branch (an input).
- The $V-A$ chiral structure -- the representation content of [H-Weak], not derived from left-admissibility.
- $\sigma_c(n_3) = 3 \to C^3_{\mathrm{gen}}$ -- three generations as a gauge-singlet factor,
  conditional on the supplied rank-three selection rule of O23 (Theorem 3.1 proves the
  three-dimensionality of the neutral sector of a supplied spinor carrier; carrier selection
  and observable identification are open).

## Three Structural Results (Q14)

- **Theorem A(a)** (algebra)
  - Central output: $\mathrm{Sym}^2 = \mathfrak{sl}_2(\mathbb{C})$ adjoint and $\wedge^2 = $ determinant line on the
    supplied doublet
  - Status: proved on the supplied model data, independent of any metric
- **Theorem A(b)** (Lorentz reading)
  - Central output: $\mathcal{S}_\Pi$; $\mathrm{Sym}^2(S_L) \simeq \mathrm{ad}(P_\Pi)$ and $\wedge^2(S_L)$ trivial
  - Status: conditional on [H-Spin]
- **Theorem A(c)** (electroweak reading)
  - Central output: $\mathfrak{su}(2)_L \subset \mathrm{Sym}^2(E_{\mathrm{weak}})$ and
    $L_Y = \wedge^2(E_{\mathrm{weak}})$
  - Status: conditional on [H-Weak]; $E_{\mathrm{weak}}$ is not constructed
- **Theorem B** (Lorentz chirality)
  - Central output: $P_R E_\Pi P_R = 0$
  - Status: conditional on [H-Spin], the Born--Infeld datum of O30; left-admissibility is the definition of the
    orientation-compatible branch (an input)
- **Theorem B** ($V-A$)
  - Central output: weak chiral selection
  - Status: conditional on [H-Weak]; not derived from left-admissibility
- **Theorem B** (weight rigidity)
  - Central output: $Y_R$ constrained by the anomaly-cancellation trace
    $\mathrm{Tr}_{\mathcal{S}_\Pi}(\gamma_5 Y A_\Pi(x)) = 0$
  - Status: conditional on [H-Spin], [H-Weak], a supplied three-dimensional colour module and the admissible matter
    decomposition (Q14 Prop. 4.4)
- **Theorem B** (Standard Model pattern)
  - Central output: that pattern selected among the allowed weights, up to an overall sign, rescaling and the exchange
    of $u_R$ and $d_R$; the cubic constraint vanishes on it at colour multiplicity three
  - Status: conditional on the same hypotheses and module **and** on the minimal integral normalisation of $L_Y$, whose
    connection to the pattern Q14 lists as an open direction
- **Theorem C** (3 generations)
  - Central output: $C^3_{\mathrm{gen}} \subset \ker(\mathrm{ad}_{\mathrm{SU}(2)} \oplus Y)$; gauge-singlet generation
    space
  - Status: conditional on the supplied rank-three carrier (O23), and on [H-Spin] and [H-Weak] through the bundle it
    multiplies
- **Dynamic generation lifting** (Q14 §6)
  - Central output: On model operators on a distinct supplied doublet $V_{\mathrm{gen}}$: the static degeneracy of
    $C^3_{\mathrm{gen}}$ is obstructed; admissible lifts form a 2D $J_\Pi$-odd sector; the oriented cascade generator
    carries a non-zero $J_3$ projection ($\alpha \neq 0$)
  - Status: qualitative mechanism; Q14 does not supply the reading of the model operators as restrictions of $E_\Pi^2$
    (named [H-Res] for $\mathrm{diag}(1,\tfrac12+u,\tfrac12-u)$), the level-to-generation map is not established,
    $\varepsilon = 1/10$ is a matching value; amplitude deferred to cascade normalisation
- Colour sector
  - Central output: $\mathcal{S}_\Pi \otimes V_{\mathrm{color}}$ (quark bundle)
  - Status: conditional on the same supplied colour module, [H-Spin] and [H-Weak].
    O31 is a withdrawal notice: the co-admissibility of the individual profiles (which Q14 identifies with
    $[H\text{-color}]_{\mathrm{pointwise}}$), the uniqueness of $\mathrm{SU}(3)$ and every derivation of a gauge factor
    are withdrawn

## Constituent Papers

- **Q14** -- *Toward Fermionic Matter from Projective Dirac Admissibility: Chirality and Electroweak Structure Rest on a
  Lorentzian Spin Solder and a Distinct Weak Factor*.
  The sole constituent paper of the sub-programme: the $\mathfrak{sl}_2(\mathbb{C})$ tensor algebra on supplied model
  data with its Lorentz reading [H-Spin] and its electroweak reading [H-Weak], projected Dirac operator and the
  projective endomorphism $E_\Pi$, anomaly-cancellation trace constraining the hypercharge weights, Standard Model
  pattern selection under the minimal integral normalisation of $L_Y$, three-generation factor from $\sigma_c(n_3)=3$.

## Position in the Programme

The fermionic matter sub-programme sits at the **apex of Branch III**.
It is the first paper of the Q-series that depends simultaneously on all four upstream layers:

- the admissible Weil fibre structure on the supplied carrier (Notes 1 and 5);
- the conditional Lorentzian geometry (Note 2);
- the gauge bundle for a supplied compact structure group (Note 3), which singles out no particular group;
- the conditional gauge-gravity system (Q13, summarised in Presentation Note 8).

## Scope Statement

This sub-programme addresses the **identification** of the fermionic sector: spinor bundle, chirality, hypercharge
quantum numbers, and generation factor.
The algebra of the spinor doublet is proved on the supplied model data, its Lorentz reading rests on [H-Spin] and the
weak chiral selection on [H-Weak], neither of which is supplied; the hypercharge weight rigidity and the generation
factor remain conditional on a supplied colour module and a supplied rank-three carrier respectively, and the Standard
Model hypercharge pattern carries the further minimal-integral-normalisation premise.
It does **not** derive the mass spectrum, the Yukawa couplings, or the CKM/PMNS mixing matrices.

## Open Deliverables

- **Explicit $E_\Pi$, splitting amplitude and the Yukawa sector.** For the compression remainder of the projected Dirac
  square the structural form is the Schur complement of the eliminated spinorial block, $-N^\dagger N \preceq 0$ with
  $N=(1-P)^{1/2} D\,\Pi_S^{*}$; that remainder is the projective endomorphism $E_\Pi$ of Q14 only when
  $\Pi_S D^2 \Pi_S^{*}$ is the Lichnerowicz operator, an identity that no source states, and Q14 assumes
  $E_\Pi \preceq 0$ as a hypothesis.
  The open part is the explicit Lorentzian block along the $J_\Pi$-odd modulus.
  The Schur-null and Schur-transverse loci of the locking operator form a dichotomy proved under explicit hypotheses,
  and which locus holds is open: the exact $\mathfrak{sl}_2$ opening (produced by $[E,F]=H$) is not transported to the
  locking operator without the transport hypothesis [H-Tr], supplied by no source.
  The Born-Infeld saturation margin is defined for a supplied two-form; its Lorentzian genus is not determined, the
  existence of a non-zero split is the hypothesis [H-Nd], no lock is selected between a boundary contact and an interior
  stationary point, and no amplitude mechanism is selected.
  The split value $|u|$ is dictionary-bound through the chiral-frontier normalisation $\mathcal{N}_A$.
  Under the generation-reading hypothesis [H-Gen] a $J_\Pi$-commuting locking operator gives no split, so a non-zero
  split would need a locking operator that breaks $J_\Pi$-equivariance, and no mechanism for it is derived.
  Its first-principles front is upstream and structural: the ADE case selection and the level-to-generation map, the
  projective-resolution growth $\Lambda_{\mathrm{proj}}(n)$ and the cascade exponent $\beta$ (no structural bound on
  $\beta$ is available), and the transfer constant $N_{\mathrm{casc}}$.
  The integral normalisation of $\mathcal{L}_{\mathrm{Yuk}}$ and generation mixing remain open; Q14 excludes a complex
  metaplectic phase as a source of $R_{\mathrm{mix}}$ within its metaplectic step model, where $R_{\mathrm{mix}}$ is not
  reached by the image of $\mathfrak{sl}_2(\mathbb{C})$ (Remark 6.4).
  The projection $A_\Pi^{\mathrm{odd}}$, the anti-Hermitian part of the $J_\Pi$-odd part of the $\mathfrak{sl}_2$ lift
  of the step generator, vanishes identically for all complex coefficients, because, for the internal antilinear parity
  $J_\Pi$ of the generation copy (Q14 Section 6; not the spinor-level lift of Q14 Theorem 3.7), the $J_\Pi$-odd part of
  the lift is its Hermitian part; this is a statement about $A_\Pi^{\mathrm{odd}}$ as defined in the companion PYO, a
  generator that is not the anomaly density $A_\Pi(x)$ of Q14.
  It does not determine the polar factor: the polar generator of a morphism family $Y(\gamma)=U(\gamma)P(\gamma)$
  between fixed orthonormal frames ($P>0$, real parameter) is $\Omega=U^\dagger\,dU/d\gamma$, defined by the Sylvester
  equation $\Omega P+P\Omega=U^\dagger\,dY-dY^\dagger U$.
  Singular supports ($P$ not invertible) and moving frames are not covered.
  At the identity, for $dY=L(M)$ the $\mathfrak{sl}_2$ lift, $\Omega(0)$ is the anti-Hermitian part of $L(M)$, which is
  $J_\Pi$-even and generally non-zero (internal entry $\tfrac{\sqrt2}{2}(q-\bar p)$ for $pE+qF+rH$).
  An exact real counterexample ($g=e^{tE}e^{sF}$, $t=2$, $s=1$) has a finite polar factor of $\mathrm{Sym}^2 g$ with a
  non-zero external entry $1/17$, so a vanishing infinitesimal generator does not exclude a non-zero external entry of
  the finite factor; with real data the Jarlskog invariant is zero.
  Whether a physical family of Yukawa morphisms exists, and which polar class it has, is open: the corpus supplies no
  such family.
  The external block $R_{\mathrm{mix}}$ of the Hermitian square is not reached by the image of $\mathfrak{sl}_2$ (Q14
  Remark 6.4; Q14 excludes the internal block by hypothesis only, Proposition 6.3(i)-(ii)), a different object.
  No physical exclusion of mixing is claimed.
  The operators on the generation factor are model operators on a distinct supplied doublet, and Q14 does not supply
  their reading as restrictions of $E_\Pi^2$; [H-Res] names that reading for the model operator
  $\mathrm{diag}(1,\tfrac12+u,\tfrac12-u)$, and it is not supplied.
- **The two hypotheses [H-Spin] and [H-Weak].** Constructing the Lorentzian spin solder from the metaplectic action, and
  a distinct rank-two weak factor $E_{\mathrm{weak}}$ with structure group $\mathrm{U}(2)$ (or showing that the
  admissible fibre supplies neither); reading the residual reflection $R_b = W(-I)$ as the scalar $-1$ on the chiral
  carrier $S_L \oplus S_R$ is the hypothesis [H-WS] of Q11OF, supplied by no source (a group-level map from the finite
  Weil group to the $\mathrm{SL}(2,\mathbb{C})$ of [H-Spin] is not available for a prime $q>5$, e.g. $q=61,101,151$).
- **An admissible colour sector.** No colour module is derived, so the quark bundle and the rigidity of the hypercharge
  weights both rest on a supplied one, and the Standard Model pattern rests on it too.
  O31 withdraws the co-admissibility of the individual capacity profiles, the uniqueness of $\mathrm{SU}(3)$, the
  arithmetic criterion for colour triplets, and every derivation of a gauge factor, with no weaker positive statement in
  their place; the gauge structure sub-programme singles out no particular group either, keeping a structural
  $\mathrm{U}(1)$ sector and an $\mathrm{SU}(2)$ sector conditional on the supplied spinor carrier, without assembling
  them into a group.
  The open problem is the construction of an admissible colour sector itself.
- **Full matter content in Lorentzian signature.**
  $S^{\mathrm{matter}}_\Pi = (\mathcal{S}_\Pi \oplus (\mathcal{S}_\Pi \otimes V_{\mathrm{color}}))
  \otimes C^3_{\mathrm{gen}}$
  with explicit gauge couplings and three-generation Yukawa structure.

## Build

```bash
bash compile.sh
```

This runs `pdflatex -> bibtex -> pdflatex -> pdflatex -> pdflatex` on `tex/FermionicMatterNote.tex` and produces
`out/FermionicMatterNote.pdf`.
The fourth LaTeX pass settles the cross-references, so a build from a clean tree ends with no outstanding rerun warning.

## Changes in version 3.4

- Corrected: the central question said that the bosonic stratification derives the bosonic sector of the Standard
  Model. It supplies a gauge–gravity architecture for a supplied compact structure group; the group is supplied,
  as the note already states for the gauge input.
- Corrected citation: the gauge-extended functional $S_\Pi[g,A]$ and the $a_4$ variation are attributed to
  Presentation Note 8 and Q12, not to Presentation Note 4, which treats the gravitational sector.
- Completed hypotheses: non-commutation of the admissible generators needs, beyond irreducibility, a fibre of
  dimension greater than one and a conjugate pair generating the acting group (HeisenbergStructure).
  Stated in both places where the note cites it, and in this README.

## Changes in version 3.3.1

Coherence correction attached to the O31 cascade, aligned with the Ternary Phase Carrier 1.3: the
colour-to-generation breaking along the neutralisation route is no longer said to be shown closed by an exact
colour degeneracy, since the O31 colour-triplet results are withdrawn; whether that breaking can arise from the
colour sector is open. The sum-zero of the carrier's pure-phase regime is the identity $1+\omega+\omega^2=0$,
and its colour reading is an assumption of the carrier note.

## Changes in version 3.2

The admissible Heisenberg carrier, its associated Weil action and the supplied spinor doublet are distinct.
Connection-dependent admissible interpretations retain Q6a's two unproved continuum hypotheses: a smooth
effective fibre bundle and a differentiable spatial continuum, the latter open in Q5a.
