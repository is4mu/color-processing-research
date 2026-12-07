# Exact-real sRGB transfer-function consistency and ideal rounding

Document version v0.1 | MATH | Responsible maintainer: is4mu

is4mu is the responsible human maintainer, directing scope and governance and responsible for approval of any release. Research derivations, writing and critical review were conducted primarily by AI in separate project roles and chats. Shared context, prior familiarity and expected outcomes were disclosed; independence of models, runtimes, oracles and reported chronology was not established. This is not independent human mathematical review or peer-reviewed publication, and does not imply sole human authorship or that the maintainer has already manually inspected or approved the exact final text.

Suggested citation: is4mu (responsible maintainer), *Exact-real sRGB transfer-function consistency and ideal rounding*, Color Processing Research, document version v0.1, intended repository `is4mu/color-processing-research`. Actual publication date and file identities are recorded only in an authorized release record/tag; no DOI or live public URL is asserted. See the [scoped license notice](../LICENSE.md).

## Abstract

This study consolidates four previously completed and critically reviewed mathematical investigations: a general two-piece linear/power family, a fixed documented normalized scalar sRGB-related pair, its exact residual extrema and ideal single-final-rounding detectability, and ideal binary16 separately rounded transforms. We prove exact domains, endpoint ownership, images, invertibility and composition identity sets, then classify represented inputs under declared mathematical numerical grids. The linear-light and encoded real round trips disagree with identity precisely on two half-open intervals; their positive maximum absolute residuals have strict rational enclosures. None of those intervals contains a binary16 numerical input, but staged binary16 round trips fail both universal identities. The second branch is unchanged by intermediate rounding for every admitted binary16 input. These results do not establish actual finite arithmetic or implementation behavior.

## 1. Question, source and scope (SRGB-01)

The question is what exact mathematical properties, discrepancies and ideal rounding effects follow from the declared scalar normalized transfer formulas. The historical documentary basis is the dated W3C draft [1], §§10.2, 10.3 and 19. Earlier documentary inspection recorded the decoder in the specification body, linear-light coordinate context, and non-normative sample functions in §19. Author and separate reviewer reported matching indexed-document version, context and formula transcription; raw HTML bytes, archive authenticity and a raw-document hash were not established. A subsequent bounded editorial source-context check on 7 December 2026 corroborated the dated draft/status via its publication history and the literal constants and lower-branch equality predicates for normalized nonnegative scalar input. The decoder appears in §10.2, §10.3 provides linear-light context, and §19 supplies non-normative sample encoding functions. The sample encoder is not an independent normative encoding requirement. The later check used retrieved/indexed HTML, not an authenticated original byte stream; neither historical inspection nor corroboration establishes raw bytes/hash, IEC equivalence, normative precision requirements, actual JavaScript arithmetic or CSS pipeline/product conformance. The dated Candidate Recommendation Draft is work in progress. This study uses original mathematical exposition, not reproduced source code or prose.

The cited W3C source is *CSS Color Module Level 4*, Candidate Recommendation Draft, 4 December 2026, copyright © 2026 World Wide Web Consortium (W3C), [dated edition](https://www.w3.org/TR/2026/CRD-css-color-4-20261204/) and [Software and Document license — 2023 version](https://www.w3.org/copyright/software-license-2023/). This study is an independent mathematical restatement, not reproduced W3C prose or code, a normative derivative specification, or an endorsed W3C product. The source's own terms and notices apply to source material; a link does not replace any full notice required for copying protected expression.

Treat decimal constants as exact rational reals. Use x for normalized nonnegative linear-light scalar and y for normalized nonnegative encoded scalar, with separate domains X=[0,1] and Y0=[0,1]. They have the same numerical interval but different meanings. All maps below are mathematical scalar functions, not an assertion about a software color pipeline, extended or negative signals, signed zero, code words or physical luminance. Real powers of positive z mean exp(p ln z); use reciprocal positive exponent identities only on admitted positive bases. Exact comparisons have no tolerance. The only rounding is the explicitly specified ideal numerical Q in later sections; no rounded constants, inputs, internal operations, power evaluations or actual comparisons are assumed.

## 2. A general branch lemma (SRGB-02)

For finite real a,b,p>0, c real and 0<t<1, define F(x)=a x for 0≤x≤t and b x^p+c for t<x≤1. Put T=t^p, L=at>0, U=bT+c, V=b+c>U, J=U−L, m=bp t^(p−1). The lower branch owns the join: F(t)=L, not U unless J=0. F(0)=0 and F(1)=V. Both branches are continuous and strictly increasing on their own intervals.

Continuity at t holds iff J=0, since the right limit is U and the actual value and left limit are L. The exact images are [0,L] and (U,V]. Global strict increase and global nondecrease each hold iff J≥0: across the join, for x1≤t<x2, F(x1)≤L≤U<F(x2) suffices; if J<0, right-hand values sufficiently near t are smaller than F(t), contradicting both. If J<0 and V≥0 the images overlap (min(L,V) belongs to both), hence F is not injective. If additionally U>0 and V=1≥L, their union is [0,1] with overlap (U,L]. If J>0 a gap (L,U] is missing between branch images; if J=0 there is no gap. Endpoint normalization V=1 alone does not imply continuity, injectivity or full coverage. In the nondecreasing family with V=1, coverage of [0,1] is equivalent to J=0. These conditions are not asserted for shifted-power branches outside this family.

Interior derivatives are a and bp x^(p−1). The actual right difference quotient at t is J/h+b[(t+h)^p−t^p]/h for h>0; if J≠0 it diverges with the sign of J, despite a finite right branch slope m. Thus finite differentiability at t iff J=0 and a=m. The stated family then has continuous first derivative, using finite one-sided derivatives at closed endpoints. We use the join/branch/derivative conditions in the fixed pair; the more general parameter classifications and inverse derivatives from the underlying family study are not required for this paper. No generalized replacement threshold or modified transfer curve is proposed.

## 3. Fixed exact pair (SRGB-03)

Use the exact constants

| Symbol | Exact value | Decimal label when applicable |
|---|---|---|
| a | 323/25 | 12.92 |
| b | 211/200 | 1.055 |
| k | 11/200 | 0.055 |
| p | 5/12 | 1/2.4 |
| q | 12/5 | 2.4 |
| t | 7827/2500000 | 0.0031308 |
| s | 809/20000 | 0.04045 |

Here b=1+k and pq=1. Define branch expressions H(x)=b x^p−k on the positive comparison interval [t,1], and P(y)=((y+k)/b)^q on the necessary positive-base comparison arguments. In the actual transforms:

    E(x) = a x      for 0≤x≤t
           H(x)     for t<x≤1

    D(y) = y/a      for 0≤y≤s
           P(y)     for s<y≤1.

Both maps are initially real-valued and total on their declared input intervals. Their actual images are derived below. Lower branches own equality. H(t) and P(s) are comparison/limit expressions, not the actual upper-branch values of E(t) and D(s). Define

    L=at=2528121/62500000, U=H(t),
    v=s/a=809/258400,
    w=P(s)=(1909/21100)^(12/5),
    r=P(L)=(5965621/65937500)^(12/5),
    m=bp t^(p−1).

The six exact sign certificates in companion §1 establish

    0<U<L<s<1, 0<t<r<v<w<1, m<a.

The rational identities (L+k)/b=5965621/65937500, (s+k)/b=1909/21100, bp/a=1055/31008 and k/b=11/211 are used there. With the positive branch bases, P(H(x))=x and H(P(y))=y on the relevant comparison arguments. Such algebraic identities do not establish identities of the actual piecewise functions unless the selected branches are admitted.

## 4. Continuity, actual images and inverses (SRGB-04)

The general lemma applies to E with c=−k, terminal V=1. E(0)=0, E(1)=1, E(t)=L, right limit U<L. E is discontinuous, each branch strictly increasing, globally neither nondecreasing nor strictly increasing (also not nonincreasing). Its exact image is [0,L] union (U,1]=[0,1]. Values y in [0,U] have only a lower-branch preimage, y in (U,L] have exactly two, y in (L,1] have only an upper-branch preimage; U is attained on the lower branch only. In particular E(t)=E(r)=L, since r>t and H(P(L))=L. Thus E is onto but not injective; no global left or two-sided inverse on X exists. The documented D(L)=t selects the lower preimage in this example.

D is a shifted-power map, not an application of the general unshifted family theorem. It has D(0)=0, D(1)=1, D(s)=v and right limit w>v, hence is discontinuous. Lower branch strictly increasing because a>0, upper branch because the positive base and positive power increase. Across s, D(y1)≤v<w<D(y2) when y1≤s<y2. Thus D strictly increases on all Y0, is injective, with actual image Z=[0,v] union (w,1]; (v,w] is absent from that image, v is attained, w is not. D is bijective onto Z, not onto X.

The unique actual inverse K:Z→Y0 is a x on [0,v], H(x) on (w,1]. For the lower branch a x≤s and D(a x)=x; for the upper branch H(x)>s and P(H(x))=x. Conversely if y≤s then D(y)≤v and K(D(y))=y; if y>s then D(y)>w and K(D(y))=y. K strictly increases and is continuous in the relative topology (the two components are relatively clopen, and each formula is continuous there). D is discontinuous, so the pair is not a homeomorphism of full closed intervals. K is absent on (v,w], not assigned a repaired gap value. On Z, E=K on [0,t] union (w,1]; E<K on (t,v] by §5. No numerical inverse comparison on (v,w], where E exists but K does not.

## 5. Exact two-direction round trips (SRGB-05)

Define the comparison h(x)=H(x)−a x on [t,1]. h(t)=U−L<0 (not the actual E residual at t). On (t,1), h'(x)=bp x^(p−1)−a≤m−a<0 since p−1<0 and x≥t. By the mean value theorem h strictly decreases, remains negative throughout [t,1], and has no root in the relevant cross-branch regions. No claim about algebraic roots outside this comparison interval.

Define T_x=D∘E on X and T_y=E∘D on Y0. Both admitted everywhere because E(X)=Y0 and D(Y0)=Z⊂X.

For T_x, E's lower branch never reaches s since L<s. On its upper branch H strictly increases and H(w)=s, so the second D uses its lower branch through w (including equality), upper after w. For T_y, D's lower branch crosses t precisely at y=L because D(L)=t and L<s. D's upper branch returns >w>t so the second E is upper there. In chronological branch order, the partitions are:

| Composition | Lower/lower | Lower/upper | Upper/lower | Upper/upper |
|---|---|---|---|---|
| T_x | [0,t] | empty | (t,w] | (w,1] |
| T_y | [0,L] | (L,s] | empty | (s,1] |

Lower/lower gives identity by linear cancellation; upper/upper by the positive reciprocal-power identities. Cross-branch residual (output minus original in the same coordinate) is h(x)/a in T_x and h(y/a) in T_y, strictly negative by the comparison lemma. Therefore:

| Composition | Identity set I | Mismatch set M | Residual on M |
|---|---|---|---|
| T_x | [0,t] union (w,1] | (t,w] | h(x)/a |
| T_y | [0,L] union (s,1] | (L,s] | h(y/a) |

Both mismatch sets nonempty, no positive residual, no undefined inputs and 0≤T_i(z)≤z. At x=t and y=L residual zero, not the comparison h(t). At x=w, T_x(w)=v<w; at y=s, T_y(s)=H(v)<s. At r, T_x(r)=t<r. Both endpoints 0 and 1 fixed. Input interval widths are w−t and s−L=4/62500000=0.000000064, not residual magnitudes or tolerances. Missing values of D do not make either full composition unadmitted.

## 6. Continuous-domain residual extrema (SRGB-06)

On each mismatch interval the actual signed residual is strictly decreasing (positive 1/a and increasing y/a). Its signed minimum and positive absolute maximum occur uniquely at the included upper endpoint, so

    A_x = w−v = (1909/21100)^(12/5)−809/258400,
    A_y = s−H(v) = 809/20000−(211/200)(809/258400)^(5/12)+11/200.

Signed minima are −A_x and −A_y. Signed maxima and absolute minima over the full admitted domains are zero exactly on the identity sets. On the mismatch sets alone the signed suprema are (U−L)/a and U−L, not attained, with corresponding positive nonattained absolute infima (L−U)/a and L−U. At excluded lower endpoints the actual residual is zero, so those comparison limits are not actual residual values there. Since v>t and H(v)>H(r)=L (v>r), A_x<w−t, A_y<s−L. The two maximum magnitudes are not the corresponding mismatch interval widths.

Exact integer comparisons and finite bisection brackets in companion §2 give strict rational enclosures:

| Direction | Strict lower bound | Strict upper bound |
|---|---:|---:|
| Linear-light | 2329/10^12 | 2330/10^12 |
| Encoded | 29591/10^12 | 29592/10^12 |

Each enclosure has width exactly 10^−12; these are certified rational endpoints, not numerically evaluated values, error tolerances or claims of perceptual significance.

## 7. Declared numerical grids and represented mismatch sets (SRGB-07)

For each format use integer precision P_f (including the leading bit, distinct from branch P(y)) and integer exponent bounds:

| Format | P_f | e_min | e_max |
|---|---:|---:|---:|
| binary16 | 11 | −14 | 15 |
| binary32 | 24 | −126 | 127 |
| binary64 | 53 | −1022 | 1023 |

Define G_f as the intersection with [0,1] of the finite nonnegative numerical set:
- 0 (numerical signed zeros identified);
- subnormal j·2^(e_min−P_f+1), integers 1≤j<2^(P_f−1);
- normal j·2^(e−P_f+1), integers 2^(P_f−1)≤j≤2^P_f−1 and e_min≤e≤e_max.

Normal binades [2^e,2^(e+1)) are disjoint; the integer index is unique within each, and subnormals are below the first normal binade. Both endpoints included; through exponent −1 plus 1 at exponent 0. These are mathematical numerical values, not bit patterns or claims of actual IEEE arithmetic. The exact represented mismatch sets follow from strict binade localization (companion §3): 2^−9<t<w<2^−8 and 2^−5<L<s<2^−4. Thus spacings 2^−n with n=P_f+8 for x or P_f+4 for y. For (l,u], j must satisfy l·2^n<j≤u·2^n, giving floor(l·2^n)+1 to floor(u·2^n) inclusive, clipped to binade integers if necessary (not needed here). All four thresholds are nonmembers on the relevant grids, proved by strict rational remainders or algebraic adjacent comparisons in the companion. The complete sets are:

| Format / direction | n | Included integer j | Count |
|---|---:|---|---:|
| binary16 / x | 19 | empty (1642>1641) | 0 |
| binary16 / y | 15 | empty (1326>1325) | 0 |
| binary32 / x | 32 | 13446684…13446714 | 31 |
| binary32 / y | 28 | 10858198…10858214 | 17 |
| binary64 / x | 61 | 7219133293246234…7219150086856934 | 16793610701 |
| binary64 / y | 57 | 5829450134296334…5829459357668370 | 9223372037 |

Each included input is exactly j·2^−n; every integer in the range is included; first/last absent for empty rows. Counts are of distinct numerical values, not bit patterns, sampled pixels, probabilities or observed mismatch frequencies. No input quantization of an arbitrary other real value or distribution is modeled. No enumeration.

## 8. Ideal nearest-even rounding once, at the end (SRGB-08)

Q_f chooses the nearest member of G_f in exact numerical distance, ties to even retained integer. Treat zero as index zero; all consecutive pairs have opposite parity: consecutive subnormals incl zero, last subnormal odd/first normal even, consecutive normal indices, and each binade boundary from last odd to first even (including 1). Neighbor distances may differ across binades. For real v in [0,1], either v is a grid member (unique distance zero), or between consecutive neighbors; only those can minimize, and midpoint ties select exactly one even index. Restriction to [0,1] changes no nearest result there, as points above 1 (or below zero) are farther than included endpoints. Thus Q_f well-defined and fixes every grid member. No machine rounding mode or nonfinite/signed-word behavior is claimed.

The one-final model C_{i,f}(z)=Q_f(T_i(z)), z∈G_f, assumes both transforms internally exact with no intermediate rounding. For z>0 let p_z be its actual predecessor, g=z−p_z>0, d=z−T_i(z)≥0. Because 0≤T_i(z)≤z, any grid value >z is farther. If T_i(z)>(z+p_z)/2 then z is closest; if equal tie selects z iff retained even; if less predecessor is closer than z, though not necessarily the actual rounded output. Hence

    C_{i,f}(z)≠z iff d>g/2 or (d=g/2 and z retained odd).
    C_{i,f}(z)=z iff d<g/2 or (d=g/2 and z retained even).

Zero and all exact identity inputs are fixed. Every nonempty mismatch intersection has j above the minimum binade index, so actual predecessor is (j−1)·2^−n, half-gap 2^−(n+1). By strict decrease of h from the excluded lower endpoints, d>(L−U)/a for x and d>L−U for y. Companion §4 proves L−U>10^−8 exactly; thus d_x>25/(323·100000000) and d_y>1/100000000. The strict binary32 half-gap margins are positive, and binary64 has smaller gaps. Every represented mismatch in all four nonempty intersections survives ideal final rounding, with result strictly below input, no ties and no masked members. The detected sets equal G_f∩M_i, identity sets G_f∩I_i; masked sets empty. Both binary16 mismatch intersections are empty, hence T_i and C_{i,16} fix every admitted binary16 numerical input. This is absence of real-mismatch grid inputs, not masking and not actual half-precision arithmetic immunity. No actual output word or number of spacings crossed is evaluated.

## 9. Two ideal transform-output rounds in binary16 (SRGB-09)

Write G=G_16 and Q=Q_16. Define E16=Q∘E and D16=Q∘D on respective G and

    S_x=D16∘E16, S_y=E16∘D16.

Both total since E,D return values in [0,1], Q returns G, and second transform accepts them. Endpoints 0/1 fixed. These are two output rounds with internally exact functions and actual exact predicates at the rounded intermediate, not a sequence of rounded internal arithmetic operations. No assumption S_i(z)≤z.

For 0<z<1 in G, actual predecessor p_z and successor n_z determine midpoint bounds l_z=(p_z+z)/2 and u_z=(z+n_z)/2. The exact Q-cell A_z is [l_z,u_z] for even retained z, (l_z,u_z) for odd z. Both inclusions follow from opposite neighboring parity and the closest-neighbor argument. Endpoint cells A_0=[0,2^−25], A_1=[4095/4096,1], using actual neighbors only. The cells partition [0,1]. Positive subnormals and minimum normal have equal neighbor gaps 2^−24; within normal binade spacing d_e=2^(e−10), the predecessor gap is d_e except first index of a later binade (e>−14) has d_e/2; successor gap d_e including the transition to 1. The later first-index midpoint distances are d_e/4 and d_e/2, not symmetric.

Necessary and sufficient test: x-direction choose unique u∈G with E(z)∈A_u, then S_x(z)=z iff D(u)∈A_z. For y-direction choose unique u with D(z)∈A_u, then S_y(z)=z iff E(u)∈A_z. First exact evaluation uses original predicate; second uses u≤s for D or u≤t for E, lower equality included. The companion gives exact rational/positive-power comparator formulas for both cell bounds, including parity and zero endpoints. This characterizes each input without enumerating the grid, not a complete evaluated mismatch map. Exact and one-final baselines remain identities for all G.

## 10. Global second-branch selection and local identities (SRGB-10)

From the exact adjacent grid brackets in companion §3,

    x−=1641·2^−19 < t < w < x+=1642·2^−19,
    y−=1325·2^−15 < L < s < y+=1326·2^−15.

The two pairs are consecutive grid points. Let alpha=(x−+x+)/2=3283/1048576 and beta=(y−+y+)/2=2651/65536. Upper neighbors have even indices, hence own midpoint ties. For any real v∈[0,1], Q(v)≤t iff v<alpha, and Q(v)≤s iff v<beta: below midpoint lower neighbor closer than every value at or above upper neighbor; above midpoint converse; tie selects upper. Companion §5 shows t<alpha, s<beta. Potential second-branch changes therefore only upper exact→lower rounded when D(z)∈(t,alpha) or E(z)∈(s,beta). At midpoint upper selected, at original threshold lower selected. The induced midpoints are decision boundaries of Q followed by the unchanged predicates, not modified sRGB thresholds.

Strict certificates show E(x−)<beta<E(x+), D(y−)<alpha<D(y+). Every x∈G is ≤x− or ≥x+. In the first case E uses lower branch, E(x)≤E(x−)<beta and E(x)≤L<s; both D predicates lower. In the second E uses upper H, H(x)≥H(x+)>beta>s; both D predicates upper. Every y∈G is ≤y− or ≥y+. In first case D lower, D(y)≤D(y−)<alpha and y≤y−<L gives D(y)<t; both E predicates lower. In second D upper, P(y)≥P(y+)>alpha>t; both E predicates upper. These partitions cover the entire G, including endpoints. No second-branch change exists in either direction; proof uses within-branch monotonicity, not false global E monotonicity or D surjectivity, and not sampled cases.

The same exact certificates and both actual cell bounds give E16(x−)=y−, E16(x+)=y+, D16(y−)=x−, D16(y+)=x+. Hence four join-adjacent staged round trips are exact identities; lower pair uses both lower branches, upper pair both upper. All four cell inclusions strict, no tie. Positive local controls and global absence of branch changes do not imply global staged identity.

## 11. Staged universal identities are false (SRGB-11)

Choose x=2047/2048, actual predecessor of 1. It is above w and uses E upper, exact second D upper. Companion §5 certifies H(x)>4095/4096 and strict H(x)<1 by branch order. Thus E16(x)=1 (strictly within A_1), D(1)=1, Q(1)=1. S_x(x)=1>x, signed residual +2^−11. The intermediate collides with E16(1)=1. Exact and one-final baselines fix x, and the second branch stays upper.

Choose y=2^−24, smallest positive subnormal. y<L<s, D lower gives 25/(323·2^24)>0. Exact comparison 50<323 gives value <2^−25, strictly within A_0. D16(y)=0, E(0)=0, Q(0)=0. S_y(y)=0<y, signed residual −2^−24. The intermediate collides with D16(0)=0. Exact and one-final baselines fix y; the second branch remains lower.

Each witness establishes intermediate quantization sufficient to cause mismatch in this ideal model (exact second evaluation on rounded intermediate already differs, final Q fixes it), not a statement of the sole cause of all mismatches or actual numerical behavior. Neither witness lies in the real mismatch input sets.

In fact the exact preimage of zero under D16 is {j·2^−24: integer 0≤j≤6}. For j through 7, these inputs are <s and <L, so D lower. A_0 membership is 50j≤323; at j=6 margin 23 positive, j=7 margin 27 in opposite direction, no tie. D globally strictly increases; all larger G inputs give D(y)≥D(7·2^−24)>2^−25, excluded. Thus six positive encoded inputs give S_y=0<y. This is a compact proven subset, not the full staged mismatch count or exact S_y zero preimage. No global enumeration. Full staged maps, counts, extrema and possible residual signs beyond proven cases remain unknown. In particular no actual underflow, flush-to-zero or hardware behavior is claimed.

## 12. Evidence, contribution and interpretation (SRGB-12)

The scientific value is a unified explicitly conditional analysis of a familiar transfer pair, rigorous endpoint ownership, actual inverse domains, exact identity sets, certified bounds, numerical-grid counts and a contrast between two ideal rounding models. General branch arguments and the documented functions are established mathematical tools and replication/reconfirmation, not a novelty claim. The rounded-cutoff mismatch, discontinuity and two branch intersections were already discussed by Jason Summers [2]; the Khronos specification [3] also addresses rounding/continuity and tangent/intersection analysis, including a more precise cutoff. We credit these earlier treatments and do not substitute their alternative thresholds, adopt practical-impact claims or infer IEC authority/equivalence. SRGB-03–06 consolidate exact branch/image, multiplicity, inverse-domain, two-direction partition and residual-bound reasoning under the fixed literal model.

Direct3D [4] describes ideal integer-code/float conversions, round-trip-related tolerances and integer output quantization; Lomont with Claude Fable 5.2 [5] is an AI-assisted secondary technical discussion of integer sRGB code round trips through half float and rounding choices. Those input/output code domains and rounding/accuracy contracts differ from the all-numerical-value binary grids and explicitly exact one-final and two-output-round nearest-even models of SRGB-07–11. No reported numbers, tolerances, practical conclusions or implementation claims from [2–5] are imported or independently established here; no contradiction with the declared models is established. SRGB-01 retains documentary attribution; SRGB-02 uses established conditional mathematics; SRGB-12 retains limits and review history.

A bounded related-work check on 7 December 2026 examined directly relevant retrieved public HTML sections and queries concerning joins, inverse and round-trip behavior, floating-point representation and rounding; it was not a comprehensive literature, patent, database or historical search. Within the reviewed set no direct matching full analysis of the identical half-open mismatch sets, strict residual extrema brackets, six grid counts and ideal one-final classification together with global staged branch stability and both endpoint witnesses was identified. This is a bounded search observation, not proof of absence, novelty or priority. The contribution claimed here is a rigorously reproducible consolidation of accepted mathematical results and exact certificates under the stated premises. Originality and priority remain unestablished; no new scientific discovery or comprehensive survey is claimed.

The four underlying studies were accepted as symbolic proof under declared premises after separate critical mathematical review. The reviewers reported independent derivations before detailed target exposure and later rechecks, including all relevant exact certificate signs, with disclosed criteria and prior familiarity/shared context. This is not verified blindness, chronology, independent model/runtime/oracle, actual execution or peer-reviewed journal publication. The earlier review of the residual/grid study first stopped due to an overly broad encoded comparison bracket containing a negative target and a gcd helper sign-normalization failure. No aborted calculation was accepted; corrected positive gcd and positive-base bracket [0,64000] were used, and exact results matched (companion §2). A prior join comparison used unreduced denominators, yielding equivalent positive margin 80000 rather than reduced 4; this was a sign-preserving normalization, not a failed theorem. The source-context check included a reread after initial target exposure. No material required mathematical corrections were reported in the accepted four studies; that does not establish infallibility. The original detailed evidence and correction history remain preserved. An earlier exact editorial packet received separate AI-led fidelity and reproduction review: all twelve public claim groups passed within declared premises, four with explicit limits, and no required or editorial scientific correction was reported. The reviewers reported public-packet-only reasoning and exact integer/rational checks before inspecting the private crosswalk; this chronology and independent model/runtime/oracle or human review were not verified. The later editorial/rights/metadata delta requires separate review and approval; the underlying accepted mathematical content is preserved. Neither editorial preparation nor finalization reran the research calculations or tested a program.

Evidence status: SRGB-02…SRGB-10 are proved mathematical results under the explicitly stated premises; SRGB-11 includes exact counterexamples and the proved zero-preimage result. SRGB-01 distinguishes historically observed documentary attribution from the declared exact model. SRGB-12 records scope, review and unknown applicability. Actual correspondence to a particular normative or implementation contract is conditional on separately established meanings, constants, domains, representation and execution. The actual precision, threshold comparison, coefficient representation, intermediate operations, power implementation, code/bit semantics, exceptions and measured outputs remain untested/unknown. No CSS/IEC violation, browser/library/ACES defect, normative precision determination, interop, integrity, appearance, production or performance finding. No adopted reference or tolerance. Negative/extended inputs, other encodings, actual hardware/software and other precision/modes outside the defined models are excluded. The public proofs and certificates are complete for this bounded claim set; not a claim to settle every property of sRGB or numerical processing.

## References

The following public-source descriptions and locators are those recorded in the bounded source-context and related-work assessment (accessed 7 December 2026); historical attribution to [1] is distinguished in §1. They are references, not mathematical proof dependencies.

1. World Wide Web Consortium (W3C), *CSS Color Module Level 4*, Candidate Recommendation Draft, 4 December 2026, header/status and §§10.2, 10.3, 19 (non-normative samples). [Dated edition](https://www.w3.org/TR/2026/CRD-css-color-4-20261204/); [publication history](https://www.w3.org/standards/history/css-color-4/). Accessed 2026-12-07. Copyright © 2026 World Wide Web Consortium (W3C); [Software and Document license — 2023 version](https://www.w3.org/copyright/software-license-2023/).
2. Jason Summers, *A close look at the sRGB formula*, ImageWorsener, created February 2012 (footer), initial formulas and join discussion. [Technical note](https://entropymine.com/imageworsener/srgbformula/). Accessed 2026-12-07.
3. Khronos Group, *Khronos Data Format Specification*, v1.4.0, February 2025 (revision table), §§13.3.1–13.3.2 and §13.3 constant derivation/discussion. [Versioned specification](https://registry.khronos.org/DataFormat/specs/1.4/dataformat.1.4.html). Accessed 2026-12-07.
4. Microsoft, *Direct3D 11.3 Functional Specification*, v1.17, 20 June 2025, §§3.2.3.7–3.2.3.8 (retrieved excerpt and version header). [Archived specification](https://microsoft.github.io/DirectX-Specs/d3d/archive/D3D11_3_FunctionalSpec.htm). Accessed 2026-12-07.
5. Chris Lomont with Claude Fable 5.2, *Color and HDR Notes / Color Spaces and HDR: Representations, Standards, Stops, and How They Fail*, 11 November 2026, §§7.2, 7.4. [AI-assisted secondary technical discussion](https://lomont.org/posts/2026/colorandhdrnotes/). Accessed 2026-12-07.
