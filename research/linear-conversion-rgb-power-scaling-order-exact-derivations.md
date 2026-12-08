# Exact derivations: linear conversion and luminance-dependent RGB power-scaling order

Companion to the [research narrative](linear-conversion-rgb-power-scaling-order.md), Color Processing Research, proposed v0.8, MATH. These are reproducible symbolic derivations from the accepted bounded research, not numerical certificates or observed results. Every expression below uses the premises in D1 unless a further restriction is explicitly stated.

## D1. Premises, notation and equality convention

All quantities are finite exact reals. Source x is a column in R^3. A is a fixed invertible real 3-by-3 linear map without offset. The fixed source and destination weight columns w,v are strictly positive componentwise and normalized by w^T e=v^T e=1 for e=(1,1,1)^T. The common fixed finite exponent satisfies g>0. Put u=A^T v, t=w^T x, s=u^T x=v^T Ax and z=Ax. Since v!=0 and A^T invertible, u!=0. This pulled-back column is not independently constrained to be positive or normalized; see D9a.

Define F_(w,g)(x)=t^(g-1)x only for t>0 and F_(v,g)(y)=(v^T y)^(g-1)y only for v^T y>0. The real power has a strictly positive base. Set P(x)=A F_(w,g)(x) and Q(x)=F_(v,g)(Ax), with their respective composition domains in source coordinates. Define H(a)={x:a^T x>0}, D_P and D_Q as their raw domains, J=D_P intersect D_Q, C+={x:x_i>=0 for every i, x!=0}, J_C=J intersect C+, K={x in C+:Ax>=0 componentwise}. Write b_i for the coordinate unit columns, I for identity.

Partial-function equality requires equal domains and equal values on that domain. A restriction to S keeps each map's own domain intersect S. Equality of values on J intersect S is weaker if restricted domains differ. Universal equality on an empty set is vacuous. Undefined expressions are unadmitted, not a value or a defined nonidentity. In particular the raw definition excludes a nonpositive base even for g=1. The separately defined black extension in the [v0.7 study](luminance-dependent-rgb-power-scaling.md) is not part of these maps. No new boundary-limit or inverse result is considered.

## D2. Signed raw domains: exhaustive classification

A is defined on every real vector and has no other admission constraint; hence D_P=H(w), D_Q=H(u), J=H(w) intersect H(u). Each half-space is open and nonempty: its nonzero coefficient column evaluated on itself gives a strictly positive squared norm. At x=0 both bases are zero. For signed nonzero x, cancellation can give t=0 or s=0. t<=0 excludes P and s<=0 excludes Q regardless of the other base and g. All admitted x are nonzero and z=Ax is nonzero by invertibility.

If u=cw, then c!=0 and s=ct. For c>0 the signs and zero planes coincide, so both raw domains and J are the same nonempty half-space. For c<0 the domains are the opposite nonempty open half-spaces, J is empty, and on t=s=0 neither is admitted. Neither domain contains the other in the negative case.

If u and w are independent, the matrix with rows w^T,u^T has rank two and maps R^3 onto R^2. To see this, restrict to the span of the two coefficient columns: their Gram matrix is positive definite since every nontrivial linear combination has strictly positive squared norm. Thus any desired pair (t,s) is realized. In particular (1,1), (1,-1), (-1,1), (-1,-1) give both-admitted, P-only, Q-only and neither-admitted cases. (1,0) and (0,1) realize separate boundaries; (0,0) contains the origin and common kernel line. These choices are proof witnesses, not sampled tests. J is nonempty and open, proper in both domains; both exclusive parts are nonempty, and the boundary planes differ. Neither domain includes the other. This covers all possible nonzero u: signed domain equality iff positive proportionality, with no signed proper inclusion.

## D3. Restrictions to nonnegative source and destination

For every x in C+, positivity of w yields t>0. Therefore D_P intersect C+=C+, while D_Q intersect C+=J_C=C+ intersect H(u). There is no Q-only input on C+. If every u_i>0, at least one positive term in u^T x makes every member admitted. Conversely evaluating at b_i shows each u_i>0 is necessary for J_C=C+. If all u_i<=0 the sum cannot be positive; conversely a positive u_i admits b_i. Thus J_C is empty iff all u_i<=0; otherwise if some u_i>0 and some u_j<=0 it is a nonempty proper subset, witnessed by b_i and b_j. An empty J_C is also a proper subset of nonempty C+ but is distinguished from nonempty proper inclusion.

When J_C is nonempty, choose i with u_i>0. Take x=b_i+epsilon e with epsilon>0 sufficiently small that u_i+epsilon u^T e>0 (if u^T e<0 take epsilon<u_i/(-u^T e)). Then all source coordinates and the destination scalar are strictly positive. By continuity a small open ball about x remains in J_C. Thus nonempty J_C spans R^3; the argument is a strict-inequality argument, not a numerical survey.

If x is in K, z is nonnegative and nonzero by invertibility; positivity of v gives s>0, and t>0 already. So K subset J_C, and both domains restricted to K are K. The nonzero part of this intersection of closed polyhedral cones is invariant under positive scaling, but may be empty or lower-dimensional. We do not classify all intersections. Destination nonnegativity is stronger than joint scalar admission in this setting: D9b gives nonempty J_C with empty K and signed z. A positive multiplier preserves the sign and zero support of every component of z, whether P is admitted alone or both are admitted. In particular for x in C+, P is nonnegative iff z is nonnegative, and such x also admits Q. A signed destination is not a raw computation error in this mathematical definition.

## D4. Exact factors, difference, ratios and rays

For x in J, t,s>0 and z!=0. Linearity of A, with no offset, permits moving the source scalar through A:

P(x)=t^(g-1)z, Q(x)=s^(g-1)z,

P(x)-Q(x)=[t^(g-1)-s^(g-1)]z,

Q(x)=(s/t)^(g-1)P(x), P(x)=(t/s)^(g-1)Q(x).

Both factors are strictly positive, both outputs nonzero and on the same positive ray through z. All displayed scalar divisions have positive denominators; component ratios Q_i/P_i and P_i/Q_i are defined only where z_i!=0. There is no vector division. For positive a, a^(g-1)=exp((g-1)log a). This is strictly increasing at g>1, decreasing at 0<g<1, and constant one at g=1. Equality of two scalar multiples of z!=0 forces equal scalars by any nonzero component. For g!=1 injectivity on positive bases gives equality iff t=s; conversely t=s or g=1 makes the factors equal. Thus on J, P=Q iff g=1 or (u-w)^T x=0. Distinct factors yield defined nonidentity, not an error estimate; an excluded expression does not have a value to compare.

For alpha>0 each base scales by alpha, so each admission is invariant along the positive ray. Using exact positive-base powers and linearity, P(alpha x)=alpha^g P(x) and Q(alpha x)=alpha^g Q(x) on the respective domains. This reuses the positive-ray property of the prior power-scaling study. Along a jointly admitted positive ray, equality or defined nonidentity persists. It implies no equality on other rays or admission along negative rays.

## D5. Equality over the full signed model

Let E={x in J:P(x)=Q(x)}. At g=1 E=J. At g!=1 E=J intersect ker((u-w)^T). If u,w are independent, the surjectivity in D2 gives both (t,s)=(1,1) and (1,2). The former is a matching point, the latter a defined nonidentity at g!=1. The matching plane (u-w)^T x=0 is two-dimensional and w is not identically zero on it (independence); intersecting it with t>0 gives a relatively open positive half-plane. This set is nonempty and proper in J, not whole-map equality.

For positive proportionality, s=ct with t>0 on J. At g!=1 the condition t=s holds for all J iff c=1 and otherwise nowhere; at g=1 all J values match. Negative proportionality has no jointly admitted point for any g, so universal equality on J is vacuous only. Together with D2:

| Relation | Signed domains | g=1: all J / partial maps | g!=1: all J / partial maps |
|---|---|---|---|
| u=w | equal, nonempty | equal / equal | equal / equal |
| u=cw, c>0, c!=1 | equal, nonempty | equal / equal | unequal / unequal |
| u=cw, c<0 | disjoint, nonempty individually | vacuous / unequal | vacuous / unequal |
| u,w independent | overlapping unequal | equal / unequal | unequal / unequal |

Consequently at g=1 all-joint equality always holds, and signed partial-function equality iff u=cw with c>0. At g!=1 equality on all J iff u=w or J empty; if J nonempty it is iff u=w. Signed partial-function equality at g!=1 is iff u=w. Negative proportionality is not equality of signed partial functions. The proof is exhaustive by D2, not extrapolation from the two chosen witnesses.

## D6. Equality on a declared restriction

Let S be any specified subset of R^3 and J_S=J intersect S. At g=1 equality on all J_S holds. At g!=1 the pointwise criterion in D4 makes all-joint equality equivalent to (u-w)^T x=0 for every x in J_S. A linear functional vanishes on a set iff it vanishes on its linear span; take span(empty)={0}. Thus the criterion is annihilation of span(J_S). Equality as restricted partial functions additionally requires D_P intersect S=D_Q intersect S.

On C+, the P domain is C+. Therefore partial equality at g=1 iff every u_i>0, by D3; common-domain value equality alone is insufficient. At g!=1 partial equality requires all C+ admitted by Q, and evaluation on each b_i in the equality criterion gives u_i=w_i. The converse follows from u=w. More generally nonempty J_C contains the open ball established in D3. If the functional (u-w)^T vanishes on that ball, varying each coordinate slightly within the ball and subtracting implies each coefficient is zero. Hence for g!=1 all-joint equality on nonempty J_C iff u=w. When J_C is empty, its all-joint equality is vacuous, but the restricted partial maps on C+ have different domains. In the proper-subset case there are P-only inputs, not defined nonidentities there.

On K the two restricted domains are both K. Therefore value equality there and restricted partial-function equality coincide: iff g=1 or u-w annihilates span(K). Empty K yields two empty maps (vacuous equality). If span(K)=R^3, at g!=1 equality forces u=w, and u=w suffices. On a proper span it need not force u=w; D9c demonstrates a nonempty ray. Equality on one ray or lower-dimensional set is not a proof of full-map equivalence.

## D7. Unique covector transport and family membership

Under passive coordinates y=Ax, the old scalar is w^T A^(-1)y. Preservation at every source x means (v^T A-w^T)x=0 for all x. Applying this row to each coordinate unit column proves v^T A=w^T, equivalently A^T v=w. Invertibility gives the unique solution v_star=A^(-T)w. Conversely substitution gives equality of the scalar everywhere. A spanning set also suffices for a linear functional, whereas a proper span need not. This is transport of a covector, not transformation of an RGB column by A or arbitrary substitution of weights.

The necessary and sufficient conditions for v_star to be admissible are (v_star)_i>0 for each i and m=e^T v_star=w^T A^(-1)e=1. Neither is guaranteed by invertibility. If the conditions hold, choosing v=v_star gives u=w, so D5 gives signed partial equality for all permitted g. If the conditions fail, no member of the declared positive normalized family can preserve the scalar everywhere, by uniqueness.

For the conditional case v_star strictly positive with sum m>0, renormalizing it to v=v_star/m gives u=A^T(v_star/m)=w/m. Then s=t/m, so positive proportionality preserves the signed raw domain. Scalar equality for all x holds iff m=1. At g!=1, D5 shows unequal values if m!=1; at g=1 the partial functions agree even if the scalar does not. This only addresses positive transported weights; it is not an analysis of normalization of arbitrary signed weights. Global scalar preservation is equivalent to u=w, hence equivalent to signed partial equality at g!=1 but only sufficient (not necessary) at g=1. Joint equality without domain equality is weaker still; negative proportionality is vacuous, not partial equality.

## D8. Additional condition Ae=e

Assume now Ae=e, not a general premise. For x=r e, r>0, one has z=r e, t=r w^T e=r and s=r v^T Ae=r. The ray is in K and P=Q=r^g e. At r<=0 both bases are nonpositive; both raw evaluations are excluded. Also u^T e=v^T Ae=1. If u=cw, then c=1 since w^T e=1. By D2 and D5 under Ae=e, equality of signed raw domains and equality of signed partial maps each hold iff u=w, including g=1. A^(-1)e=e ensures e^T v_star=w^T e=1; positivity of v_star remains an independent condition. D9d supplies exact counterexamples even when A maps C+ into C+. No assertion of physical neutrality, appearance, chromaticity or an actual color-space matrix follows.

## D9a. Proportional controls: A=cI

Let v=w and A=cI for real c!=0. The determinant c^3 is nonzero, u=cw, and v_star=w/c. For c=1 the identity control gives equality on H(w) for every g. For c>0 with c!=1 both domains coincide, and x=e gives t=1, s=c, z=ce!=0. P=ce and Q=c^g e. At g!=1 these differ because c^(g-1)!=1; at g=1 the partial maps both equal A on H(w), but the scalar differs at e. The transported weight sum is 1/c, not one in this positive nonidentity case. Thus equal raw domains do not establish equal values at g!=1, and partial-map equality at g=1 does not establish scalar preservation.

For c<0 the signed domains are disjoint and nonempty; J is empty, so joint equality is vacuous and partial equality false. K is empty since every x in C+ has at least one strictly positive component that becomes negative. The transported v_star is entirely negative. This also demonstrates that invertibility does not guarantee nonempty K, normalization or positivity of transported weights. For c>0 the C+ restrictions admit both maps; for c<0 only P is admitted there.

## D9b. Joint admission with signed destination and empty K

For any stipulated w,v choose a real d>max(0,v_1/v_2) and the triangular matrix with rows (-1,-1,-1), (0,d,0), (0,0,d). Its determinant -d^2 is nonzero. At x=b_2, t=w_2>0, z=(-1,d,0)^T and s=-v_1+d v_2>0. Thus both maps are admitted although the first destination component is negative. At any x in C+, the first component of Ax is -(x_1+x_2+x_3)<0; so K is empty despite nonempty J_C. This refutes the implication from joint C+ admission to destination nonnegativity or nonempty K. These are symbolic inequalities, not a numerical case or software error.

## D9c. Equality on a nonempty ray only

Take v=w, A=diag(-1,-1,1). Its determinant is 1, and u=(-w_1,-w_2,w_3)^T is not proportional to w because all w_i are strictly positive. For x in C+ and Ax nonnegative, x_1=x_2=0 and x_3>0, so K={r b_3:r>0}. On K, Ax=x and t=s=r w_3>0, hence P=Q for all g. But u!=w and signed domains overlap unequally by D2; at g!=1 defined nonidentity occurs by D5. This refutes the inference from nonempty K-restricted equality to whole-map equivalence. No general cone classification follows.

## D9d. Neutral preservation, cone preservation and conditional transport

First choose v=w and A=I+a b_1(b_2-b_1)^T, 0<a<1. This is upper triangular with diagonal (1-a,1,1), determinant 1-a>0, nonnegative entries and row sums one. Thus Ae=e and A maps C+ into C+ (K=C+). Direct multiplication gives u=((1-a)w_1,w_2+a w_1,w_3)^T, strictly positive and normalized but different from w. By D8 the positive neutral ray agrees and the signed domains differ. At x=b_1, t=w_1>0, s=(1-a)w_1>0, z=(1-a)b_1!=0. At g!=1 there is a defined nonidentity. At g=1 common-domain equality still does not give equal signed partial maps. On C+ both maps are admitted everywhere and at g=1 agree there, whereas for g!=1 they do not. Thus even joint neutral-direction and nonnegative-cone preservation do not suffice for full signed equality or g!=1 equality throughout C+.

Solve A^T v_star=w, with the same matrix:
(v_star)_1=w_1/(1-a), (v_star)_2=w_2-a w_1/(1-a), (v_star)_3=w_3.
Their sum is one, as D8 predicts. The second entry is zero at a=w_2/(w_1+w_2), which is strictly between zero and one. For w_2/(w_1+w_2)<a<1 the second entry is negative. Neither is admissible under strict positivity, despite normalization, invertibility, Ae=e and A nonnegative. For 0<a<w_2/(w_1+w_2), all three entries are strictly positive. In this latter case choosing v=v_star (a separate choice from the first v=w case) is admissible and gives exact equality of the signed partial maps for every g by D7. This is the nonidentity-matrix positive control. No actual matrix, weights or physical color quantities are instantiated.

## D10. How to verify and interpret

Read D1 first, including raw admission and the distinction between all-joint and partial-map equality. Check D2 by the two proportional cases and rank-two argument; D3 by coordinate axes, the strict open-ball construction and positive weights. Verify D4 using exact positive-base powers and cancellation only for nonzero z. Check D5 and D6 using the domain classification and the annihilator condition, with empty sets handled explicitly. D7 follows by linear functional equality and invertibility; D8 imposes Ae=e only where stated. For D9a–D9d check determinant, allowed parameter intervals, admitted input scalars, exact vectors and inequalities as written; these include matching controls, nonmatching controls and vacuous/undefined cases. The logical universal conclusions follow from the proofs, not from the number of witness inputs. Nothing requires floating-point evaluation, enumeration, a numerical tolerance, a source download or an executable dependency.

This companion reproduces the accepted exact-real scope only; it does not extend the v0.7 inverse/boundary study or adopt an alternative weight family or nonlinear map. It contains no actual measured output, implementation, normative compliance, physical luminance/chromaticity or appearance, optimizer soundness, finite-precision, production, security, interoperability or performance finding. Actual matrices, coefficients, ordering and exception policies are unobserved; R4 NOT_RUN and the mathematical model is not a qualified reference. The [research narrative](linear-conversion-rgb-power-scaling-order.md) records the bounded contribution, the six counterexamples, all disposition counts and limitations, and the AI-led scientific review's independence constraints. The [manifest](../MANIFEST.sha256) supports byte integrity, not proof validity.
