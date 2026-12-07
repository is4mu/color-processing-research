# Exact-real ACES 2 scalar tone scale: domains, inverse admission and luminance normalization

Document version v0.3 | MATH | Responsible maintainer: is4mu

is4mu is the responsible human maintainer, directing scope and governance and responsible for approval of any release. The underlying scientific derivation, writing and critical review were primarily AI-led in separate project roles and chats. Prior context and expected outcomes were shared; independence of model, runtime, oracle and reported chronology was not established. This is not human peer review or a claim of sole human authorship. Review of the original scientific study and review of an exact public export are distinct; publication requires separate authorization.

Suggested citation upon authorized release: is4mu (responsible maintainer), *Exact-real ACES 2 scalar tone scale: domains, inverse admission and luminance normalization*, Color Processing Research, document version v0.3, intended repository `is4mu/color-processing-research`. Actual publication date, tag and file identities belong in the authorized release record; no DOI is asserted. See the [license notice](../LICENSE.md) and [exact certificate companion](aces2-tone-scale-exact-certificates.md).

## Abstract

This study presents a previously accepted exact-real analysis of the scalar tone scale in a fixed ACES 2-family source snapshot. Under positive finite parameter premises the forward expression excludes a single removable point, has a nonpositive zero fiber, and is strictly increasing on the nonnegative interval with an unattained finite upper bound. The derived positive inverse differs from the source-derived clamped expression: its domain, image, sign and round trips depend on whether the inverse cap lies below, at, or above the forward image supremum. For three specified peak settings, the exact initialization yields the first case, with a finite saturation input beyond the input mapping to the peak. The direct caller's luminance normalization is distinguished from formal unscaled numeric substitution. All findings concern admitted exact-real expressions, not actual floating-point execution, a verified release, or complete Output Transform behavior.

## 1. Documentary model, scope and attribution (TS-01)

The fixed public source snapshot is aces-aswf/aces-core commit 069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80, tree fcf1a9ee50622b6483e1e6f61e0595d1044c548c, dated 1 September 2026 UTC (19:01:05Z). It belongs to the ACES 2 family: historical observations include transform identifiers v2.0/a2.v1 and the first CHANGELOG heading Version 2.0 (4 April 2025). Earlier attempts to establish an exact release tag were inconclusive (empty release collection, rejected tag-list request, particular candidate tag probes not found and unavailable tags page). This does not establish absence of tags. No verified tagged release, latest-version assertion, distributed binary equivalence or raw publisher authentication follows.

The historical author and separate AI-led reviewer inspected only the relevant pinned source ranges and limited documentary context on 7 December 2026 JST. The source locations are [Tonescale](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/lib/Lib.Academy.Tonescale.ctl) lines 1–97: structure 14–27, initialization 30–74 (constants 34–43, relations 46–58, assignments 60–71), forward 77–86 and inverse 88–97; [OutputTransform](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/lib/Lib.Academy.OutputTransform.ctl) lines 61, 532, 534, 536, 550, 552, 554 (from bounded ranges 1–100 and 510–575), for the reference luminance definition and direct scalar caller scaling only. The fixed [CHANGELOG](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/CHANGELOG.md) first version heading supplies version context. The historical records report matching returned-text sizes and digests for five allowed text retrievals; range-text digests and full-file object metadata are distinct, returned strings lacked terminal LF, and no independent raw-byte authentication was established. The indexed/rendered documentation was not a raw HTML byte artifact. No source, documentation or issue retrieval was undertaken for this consolidation.

The source headers attribute copyright to Contributors to the ACES Project and specify Apache-2.0; see the [pinned LICENSE](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/LICENSE). A bounded historical license/header check on 7 December 2026 found only the conventional LICENSE basename among LICENSE/NOTICE/COPYING in the fixed tree metadata, not a comprehensive audit of notices or distributions. Apache-2.0 §4 sets conditions when distributing copies or derivatives, including the license, relevant notices, notices of modifications where applicable and any pertinent NOTICE attribution. ACES Documentation, *Tone Mapping* (10 September 2025), was observed on 7 December 2026 at its [official page](https://docs.acescentral.com/system-components/output-transforms/technical-details/tone-mapping/) and displays a [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) footer. Those terms govern respective third-party material, not a grant over that material by this research. The documents here are independent mathematical exposition and necessary definitions/facts, not copies of CTL, source comments, documentation/issue wording, images, code, tables or original files. Applicable permissions and notices must be resolved before release if protected or derivative material is involved. No special permission, legal certification or endorsement is asserted.

The mathematical assumptions are finite real inputs and positive finite parameters as stated below. Literal decimal parameters are modeled as exact mathematical values, not CTL floating-point words. Max/min are real operations; for b>0, b^p=exp(p ln b), and 0^p=0 for p>0. Square roots are nonnegative; division by zero is not admitted. Do not identify mathematical zero with signed floating zero or assign actual NaN/Inf/exception behavior. Compare exact equality, strict order and composition admission, with no numerical tolerance or finite sampling. The documentation's design goals, the observed source expressions and this conditional mathematical model are separate. Neither the entire Output Transform nor actual code execution is evaluated.

## 2. Exact forward scalar model

### 2.1 Definitions, admission, plateau and monotonicity (TS-02)

Let finite n_r,m_2,s_2,t_1,g>0. For readability write r=n_r, m=m_2, s=s_2, t=t_1, p=g (not r_hit or initializer's m). n,u_2 positive finite will be added only for the inverse cap. Treat decimal literals as exact reals, not actual CTL float bit patterns. Let x be the dimensionless scalar input coordinate (caller §4.4); define

    a(x)=max(0,x)/(x+s),
    f(x)=m a(x)^p,
    phi(v)=v²/(v+t)   for v≥0,
    H(x)=max(0,phi(f(x))),
    P(x)=r H(x).

P is physical luminance coordinate in cd/m² by source return and call context, H normalized. No assumption that real display attains the full mathematical image. Evaluate the expressions as written, not an algebraic extension that deletes an inadmissible division.

For x=-s, numerator max(0,-s)=0 and denominator=0; ratio undefined. This is a removable exact-real hole, not permission to assign 0/0. For x≤0, x≠-s, numerator is zero and denominator nonzero (possibly negative); exact zero ratio, positive power zero, flare denominator t>0, H=0. In exact reals zero has no sign. For x>0, 0<x/(x+s)<1 so f∈(0,m). In all admitted cases f≥0, f+t>0, phi≥0 and outer max does not change result. Thus D=R excluding {-s} is the exact finite-real domain. P is finite/nonnegative there, with zero preimage (-∞,0] excluding {-s}. Positive output iff x>0.

For 0≤x1<x2,

    x2/(x2+s)−x1/(x1+s)=s(x2−x1)/((x2+s)(x1+s))>0.

Positive powers strictly increase on [0,∞), including zero by their continuous extension. Also phi'(v)=v(v+2t)/(v+t)²>0 for v>0, phi(0)=0 and phi(v)>0 for v>0; equivalently the difference for 0≤v1<v2 is (v2−v1)(v1 v2+t(v1+v2))/((v2+t)(v1+t))>0. Thus H and P strictly increase on [0,∞), nondecrease on D with equality for x1<x2 exactly if both are nonpositive. In particular x=-s/2 and 0 are distinct admitted inputs both giving 0, an exact counterexample to global injectivity/strict increase. No need for derivative at the excluded point.

### 2.2 Continuity, range and limits (TS-03)

Each admitted expression is continuous relative to D, including at zero (right limit zero, left constant zero). At x=-s both one-sided limits are zero since a punctured neighborhood is nonpositive. The unique continuous extension across this hole sets H(-s)=0 (and P=0), but the source expression remains undefined there. As x→-∞, H=0; no divergence at the removable hole. As x→+∞, x/(x+s)→1 from below, f→m from below, and

    A=phi(m)=m²/(m+t)>0,  lim H(x)=A,  lim P(x)=r A.

At finite positive x, f<m implies H<A. At x=0, H=0; on [0,∞), continuity and strict order plus the limiting value imply H([0,∞))=[0,A), H((0,∞))=(0,A). Hence full image H(D)=[0,A), P(D)=[0,rA). Neither upper bound is attained; both are horizontal asymptotes on the unbounded positive real domain. No vertical asymptote at -s. This is an exact-real property of isolated helper, not a conclusion about whether an external all-float or non-asymptotic design goal is violated by a particular implementation or its actual domain. Every y∈(0,A) has exactly one positive preimage; zero has the above nonunique fiber. Nothing outside [0,A) has a preimage. P has identical classification after positive scaling by r.

### 2.3 Mathematical positive inverse (no clamp) (TS-04)

For y≥0, solve y=phi(v) for v≥0:

    v²−yv−yt=0,
    h(y)=(y+sqrt(y(4t+y)))/2.

The square root exists; h(0)=0. For y>0, sqrt(y²+4ty)>y, so the other quadratic root is negative and h>0. Substitution (or quadratic equation with v+t>0) gives phi(h(y))=y, and uniqueness of phi on [0,∞) gives h(phi(v))=v for v≥0. Thus h is continuous strictly increasing (direct formula or inverse of continuous strict phi) and h(A)=m. For y∈(0,A), 0<h<m and

    (h/m)^(1/p)=x/(x+s),
    k(y)=s/((m/h(y))^(1/p)−1).

The base is positive, denominator positive, hence k>0. Algebraically solve for x; converse by substitution into f and phi with admissible positive powers. Thus k is unique mathematical inverse H:(0,∞)↔(0,A); P's positive inverse is k(L/r) for 0<L<rA. Strict order/continuity of k follows from the inverse relation, or decreasing positive denominator and reciprocal. As y↓0, h→0+, (m/h)^(1/p)→+∞, k→0+. As y↑A, h→m−, denominator→0+, k→+∞. Extension k(0)=0 is the inverse at zero for H restricted to [0,∞). Every right inverse K:[0,A)→D of H must equal k on (0,A), because positive fibers are singletons; at zero K(0) may be any member of (-∞,0] excluding {-s}. Conversely every such choice is a right inverse. The positive-side limit of k is zero, so only the choice K(0)=0 is continuous at zero; it gives the unique continuous right inverse of H over its actual image. This extension is not evaluation of the source inverse formula. No left/two-sided inverse of full H or P exists because the plateau is noninjective. No finite inverse at y=A exists because unattained.

## 3. Source-derived inverse, clamp, domain and composition

### 3.1 Raw inverse coordinate and exact expression admission (TS-05)

Add finite n>0 and u_2>0 independent of m,s,t,p,r for this general conditional theorem. Let C=n/(u_2 r)>0. For finite real raw input z (the raw coordinate is distinguished from physical luminance in §4.4), define

    Z(z)=max(0,min(C,z)),
    I(z)=s/((m/h(Z(z)))^(1/p)−1).

The square root part is always real and finite, since Z∈[0,C]. However z≤0 implies Z=0 and h=0; m/h is undefined in reals. For positive z, Z>0, h>0 and m/h positive finite. The denominator vanishes iff h=m iff Z=A, since positive power is strict. Thus exact raw inverse admission is {z>0 : min(C,z)≠A}. Actual Inf/NaN/zero or exception under actual arithmetic not inferred. At 0 the positive right limit exists and equals 0 for any C>0; one may extend the clamped expression continuously by setting zero on z≤0 (factor extension via Z and chosen zero representative). This is not an evaluated source expression and values at negative raw z are not determined by continuity at 0 alone. No finite continuous extension at Z=A where the positive denominator approaches zero; where both sides admitted, limits diverge with opposite signs. No actual IEEE/CTL claims.

For 0<Z<A, I=k(Z)>0, with H(I)=Z. For Z>A, h>m, hence 0<(m/h)^(1/p)<1, denominator strictly between -1 and 0, I<-s. It is an admitted negative x in D with H(I)=0, not a mathematical positive inverse. On either side of A the denominator strictly decreases as Z increases; reciprocal s/d has derivative -s/d² in d or elementary order, so the inverse expression is strictly increasing on each open side. On Z>A, as Z↓A, I→-∞; it approaches -s from below as Z→∞ in the comparison expression, though actual cap is finite and -s never attained. For C>A, global nondecrease fails across A because positive values on the left are followed by negative values on the right. This is conditional, not a finding that initialized parameters realize C>A.

### 3.2 Full raw inverse case classification (TS-06)

Let X_C=k(C)>0 when C<A. If C>A, write B_C=s/((m/h(C))^(1/p)−1)<-s.

| Relation | Exact raw domain | Image | Order / endpoint behavior |
|---|---|---|---|
| 0<C<A | (0,∞) | (0,X_C] | continuous, strict on (0,C], constant on [C,∞); 0 not attained; limit at 0+ is 0 |
| C=A | (0,A) | (0,∞) | continuous strict; tends to +∞ at A−; all z≥A undefined |
| C>A | (0,A) union (A,∞) | (0,∞) union (-∞,B_C] | continuous relative to domain, strict on (0,A) and (A,C], constant on [C,∞); at A− +∞ and A+ −∞; no global nondecrease |

All z≤0 undefined in every case. At C<A, endpoints z=C and z>C share X_C, exactly finite saturation. At C=A, clamp is at singularity rather than finite output. At C>A, z=A is only positive excluded argument, and z≥C gives B_C (negative). For C>A exact witness z=(A+C)/2 lies in (A,C) and produces I<-s, H(I)=0. No assumption that source initialization admits this case. In no case does I output exactly x=0 or x=-s in the unextended expression. All image claims follow from the continuous order and endpoint limits in §§2.3,3.1, with finite C saturation; the negative-side comparison limit at infinity is not a claim that raw z can bypass clamp.

### 3.3 Compositions in normalized coordinate (TS-07)

For H(D), inverse input z=H(x). At every admitted nonpositive x, H(x)=0, and I(H(x)) is absent because h=0. At x=-s, H itself absent. For x>0, H(x)∈(0,A) and 0<Z≤H(x)<A, so I(H(x)) exists and is positive. For C≥A, cap does not act, I(H(x))=x for all x>0. For C<A,

    I(H(x))=min(x,X_C) for all x>0,

because strict increasing H crosses C uniquely at X_C. Identity set (0,X_C], defined nonidentity (X_C,∞), signed difference X_C−x<0 there. No lower branch mismatch is assigned to undefined zero. Exact counterexample to universal positive identity with active cap: x=2X_C gives H(x)>C, I(H(x))=X_C≠2X_C; operands exact functions of parameters and X_C>0 proved. Positive control x=X_C yields equality. If a continuous zero extension of I were adopted, nonpositive admitted x would be mapped to 0, only x=0 reconstructed; this is a hypothetical representative, not source behavior.

For raw z where I is defined, I(z)∈D, so H∘I is admitted exactly on the raw inverse domain. If 0<Z<A, H(I(z))=Z. If Z>A, H(I(z))=0 by its negative admitted output. If Z=0 or Z=A, composition absent. Consequently:

| Relation | H∘I exact identity | Defined nonidentity | Absent (finite z) |
|---|---|---|---|
| C<A | (0,C] | (C,∞), result C and signed difference C−z<0 | (-∞,0] |
| C=A | (0,A) | empty | (-∞,0] union [A,∞) |
| C>A | (0,A) | (A,∞), result 0 and signed difference −z<0 | (-∞,0] union {A} |

In C<A an exact counterexample to universal raw round-trip identity is z=2C: H(I(2C))=C≠2C, with z=C exact positive control. In C>A the single z=(A+C)/2 witness in §3.2 also demonstrates the negative-output failure of inverse interpretation. For z=0, absence rather than finite error; for z=A singular if C≥A. For C<A, z=A is not singular: Z=C<A and composition is defined nonidentity. The forward map H and the clamped I are mutual inverses on the maximal matched admitted positive ranges: (0,X_C]↔(0,C] for C<A, (0,∞)↔(0,A) for C≥A. This does not mean full source I is a two-sided inverse. Nonpositive fibers, clamp saturation, singular/undefined inputs, and numerical error are separate categories.

## 4. Exact initializer and caller normalization

### 4.1 Necessary initialization relations and restrictions (TS-08)

Use initializer's own notation here, different from shorthand m,s,r,p of §2. From fixed Tonescale lines 34–58,69–71 set literal real constants

    n_r=100, g=23/20, c=9/50, c_d=10013/1000,
    w_g=7/50, t_1=1/25, r_min=128, r_max=896,
    k_0=n/n_r, m_0=k_0,
    R_h=r_hit=128+768 ln(k_0)/ln(100),
    m_1=h(m_0) with t=t_1,
    u=(R_h/(R_h+m_1))^g,
    m_init=m_1/u,
    w_i=ln(n/100)/ln 2,
    c_t=(c_d/n_r)(1+w_i w_g),
    g_ip=h(c_t),
    q=(g_ip/m_init)^(1/g),
    g_ipp2=m_1 q/(1−q),
    w_2=c/g_ipp2,
    s_2=w_2 m_1=c(1−q)/q,
    u_2=(R_h/(R_h+s_2))^g,
    m_2=m_1/u_2.

Here h is the same positive quadratic root function as §2.3 with t_1, and m_init denotes the intermediate source m, not m_2. Simplifications of u, u_2 and g_ipp2 valid only with m_1>0, denominator nonzero, etc.; do not use them to hide an undefined original expression. ln ratios express the same log ratio as source if positive arguments and common log base; source log10 for log_peak distinguished. No undocumented helper semantics assumed: usual mathematical real log, sqrt, pow. Sufficiency conditions for the positive parameter proof: n>0, R_h>0, c_t>0, g_ip<m_init, all fixed positive literal constants as above. Then m_0>0, positive sqrt arguments m_0(m_0+4t_1), c_t(c_t+4t_1); m_1,g_ip>0. ln(k_0) and log10(k_0) finite, ln(100),ln2 positive, m_1 nonzero; original R_h/m_1 ratios positive, sum +1 positive, u∈(0,1); m_init>m_1>0; q∈(0,1), original denominator q−1 strictly negative and g_ipp2>0; w_2,s_2>0, original sum R_h/m_1+w_2 positive, u_2∈(0,1), m_2>0. All real finite. These are sufficient conditions for the analyzed positive family, not claimed necessary for every mathematically evaluable or floating initialization outside scope. No arbitrary peak analysis.

### 4.2 Exact certificates for the three admitted peaks (TS-09)

For n=100,1000,4000, k_0 respectively 1,10,40. The following inequalities settle the required initialization without transcendental numerical approximations:

| n (cd/m²) | k_0 | R_h exact expression / bound | w_i exact expression / bound |
|---:|---:|---|---|
| 100 | 1 | 128 | 0 |
| 1000 | 10 | 128+768/2=512 (ln100=2ln10) | ln10/ln2, 0<w_i<4 since 1<10<16 |
| 4000 | 40 | 128+768 ln40/ln100, 128<R_h<896 since 1<40<100 | ln40/ln2, 0<w_i<6 since 1<40<64 |

In all cases R_h≥128>0 and 0≤w_i<6 (strict upper from 40<64=2^6). Thus

    0< c_t=(10013/100000)(1+(7/50)w_i)
       < (10013/100000)(1+6·7/50)
       = (10013·46)/(100000·25)
       = 460598/2500000 < 1 ≤ m_0.

Exact witnesses: denominators positive; 460598<2500000; 10013,46 positive. The previously reproduced integer products and positive comparison margin are 10013·46=460598, 100000·25=2500000 and 2500000−460598=2039402>0 (see companion §3). Lower bound 10013/100000>0. No log approximation or tolerance. h(y) continuous strictly increasing, so 0<g_ip=h(c_t)<h(m_0)=m_1<m_init since u∈(0,1). For completeness m_1>m_0≥1 (sqrt(m_0²+4m_0 t_1)>m_0) and m_1<m_0+t_1 (compare squares with (m_0+2t_1)², positive difference 4t_1²). These are strict exact bounds, not computed machine values. Therefore 0<q<1 and every sufficiency condition in §4.1 holds for each of the three peak values. No separate numerical power evaluation is necessary. g>0, t_1>0, m_2,s_2,u_2,n_r,n positive finite; no singular initialization in this declared exact-real three-case proof. Actual rounded initializer and representation UNKNOWN/NOT_RUN. n=48 or other peaks not assessed.

### 4.3 Clamp versus asymptote and exact controls at initialized parameters (TS-10)

Using 0<u_2<1 and m_1=h(m_0), derive phi(m_1)=m_0=m_1²/(m_1+t_1). Define A=phi(m_2) and C=n/(u_2 n_r)=m_0/u_2. Then

    C=m_1²/[u_2(m_1+t_1)],
    A=m_1²/[u_2(m_1+u_2 t_1)].

Because u_2>0, t_1>0 and u_2<1, denominator of A is strictly smaller and both positive. Equivalently

    A−C=m_1² t_1(1−u_2)/
          [u_2(m_1+u_2 t_1)(m_1+t_1)]>0.

Also C>m_0>0. Thus all three fixed peaks satisfy 0<m_0<C<A, the first case of §3.2, without numerical comparison of evaluated powers. In physical units n< n_r C=n/u_2< n_r A, strict. This does not assert actual display above peak or pipeline reachability. Source's forward_limit assigned 8R_h and inverse_limit assigned C, log_peak assigned log10(k_0); scalar forward expression does not reference forward_limit; scalar inverse recomputes C directly rather than reading inverse_limit. Do not infer any other callers or limit enforcement. For these three cases 8R_h positive finite, log_peak finite, no code path claim.

By the defining u_2=(R_h/(R_h+s_2))^g and m_2=m_1/u_2, at x=R_h>0,

    f(R_h)=m_2 u_2=m_1,
    H(R_h)=phi(m_1)=m_0,
    P(R_h)=n_r m_0=n.

Since m_0<C<A and H strictly increases on [0,∞), X_C=k(C)>R_h and finite. The exact control I(m_0)=R_h is admitted (clamp inactive), gives H(I(m_0))=m_0 and P(I(m_0))=n. At x=X_C, H=C, P=n_r C, I(C)=X_C; above X_C the normalized round trip saturates as proved. These are symbolic equality and limit controls for n=100,1000,4000, not measurements or additional parameter sweeps. No assertion of exact grey anchoring, toe/shoulder perceptual fit, table agreement or numeric saturation threshold. The mathematical D and C comparisons are based on the source-derived literals, not actual float arithmetic.

### 4.4 Direct caller scaling and raw-versus-physical round trips (TS-11)

The historical source observation at Tonescale line 88 concerns the description of the inverse input as a physical luminance; the forward expression at line 85 multiplies by n_r. A descriptive unit label is not by itself a mathematical inverse contract. Actual direct caller observations at fixed OutputTransform line 61 (ref_luminance R_ref=100); 532 converts J to Y then divides by R_ref; 534 passes that dimensionless scalar to tonescale_fwd; 536 sends its physical-valued result to Y_to_J. At 550 the inverse extracts a luminance coordinate, 552 divides it by R_ref before tonescale_inv, 554 multiplies the returned linear scalar by R_ref before converting back to J. Only these conversion factors are studied. No JMh transform, chroma, gamut, actual caller-domain or complete-pipeline inverse claim.

For scalar forward P=rH (r=n_r) and physically labelled luminance L, define the caller-normalized inverse J_L(L)=I(L/R_ref). In general R_ref>0 and r>0, P∘J_L(L)=r H(I(L/R_ref)); J_L(P(x))=I((r/R_ref)H(x)). The normalization matches H as a function on the full positive domain when R_ref=r; the source fixes both 100 as exact real literals. For fixed peaks, therefore

    J_L(P(x))=I(H(x))=min(x,X_C) for x>0,
    P(J_L(L))=r min(C,L/r)=min(L,rC) for L>0.

On the second composition, admissible L>0 since C<A, identity set (0,rC] and defined nonidentity (rC,∞); for L≤0 absent. On the first, x=-s_2 forward absent, remaining nonpositive x inverse absent, positive identity (0,X_C] and defined nonidentity above X_C. At P=0 (e.g. x=0), raw inverse denominator h=0 in exact expression; J_L(0) absent. The source caller's scale addresses units but does not eliminate plateau, hole or cap. Positive controls at R_h and L=n established in §4.3. If a hypothetical continuous zero extension is used, the zero representative can be recovered; this is not the source expression. In general C≥A cases, use §3.3 with L/r under R_ref=r: physical identity and undefined sets are the raw sets scaled by positive r; for Z>A physical output zero. For different R_ref the formulas above hold with the explicit ratio, not an assumption of inverse agreement.

Formal unnormalized numerical substitution I(P(x)) is a different composition, not the actual caller or a dimensionally endorsed use. For x>0, v=min(C,rH(x))>0. If v=A, inverse absent; if v<A, I(P(x))=k(v)>0, equal to x iff v=H(x) by strict order; if v>A, I(P(x))<-s and cannot equal positive x. Nonpositive admitted x yields inverse absence, x=-s forward absence. Conversely P(I(z))=rZ for 0<Z<A, zero for Z>A, absent otherwise. It equals the original numeric z only where defined and rZ=z (positive branch); this does not establish a physical inverse contract. For initialized r=100, C<A, raw unscaled I(P(x)) for x>0 is strictly above x when H(x)<C (both cap and rH exceed H), equals x at H=C, and below x when H>C. Thus only x=X_C is identity, with exact absence on nonpositive x. One material exact counterexample to direct unscaled positive inverse identity is x=R_h: H=m_0<C, r>1, min(C,r m_0)>m_0, and k strictly increasing, so I(P(R_h))>R_h, in contrast to I(P(R_h)/100)=R_h. No actual caller unscaled behavior is alleged. Physical-to-physical composition must use L/R_ref, not the raw inverse argument as a cd/m² quantity. No assertion of actual call-site numerical reachability, additional graph unit consistency or specification breach.

## 5. Related work, contribution and evidence limits (TS-12)

The official *Tone Mapping* documentation (page dated 10 September 2025; observed 7 December 2026) describes a J-only tone-mapping stage, a Michaelis–Menten-type curve and peak-dependent parameters. It gives objectives for curve shape, increasing and continuous response, supported input domain and asymptotes, with example peaks including the three used here. These are design context, not demonstrated normative requirements for this isolated finite-real expression at arbitrary reals, exact source snapshot correspondence, or binary behavior. No documentation table, figure, alternate numerical result or design-objective violation is inferred.

The earlier public [aces-core issue #160](https://github.com/aces-aswf/aces-core/issues/160), opened 16 January 2026 and observed 7 December 2026, discusses a mismatch between the standalone inverse's luminance description and the direct caller's normalization, noting normalization in the complete pathway. Its linked source revision c6c021b558a9c54f22e60937c9c8a1b69bf4a2b0 differs from the pin studied here. That discussion was already known before the original independent review, and was not used as proof, an actual result at the studied pin, or a verified need for a patch. Its open status at the bounded observation is historical, not a statement of current status. No issue interaction or new source lookup is part of this consolidation.

The contribution is explicit reproducible analysis of the admitted finite-real domains, zero fiber, actual image, inverse and cap cases, composition admission, exact three-case initialization and direct normalization distinction. The earlier curve formulation and unit-contract concern are credited as existing background. This bounded related-work check of official documentation and prior discussion is not a comprehensive search and establishes neither novelty, priority nor absence of prior results. The [sRGB study](srgb-transfer-functions.md) and [HDR study](hdr-transfer-functions.md) are earlier distinct mathematical models; their proofs and files are unchanged. There is no cross-model performance, color-quality or implementation comparison.

The original scientific report was accepted after separate AI-led author and critical reviewer roles examined the fixed source/model and exact proof. The original review matched all 45 ledger dispositions (including administrative and limitation entries); seven exact counterexamples were adjudicated, not seven actual software defects. There were no required or editorial scientific corrections. Reviewers reported source-first derivation and exact integer checks, with prior context and expected outcomes disclosed. Verified blindness, independent chronology, different model/runtime/oracle, independent human review and peer review are not established. The separate scientific acceptance and the independent review of an exact public packet are distinct activities, and neither alone authorizes release. The companion reuses the accepted comparisons and witnesses; no new proof or numerical computation is reported for this editorial consolidation.

Actual testing NOT_RUN; actual precision, rounded constants, floating-point evaluation, implementation bug or reachability, CTL/OCIO agreement, full JMh/chroma/gamut or other transform behavior, normative conformance, qualification, tolerances, performance, perception and production consequences remain UNKNOWN or outside scope. The three peaks are the only initialized settings evaluated; no arbitrary-peak, version, all-float-domain or system-wide result is claimed. A finite-real asymptote, removable hole, zero fiber, absent composition, or defined nonidentity is not by itself evidence of an actual software defect. The mathematical proofs are reproducible from this packet alone; source-context checking and permission are separate. Prior tag-lookup failures and bounded text/identity limitations are retained above. No source access, execution, code modification, new study or external report was needed for the consolidation.

## References

- Contributors to the ACES Project, aces-aswf/aces-core, ACES 2-family snapshot 069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80 (1 September 2026 UTC), [Tonescale](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/lib/Lib.Academy.Tonescale.ctl) lines 1–97, [OutputTransform](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/lib/Lib.Academy.OutputTransform.ctl) direct locators in §1, [CHANGELOG](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/CHANGELOG.md) first version heading, and [Apache-2.0 LICENSE](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/LICENSE). Historical source observations recorded 2026-12-07. Not a verified release.
- ACES Documentation, *Tone Mapping*, 2025-09-10, sections Tone-mapping, Requirements, Tone-mapping Function, Values, [official page](https://docs.acescentral.com/system-components/output-transforms/technical-details/tone-mapping/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) footer; observed 2026-12-07.
- aces-aswf/aces-core, [issue #160](https://github.com/aces-aswf/aces-core/issues/160), opened 2026-01-16; observed 2026-12-07. Earlier discussion of inverse unit normalization at a different revision, not proof or new source access.
