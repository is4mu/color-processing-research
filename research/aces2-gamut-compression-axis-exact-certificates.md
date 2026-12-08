# Exact certificates — ACES 2-family gamut compression-axis geometry

Companion to [the mathematical narrative](aces2-gamut-compression-axis.md). MATH; no actual implementation test. Responsible maintainer is4mu; AI-led research and critical review. Use exact rational arithmetic or hand calculation. No tolerance, floating-point square-root approximation, external data, or target program is needed. These are the three designated mathematical counterexamples W01–W03 and the reviewed normal/conditional controls, not actual parameter reachability or new experiments. All interval claims require the proofs in the narrative rather than these finite checks.

## 1. Reproduction convention

Use H>0, 0<F<H, supplied g>0, M>=0, i and primary J in [0,H] and fixed hue/context. Write K=H-F, m=M/g, a=m/F, r=aK. Define S, C_M and P_D as in narrative sections 2–3, and the written A_M in section 5. Evaluate each quotient only after checking the radicand and denominator; 0/0 has no value. For rational squares use the principal nonnegative square root, verifying the square and sign. Do not turn a missing quotient into a root by multiplying by its denominator. All displayed fractions denote exact rationals.

## 2. W01 — duplicate lower endpoint

Inputs: H=2,F=1,g=1,M=2. Hence K=1,m=2,a=2,r=2,z_l=z_u=1/2. Check lower P_1(t)=-t+2t^2, C_2(0)=0 and C_2(1/2)=-1/2+2(1/4)=0. Both distinct intercepts in [0,2] map to primary J=0. The lower polynomial there is 2i^2-i=0 and factors as i(2i-1). The two roots are exactly 0 and 1/2. Thus universal injectivity fails even among intercepts mapping to the slab. At that J, b=-1,c=0,D_q=1, b+sqrt(D_q)=0; numerator is zero and A_2(0) absent, not either intercept. This is the reviewed lower fold witness.

## 3. W02 — duplicate upper endpoint, written selection and conditional composition

Same H,F,g,M as W01. For t=0 and t=1/2, P_1(t)=0, so C_2(2)=C_2(3/2)=2. The upper equation at J=2 is 2i^2-7i+6=0=(2i-3)(i-2). Verify b=-7,c=6,D_q=49-48=1, sqrt(D_q)=1, denominator -8 and numerator -12. A_2(2)=(-12)/(-8)=3/2. Reconstructing gives 2, but constructing from original i=2 and solving returns 3/2, not 2. It is a defined nonidentity. The selected inner intercept 3/2 does recover. The other endpoint is not recovered even though the written quotient is admitted.

Reuse this same mechanism for the reviewed conditional interface case. Start at J=2,M=0, H=2,F=g=1, fixed h. The upper denominator is -2 and A_0(2)=2; S(2)=0. Assume both calls' earlier opaque operations admitted and positive boundaries, and supply the first scalar return M'=2. Then J'=2+2(0)=2. In the same context the next solve gives 3/2 as above; S(3/2)=(2-3/2)(3/2-1)=1/4. Even if the reverse opaque scalar return is exactly 0, the final J''=3/2+0(1/4)=3/2 rather than 2. M''=0 and hue unchanged under the stated interface. This is a conditional consequence of W02, not a new witness of actual remap behavior or reachable parameters.

## 4. W03 — unique geometric root, absent written quotient

H=2,F=1,g=1,M=1,J=0. Then a=m=r=1. Both normal forms have P_1(t)=t^2, hence the full geometric map is a strict bijection by the difference argument. The lower equation for J=0 is i^2=0, with the sole (double) root i=0. Yet b=0,c=0,D_q=0, denominator 0+sqrt(0)=0 and numerator 0: the literal written quotient is 0/0. There is no evaluated value, even though the geometric inverse and one-sided extension give zero. This falsifies universal written totality under the non-strict geometric thresholds, not geometric bijectivity.

## 5. Normal and conditional controls

These controls reproduce the admitted general statements and endpoint cases with their exact symbolic or rational operands; they do not enlarge the input domains or substitute examples for proofs.

| Control | Exact check and expected result |
|---|---|
| M=0, either branch | m=a=r=0, C_0(i)=i; lower b=1,c=-J,D_q=1, quotient 2J/2=J. Upper b=-1,c=J,D_q=1, quotient -2J/(-2)=J. Lower J=0 is admitted (m<1). |
| Zero slopes and fixed points | S(0)=0, S(F)=0 on both definitions, S(H)=0; multiply by any admitted M to get C_M(0)=0,C_M(F)=F,C_M(H)=H. |
| Focus ownership and root | At J=F, lower factors (i-F)(ai+1); upper in t factors (t-K)(at+1). For a>0 the other roots are -1/a in i or t; the selected intercept is F, with upper owning equality. With H=2,F=g=1,M=2 (W01/02 parameters), at J=1 lower b=-1,c=-1,D_q=9, denominator 2, quotient 2/2=1; upper b=-7,c=5,D_q=49-40=9, denominator -10, quotient -10/-10=1. |
| Upper double root admitted | W03 parameters but upper endpoint J=H=2: r=1, b=-(1+1+2)=-4,c=4,D_q=16-16=0; quotient -8/(-4)=2. Unlike lower threshold, denominator nonzero. |
| Interior primary uniqueness/admission | On the relevant half 0<x<D, P_D(t)-x has a positive root and (for a>0) product -x/a<0, hence negative other root; endpoint values 0,D bound the positive root in (0,D). If a=0 solve t=x. J=F handled above. Lower J>0 has sqrt(D_l)>abs(1-m); upper denominator negative throughout. Thus interior identities hold even in fold regimes. |
| Selected folded upper endpoint | W02: H-z_u=3/2, C_2(3/2)=2 and A_2(2)=3/2. This is an admitted identity despite r>1. |
| Focus separation | For i<F, M S(i)<=0 and C_M(i)<=i<F; for i>F, M S(i)>=0 and C_M(i)>=i>F. For i=F, C_M(i)=F. These exact inequalities apply to all nonnegative M. |
| Positive-branch scalar return with recovery | Assume both calls admitted, identical i,S and relevant context, and reverse scalar returns M. Substitution gives J''=i+MS(i)=J, M''=M, h''=h; no conclusion about whether the opaque return holds. At the fixed focus S(F)=0, both admitted solves select F for any nonnegative scalar return. |

The reviewed nonpositive-guard illustration is conditional, not an additional adverse mathematical witness of an actual helper. Fix H=2,F=g=1,J=F=1,h; two inputs M=0 and M=1/2 have i=F; the supplied cusp pair (J_c,M_c)=(1,0) has admitted intercept 1. Assume the earlier operations admitted and boundary B=0 for both. The guard returns exactly (1,0,h) for each. Distinct inputs have the same output under these premises, with no assertion of actual boundary values.

## 6. Distinguish the other adverse regimes

The full proofs cover m>1: J=0 has two roots 0,z_l but absent quotient; m=1: J=0 has one root but absent quotient; r>1: J=H has two roots but admitted quotient selects H-z_u. The excursion intervals in the narrative are images outside the primary J domain, not missing or nonidentity evaluations of the primary solver. One-sided extensions are mathematical functions on selected domains, not the written quotient at an excluded point. For positive boundaries the line relation is conditional on admitted opaque operations and supplied M'>=0; an out-of-slab output is not admitted to the second solve by this model. No control demonstrates a reachable actual preset, precision, defect, conformance, performance, or complete-transform behavior.

For checking the general results, reconstruct the difference and completed-square identities, endpoint fibers, discriminant signs, selected intervals and both compositions exactly as set out in the narrative. A proof of the stated conditional identity uses the same recovered intercept/slope and exact reverse scalar return, not a claim that every such return or context is achieved in practice. The companion contains no program and establishes no numerical tolerance. Attribution and rights boundaries are in [LICENSE.md](../LICENSE.md).
