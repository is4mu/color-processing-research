# Exact-real HDR transfer functions: invertibility and domain consistency of PQ and HLG

Document version v0.2 | MATH | Responsible maintainer: is4mu

is4mu is the responsible human maintainer, directing scope and governance and responsible for approval of any release. Derivation, writing and critical review were conducted primarily by AI in separate project roles and chats. Shared context, prior familiarity and expected outcomes were disclosed; independence of models, runtimes, oracles and reported chronology was not established. This is not independent human mathematical review or peer-reviewed publication, and does not imply sole human authorship or that the maintainer has already manually inspected or approved this exact text.

Suggested citation upon authorized release: is4mu (responsible maintainer), *Exact-real HDR transfer functions: invertibility and domain consistency of PQ and HLG*, Color Processing Research, document version v0.2, intended repository `is4mu/color-processing-research`. Actual publication date, tag and file identities belong in the authorized release record; no DOI is asserted. See the [license notice](../LICENSE.md) and [exact certificate companion](hdr-exact-certificates.md).

## Abstract

Two previously accepted bounded exact-real investigations of source-derived HDR transfer expressions are consolidated. The PQ electro-optical transfer function (EOTF) is onto its normalized display-light interval but constant over a nontrivial black interval. The documented inverse-EOTF is a genuine inverse on a restricted encoded domain and selects the unique black representative making the right inverse continuous. One full-domain composition is the identity and the other is a projection. In the HLG opto-electronic transfer function (OETF), the defining constants yield a continuous strictly increasing function whose actual image is a proper subset of the nominal nonlinear interval. The documented inverse-OETF agrees with the mathematical inverse on that image but returns inadmissible scene-linear inputs above it. All admitted HLG round trips are identities. The strict upper endpoint inequality is certified by finite rational bounds. These are declared exact-real model results, not actual implementation or normative precision findings.

## 1. Documentary basis, premises and units (HDR-01)

The historical source is the International Telecommunication Union, Radiocommunication Sector (ITU-R), *Image parameter values for high dynamic range television for use in production and international programme exchange*, Recommendation ITU-R BT.2100-3 (02/2025), English edition, Table 4 printed pp. 4–5 (PQ EOTF and inverse-EOTF, Notes 4a–4b), and Table 5 printed pp. 5–6 (HLG OETF, scalar inverse-OETF and Notes 5a–5c). The [official edition catalogue](https://www.itu.int/rec/R-REC-BT.2100-3-202502-I/en) was historically inspected on 6 December 2026 JST. The PQ author reported indexed-text and displayed-page inspection; the HLG author and separate reviewers reported same-edition displayed-page inspection of an existing supplied copy, including mathematical grouping and branch ownership. These are bounded historical documentary observations. No source access or reacquisition occurred for this consolidation. The coordinating acceptance role checked research/review records, not the original pages firsthand.

A separate bounded catalogue check on 7 December 2026 corroborated the edition listing as in force and freely downloadable; this was catalogue-only, not a new inspection of the protected Recommendation or verification of publisher bytes. The earlier source observations and their limits remain unchanged.

Local matching identity and same-edition displayed content do not establish publisher-server byte equality, archive authenticity, the first author's raw-document identity or full normative meaning. The recorded source carries a © ITU 2025 rights notice restricting reproduction without permission. Free catalogue access does not confer redistribution permission. This study cites the edition and presents necessary scalar mathematical facts in independent mathematical exposition, not the source document, its published tables, images, prose or code. During preparation, permission and notice requirements for public use of source-derived mathematical expressions remained unresolved; any material uncertainty must be resolved before authorization to publish. No ITU endorsement or right to redistribute is asserted.

PQ and HLG use separate variables with different meanings. PQ x denotes the dimensionless nonlinear encoded signal, y normalized display-linear light and L absolute component luminance in cd/m². This component meaning is not arbitrary RGB composite luminance. The PQ EOTF and inverse-EOTF differ from the scene OETF, which is documented in relation to an OOTF; neither latter function is analyzed. HLG x denotes normalized relative scene-linear component and y nonlinear HLG signal; its scalar inverse-OETF is not itself a display EOTF. No cross-encoding conversion or complete HDR system is modeled.

The constants and operations below are exact mathematical premises drawn from the recorded expressions, not a determination of mandated precision. Only the stated real intervals are admitted. No rounded coefficient, code word, finite representation, quantization, nonfinite value, signed zero, extended or negative input, actual branch implementation or tolerance is modeled. Distinguish actual images from nominal intervals and composition admission from defined inequality.

## 2. PQ: model, domains and signs (HDR-02)

In §§2–6 let X=[0,1] be the encoded interval, Y0=[0,1] normalized display-linear interval, and Z=[0,10000] cd/m². Let S(y)=10000y and J(L)=L/10000 be mutually inverse positive coordinate scalings (L is the numerical luminance in cd/m²). Both are continuous strictly increasing bijections. The 10000 scale is mathematical, not actual display peak, black floor, reference white or mastering conditions.

| Symbol | Exact rational |
|---|---|
| m1 | 1305/8192 |
| m2 | 2523/32 |
| c1 | 107/128 |
| c2 | 2413/128 |
| c3 | 2392/128=299/16 |

Define normalized D and the separately documented inverse-EOTF expression E, initially real-valued:

    D(x)=(max(x^(1/m2)−c1,0)/(c2−c3 x^(1/m2)))^(1/m1)
    E(y)=((c1+c2 y^m1)/(1+c3 y^m1))^m2
    D_L=S∘D; E_L=E∘J.

The max is only on the numerator; outer exponents apply to the quotient. The name inverse-EOTF does not establish full-domain invertibility. For exponent p>0 use z^p=exp(p ln z) when z>0 and the continuous extension 0^p=0. These powers are continuous strictly increasing on nonnegative reals: for positive arguments use log/exp order, and at zero use the right limit 0 and positivity away from zero. Reciprocal positive exponents compose to identity, including zero where both powers vanish. Each maps [0,1] bijectively to itself.

Let

    d=c2−c3=1−c1=21/128>0,
    Δ=c2−c1 c3=6615/2048>0,
    c1+c2=1+c3,
    b=c1^m2=(107/128)^(2523/32).

Companion §1 supplies exact reductions and signs. Since 0<c1<1 and m2>0, 0<b<1. Put u=x^(1/m2), v=y^m1, both in [0,1]. Then u≤c1 iff x≤b, equality iff x=b. A(u)=c2−c3u is bounded by d≤A(u)≤c2; B(v)=1+c3v by 1≤B(v)≤1+c3. Both denominators are positive. No numerical evaluation of b is needed.

## 3. PQ: EOTF shape and fibers (HDR-03)

For u≤c1 the numerator vanishes. For u>c1 the numerator n=u−c1>0 and A(u)−n=(1+c3)(1−u)≥0, equality only at u=1. Thus the quotient is in [0,1] and D is total, D(0)=D(b)=0 and D(1)=1 uniquely at x=1. The black preimage is exactly [0,b]. Define r(u)=(u−c1)/A(u) on [c1,1]; r(c1)=0, r(1)=1. On [b,1] the expression for D equals r(u)^(1/m1), including the zero boundary. For c1≤u1<u2≤1,

    r(u2)−r(u1)=Δ(u2−u1)/(A(u2)A(u1))>0.

Strict order of r and the powers gives strict increase of D on [b,1]. D is constant on [0,b], positive above b, so globally nondecreasing: for x1<x2, equality occurs iff x2≤b. Continuity follows from continuous powers, max and division by a strictly positive denominator. At b the right-hand positive values approach 0; there is no jump or gap at black. Endpoint limits agree with actual values.

By continuity and strict order with endpoints 0 and 1, D([b,1])=[0,1] and D((b,1])=(0,1]. The full D is onto Y0 but not injective: precisely one preimage for every positive y, all of [0,b] for y=0. The absolute D_L has image Z, identical zero fibers and order, and unique top input x=1 by positive scaling. No display black/underflow assertion follows.

## 4. PQ: inverse-EOTF expression and image (HDR-04)

Set s(v)=(c1+c2v)/B(v) on [0,1]. Exact subtraction gives

    s(v)−c1=Δv/B(v)≥0, equality iff v=0;
    1−s(v)=d(1−v)/B(v)≥0, equality iff v=1;
    s(v2)−s(v1)=Δ(v2−v1)/(B(v2)B(v1))>0 for v1<v2.

Therefore E=s(v)^m2 is total continuous strictly increasing, with E(0)=b>0, E(1)=1, exact image [b,1] and positive-input image (b,1]. Positive y tending to zero gives E(y)→b, not a discontinuity. E is injective but not onto X; the missing [0,b) is an image exclusion, not undefined D. E_L inherits the image and shape on Z. The black representative follows from the expression itself, not an added branch.

## 5. PQ: restricted inverse and all right inverses (HDR-05)

D_R=D restricted to [b,1] is a continuous strict bijection onto Y0. If y=D_R(x), then v=y^m1=r(u); rearrange v A(u)=u−c1 to B(v)u=c1+c2v. Division is admitted since B(v)>0, giving u=s(v), x=u^m2=E(y). Conversely E(y) is in [b,1]. For an explicit inverse check,

    s(v)−c1=Δv/B(v), A(s(v))=Δ/B(v)>0;
    B(r(u))=Δ/A(u)>0, c1+c2r(u)=Δu/A(u).

These identities give r(s(v))=v on [0,1] and s(r(u))=u on [c1,1]. Only positive denominators and Δ are canceled, not v or u−c1, so the zero boundary is included. No negative-base un-clamped expression is used. Thus the derived unique inverse of D_R equals the documented E. They are mutual continuous inverses on those intervals.

The full D has no left or two-sided inverse because D(0)=D(b)=0 with b>0. E is not onto X, hence lacks a right inverse on full X. E is a right inverse of full D and D is a left inverse of E; the restricted relationship is two-sided.

For any right inverse K:Y0→X, D(K(y))=y forces K(y)=E(y) for positive y by the singleton fiber property and K(0)∈[0,b]. Conversely all such choices work. Every such K strictly increases, since positive outputs exceed b≥K(0) and E strictly increases there; its image is {K(0)}∪(b,1]. Its positive-side limit at zero is b, forcing K(0)=b for continuity. Thus E is the unique continuous right inverse; other choices are discontinuous at zero. This characterizes mathematical representatives, not a modified PQ proposal. Absolute-coordinate analogues follow via S and J.

## 6. PQ: round trips and exact controls (HDR-06)

E always returns a point of [b,1], where D_R is its inverse, so D(E(y))=y for every y∈Y0. For x≤b, E(D(x))=E(0)=b; for x>b the restricted inverse gives x. Therefore

    D(E(y))=y on Y0,
    E(D(x))=max(x,b) on X.

Both compositions are total. The latter's identity set is [b,1], nonidentity set [0,b) with strictly positive signed difference b−x; no negative residual or undefined input occurs. In absolute units,

    D_L(E_L(L))=10000 D(E(L/10000))=L,
    E_L(D_L(x))=E(D(x))=max(x,b),

with L admitted on Z and x on X. The same classifications hold, not an actual display normalization.

| Input | Intermediate | Final | Classification |
|---|---|---|---|
| encoded x=0 | y=0 | b | defined nonidentity |
| encoded x=b | y=0 | b | identity |
| encoded x=1 | y=1 | 1 | identity |
| normalized y=0 | x=b | 0 | identity |
| normalized y=1 | x=1 | 1 | identity |
| absolute L=0 or 10000 cd/m² | x=b or 1 respectively | same L | identity |

The encoded 0→0→b refutes universal identity; representative and top are positive controls. This projection is many-to-one information loss and representative selection, not an added clamp, rounding effect or a normative defect.

## 7. HLG: model, continuity and branch images (HDR-07)

Notation resets in §§7–11. X=[0,1] now denotes relative normalized scene-linear x and N=[0,1] nominal nonlinear y. Use exact

    a=17883277/100000000,
    b=1−4a=7116723/25000000,
    c=1/2−a ln(4a),
    t=1/12, s=1/2.

The recorded defining equations and calculated decimal labels are distinct. Retain the defining logarithmic c, not a separately rounded c; do not impose F(1)=1 as another defining equation. The symbol b is unrelated to the PQ threshold.

Define the scalar OETF F on X and documented inverse-OETF expression J on N, initially real-valued:

    F(x)=sqrt(3x)           for 0≤x≤t;
         a ln(12x−b)+c     for t<x≤1.
    J(y)=y²/3                         for 0≤y≤s;
         (exp((y−c)/a)+b)/12           for s<y≤1.

Both lower branches own equality. ln is natural log on positive arguments; sqrt is nonnegative. J here is not PQ scaling or an EOTF. Since 0<4a<1 and 0<b<1, c is finite. The lower radicand ranges over [0,1/4]; the upper log argument is in (4a,11+4a], so both branches finite. F(0)=0 and F(t)=s. The upper comparison at t equals a ln(4a)+c=s, hence both limits and actual join agree. Endpoint limits equal actual values. Each branch strictly increases by square-root/log order; for x1≤t<x2, F(x1)≤s<F(x2). Thus F is continuous and strictly increasing on X. Define

    R=(11+4a)/(4a)=292883277/17883277,
    M=F(1)=s+a ln R.

R>1 makes M>s. By continuity and strict order the branch images are [0,s] and (s,M], respectively, so [0,M] has no internal gap or overlap; s is lower-owned. The upper inequality in §9 proves [0,M] proper within N. Positive x gives positive output; no black plateau.

## 8. HLG: actual join derivatives and endpoints (HDR-08)

On 0<x<t the derivative is 3/(2 sqrt(3x)); on t<x<1 it is 12a/(12x−b); both positive finite. Verify actual join difference quotients for sufficiently small h:

    h<0: (F(t+h)−F(t))/h=3/(sqrt(1/4+3h)+1/2)→3;
    h>0: (F(t+h)−F(t))/h=a ln(1+(3/a)h)/h→3.

The first rationalizes the square-root difference and the second uses the defining c and ln(1+z)/z→1. Both branch derivative limits are 3 as well. Hence F is C1 on (0,1), including t. At x=0 the right quotient sqrt(3h)/h=sqrt(3)/sqrt(h)→+∞; F remains continuous but lacks a finite right derivative. At x=1 the left derivative is positive finite 12a/(11+4a) and the interior derivative tends to that value. No two-sided endpoint derivative, finite closed-domain C1, higher derivative or conditioning result is claimed.

## 9. HLG: strict upper endpoint via finite bounds (HDR-09)

Since a>0, M<1 iff ln R<1/(2a). R>16 by the recorded exact comparison (companion §2); write ln R=4 ln 2+ln(R/16). For 0<z<1, positive integer N,

    S_N(z)=2 Σ_(k=0)^(N−1) z^(2k+1)/(2k+1),
    T_N(z)=2 z^(2N+1)/((2N+1)(1−z²)).

Use ln((1+z)/(1−z))=2∫_0^z du/(1−u²) and the finite identity
1/(1−u²)=Σ_(k=0)^(N−1)u^(2k)+u^(2N)/(1−u²).
The integrated remainder is strictly positive, and for 0<u<z the reciprocal factor is strictly below 1/(1−z²). Integrating gives

    0<ln((1+z)/(1−z))−S_N(z)<T_N(z).

For ln 2 take z1=1/3,N1=16; for ln(R/16) take z2=6750845/579015709,N2=4. Both z are strictly in (0,1). Set

    L=4 S_16(z1)+S_4(z2),
    U=L+4 T_16(z1)+T_4(z2),
    B=139795407/50000000,
    Q=50000000/17883277=1/(2a).

The exact retained rational certificates in companion §2 prove U<B<Q and directly U<Q. The strict remainder gives L<ln R<U, thus s<M<1. B is only a separating witness, not an approximation or tolerance. No numerical estimate of c, M or the deficit is given. Literal F(1)=1 is refuted under this model, not a normative precision or normalization intent claim. The actual image Y=[0,M] is a proper subset of N.

## 10. HLG: actual inverse and nominal expression (HDR-10)

F:X→Y is a continuous strict bijection. The unique inverse G:Y→X has no value outside Y. For y∈[0,s], solve y=sqrt(3x) by nonnegative squaring, giving x=y²/3∈[0,t]. For y∈(s,M] divide y−c by a>0 and exponentiate to derive

    G(y)=(exp((y−c)/a)+b)/12.

At s the upper comparison exponential is 4a, giving t, which the actual lower branch owns. At M the exponential is 12−b, giving 1; order shows the admitted upper inputs map to (t,1]. G is continuous and strictly increasing, including join and endpoints, with image X. Every y∈Y has exactly one preimage, none for y∈(M,1].

J uses those same expressions on full N, hence J=G on Y. J is finite continuous strictly increasing on N, by lower polynomial and upper exponential order with agreeing join. J(0)=0,J(s)=t,J(M)=1; since M<1, J(1)>1 and J(y)>1 iff M<y≤1. J's image is [0,J(1)], so the nominal expression exists but does not map full N into X. No true inverse value exists there, nor is clipping, rescaling or F extension adopted.

## 11. HLG: round-trip admission and controls (HDR-11)

For x≤t, F(x)∈[0,s], G(F(x))=(sqrt(3x))²/3=x; for x>t, F(x)∈(s,M], the inverse uses exp(ln(12x−b)) with positive argument and gives x. Since J=G on Y, J(F(x))=x throughout X. For y≤s, G(y)∈[0,t], F(G(y))=sqrt(y²)=y by nonnegativity; for s<y≤M, G(y)∈(t,1], F uses ln(exp((y−c)/a)) and gives y. Thus F(G(y))=F(J(y))=y throughout Y. For y∈(M,1], G is absent; J(y) is defined but exceeds 1, outside X. F(J(y)) is unadmitted, not a defined nonidentity. The upper formula is not extended beyond X.

| Composition and starting domain | Identity | Defined nonidentity | Undefined/unadmitted |
|---|---|---|---|
| G∘F or J∘F on X | X | empty | empty |
| F∘G on Y | Y | empty | empty |
| F∘G relative to N | Y | empty | (M,1] (G absent) |
| F∘J relative to N | Y | empty | (M,1] (J outside X) |

Exact scene-linear controls: 0→0→0, t→s→t, 1→M→1. Nonlinear controls: 0→0→0, s→t→s, M→1→M. At nominal y=1, G(1) absent, J(1)>1, F(J(1)) unadmitted. F(1)<1 and J(1)>1 refute literal exact full nominal normalization and full nominal inverse mapping, not observed software behavior. All admitted compositions are identities.

## 12. Contribution, contrast and evidence limits (HDR-12)

The [published v0.1 sRGB study](srgb-transfer-functions.md) concerns defined mismatch intervals and distinct ideal rounding models. PQ has a defined nonidentity on the full encoded black interval except its selected representative. HLG has no defined round-trip inequality on admitted inputs; above its actual image the nominal inverse expression cannot be composed with the admitted forward map. These are distinct properties, not a common physical error metric, cross-encoding conversion or perceptual comparison.

The contribution is the reproducible consolidation of exact domains, fibers, inverses and composition admission, with exact rational certificates. The results use established mathematical methods under stated premises. Originality and priority are not established. A bounded catalogue and related-work assessment on 7 December 2026 identified earlier treatment of PQ formulas, including the zero-limited EOTF and inverse-EOTF, and HLG join/endpoint-constant derivation and rounded versus defining constants in the Khronos Data Format Specification v1.4.0 (informative §13.5.5 and §§13.5.1, 13.6.1–13.6.2). The present results are reproducible exact derivations of the right-inverse family, actual-image and composition-admission distinction and rational log enclosure under declared premises, not a claim to first discovery. No identical combined proof/certificate presentation was identified in the bounded reviewed HTML/catalogue set; this is not proof of absence or a comprehensive literature or priority search. Earlier editions and alternative constants in related work are not adopted or treated as verification of BT.2100-3.

Two underlying studies were accepted after separate AI-led critical mathematical and bounded documentary reviews; 41 PQ and 39 HLG claim entries were adjudicated within their scopes, with zero required or editorial corrections reported. Reviewers reported derivation and exact checks before detailed target exposure and later rechecks, with shared context and prior expected results. No verified blindness, chronology, independent model/runtime/oracle, human mathematical review, peer review or publisher authentication is claimed. The underlying studies and an earlier exact HDR editorial packet underwent separate AI-led critical mathematical and fidelity/reproduction review; this does not itself authorize publication or establish independent human review.

Relevant history: PQ's author reported resolving ambiguous linearized grouping by displayed-page inspection and indexed-text line-count variation (805/806); printed page/table locators were primary. The separate PQ reviewer initially lacked displayed-page/raw access, stopped without completing review, then reported recovery using an existing same-edition copy and direct page inspection. In HLG the author initially could not materialize a previously held source through the document library, stopped before adopting formulas, and resumed after the same existing copy was supplied. The HLG reviewer reported inspection of that copy without reacquisition. Earlier failed attempts are not retrospectively counted as successes. The coordinating acceptance role did not witness the authors' chronology or inspect original pages firsthand. Local identity is not publisher-byte equality, archive authenticity, original author's raw-byte identity or rights clearance. No current failed mathematical comparison was reported in those accepted studies. This consolidation did not rerun research calculations, access the source or test a program.

HDR-01 contains bounded source observations and model premises; HDR-02–11 are exact mathematical derivations and counterexamples within those premises; HDR-12 records scope and evidence limits. The companion supplies reproducible integer/rational comparisons without private proof dependencies. Actual testing NOT_RUN; actual normative or implementation correspondence UNKNOWN without separately established definitions, constants, representations and execution. No normative violation/equivalence, actual precision, FP/quantization grid, implementation finding, reference qualification, tolerance, performance, interoperability, appearance or production claim. PQ OETF, HLG OOTF/EOTF, system gamma, HDR mapping, other editions and extended domains are excluded. No endpoint repair or changed threshold.

## References

International Telecommunication Union, Radiocommunication Sector (ITU-R), *Image parameter values for high dynamic range television for use in production and international programme exchange*, Recommendation ITU-R BT.2100-3 (02/2025), English, Geneva 2025. Table 4 printed pp. 4–5 and Notes 4a–4b; Table 5 printed pp. 5–6 and Notes 5a–5c. [Official edition catalogue](https://www.itu.int/rec/R-REC-BT.2100-3-202502-I/en). Historical inspection recorded 2026-12-06 JST; no fresh retrieval. © ITU 2025, rights notice as described in §1; no redistribution permission asserted.

Khronos Group, *Khronos Data Format Specification*, v1.4.0, §§13.5.1, 13.5.5 (informative), 13.6.1–13.6.2. [Versioned specification](https://registry.khronos.org/DataFormat/specs/1.4/dataformat.1.4.html). Accessed 2026-12-07.
