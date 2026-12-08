# Exact-real ACES 2 scalar chroma compression: guarded toe functions, inverse admission and conditional composition

Document version v0.4 | MATH | Responsible maintainer: is4mu

is4mu is the responsible human maintainer, directing scope and governance and responsible for approval of any release. Research derivation, writing and critical review were primarily AI-led in separate project roles and chats. Prior questions, familiarity and context were disclosed. The critical reviewer reported a source-first derivation before reading the author's proof; verified blindness, chronology, independence of model/runtime/oracle and independent human review were not established. This is not a peer-reviewed publication or a claim of sole human authorship. Scientific review, exact public export review and authorization to release are distinct. Suggested citation upon authorized release: is4mu (responsible maintainer), *Exact-real ACES 2 scalar chroma compression: guarded toe functions, inverse admission and conditional composition*, Color Processing Research, document version v0.4, intended repository `is4mu/color-processing-research`. Actual publication date, tag and file identities belong in the authorized release record; no DOI is asserted. See [license notice](../LICENSE.md) and [exact certificate companion](aces2-chroma-compression-exact-certificates.md).

## Abstract

Under stated finite exact-real parameters, the guarded ACES 2-family toe admits every real forward input in the required parameter families, but its written inverse excludes a negative argument. With nonzero shape strength the forward image has an unattained lower endpoint, and the inverse quotient has a defined branch outside that image. With zero strength the negative tail is a plateau and the inverse expression has a removable missing point. These distinctions matter when the toe is reflected about the normalized chroma limit: even nonnegative original chroma can require a negative toe argument. The composite forward is either strictly increasing with a finite unattained upper bound or nondecreasing with an attained plateau. Both round trips are classified under matching positive scalar context, including inverse inputs outside the actual image, the secondary sign threshold and values reached outside the primary nonnegative coordinate. Exact normalization, offset and zero-context boundaries are distinguished from actual preset reachability and floating-point behavior. All results are bounded mathematical and documentary findings; no implementation execution, observed defect, normative, perceptual or full Output Transform conclusion.

## 0. Scope and exact-real admission

Let h be finite real hue; let original J, tone-mapped T, Jmax, gamma, N and R be finite strictly positive reals, and sat, compr and sat_thr finite nonnegative reals. N and R are supplied scalar values fixed with context; positivity of an actual scale, lookup, preset or angle conversion is not established. M and M' in the primary context are arbitrary finite nonnegative reals, including values outside the nominal normalized limit. Analyze required negative toe arguments, and only the negative original-coordinate values reached in the inverse-start composition; there is no arbitrary signed M sweep. Named J=0/T=0 cases and zero scalar branches are treated separately in §5. No nonfinite, complex, uninitialized, arbitrary signed parameter or arbitrary negative-limit generalization.

Exact literal decimals are rationals. Max/min are real operations, roots are nonnegative, powers on positive bases are real powers, and 0^gamma=0 only for gamma>0. Division by zero is absent, even 0/0 or multiplication by an undefined value. Negative radicals and zero to negative powers are absent. Source early returns are applied before subsequent parameter operations in this mathematical model, not a claim about any interpreter. Test exact equality, strict order, domains, images, fibers, relative continuity, branch limits and admission; no tolerance or sampled inference. Distinguish a defined nonidentity, an absent expression, a reached value outside the stipulated primary domain, and a mathematical extension not evaluated by source. Counterexamples are symbolic mathematical witnesses, not observed implementation defects. The primary theorem assumes supplied N,R>0; the separate harmonic bound additionally assumes a real angle and ordinary real trigonometry.

## 1. Documentary model and exact scalar equations

### 1.1 Fixed source and documentary context (CHC-01)

Historical source: aces-aswf/aces-core commit 069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80, tree fcf1a9ee50622b6483e1e6f61e0595d1044c548c, dated 1 September 2026 UTC (19:01:05Z). This is an ACES 2-family development snapshot, not a verified tagged release or distributed binary. Earlier release-tag verification was inconclusive, not proof of absence of tags. The original author and separate AI-led critical reviewer reported matching fixed commit/tree/blob metadata and returned-text identities in four bounded inclusive ranges of [Lib.Academy.OutputTransform.ctl](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/lib/Lib.Academy.OutputTransform.ctl): L384–410 (toe), L412–433 (normalization), L435–524 (forward and inverse chroma) and L526–560 (immediate caller). Matching returned UTF-8 range sizes and digests do not authenticate raw full-object or publisher bytes; the returned ranges lacked terminal LF. Earlier source location work included adjacent fragments that were excluded from the admitted evidence; no conclusion here rests on them. No source reaccess in this editorial consolidation.

ACES Documentation, [*Chroma Compression*](https://docs.acescentral.com/system-components/output-transforms/technical-details/chroma-compression/), dated 10 September 2025, observed 7 December 2026 JST, footer [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Sections Introduction, Forward Procedure, Inverse Procedure and The toe function describe an M adjustment with fixed stage J/h, power-ratio rescaling, hue-dependent normalization and reach, reflected and ordinary toe operations and reversal of order in the inverse; the design statement describes invertibility. This is prior design context, not a normative universal quantification, proof of applicability to the fixed source, actual preset validity, verified binary equivalence or proof that the guarded source expressions are inverses on all reals. The fixed source additionally has a strict greater-than-limit toe bypass, zero scalar bypass and clamped snJ. The documentation was observed as parsed/rendered text, not raw HTML bytes. No documentation images, linked pages or other helpers were used for this research.

Source attribution: copyright Contributors to the ACES Project, Apache-2.0; [fixed LICENSE](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/LICENSE). Historical header/license and conventionally named notice screen for this same file and pin were already recorded; the screen found LICENSE only among conventional LICENSE/NOTICE/COPYING names, not a comprehensive notice audit. Apache-2.0 §4 conditions apply if distributing copies or derivatives, including license, applicable modification notices and relevant NOTICE attribution; a link alone is not a substitute for required notices. The documentation's own license governs its material. This text uses independent mathematical exposition and necessary facts and definitions, not CTL listings, source comments, copied documentation expression, figures, tables or third-party files. No endorsement, special permission, legal certification or third-party relicensing is asserted. Any necessary rights, notice or permission condition must be satisfied before authorization.

### 1.2 Toe model and parameter order (CHC-02)

Let epsilon=1/1000. External toe arguments x, ell, a, b finite, with a,b from the admitted chroma families. For either direction, if x>ell return x without evaluating k parameters (393–394). Equality belongs to algebraic branch. Otherwise define

    d=k2=max(b,epsilon),
    k=k1=sqrt(a²+d²),
    B=k3=(ell+k)/(ell+d).

For the primary families ell=L or ell=L−epsilon with L>0 and d≥epsilon, so ell+d>0, ell+k≥ell+d>0, B≥1 finite and d>0; k≥d, with equality iff a=0. The exact radical and inverse expressions in independent notation are

    Delta(x)=(Bx−k)²+4dBx,
    F(x)=(Bx−k+sqrt(Delta(x)))/2   (x≤ell),
    I(y)=y(y+k)/(B(y+d))         (y≤ell).

Both F and I are identity on the bypass x>ell or y>ell; F is the direction using the radical, I the direction using the quotient. Locators 396–398, 400–408. Do not cancel y+d at its zero or force a bypass at equality. The boundary T=0 can make ell+d=0 and is handled separately, not covered by the primary positive-L proof. No assertion of arbitrary negative-limit or signed parameter behavior.

### 1.3 Chroma model, context and ordering

Under §0 primary context let

    n=T/Jmax>0,  s=max(0,1−n),
    q=(T/J)^gamma>0,
    L=n^gamma R/N>0,
    ell_e=L−epsilon,  a_e=s·sat,  b_e=sqrt(n²+sat_thr),
    ell_c=L,          a_c=n·compr, b_c=s.

Use d_e,k_e,B_e and d_c,k_c,B_c from §1.2 for the expansion and compression families. All are real finite with d>0 and ell+d>0; detailed proof §§3,5. N=hue-dependent normalization from helper 412–433, not assumed a true gamut cusp; R=returned reach scalar from lookup, not evaluated/verified by this research. Units/scale: u=M q/N is dimensionless normalized rescaled M, v=M'/N is normalized transformed M; L and epsilon are in that normalized coordinate. q is dimensionless power of J ratio. N restores M scale, R/N enters L; no mapping to physical luminance or chromaticity identity asserted.

Define reflected radical E(u)=L−F_e(L−u) and reflected quotient D(w)=L−I_e(L−w); ordinary compression K=F_c and U=I_c. Normalized forward G=K∘E and inverse V=D∘U as partial expressions. Let

    F_M(M)=N·G(M q/N)      for M≠0,
    I_M(M')=(N/q)·V(M'/N)  for M'≠0,

where divisions/powers are admitted and q^-1=(T/J)^(-gamma) only under positive matching context. The forward sets F_M(0)=0 when M=0, and the inverse sets I_M(0)=0 when M'=0, by their respective explicit outer bypasses; no parameters are evaluated in either zero branch. This order matches 451–485 and 503–519: compute shared normalized parameters, forward rescales/divides by N then reflected toe radical then ordinary toe radical then N; inverse divides by N then ordinary quotient then reflected quotient then N then inverse power. Both inner calls use explicit direction flags (forward false 476/482, inverse true 516/517). Outer optional invert arguments (443,495) are not read in these bounded function bodies; do not infer a defect or any external calling convention. Output coordinate triples at 488–489,522–523 set first coordinate to passed T/J respectively and retain h (not proof of same-context restoration). Distinguish the source's zero guard before all scalar work (451/503) from simplifying the composed formula at zero. The full nonzero primary context will be proved admitted, not simply presumed by notation.

## 2. Complete exact toe classification in the needed family

### 2.1 Nondegenerate toe: k>d, ell+d>0 (CHC-03)

Use the quadratic in output y,

    Q_x(y)=y²+(k−Bx)y−dBx.

Its discriminant is exactly

    Delta(x)=(Bx−k+2d)²+4d(k−d)>0

for every finite real x, since d>0 and k>d. Thus the radical is real, finite, and roots distinct. At y=−d, Q_x(−d)=d(d−k)<0, hence the larger root is strictly above −d, the smaller strictly below −d. F on its algebraic branch is the larger root; no selection by arbitrary sign of x, including negative reflected inputs. Solving Q_x(y)=0 for x at y≠−d gives

    W(y)=y(y+k)/(B(y+d))
        = [y+(k−d)−d(k−d)/(y+d)]/B.

On each side of −d, W'(y)=[1+d(k−d)/(y+d)²]/B>0. In particular W strictly increases continuously on (−d,infinity), tends to −infinity as y↓−d (negative divergent term), to +infinity as y→+infinity; hence bijective onto R there. On (−infinity,−d), W also strictly increases continuously, with W→−infinity at −infinity and W→+infinity as y↑−d (positive divergent term). Both side branches separately bijective onto R for the algebraic W. This proof is analytic, not approximated.

Because ell>−d, W(ell)=ell by the definition of B and nonzero ell+d, and the larger root at x=ell must equal ell by unique solution on y>−d. Therefore the larger-root map on x≤ell is strictly increasing continuously with image (−d,ell]. For x>ell the bypass is identity, giving exact join F(ell)=ell and both one-sided limits ell. Consequently the full F:R→(−d,infinity) is continuous strictly increasing bijective onto its actual image. As x→−infinity, F→−d from above, never attains −d; as x→+infinity it follows identity and diverges. F(0)=0: if ell<0 bypass, if ell≥0 the larger root at zero is 0 (k>0); same reasoning W(0)=0 on algebraic branch and I(0)=0 otherwise. Thus sign is preserved at all finite x, zero only at x=0. No forward singularity at x=−d; that number is the inverse's excluded argument, not forward's excluded input. Distinct input fibers are singleton for y>−d, none otherwise.

For needed shape comparisons, on y>−d and y≤ell,

    W(y)−y = y(k−d)(ell−y)/[(ell+k)(y+d)].

All denominator factors positive. When ell≥0, on 0<x<ell the output y=F(x) lies in (0,ell), hence W(y)>y, x>F(x); equality at 0,ell and bypass. On x<min(0,ell), F(x)<min(0,ell) (strict order and endpoints), so W(y)<y, x<F(x)<0. At ell<0, positive x are bypass; the negative range between ell and zero is also bypass. These comparisons explain the reflected sign regimes later; no derivative at the join needed. For ell=0 the positive branch bypasses except equality at 0. No new claim on arbitrary ell≤−d.

### 2.2 Nondegenerate written inverse and both compositions (CHC-04)

I(y) is admitted iff y≠−d: for y>ell bypass; for y≤ell B positive and y+d nonzero except −d<ell. At y=−d the numerator (−d)(k−d) is nonzero and denominator zero. On its actual forward image y>−d, the algebraic I for y≤ell is W, strictly increasing with image (−infinity,ell]; join at ell equals ell, bypass gives the rest. Thus I restricted to (−d,infinity) is the unique genuine inverse F^-1, continuous strict and bijective onto R. At y↓−d from above, I→−infinity; no finite extension at that boundary. For y<−d the branch is W with strict increase and image R, I→−infinity as y→−infinity and +infinity as y↑−d. It is a defined quotient on a non-image input, not a true inverse at that input. Raw I on R excluding {−d} is continuous relative to that domain, not globally nondecreasing (the branch immediately below −d gives arbitrarily large positives and the branch immediately above gives arbitrarily large negatives). Every finite output has exactly two preimages of raw I, one on each component, because both components are bijections onto R. No finite two-sided extension across −d. I's +infinity limit is identity in bypass.

Both compositions:
- I(F(x)) exists and equals x for all finite x∈R, because F's actual image is (−d,infinity) and corresponding branch identity or W. Positive controls x=0 and ell, including ell negative and equality branch, yield the same values in both directions.
- F(I(y)) exists for every y≠−d, is y on y>−d, and strictly above y on y<−d since its value must exceed −d. At −d the inner quotient absent, not a finite error. Exact witness for universal raw-right-inverse failure: y=−2d<−d, quotient admitted, F(I(y))>−d>y. No actual evaluated floating output.
Thus inverse is complete on the actual image, not over the written raw expression's whole admitted domain. Raw I not injective: its two branch preimages of every real output proven; designated witness for that false universal is the algebraic pair y=0 and y=−k (k>d). I(0)=0 (either bypass or quotient), I(−k)=0 with −k<−d<ell and nonzero denominator. This is distinct from the right-inverse witness. No need for a numerical parameter example.

### 2.3 Degenerate toe: k=d (a=0), ell+d>0 (CHC-05)

B=1 and Delta(x)=(x+d)². On algebraic branch the larger-root expression is (x−d+|x+d|)/2=max(x,−d). Since ell>−d, on bypass x>ell the same equality holds (x>−d). Hence F(x)=max(x,−d) for all finite x, continuous nondecreasing, constant on (−infinity,−d], strict on [−d,infinity); image [−d,infinity), fibers singleton for y>−d and full plateau for y=−d. The lower endpoint is attained now, not just an asymptote. At x=0 and ell F identity; x→−infinity constant −d, x→+infinity identity. For x<−d F>x; for x≥−d F=x. A zero input strength does not give identity on all real inputs. Designated witness against injectivity/identity of the degenerate negative tail: x=−2d and x=−d have the same F=−d, despite distinct inputs, and F(−2d)≠−2d. No actual negative M assumption.

For y≤ell the quotient has factors y(y+d)/(y+d), equal to y only when y≠−d; at −d the expression is 0/0. Bypass cannot remove the singular point since −d<ell. Thus raw I is identity on R excluding {−d}, image the same, strictly increasing and continuous relative to domain, with both limits −d at the missing point. Unique continuous extension I_ext(−d)=−d is mathematical only; written inverse absent there. Both tails identity as y→±infinity. I(F(x)) equals x for x>−d, is absent for x≤−d (the attained endpoint hits excluded raw inverse). F(I(y))=y for y>−d, equals −d>y for y<−d and absent at −d. A right inverse on actual image [−d,infinity) must choose y itself at y>−d and any x≤−d at endpoint; continuity from above forces −d. With that extension F restricted to [−d,infinity) is bijective and has identity inverse; entire F still noninjective. No extra numerical substitution at singular point. For both degenerate and nondegenerate cases F(0)=I(0)=0, F(ell)=I(ell)=ell, sign of F for nonzero x preserved (negative plateau value <0), and F maps nonnegative reals bijectively onto nonnegative reals, strictly increasing there. I is its genuine inverse on this nonnegative interval. This shared property, not arbitrary negative-domain invertibility, suffices for ordinary compression.

### 2.4 Consolidated toe admission and inverse table

All rows under finite parameters ell+d>0, d>0, k≥d.

| Property | k>d | k=d |
|---|---|---|
| F domain | R | R |
| F image | (−d,infinity) | [−d,infinity) |
| F order | strict, continuous | nondecreasing, continuous; plateau x≤−d |
| raw I domain | R excluding {−d} | R excluding {−d} |
| raw I image | R (two preimages per output) | R excluding {−d} (singleton) |
| raw I order | each side strict; not globally nondecreasing | globally strict on domain |
| I∘F identity | all R | x>−d only; x≤−d absent |
| F∘I identity | y>−d | y>−d |
| F∘I defined nonidentity | y<−d, result >−d>y | y<−d, result −d>y |
| F∘I absent | y=−d | y=−d |
| raw inverse endpoint | divergent opposite side limits, no finite extension | removable 0/0, continuous extension −d |
| nonnegative restriction | bijection, inverse admitted including zero | identity, inverse admitted including zero |

These facts follow from the explicitly guarded expressions; the join at ell, which can be negative in the reflected family, never equals −d under primary L>0. In particular no false inference from a canceled factor, a negative square root argument, or a documentation assertion of invertibility.

## 3. Fixed-context reflected expansion and forward chroma

### 3.1 Parameter admission, offset and strength regimes (CHC-06)

With §0 primary J,T,Jmax,gamma,N,R>0, n,q,L>0, s∈[0,1), radicand n²+sat_thr>0, b_e>0, a_e,a_c≥0. d_e=max(b_e,epsilon)>0, d_c=max(s,epsilon)>0; floors operate before k parameters. For b_e≤epsilon iff n²+sat_thr≤epsilon², d_e=epsilon (equality same value); for larger b_e it equals b_e. For s≤epsilon d_c=epsilon (equality same value), otherwise d_c=s. Because L>0, ell_e+d_e=L−epsilon+d_e≥L>0; ell_c+d_c=L+d_c>0. Both B positive and all radicands for toe parameter definitions valid; no denominator or power inadmission before helper work. k_e>d_e iff a_e>0; k_c>d_c iff a_c>0. Explicit cases:

| n | s | expansion strength | compression strength / floor |
|---|---|---|---|
| 0<n<1 | 1−n>0 | nondegenerate iff sat>0; degenerate iff sat=0 | a_c=n·compr; nondegenerate iff compr>0; d_c=max(1−n,epsilon) |
| n=1 | 0 | a_e=0, degenerate | a_c=compr; d_c=epsilon |
| n>1 | 0 | a_e=0, degenerate | a_c=n·compr; d_c=epsilon |

This is conditional on supplied n, not proof of actual peak/preset or table reach. In particular n≥1 makes expansion's shape degenerate even if sat>0. Nonzero compression still possible. In both families zero strength has k=d, not a license to erase the written singularity or negative plateau. Actual parameters might never visit some regimes; UNKNOWN, not assumed.

The reflection input is x=L−u, limit ell_e=L−epsilon. The greater-than-limit bypass is exactly u<epsilon; equality u=epsilon belongs to the algebraic branch, but F_e(ell_e)=ell_e, so E(epsilon)=epsilon. E(0)=0 by bypass; E(L)=L because F_e(0)=0, including negative ell_e when 0 bypasses. E(u) positive for u>0 as shown below. The offset is in normalized units; in original M the threshold u=epsilon is M=N epsilon/q, not an unscaled M constant. It concerns expansion only: the ordinary compression may still act there.

Write S=L+d_e. Then S>L and S>epsilon (since d_e≥epsilon and L>0). Limit regimes, including where reflected x becomes negative:

| Relation | ell_e | Reflected expansion, nondegenerate |
|---|---|---|
| L>epsilon | positive | E=u for 0≤u≤epsilon, E>u for epsilon<u<L, E(L)=L, E<u for u>L |
| L=epsilon | zero | E=u for 0≤u≤L=epsilon, E<u for u>L |
| 0<L<epsilon | negative | E=u for 0≤u≤epsilon (includes L), E<u for u>epsilon |

Proof: for u<epsilon bypass, equality at epsilon as above. For epsilon<u<L (only L>epsilon), 0<x<ell_e and F_e(x)<x by §2.1, hence E>u. At u=L, x=0. For u>max(L,epsilon), x<min(0,ell_e), F_e(x)>x, hence E<u. For L<u≤epsilon when L<epsilon, bypass/join identity. This proves the expansion may reverse its comparison with the original normalized M beyond the nominal limit; does not prove perceptual expansion/compression or actual reach. In degenerate case E(u)=min(u,S) from §2.3, so E=u for u≤S (all three L regimes), E=S<u for u>S; S>epsilon and L ensure both joins within identity portion. The negative toe tail is essential even at zero strength.

### 3.2 Expansion domain, image and fibers (CHC-07)

For k_e>d_e, F_e strictly increases continuously on R with image (−d_e,infinity), so L−F_e(L−u) strictly increases continuously; two decreasing affine reflections reverse order twice. Its image on primary u≥0 is [0,S): E(0)=0, E(L)=L, E>0 for u>0, and u→infinity gives L−(−d_e)=S approached from below but never attained. For u>L, E>L by strict order. For k_e=d_e, E=min(u,S), continuous nondecreasing, strictly increasing on [0,S] and constant on [S,infinity); image [0,S], positive for u>0, E(L)=L and E>L for u>L. Fibers for w<S on [0,S) singleton, at S full [S,infinity) when degenerate, no others; for nondegenerate all image fibers singleton. Note that for u>L the inner toe input L−u is negative, possibly below −d_e; the radical remains defined in both regimes by §2. An analysis restricted to nonnegative toe arguments would miss the upper saturation.

### 3.3 Ordinary compression and composite forward

For w≥0, K=F_c strictly increases continuously from zero onto [0,infinity); U=I_c is inverse there, admitted at zero and ell_c=L. K(L)=U(L)=L and both identity above L. For a_c>0, K(w)<w on 0<w<L and U(v)>v on 0<v<L by §2.1; for a_c=0, identity for all nonnegative w, but raw I_c still has its negative singular point which cannot occur on this nonnegative inverse-compression input. Zero compression does not restore lost reflected fibers. For w≥L, K(w)=w. Under either expansion regime E(u)≥0, so K(E(u)) admitted; K cannot introduce new fiber collision or change upper endpoint because S>L. In particular E(u)>L for u>L, hence G(u)=E(u) there. G(0)=0 and G(u)>0 for u>0, so zero bypass causes no additional discontinuity or missing image in the primary context.

Thus normalized G on [0,infinity):
- nondegenerate expansion (a_e>0): continuous strictly increasing bijection onto [0,S), upper limit S unattained;
- degenerate expansion (a_e=0): continuous nondecreasing with strict order on [0,S] and plateau [S,infinity), image [0,S], singleton fibers below S and full [S,infinity) at S.

Since q,N>0, M→u=M q/N and G→M'=N G are increasing bijective coordinate scalings on their respective ranges. Consequently physical-coordinate forward F_M is total on finite nonnegative M, continuous, strict in the nondegenerate case, nondecreasing in degenerate case; images [0,N S) or [0,N S], respectively. Degenerate plateau begins at M_star=N S/q and has value M'_star=N S. The raw inverse threshold is M'_star, not N L or original M_star unless scale matches. Positive control original M=N L/q maps to M'=N L and is not a cap; inverse recovery checked §4. Zero input uniquely maps to zero. For u>L any compression parameters have no effect on the composite because ordinary toe bypasses its output input above L; tail classification independent of compression strength. No overall comparison G(u)>u inferred from expansion alone when epsilon<u<L, since compression may offset expansion. For both strengths zero, G=min(u,S) on full primary nonnegative u; even then not universal identity because of reflected negative tail. This is an abstract conditional statement, not a preset finding. The degenerate plateau witness in §4.3 serves also against global identity for the both-zero case.

## 4. Raw inverse chroma, its image, both round trips

### 4.1 Raw admission and classification (nonnegative transformed input) (CHC-08)

Use normalized v=M'/N≥0. U(v) exists for all v≥0 and gives w≥0, strict continuous bijection onto [0,infinity). w<L iff v<L, w=L iff v=L, w=v when v≥L. Since S>L, w=S iff v=S, w>S iff v>S. Let y=L−w. D(w)=L−I_e(y). At w=0, y=L>ell_e, bypass returns y and D=0; if v=0 actual outer branch returns zero directly. For 0≤w<S, y>−d_e, raw I_e equals genuine inverse on actual image interior in both regimes (§2). At w=S, y=−d_e<ell_e, raw quotient is absent for either shape, with nonzero numerator if a_e>0 and 0/0 if a_e=0. At w>S, y<−d_e and I_e written quotient is admitted, even though this y is outside F_e's actual image. This is the key difference between source-domain and true inverse-domain admission. Consequently V, and physical I_M, have exact primary raw domain [0,infinity) excluding {S} or {N S} respectively. In all nonzero admitted contexts here N/q positive; coordinate scaling cannot rescue singularity. At zero inverse bypass, mathematical formula's continuous value is also zero under primary conditions.

For a_e>0, on 0≤v<S, V is strictly increasing continuously onto [0,infinity), since U traverses [0,S), D is genuine E^-1 there by double reflection, and G maps all primary u onto [0,S). As v↑S, V→+infinity. For v>S, U(v)=v, y=L−v<−d_e, V=L−W_e(L−v). Since left W branch strictly increases continuously onto R, this V branch also strictly increases continuously onto R. As v↓S+, y↑−d_e from below and W_e→+infinity, V→−infinity; as v→+infinity, y→−infinity and W_e→−infinity, V→+infinity. Hence raw V is not globally nondecreasing across excluded S; relative continuity on its domain; image R; negative outputs each have one preimage (outer branch), nonnegative outputs including 0 each have two preimages (one from each branch). The outer branch is defined but not a true inverse of G there. No finite extension at S.

For exact boundary of negative returned u, define y0 as the unique solution on (−infinity,−d_e) to W_e(y0)=L (exists by left branch bijection), explicitly the smaller root

    y0=(B_e L−k_e−sqrt((B_e L−k_e)²+4d_e B_e L))/2,
    v0=L−y0>S.

Root selection justified by polynomial sign at −d_e as in §2.1. This is a symbolic algebraic threshold, not using bypassed forward F_e(L) or a numerical evaluation. Then V(v)<0 on (S,v0), V(v0)=0, V(v)>0 on (v0,infinity), via strict outer order and root equation. These negative returned values are within source quotient admission but outside the stipulated nonnegative original coordinate. Designated witness against universal nonnegative output of raw inverse: v=(S+v0)/2, strictly between S and v0, admitted and V<0. Designated witness against injectivity of full raw inverse: v=0 and v=v0 both return 0 (outer bypass only at v=0). This v0 also gives a specific exact defined nonidentity for the reverse round trip in §4.3. All witnesses conditional, no actual parameters or reachability claim.

For a_e=0, on 0≤v<S, D(w)=w since I_e identity on y≠−d_e. Thus V(v)=U(v) maps [0,S) bijectively and continuously strictly onto [0,S); at v↑S, V→S. For v>S, U(v)=v and D(w)=w, so V(v)=v with limit S as v↓S and +infinity at infinity. Raw V domain [0,infinity) excluding {S}, image same, strict increasing on whole domain with singleton fibers, removable excluded S, unique continuous mathematical extension V_ext(S)=S. Extension not written evaluation at S; forward plateau has multiple preimages. No negative return in degenerate case under primary nonnegative v. For both shapes finite physical raw I_M domains/images/orders follow by positive scaling N/q and v=M'/N. In nondegenerate case physical image R, counts unchanged; degenerate image [0,infinity) excluding {N S/q}, strict. Raw I_M excluded M'=N S regardless of q. As M'→0+ raw inverse tends 0, consistent with zero guard.

### 4.2 Forward-start composition under matching context (CHC-09)

For u≥0, G(u)≥0 and G(0)=0. If a_e>0, every v=G(u)<S, so U(K(E(u)))=E(u); the reflected inverse exactly cancels F_e on its actual image. V(G(u))=u for all finite u≥0. At zero this is the two actual zero branches. If a_e=0, for u<S, G(u)<S and V(G(u))=u. At u≥S, G(u)=S, so written V(G(u)) absent, including u=S itself. No finite nonidentity is assigned to that absent quotient. Degenerate forward plateau falsifies universal injectivity: designated witness u=S and u=S+epsilon (both positive distinct) give G=S. It also covers the both-zero-strength tail against universal identity and shows absent forward-start inverse at these inputs. For actual physical M the identity sets scale by N/q; nondegenerate all M≥0; degenerate 0≤M<N S/q; absence at and above N S/q.

If one chooses a mathematical right inverse of the degenerate G on its image, it must equal V(v) for 0≤v<S and may choose any u≥S at v=S. The unique continuous choice from below is u=S. That extension gives V_ext(G(u))=min(u,S); it does not cure full forward noninjectivity and is not actual source evaluation. In nondegenerate case V restricted to [0,S) is genuine inverse and no finite extension to S. No source branch change suggested.

### 4.3 Inverse-start composition, image restriction and reached signed values

For 0≤v<S, both regimes yield G(V(v))=v, with zero bypass and exact inverse identities; v=S inner inverse absent. For a_e=0, v>S has V(v)=v>S and G(V(v))=S<v. Designated reverse nonidentity witness v=S+epsilon (same threshold-offset number as plateau witness, now inverse-start). For a_e>0, v>S lies outside forward's actual image. At v0, V=0 and forward zero guard gives G(0)=0≠v0, a defined nonidentity even inside primary input domain. For v>v0, V>0, so G(V)<S<v. On S<v<v0 the returned original normalized coordinate is negative: composition is outside the stipulated primary nonnegative forward domain, NOT an absent expression due to a zero denominator. To distinguish these two categories, evaluate only the reached negative u=V(v) in this interval, not an independent signed M classification. At such u<0, reflected input L−u>L>ell_e, so E(u)=u by bypass. Ordinary F_c at that finite negative input is admitted by §2, and F_c(u)<0 (strict nondegenerate sign or degenerate max(u,−d_c)<0). Positive normalization/rescaling still admitted; source expression for the reached negative value therefore returns a negative M' coordinate, unequal to v>0. No assertion that signed M is physically admitted or reachable in actual pipeline. This limited evaluation is needed for the reverse composition and uses only already proved toe and source guards. At v=v0 zero returned coordinate triggers the forward guard. In all defined source evaluations for v>S, resulting normalized value <v (strict negative difference); only the primary-domain convention excludes the negative-return interval.

Summary table in normalized coordinates (physical intervals scale by N/q for u, N for v):

| Regime / composition | Exact identity | Defined nonidentity within primary nonnegative coordinates | Expression absent | Outside primary coordinate, expression analysis |
|---|---|---|---|---|
| a_e>0, V∘G | u≥0 | none | none | none |
| a_e=0, V∘G | 0≤u<S | none | u≥S | none |
| a_e>0, G∘V | 0≤v<S | v≥v0 | v=S | S<v<v0; reached negative u admitted by expression, output <0<v |
| a_e=0, G∘V | 0≤v<S | v>S, result S | v=S | none |

For both shapes raw inverse totality over [0,infinity) is false: designated exact witness v=S (inverse quotient y=−d_e). This is an absence, distinct from counterexample v=v0 or S+epsilon. Nondegenerate genuine mutual inverse G:[0,infinity)↔[0,S), degenerate mutual inverse only on matched [0,S)↔[0,S) (or continuous endpoint extension on restricted [0,S] with no full inverse of plateau). These are fixed-context conditional scalar results, not all actual input values or complete-transform inversion. Positive controls: u=v=L gives E(L)=K(L)=L, U(L)=D(L)=L, since L<S, both normalized identities. Original M=N L/q, transformed M'=N L, inverse recovers M. At zero both guards; at u=epsilon E identity and continuity, but K may change that value, so use E threshold control only. All branch image and limit arguments analytic, no test run.

### 4.4 Scale and context matching (CHC-10)

For forward output M'=N K(E(M q/N)), an inverse with exactly same J,T,h, parameter tuple, supplied N,R, and therefore same n,L,q, both toe families, uses M'/N=G(u) and inverse factor (T/J)^(-gamma)=1/q since T/J>0. On admitted identity intervals V(G(u))=u, I_M(F_M(M))=(N/q)u=M. Conversely F_M(I_M(M'))=N G(V(v)) on the admitted primary identity intervals, hence M'. These algebraic cancellations depend on nonzero admitted N,q and matching context; they are not cancellations of a zero/undefined factor. If original J is not restored, T,h differ, parameter or lookup differs, scales and/or L/toe shape may change, so neither identity follows from this proof. No blanket necessity that every different context must fail at every input (e.g. zero guard); no actual mismatched-context inference. Matching admitted scalar maps and scales are sufficient for the stated identity intervals; applying this theorem to the coupled caller additionally requires evidence of recovered relevant context. A forward output can approach/exceed nominal normalized limit L and still be positive and inside the actual image below S, or attain S in the degenerate case. No actual hue/gamut/preset domain claim.

## 5. Normalization, zero-context boundaries and caller limits

### 5.1 Directly useful exact normalization bound (CHC-11)

Only helper 412–433 analyzed, not degrees_to_radians or scale initializer. Conditional on its angle conversion yielding a finite real angle theta, set a=cos(theta), b=sin(theta) and ordinary real trig. Displayed polynomial combinations a²−b², 2ab, 4a³−3a, 3b−4b³ are cos(2theta), sin(2theta), cos(3theta), sin(3theta) by elementary multiple-angle identities; each has absolute value at most 1, as do a,b. Use the exact rational coefficient units 10^-5 for the unscaled normalization harmonic sum C_h:

    C_h=(7712896 + 1134072 cos(theta) + 1646899 cos(2theta)
             + 788380 cos(3theta) + 1466441 sin(theta)
             − 637224 sin(2theta) + 919364 sin(3theta))/100000.

Source decimal literals treated exactly; no fitted gamut or angle-helper semantics assumed. Triangle inequality yields

    1120516/100000 ≤ C_h ≤ 14305276/100000.

Reproducible exact integer certificate (previously checked using exact integer addition/subtraction in the original study and its separate critical review; reproduced here from the accepted record, not recalculated):
| Integer operands | Expected exact result |
|---|---:|
| 1134072+1646899+788380+1466441+637224+919364 | 6592380 |
| 7712896−6592380 | 1120516 >0 |
| 7712896+6592380 | 14305276 |

All denominators 100000 positive. Thus C_h>0 for any such real angle, no claim of sharp extrema. For supplied finite scale lambda=chroma_compress_scale, N=C_h lambda, so N>0 iff lambda>0 under stated real-trig premises. This is only a conditional sign bound, not proof that actual scale is positive, actual angle conversion finite, normalization equals a true cusp, or actual preset/reach values. The primary scalar proof assumes supplied N,R>0 and does not require the real-angle premise; that additional premise belongs only to this normalization-envelope proof. R is not proved positive from lookup; required as supplied R>0. No use of documentation fitted-scale formula or parameter initializer. If N=0 division in L/normalization absent for nonzero branch; if R=0 L may be zero and primary L>0 no longer applies. Negative N/R or unverified angle/preset require separate evidence and are outside this study, except named zero-M branch. No signed parameter expansion.

### 5.2 Explicit zero-M / zero-M' branch (CHC-12)

At lines 449–451,501–503 each function initializes the scalar from the given input and skips the entire parameter/rescale/toe block if that scalar equals zero. Hence for finite passed coordinates J,T,h and finite exact zero M or M', source-defined output is respectively (T,0,h) or (J,0,h), even if nonzero-branch positivity or normalization conditions fail (e.g. J=0, T=0, N/R not established). This is an observation/proof of this explicit branch only, not a claim that arbitrary invalid caller computation, uninitialized structs or actual signed zero/NaN semantics are safe. The passed coordinates must themselves be available; does not prove the immediate caller can produce them. No parameters computed in the scalar block, so no need to infer a division through zero. If both coordinates/other context are positive primary, this bypass agrees with the continuous zero value of G,V established above. Outside primary, cannot conclude invertibility from the guard alone.

### 5.3 Boundary J=0 with T>0 (and J=T=0)

For nonzero M, J=0 and T>0, with other supplied parameters admitted, the rescale base T/J at 466 is undefined. Earlier positive-T limit/parameters may be valid (as in primary), but no total forward expression. For nonzero M' the final base T/J at 519 is undefined whenever reached; earlier toe steps might also be absent at their singularity; in no case is a full nonzero inverse admitted. At J=T=0, 0/0 similarly invalid at rescale/final inverse whenever reached; preceding operations may fail earlier; no nonzero branch full expression. No assigning zero/infinity, even if an earlier scalar is zero. Zero scalar branch bypass as §5.2. Designated forward totality witness for boundary with J=0,T>0: any positive M under these otherwise admitted parameters gives T/J division by zero. Not an actual executable observation.

### 5.4 Boundary T=0 with J>0

Hold J,Jmax,gamma,N,R>0, finite nonnegative sat,compr,sat_thr, finite hue. n=0, s=1, L=0 from 0^gamma=0, q=0, ell_e=−epsilon, a_e=sat, b_e=sqrt(sat_thr), ell_c=0, a_c=0, b_c=1, d_c=1. These are exact ordinary real values. For any finite positive M, rescale yields 0, divide by positive N yields u=0. Reflected toe input L−u=0 exceeds ell_e=−epsilon, so toe returns 0 before computing d_e,k_e,B_e, even if ell_e+d_e=0 would have made algebraic branch invalid. E=0. Compression toe at 0=ell_c uses d_c=k_c=1, B_c=1 (positive denominator), radical defined and result 0. Denormalization yields M'=0. M=0 bypass also zero; entire forward primary nonnegative input image {0}, constant, not injective. This is not cancellation by q: forward admitted by exact positive exponent and early guard. All positive inputs lost; designated witness against universal boundary roundtrip/injectivity can use M=N>0 and M=0, both map to zero, zero inverse guard returns zero and fails to recover N. No actual display/preset or machine underflow claim.

Inverse for T=0,J>0, M'>0: divide by N, v>0. Compression toe input v>ell_c=0 bypass, gives v. Expansion reflected inverse input y=−v. If 0<v<epsilon then y>−epsilon and bypass before parameter computation. For v≥epsilon (including equality) need d_e=max(sqrt(sat_thr),epsilon). If d_e=epsilon, ell_e+d_e=0, parameter quotient undefined irrespective of numerator (0/0 if a_e=0, nonzero/0 otherwise); written inverse stops at that step. If d_e>epsilon, ell_e+d_e>0, k_e≥d_e; the toe family proof of §2 applies to this needed ell=−epsilon (strictly >−d_e); at v=d_e y=−d_e excluded, otherwise quotient admitted. However whenever these inner inverse steps are admitted, final inverse rescale has base T/J=0 and exponent −gamma<0, undefined. Thus no nonzero inverse M'>0 is admitted in this boundary, regardless of earlier admissible values; M'=0 bypass returns zero. This also explains why algebraic cancellation q*(1/q) cannot be invoked. No need to classify arbitrary negative physical M or arbitrary negative ell beyond this necessary boundary. With J=T=0, base is 0/0, as above. Actual machine behavior, exception, Inf/NaN and reachability UNKNOWN.

### 5.5 Immediate caller, restoration and bounded antecedent (CHC-13)

In the fixed range L526–542, the immediate forward caller converts original J into a linear coordinate using J_to_Y and reference normalization, applies tone scale, converts back using Y_to_J to obtain T, and passes the original triple and T to forward chroma. In L544–560 the inverse derives luminance from the passed T, normalizes before inverse tone scale, converts the resulting linear coordinate back to a candidate J, then calls inverse chroma with that J and the transformed triple. The direct flags at L539 and L557 are false and true respectively, while the two chroma function bodies do not read their outer flags and use explicit inner toe direction flags. These are bounded source observations, not a defect finding or proof of actual caller behavior. Return triples set the first coordinate to the respective passed coordinate and retain h within the chroma stage only. No other helper or pipeline internals are analyzed.

The previously released [tone-scale study](aces2-tone-scale.md) establishes bounded exact-real scalar admission, cap-dependent round trips and reference scaling under its own premises. Its results do not establish restoration of the relevant J/T/h or scalar parameter context by a coupled caller. Matching admitted scalar maps and scales are sufficient for the identity intervals proved here; applying those identities to the coupled caller additionally requires evidence of recovered relevant context. We do not assert that matching context is necessary for every coincident input or prove it is actually restored. No new tone-scale derivation, appearance model, gamut, other helper, preset or complete Output Transform analysis.

## 6. Contribution, correction history and limitations (CHC-14)

The bounded contribution is precise admission, image, branch, singularity, fiber and identity classification for the guarded toe and reflected/composite mapping, active and degenerate branches, zero/offset/scale and conditional normalization/caller limits. The official documentation's curve and intended sequence are earlier context. This is not a comprehensive literature or prior-art search and establishes neither novelty, priority nor absence of earlier results. The [sRGB study](srgb-transfer-functions.md), [HDR study](hdr-transfer-functions.md) and [tone-scale study](aces2-tone-scale.md) are preserved separate mathematical models; there is no cross-model implementation or performance comparison.

The original scientific report and separate critical review agreed on all 52 individual dispositions (31 proofs including administration, 7 bounded source observations, 10 counterexamples, 2 conditional statements, 1 unknown, 1 outside scope). Ten exact witnesses were adjudicated, not ten observed software defects. There were zero required scientific corrections and two editorial corrections: (i) the primary scalar proof assumes supplied positive N,R and only the separate harmonic-envelope proof additionally assumes a real angle and ordinary real trigonometry; (ii) matching admitted scalar maps/scales are sufficient for the stated scalar identities, and applying them to the coupled caller additionally requires evidence of recovered relevant context. The coordinating acceptance role applied exactly those two prescribed ledger-cell replacements, preserved the original report and verified the reversible text delta; no proof, operand, status or assumption changed. The corrected record did not receive a new independent full-byte scientific review. This publication text reflects both clarifications and reuses the accepted proof and certificate, not a new proof, new witness or new computation. Review of an exact public packet is a separate activity and does not itself authorize release. No claim of independent human review, verified blindness/chronology or independent model/runtime/oracle is made.

Actual implementations and tests NOT_RUN. Actual preset admissibility (including 100/1000/4000 peak settings), actual normalization/lookup positivity, angle conversion, table values, reachability, representation, finite precision, exception behavior, CTL/OCIO agreement, binary/tag correspondence, normative compliance, full JMh/gamut/whole-transform behavior, qualification, tolerances, performance, perception and production consequences are UNKNOWN or outside scope. A missing exact-real expression, defined nonidentity or mathematical plateau is not evidence by itself of an actual software defect. The proof does not assert any of the conditional witnesses is a physically reachable or actual preset input. The mathematical statements can be checked using this narrative and its companion without private material; source provenance/rights checking is distinct. No source access, new research, implementation or execution in this consolidation.

## References

- Contributors to the ACES Project, aces-aswf/aces-core, [Lib.Academy.OutputTransform.ctl](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/lib/Lib.Academy.OutputTransform.ctl) at 069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80, 1 September 2026 UTC, inclusive ranges L384–410, L412–433, L435–524, L526–560; [Apache-2.0 LICENSE](https://github.com/aces-aswf/aces-core/blob/069b0bc3e1f6c62820f19fdae2fecec3f4fc0f80/LICENSE). Bounded historical observations recorded 2026-12-07; not a verified release.
- ACES Documentation, [*Chroma Compression*](https://docs.acescentral.com/system-components/output-transforms/technical-details/chroma-compression/), 2025-09-10, Introduction, Forward Procedure, Inverse Procedure, The toe function; footer [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); observed 2026-12-07. Design context and related work, not proof of universal inversion or normative source correspondence.
