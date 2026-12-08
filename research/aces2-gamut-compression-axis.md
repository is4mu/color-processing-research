# Exact-real ACES 2-family gamut compression-axis geometry and conditional inversion

**Maturity: MATH.** Responsible maintainer: is4mu. AI-led derivation, writing and critical review in separate roles; not independent human peer review. Actual implementation tests and measurements NOT_RUN. No novelty, priority, normative, precision, defect, performance or production claim.

## 1. Question, premises and provenance

For a fixed family of straight lines in a two-coordinate plane, when does an axis intercept determine a unique point in the prescribed slab, when can the written intercept solver recover it, and what does this imply for conditional movement and return along a line? These are distinct questions. The model below is stated in full so that the mathematical derivations and [exact certificates](aces2-gamut-compression-axis-exact-certificates.md) require no source access, implementation or other study.

All quantities in the mathematics are finite exact reals. Fix H>0, a focus F with 0<F<H, a supplied g>0, a hue h and the relevant context. M>=0; the primary solver coordinate J satisfies 0<=J<=H; the intercept i belongs to [0,H]. H,F,g are held fixed when comparing lines or varying M. Use the principal nonnegative square root; division by zero and a negative radicand are not admitted. These are declared mathematical assumptions, not assertions about initialized parameters or machine representations. Images of the geometric family may extend outside the slab; that does not admit such J into the solver. No generalization to negative M, arbitrary signed J, nonfinite or uninitialized values is made.

The abstract model is informed by a fixed ACES 2-family development snapshot: aces-aswf/aces-core, commit 069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80, [Lib.Academy.OutputTransform.ctl](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/lib/Lib.Academy.OutputTransform.ctl), inclusive ranges 562–577 (slope; specifically 568–576), 579–604 (intercept solver; 585–602), 728–774 (bounded shared-core interface). Historical returned-range observations inform the model; they do not authenticate raw publisher objects, establish correspondence to a released tag or executable, establish completeness of a larger transform, or establish normative requirements. Attribution: Copyright Contributors to the ACES Project; Apache-2.0, [pinned LICENSE](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/LICENSE). No CTL listing or protected documentation is reproduced. The scope and rights of the exposition are described in [the license notice](../LICENSE.md).

The contribution is a bounded mathematical analysis of this source-derived family and its partial rationalized solver: explicit image and fiber classification, exact endpoint distinctions and conditional composition. It is separate from the [scalar tone scale](aces2-tone-scale.md) and [scalar chroma compression](aces2-chroma-compression.md) studies, which are not mathematical dependencies here. The design and expressions belong to existing ACES work; the exposition does not establish that its deductions or examples are new. No exhaustive related-work search or priority determination is claimed. The standalone derivation, not a documentary comparison, is the evidence for the conclusions.

## 2. Slope and line family

Let K=H-F, m=M/g, a=m/F and r=aK; a,m,r are nonnegative. Define

    S(i) = i(i-F)/(Fg)         for 0<=i<F
           (H-i)(i-F)/(Fg)     for F<=i<=H
    C_M(i) = i + M S(i).

The slope is continuous: both polynomials give zero at F. Its only zeros on the interval are 0,F,H. The lower interior slope is strictly negative, the upper interior slope strictly positive. Completing squares gives the lower minimum -F/(4g) at F/2 and the upper maximum K^2/(4Fg) at (H+F)/2. Derivatives on the two interiors are (2i-F)/(Fg) and (H+F-2i)/(Fg), respectively; the signs give decrease then increase on the lower half and increase then decrease on the upper. At F the one-sided derivatives are 1/g and K/(Fg); differentiability there is equivalent to H=2F. For a fixed i, a strict decrease of M increases J on the negative-slope region, decreases it on the positive-slope region and leaves J unchanged at the three zeros. This does not assume that any remapping actually decreases M.

The two polynomial forms of C_M are

    L(i) = (1-m)i + ai^2
    U(i) = -ai^2 + (1+m+Ha)i - Hm.

They agree at F with value F. For M>=0 and i<F, C_M(i)<=i<F; for i>F, C_M(i)>=i>F. Thus the two sides do not cross the focus, even when an image leaves the slab; the sole intercept with J=F is F. The points 0,F,H are fixed by every C_M; M=0 is the identity. The J-based choice of side is valid for a consistent in-range intercept under these premises, not for arbitrary coordinates.

## 3. A single normal form for both sides

In the lower interval take t=i, D=F, x=J. In the upper interval reflect input and output: t=H-i, D=K, x=H-J. Substitution in the two polynomials yields in both cases

    x = P_D(t) = (1-lambda)t + at^2,
    lambda = aD, 0<=t<=D.

The endpoints are P_D(0)=0 and P_D(D)=D. If a=0 the polynomial is t. For t_2>t_1,

    P_D(t_2)-P_D(t_1) = (t_2-t_1)[1-lambda+a(t_1+t_2)].

If lambda<=1 the bracket is positive: at equality, a>0 and t_1+t_2>0. Therefore the map is strictly increasing, continuous onto [0,D], with every fiber a singleton, including the threshold lambda=1. If lambda>1, a>0 and z=(lambda-1)/a lies strictly between 0 and D. Now

    P_D(t)=at(t-z)=a(t-z/2)^2-az^2/4.

It decreases strictly from 0 to t=z/2 and increases strictly thereafter to D. The minimum p=-az^2/4=-(lambda-1)^2/(4a) is negative. The polynomial is negative exactly on (0,z), zero exactly at 0,z, positive for z<t<=D. Hence its complete image is [p,D]; at p there is one preimage, for p<x<0 and at x=0 there are two, for 0<x<=D there is one, and elsewhere there is none. This also proves failure of nondecrease when lambda>1, without any finite sampling argument.

## 4. Full geometric map, fibers and crossings

For each folded side define z_l=(m-1)/a only for m>1 and z_u=(r-1)/a only for r>1. Set delta_l=0 for m<=1, otherwise (m-1)^2/(4a); set delta_u=0 for r<=1, otherwise (r-1)^2/(4a). No quotient is needed when a=0. By the normal form, continuity at F and the focus separation,

    C_M([0,H]) = [-delta_l, H+delta_u].

For m>1 the lower branch decreases on [0,z_l/2] and increases thereafter; for r>1 the reflected upper branch increases up to H-z_u/2 and decreases thereafter. The lower minimum is -delta_l and upper maximum H+delta_u. Reflection carries the full fiber classification in section 3 into the upper image: singleton at the maximum, double strictly between H and that maximum and at H in the folded case. No fibers outside the full image; the corresponding lower classifications hold at and below zero. No cross-focus overlap occurs.

The following properties of the full intercept interval are equivalent: nondecrease, strict increase, injectivity, image contained in [0,H], and continuous bijection onto [0,H]. Each holds **if and only if m<=1 and r<=1**, equivalently M<=min(g,Fg/K). Sufficiency follows from the strict difference inequalities on each half and focus separation. Necessity follows from a reversal, duplicate endpoint and out-of-slab image on any folded half. Continuity of the geometric inverse follows from continuity and strict monotonicity on the compact interval. Equality at either threshold does not alone destroy geometric uniqueness.

Every interior primary coordinate 0<J<H (including F) has exactly one intercept for every M>=0. Endpoint fibers and the intercept subset whose image stays in the slab are:

| Side | Condition | Endpoint fiber | Intercepts mapping into slab on this side |
|---|---|---|---|
| Lower | m<=1 | J=0: {0} | [0,F] |
| Lower | m>1 | J=0: {0,z_l} | {0} union [z_l,F] |
| Upper | r<=1 | J=H: {H} | [F,H] |
| Upper | r>1 | J=H: {H-z_u,H} | [F,H-z_u] union {H} |

At F the two closed side descriptions identify the same point. The restricted in-slab set still maps onto the slab, but its inverse is single-valued only with both non-strict thresholds. Selecting one inner interval can discard ambiguous outer endpoints; it is not necessarily the written solver. The companion's W01 and W02 give the exact lower and upper duplicate endpoint cases.

For two distinct lower intercepts i_1<i_2 in [0,F], the difference is (i_2-i_1)[1-a(F-i_1-i_2)]. Thus an intersection for M>=0 exists exactly when i_1+i_2<F. It is at the unique a=1/(F-i_1-i_2), M=gF/(F-i_1-i_2)>g, and J=-a i_1 i_2<=0. This J is primary exactly when i_1=0. On the upper side use distinct reflected coordinates t_1<t_2 in [0,K]; intersection requires t_1+t_2<K, at a=1/(K-t_1-t_2), M=gF/(K-t_1-t_2)>Fg/K, with J=H+a t_1 t_2>=H, primary exactly when t_1=0. These follow by inserting the vanishing difference bracket into P_D. Distinct lines on opposite owned sides cannot intersect for nonnegative M by section 2. These are intersections of the stated family, not of an actual gamut boundary.

## 5. The written intercept solver is a partial expression

Rearrangement of J=C_M(i) on each intercept branch gives

    lower: ai^2+(1-m)i-J=0;
    upper: ai^2-(1+m+Ha)i+Hm+J=0.

Define A_M(J) by the following literal exact-real evaluation convention, separately from the polynomial's set of roots. Compute m and a first, select by J (not i), choose b,c, evaluate D_q=b^2-4ac, then take the indicated quotient:

| J | b | c | Written A_M(J) |
|---|---|---|---|
| 0<=J<F | 1-m | -J | -2c/(b+sqrt(D_q)) |
| F<=J<=H | -(1+m+Ha) | Hm+J | -2c/(b-sqrt(D_q)) |

At equality the upper expression owns the input. The convention has no separate a=0 branch; a later algebraic simplification or continuous extension cannot supply a value for a quotient that is absent in this convention. This is exact-real formula semantics only; no floating operation ordering, precision or executable behavior is inferred.

### 5.1 Lower branch

D_l=(1-m)^2+4aJ>=0. If a=0, b=1, denominator 2, and A_M(J)=J. For a>0,J>0 the square root strictly exceeds |1-m|; the denominator is positive. Only after admission, rationalization gives the larger root (m-1+sqrt(D_l))/(2a). The other root is negative because their product is -J/a; the positive root lies in (0,F) by the normal form and the endpoint values. For m>1 it is in (z_l,F). At J=0, sqrt(D_l)=|1-m|: denominator is 2(1-m)>0 for m<1, yielding 0, but zero for m>=1 and the numerator is also zero. The written expression is then absent, even if the discriminant is positive. At m=1 the sole geometric root is 0 (double); at m>1 the endpoint roots are 0,z_l. The one-sided extension as J decreases to zero at fixed m>=1 gives 0 for m=1 or z_l for m>1, by the larger-root expression. It is not the written evaluation. W03 certifies the threshold distinction.

At the focus, the hypothetical lower polynomial factors as (i-F)(ai+1); for a>0 its other root is -1/a. The lower quotient, if evaluated at F, is admitted and selects F, consistent with the owned upper branch. For a=0 both linear roots are F.

### 5.2 Upper branch

Here b<0 and c>0 because J>=F>0. With t=H-i, rearrangement gives at^2+(1-r)t-(H-J)=0, and expansion using m=aF gives

    D_u=(1-r)^2+4a(H-J)=b^2-4ac>=0.

The written denominator b-sqrt(D_u) is strictly negative throughout, including when D_u=0. If a=0 it is -2 and the result is J. For a>0, after admission the quotient equals the smaller i-root (-b-sqrt(D_u))/(2a)=H-(r-1+sqrt(D_u))/(2a), the larger reflected t-root. For F<J<H the positive t lies in (0,K) and the other t is negative, so the selected i is the unique consistent intercept. At J=F the larger t is K and the other is -1/a, with unused i=H+1/a; the selected i is F. At J=H the larger t equals 0 for r<=1 and z_u for r>1. Thus the solver selects H for r<=1, H-z_u otherwise. The double root at r=1 is admitted. W02 gives a defined nonidentity when the original intercept is H and r>1, not a missing value.

Only two kinds of primary discriminant zero occur: lower m=1,J=0 and upper r=1,J=H. They differ in denominator admission. The entire written domain is [0,H] for m<1 and (0,H] otherwise; all admitted results are consistent intercepts in [0,H].

### 5.3 Selected interval and compositions

Let alpha=0 when m<=1, otherwise z_l; let beta=H when r<=1, otherwise H-z_u. The normal form proves C_M restricted to [alpha,beta] strictly increases continuously onto [0,H]. A_M is that geometric inverse restricted to its written domain, with image [0,beta] when m<1, and (alpha,beta] otherwise. It is strict and continuous on its domain, including at F. The excluded zero limit is alpha; it does not fill the missing quotient.

For every admitted primary J, C_M(A_M(J))=J by the chosen-root equations. For J=0,m>=1 this composition is absent. In the opposite order, A_M(C_M(i)) is not within the primary solver domain for the excursion intervals 0<i<z_l when m>1 or H-z_u<i<H when r>1. For all i mapping to interior primary J, it recovers i. Endpoint classification:

| Intercept | Condition | Result of A_M(C_M(i)) |
|---|---|---|
| 0 | m<1 | 0 |
| 0 | m=1 | absent quotient |
| 0 or z_l | m>1 | absent quotient |
| F | all | F |
| H | r<=1 | H |
| H-z_u | r>1 | H-z_u |
| H | r>1 | H-z_u (defined nonidentity) |

These cases and the excursion exclusions are exhaustive under the fixed premises. Therefore the written solver is a two-sided inverse of the full slab map exactly when **m<1 and r<=1**. Sufficiency follows from the composition classification and the geometric bijection. Necessity follows from the missing lower endpoint if m>=1 and the upper duplicate/selection failure if r>1. Individual admitted identities can hold with weaker conditions. This strict lower threshold differs from geometric bijectivity and does not imply an actual implementation failure.

## 6. Conditional shared-core interface

The source-derived interface is a bounded sequence of opaque operations, not a derivation of a whole transform. First take J,M,h and obtain the supplied gain from a context-dependent operation (including a J-like auxiliary input and threshold); then recover i, evaluate S(i), obtain a separate cusp intercept from supplied cusp data, and compute a supplied gamut-boundary value B. The cusp solve is covered by the theorem only if the same positive context, nonnegative cusp M and primary cusp J and written domain conditions apply. Otherwise it is merely a separately admitted finite opaque result, not an extension of the theorem. All preceding operations must be admitted before the following guard.

If B<=0 (including equality) the abstract guard returns (J,0,h), with the original J, not necessarily i. It skips later reach and remap operations but does not bypass earlier solver, slope, cusp or boundary operations. If two distinct M values at the same J,h are both admitted and both have B<=0, their output triples coincide. A left inverse on a domain containing both would have to send that same triple to two different inputs, an impossibility. This is conditional information loss, not evidence that such inputs or even this boundary condition occur in any actual preset. For M=0 an unchanged triple is possible; no general noninjectivity follows from one input. Setting M'=0 in C_{M'}(i) is not in general the guard.

If B>0, the bounded sequence instead looks up a reach value, estimates a reach intersection, and passes M, boundary values and direction to an opaque scalar remap. Assume these operations admitted and their returned M' finite and nonnegative. The modeled return is

    (J',M',h) = (C_{M'}(i), M', h).

It preserves the line defined by the original i,S(i) and the supplied hue, but not necessarily decreases M or stays in the slab. The scalar remap, gain, boundaries, cusp, table/reach computation and caller are not assumed total, monotonic, inverse or physically valid by their names. Positive branch does not imply containment. For another solve require J' in the primary slab and the same supplied H,F,g and relevant context. With m'=M'/g, a'=m'/F, r'=a'K, the classification of section 5 applies:

| J' | Same-context recovery of original i |
|---|---|
| 0<J'<H | yes, including F |
| 0, m'<1 | yes, i=0 |
| 0, m'>=1 | absent written quotient |
| H, r'<=1 | yes, i=H |
| H, r'>1 | only if original i=H-z'_u, not if i=H |

Here z'_u=(r'-1)/a' in its folded case. For i=F every nonnegative M' leaves J'=F; i=0 always yields J'=0 but needs m'<1; i=H always yields J'=H but may lose the original intercept. A recovered i with the same parameters yields the same slope; if context varies, that conclusion is not assured. The global sufficient condition at the second solve is m'<1,r'<=1; local recovery may be less restrictive. Coincidental equality can occur even with different contexts, e.g. at a zero slope; matching context is not asserted necessary for every individual equality.

For two nominally opposite calls, suppose both use the admitted positive branch, the input and intermediate coordinates meet the primary conditions, the relevant context is matched, the original i and slope are recovered as above, and the reverse opaque scalar remap returns exactly the original M. Then J''=i+M S(i)=J by the first admitted solve and reconstruction; M''=M and h''=h. This is a sufficient conditional identity. The reverse-start direction requires its own respective premises. No independent invertibility of the opaque remap or actual reproduction of its arguments is established here. Exact scalar return alone is insufficient: W02's upper endpoint ambiguity supplies a conditional failure even with matched context and exact reverse scalar return. Different i or context need not always yield nonidentity, since coincidences are possible.

## 7. Reproduction and limits

Use sections 2–4 to expand the polynomials and verify the difference, square and intersection factorizations, then derive complete ranges and fibers over the declared intervals. In section 5 verify radical and denominator signs before any rationalization, root location and zero/linear/focus cases; check each composition only after admission. In section 6 apply the opaque admissions and guard before using the second-solve table. The [companion](aces2-gamut-compression-axis-exact-certificates.md) gives the three designated adverse rational cases and controls; no finite examples stand in for the interval arguments. These proofs are exact equality/order arguments, with no tolerance, software installation or numerical experiment needed.

No conclusion is made about actual parameter/gain initialization or reconstruction, actual preset/context/guard reachability, cusp/reach tables, boundary and scalar curve generation or their inverse, gain dependence on auxiliary inputs or threshold, wrapper/iteration behavior, actual gamut containment, CTL/OCIO or other execution, floating precision, whole-transform inversion, normative conformance, perceptual/production consequences, performance or software defect. No qualification of a reference function or integrated validation is claimed. The scope deliberately ends at this stated source-informed abstract mathematical interface. Historical source locators provide provenance and attribution, not proof of a tagged or binary implementation, and the proof is reproducible without them. Mathematical extensions, absent expressions, out-of-primary-domain points and defined nonidentities are distinct results; none has been substituted for another.
