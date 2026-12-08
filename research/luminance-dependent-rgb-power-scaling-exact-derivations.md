# Exact derivations: luminance-dependent RGB power scaling

Color Processing Research | Proposed document version v0.7 | MATH

Companion to [the research narrative](luminance-dependent-rgb-power-scaling.md). License and attribution: [LICENSE.md](../LICENSE.md).

These are the accepted exact-real symbolic derivations under the explicitly fixed premises below, not an executable reference or numerical certificate corpus. P1-P17 are local proof locators. The infinity norm is the maximum absolute component. Symbols C+, H+, C, D, H0 and P refer only to the sets defined here; the superscript D on an extension indicates its domain. All approach statements use the ordinary real-vector topology, with the indicated relative domain. Positive-base power laws follow from exp/log. The word "luminance" is shorthand for a stipulated weighted coordinate sum, not a physical or colorimetric quantity. No numerical weights or exponent cases are selected.

## raw exact model, domain and image

### P1

All vectors are finite real columns in R^3. Fix w_i>0, sum_i w_i=1, finite g>0. Let L(x)=w^T x, t=L(x), C={x:x_i>=0}, C+={x in C:t>0}, H+={x:t>0}, P={x:L(x)=0}, H0={x:L(x)>=0}. Positivity of weights gives C+=C\{0}, and C intersect P={0}. C+ is a subset of H+; H+ can include negative components. Let e=(1,1,1)^T, so L(e)=1. P is a two-dimensional linear plane (nonzero linear functional); v=(w_2,-w_1,0)^T is a nonzero vector in P. These are symbolic proof constructions, not selected parameter cases.

### P2

Define positive-base real powers t^a=exp(a log t) for t>0. The raw map is F_g(x)=t^(g-1)x on H+ and its restriction to C+. Every admitted factor is positive and finite, and every output component is finite in exact-real arithmetic. L(F_g(x))=t^g>0 by linearity. Signs and zero support are preserved because multiplication is by a positive scalar. Thus each domain maps into itself. Raw inputs at t=0 or t<0 are unadmitted in all regimes, not a value assignment or an assertion about every alternate real power convention. In particular do not substitute 0^0, 0 times a divergent factor, or negative bases. Simplifying an expression on a positive domain does not enlarge that domain.

### P3

Write x=t u, u=x/t, L(u)=1. This representation is unique since applying L retrieves t. Conversely t>0 and L(u)=1 give an admitted vector; C+ additionally requires u_i>=0. Then
    F_g(t u)=t^g u.
The scalar function t->t^g is strictly increasing and onto (0,infinity), because exp and log are strict mutual bijections and multiplication by g>0 is a bijection of R. Hence each normalized-direction slice is mapped bijectively onto itself as a positive ray. For H+ the direction set is {u:L(u)=1}; for C+ it is its nonnegative subset. The exact images are H+ and C+, respectively, not H0 or C. To see injectivity, equal outputs imply equal positive weighted sums t^g, hence equal t, and equal u; surjectivity follows by choosing t=L(y)^(1/g), u=y/L(y) for each y in the same set. No claim about an input or output upper bound or finite gamut.

## inverse and compositions

### P4

For y in H+ set s=L(y)>0. If y=F_g(x), s=t^g uniquely determines t=s^(1/g). Then x=s^(1/g-1)y. Define G_g(y)=F_(1/g)(y)=s^(1/g-1)y, using the same weights and coordinates. Its factor is positive and finite, 1/g>0, and L(G_g(y))=s^(1/g)>0; signs preserved. It has raw domain/image H+ or C+ on restriction, respectively. The assumptions w_i>0, sum=1, g>0 and same w are fixed, not necessary conditions claimed for every imaginable model. The necessary and sufficient admitted raw inverse input condition for a preimage in H+ is L(y)>0, and for C+ it is also y_i>=0. No admitted output at zero or negative weighted sum. Uniqueness follows from P3.

### P5

Forward then inverse, with x in either raw domain:
    G_g(F_g(x))=(t^g)^(1/g-1)t^(g-1)x
                 =t^(1-g+g-1)x=x.
Reverse, with y in the same raw domain:
    F_g(G_g(y))=(s^(1/g))^(g-1)s^(1/g-1)y
                 =s^((g-1)/g+1/g-1)y=y.
Both intermediate arguments are admitted by P2/P4. All exponent regimes 0<g<1, g=1 and g>1 are covered, because all powers use positive bases and reciprocal exponent is positive. These are exact identities on their entire respective admitted domains; there is no defined nonidentity there. Outside the declared raw domains the corresponding composition is unadmitted, not a measured residual or a defined nonidentity. At g=1, F_1 is identity on H+; this alone gives no raw value at L=0. More generally F_g(x)=x iff g=1 or L(x)=1 for admitted x, since x is nonzero and t^(g-1)=1 iff (g-1)log(t)=0. The latter fixed-point statement concerns one map, not the two-map composition.

Black extensions and their inverse compositions are separately handled in P9-P11; full signed closed-half-space continuous extensions in P12-P17. They are new explicitly defined boundary values, not raw expression evaluations.

## positive scaling and normalized RGB direction

### P6

For any symbolic a>0 and admitted x, ax is admitted and L(ax)=a t. Hence
    F_g(ax)=(a t)^(g-1) a x=a^g F_g(x).
This holds for C+ and H+. The degree is g, not generally one. Since F_g(x) is nonzero, F_g(ax)=a F_g(x) iff a=1 or g=1, using (g-1)log(a)=0. Positive input scaling changes output magnitude by a^g; it does not change normalized direction.

### P7

N(x)=x/L(x) on H+, or its restriction to C+. Then
    N(F_g(x))=t^(g-1)x/t^g=x/t=N(x).
N(ax)=N(x) for every a>0. Two admitted vectors have equal N iff they are on the same positive ray: equal N gives y=(L(y)/L(x))x with positive ratio; conversely a positive multiple has the same N. The raw map preserves the positive ray for every exponent (factor >0), and P3 shows it maps that ray onto itself bijectively. For signed inputs N can have negative components and does not become a nonnegative probability vector. All these direction/sign/support facts are independent of the exponent within g>0 and of the positive input scaling; the magnitude law P6 depends on g and a. At black or any P point N is absent, even if a separate extension gives a map value.

### P8

For any i,j in {1,2,3}, x_j!=0 iff F_g(x)_j!=0, and then F_g(x)_i/F_g(x)_j=x_i/x_j by the common positive factor. Numerator zero yields zero with admitted nonzero denominator; a zero denominator is absent, including 0/0, and remains so after raw mapping. This includes signed components, with signs of admitted ratios preserved, and is unaffected by positive input scale. At black every component ratio is absent. At nonzero P points ratios might separately be admitted in input coordinates, but no raw output exists, so no raw preservation assertion. If g>1 the continuous full-plane extension discussed below maps such points to black and cannot provide admitted output ratios.

These are algebraic statements about normalized RGB coordinates and positive rays in one fixed real vector space. No colorimetric coordinate system, physical luminance, perceptual chromaticity, display or appearance premise has been specified. Actual colorimetric chromaticity preservation is not established. No color-space conversion, additional model, physical or perceptual conclusion introduced.

## nonnegative cone and the black extension

### P9

Define the separately extended map B_g:C->C by B_g(x)=F_g(x) for x in C+, B_g(0)=0. For x in C+, t>0 and w_min=min_i w_i>0. Since all w_i x_i>=0, each w_i x_i<=t, so ||x||_infty<=t/w_min. Consequently
    ||F_g(x)||_infty <= t^g/w_min.
As x->0 in C+, t->0+ by continuity of L, and t^g->0 for every g>0. This proves the full cone-relative limit, not merely a radial limit; B_g is continuous at black for all g>0. Away from black raw continuity follows from composition/product of continuous functions on positive bases. C+ is dense in C (e.g. 0 approached by t e); any continuous extension on C must take this unique black value. No raw zero-base evaluation, including at g=1, is claimed.

### P10

B_g maps C+ bijectively to C+, and zero only to zero, thus C bijectively to C. The inverse is B_(1/g) with the same fixed w and value zero, since both compositions are identity by P5 on C+ and by the explicit zero assignment at black. Both maps are continuous by P9, so B_g is a homeomorphism of C for every g>0. Positive homogeneity extends to black by zero assignment for all a>0; normalized direction and component ratios remain absent there.

### P11

To compare exactly the same black value against signed approaches, take D=H+ union {0} and use the forced cone black value: B_g^D=F_g on H+, B_g^D(0)=0. This is not an arbitrary signed policy or assignment on nonzero P. Algebraically it is a bijection D->D for all g>0; B_(1/g)^D is its unique inverse, and both compositions equal identity on H+ by P5 and at 0 by the assignment. No nonzero P input is admitted on D. Algebraic invertibility here does not imply continuity; the exact criteria follow.

## signed positive-side approaches to the zero plane

### P12

Fix p in P. Approach p through arbitrary x in H+; then t=L(x)->0+ and x->p is bounded. Use the same infinity norm. Identity
    ||F_g(x)||_infty=t^(g-1)||x||_infty
holds for all such x. If g>1, t^(g-1)->0 and boundedness of ||x|| implies F_g(x)->0 for every p, including origin. Thus the unique continuous extension on H0 (closure of H+) is E_g=F_g on H+, E_g(p)=0 on P. To verify continuity relative to H0, at any boundary p, any approaching boundary points have output zero and positive-side points have output tending to zero by this estimate. Interior continuity already holds. Density follows because p+t e belongs to H+ for every t>0 and approaches p. Uniqueness is pointwise by those limits.

### P13

If g=1, F_1(x)=x for t>0; hence F_1(x)->p on approach to any p in P, including origin. Unique continuous extension E_1=id on H0; its continuity is that of identity, not evaluation of 0^0. In P12/P13 the topology is the ordinary real-vector topology relative to H0.

### P14

If 0<g<1 and p!=0, ||x||_infty->||p||_infty>0. Since t^(g-1)=1/t^(1-g) diverges positively, for sufficiently near x the output norm is at least (||p||_infty/2)/t^(1-g) and diverges. This is an all-approach statement for every nonzero p in P, so no finite continuous extension at that point exists. The expression has finite values for each admitted x; divergence of the norm is not a floating-point special value. The positive scale also gives F_g(x)/||F_g(x)||_infty=x/||x||_infty->p/||p||_infty; no claim of physical meaning.

### P15

If 0<g<1 and p=0, arbitrary rates must be considered. Write x=t e+z, z=x-t e in P. As x->0, t->0+, z->0. Conversely any t->0+, z in P tending to 0 gives x in H+ tending to 0. Exactly,
    F_g(x)=t^g e+t^(g-1)z.
Therefore F_g(x) has a finite vector limit q iff z/t^(1-g) tends to q; any such q lies in P, because the second term is always in closed P. Norm divergence iff ||z||_infty/t^(1-g)->infinity, by the triangle and reverse triangle inequalities and t^g||e||->0. In particular the zero-limit condition is ||z||_infty=o(t^(1-g)); this is an equivalence for every approaching path, not an implicitly constrained rate. Arbitrary oscillatory or nonconverging scaled z is not assigned a limit.

All q in P occur as finite limits: take the symbolic path x(t)=t e+t^(1-g)q, t>0 tending to zero. It has L=t, x->0, and F_g(x(t))=t^g e+q->q. With q=0 the path is nonnegative, with q=v!=0 in P it yields a different nonzero finite limit, ruling out any path-independent finite limit at 0. Nonzero P vectors have both positive and negative entries by positivity of the weights, so the latter path is eventually signed; this is consistent with P9. More explicitly, as established in the critical review, for nonzero q a negative component of q dominates the order-t term because t^(1-g)/t=t^(-g)->infinity.

An unbounded alternative is x(t)=t e+t^((1-g)/2)v, using the same nonzero symbolic v from P1. It belongs to H+, tends to 0, and maps to t^g e+t^(-(1-g)/2)v, whose norm diverges by the reverse triangle inequality. These are analytic witness paths, not numerical cases, sample grids or executions. Taken together with the exact arbitrary-rate identity, they prove failure of a universal origin limit, without inferring universal behavior from a finite collection of paths. The finite cluster set at the origin is exactly P (the same reasoning applies to sequences). Hence no finite continuous extension at any P point for 0<g<1, in particular not on H0 or even D at origin. A cone-only black extension remains continuous.

### P16

Signed black value B_g^D is continuous at zero iff g>=1, by P12/P13/P15; B_(1/g)^D is continuous there iff 1/g>=1, equivalently g<=1. Both are continuous away from black on H+. Thus the algebraic bijection D->D is a homeomorphism iff g=1. At g>1 the forward map is continuous at 0 but its inverse is not; at 0<g<1 the forward map is not continuous there but its inverse is. This distinguishes topology from algebraic two-sided inversion. No arbitrary extension on the rest of P is needed.

### P17

On full H0, the g>1 continuous extension E_g has exact image D: interior image H+ by P3, all P to zero by P12. It is not surjective onto H0 (nonzero P is missing) and not injective (distinct 0 and v both map to 0). Thus no two-sided inverse on H0 and no inverse even as a bijection onto its actual image D. The already defined B_(1/g)^D is a right inverse of E_g over D (view its outputs in H0); the reverse composition B_(1/g)^D(E_g(x)) is x on H+ and returns zero on P, identity at 0 but defined nonidentity at every nonzero p in P. Any left inverse is impossible because the zero fiber P has multiple elements. No arbitrary representative choice is proposed. The inverse exponent 1/g<1 lacks a continuous signed black extension by P15. At g=1 E_1 is identity on H0 with itself as both-sided inverse including all P; normalized direction is still absent on P. At 0<g<1 no continuous extension to H0 exists; there is no such continuous extension pair to compose. No evaluation at L<0 or alternative extension policy is analyzed.

Summary of regimes (all relative to declared spaces):
| Regime | C extension | D=H+ union {0} | H0 continuous extension | H0 image and inverse |
|---|---|---|---|---|
| 0<g<1 | Unique continuous B_g; homeomorphism | Algebraic bijection; forward discontinuous at 0, inverse continuous | None at any P point | No continuous extension pair |
| g=1 | Unique continuous identity | Identity homeomorphism | Unique identity | H0; both compositions identity |
| g>1 | Unique continuous B_g; homeomorphism | Algebraic bijection; forward continuous, inverse discontinuous at 0 | Unique, all P maps to 0 | D; noninjective, not onto H0; right inverse over D only |

No conclusion about negative L, finite precision, NaN/Inf policy, clipping, actual reachability, or named standard follows from these limits.

## Reproduction and evidence limits

A reader can reproduce the symbolic argument without inaccessible records or execution: verify P1-P5 using linearity, exp/log and the scalar bijection; P6-P8 by positive common scaling and admitted denominators; P9-P11 by the component bound and explicit zero assignment; P12-P14 by the exact norm identity, density and eventual lower bound; P15 by the kernel decomposition, triangle and reverse triangle inequalities, and symbolic q/v paths; P16-P17 by the reciprocal-exponent continuity conditions and the exact image and zero fiber. Check the two inverse compositions on each admitted domain, all three exponent regimes, and distinguish raw absence from explicitly assigned or defined extension values. The finite cluster set and all-path conditions follow from the identities and bounds, not a finite set of witnesses.

The three counterexamples are the distinct q=0 and q=v origin limits (P15), the unbounded origin approach (P15), and the collapse of distinct 0 and v on H0 for g>1 (P17). They refute particular universal propositions, not implementation defects. Ordinary correct cases and the cone-relative black limit remain part of the result.

The underlying derivation and subsequent separate AI-led analytic review agreed on these bounded proofs and dispositions. Reported independent derivation preceded detailed author reading; shared context and directive exposure were disclosed. Chronology, blindness and independent human/model/runtime/oracle review were not verified. The public-format proof is a reuse of that accepted material, not a third derivation or a claim of independent review of these exact new bytes. See the narrative for scope, correction history and evidence classification. No actual experiment, formal test, numerical residual, new parameter example, actual source validation or qualification is supplied.
