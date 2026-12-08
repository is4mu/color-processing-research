# Exact certificates for guarded ACES 2 scalar chroma compression and inverse admission

Document version v0.4 | MATH | Responsible maintainer: is4mu

Companion to the [research narrative](aces2-chroma-compression.md). All definitions, parameter assumptions and proofs are in the narrative. The instructions below preserve the previously accepted exact comparisons, witnesses and controls; they are not a new experiment or proof and require no software implementation, external source or private record for mathematical checking. Treat decimals as exact rationals, operations as finite real operations, with admission before equality. Use symbolic algebra and integer/rational comparisons, not numeric power/root/log/trig evaluation. Source identity, rights and actual behavior are distinct.

## 1. Toe parameters, radical and active inverse (CHC-02–04)

For each needed toe family set epsilon=1/1000, d=max(b,epsilon)>0, k=sqrt(a²+d²)≥d, ell+d>0, B=(ell+k)/(ell+d)≥1. Equality k=d iff a=0. In both directions first check argument >ell: return the input before parameter computation; equality is algebraic. Otherwise F uses the larger root of Q_x(y)=y²+(k−Bx)y−dBx, I uses W(y)=y(y+k)/(B(y+d)). Check denominators before canceling factors.

For k>d verify the accepted discriminant identity

    (Bx−k)²+4dBx=(Bx−k+2d)²+4d(k−d)>0,
    Q_x(−d)=d(d−k)<0.

Thus the larger root is always >−d. Reproduce the rearranged quotient and order check from narrative §2.1:

    W(y)=[y+(k−d)−d(k−d)/(y+d)]/B,
    W'(y)=[1+d(k−d)/(y+d)²]/B>0.

Each algebraic side separately increases onto R, with limits −infinity and +infinity; specifically W→+infinity as y↑−d from below and W→−infinity as y↓−d from above. Check W(ell)=ell (ell+d>0), so the larger-root branch through ell joins identity, yielding F strictly increasing continuous R→(−d,infinity), lower limit −d unattained. Verify F(0)=I(0)=0 with guard ownership, both directions at ell, sign of F, and the accepted shape comparison on y>−d,y≤ell:

    W(y)−y=y(k−d)(ell−y)/[(ell+k)(y+d)].

Positive interior 0<x<ell (ell>0): F(x)<x. Negative x<min(0,ell): F(x)>x. Bypass identity. Raw I admitted on R except −d, continuous relative to domain but not globally nondecreasing; two branches onto R, two preimages for every real output. Restrict to actual image y>−d for genuine inverse. I(F(x))=x all finite x; F(I(y))=y for y>−d, defined result >−d>y for y<−d, absent at −d. No finite inverse extension across that excluded point.

## 2. Degenerate helper and extension (CHC-05)

Set k=d. Then B=1, Delta=(x+d)², so nonnegative root is |x+d|. On algebraic branch F=max(x,−d); on bypass x>ell>−d the same expression is x. Thus full image [−d,infinity), plateau x≤−d, singleton fibers elsewhere, continuous nondecreasing and strict on [−d,infinity). Raw I equals identity off −d; at −d the written quotient is 0/0, not a defined identity. Both one-sided limits −d; extension assigns −d but is not source evaluation. I∘F identity x>−d, absent x≤−d; F∘I identity y>−d, defined value −d for y<−d, absent at −d. All right inverses choose an arbitrary x≤−d at endpoint and identity elsewhere; unique continuous selection −d. Both shapes restrict to genuine inverse pairs on [0,infinity), including zero and ell when relevant; ordinary compression uses this restriction. Check narrative §2.4 table and all join/limit results.

## 3. Normalization, reflection and forward image (CHC-06–07)

Use only the positive primary context of narrative §0 and supplied N,R. Check n=T/Jmax>0, s=max(0,1−n), q=(T/J)^gamma>0, L=n^gamma R/N>0. Expansion uses ell_e=L−epsilon, a_e=s·sat, b_e=sqrt(n²+sat_thr); compression ell_c=L, a_c=n·compr, b_c=s. d_e,d_c≥epsilon. Then ell_e+d_e≥L>0 and ell_c+d_c>0; all necessary radical parameter expressions admitted. b_e floor iff n²+sat_thr≤epsilon², compression floor iff s≤epsilon, equalities same parameter value. For 0<n<1 expansion active iff sat>0; for n≥1 expansion degenerate; compression active iff compr>0 regardless. No actual preset inference.

With u=M q/N and v=M'/N, E(u)=L−F_e(L−u), K=F_c, G=K∘E; S=L+d_e>L and S>epsilon. Check u<epsilon gives reflected bypass; equality uses algebraic F_e(ell_e)=ell_e, E(epsilon)=epsilon. E(0)=0,E(L)=L. For active expansion and L>epsilon: E=u for 0≤u≤epsilon, E>u on (epsilon,L), E(L)=L, E<u for u>L. At L=epsilon: E=u through L then E<u. For L<epsilon: E=u through epsilon (includes L), E<u above epsilon. These follow by reflecting the shape comparison in §1, including negative x=L−u. Degenerate E=min(u,S). Do not infer a net expansion inequality for G on the positive interior solely from E.

Two decreasing affine maps surrounding an increasing toe give increasing E: active image [0,S), upper limit not attained; degenerate image [0,S], plateau u≥S. E>0 on u>0. K is strict continuous bijection on nonnegative half-line, identity at/above L (and for all nonnegative inputs when compression strength zero); with active compression K(w)<w for 0<w<L. Its genuine inverse U=I_c admits the whole nonnegative half-line. Since E(u)>L for u>L and S>L, G has the same upper endpoint and fiber structure as E; G=E in that tail. Physical M'=N G(u) with original M≥0, upper output threshold NS and original plateau threshold NS/q. Both zero strengths do not give global identity: G=min(u,S). Check actual zero bypass agrees with primary continuous zero limit. Neither actual hue nor reachability is established.

## 4. Raw inverse, secondary threshold and compositions (CHC-08–10)

Let w=U(v), D(w)=L−I_e(L−w), V=D∘U. U is nonnegative increasing bijection, w=v at/above L. At v=S, w=S, reflected inverse argument y=L−w=−d_e, excluded for either shape (nonzero numerator if active, 0/0 if degenerate). At v<S, y>−d_e, genuine inverse interior; at v>S, y<−d_e, written quotient admitted but input outside the actual forward toe image. Thus raw domain [0,infinity) excluding S, scaled physical exclusion NS. At zero the outer inverse bypass returns zero.

Active V: lower branch [0,S)→[0,infinity) strict continuous bijection, divergent +infinity at S from below. Upper branch V=L−W_e(L−v) increases continuously (S,infinity) onto R, with limits −infinity at S from above and +infinity at infinity. Nonnegative outputs have two preimages, negatives one. No finite extension. Reproduce exact sign threshold using the previously derived smaller root (not a new numerical witness):

    y0=(B_e L−k_e−sqrt((B_e L−k_e)²+4d_e B_e L))/2,
    v0=L−y0>S.

It solves W_e(y0)=L on y0<−d_e because Q_L(−d_e)<0. V<0 on S<v<v0, V=0 at v0, V>0 above v0. Degenerate V=U(v) for 0≤v<S, V=v for v>S, image [0,infinity) excluding S, strict order and removable missing S with unique continuous extension V_ext(S)=S.

For V(G(u)): active identity all u≥0; degenerate identity u<S and absence u≥S. For G(V(v)): both identity v<S, absent v=S; degenerate v>S yields S<v. Active v≥v0 returns nonnegative u, with G(V(v))<S<v (v0 gives zero); for S<v<v0, u<0 is outside the primary nonnegative forward coordinate. Evaluate only this reached negative expression: L−u>L>ell_e, reflected bypass E(u)=u; ordinary F_c admitted negative and F_c(u)<0 for either shape, hence result negative and unequal to v. This is a defined expression, not a division-by-zero absence, and is not a general signed-domain or physical claim. Compare exact admission and identity table in narrative §4.3.

A degenerate right inverse on [0,S] chooses V below S and any u≥S at S; unique continuous choice S, giving V_ext(G(u))=min(u,S), not source evaluation or full inverse. Physical inverse (N/q)V(M'/N) uses matching context and strictly positive q,N. On the identity intervals the two factors cancel exactly; do not cancel zero or undefined values. Same admitted maps/scales sufficient; no claim of necessity at every coincident input or that the caller restores the context. Positive controls: zero outer guards, u=epsilon expansion only (K may change value), u=v=L, M=NL/q↔M'=NL, ordinary nonnegative toe controls at zero and L. At u>L compression bypass. Limits, endpoints and sign/branch checks must accompany compositions, not just sample witnesses.

## 5. Exact normalization envelope and boundary admission (CHC-11–13)

The primary scalar theorem assumes supplied N,R>0. Separately, under real angle theta and ordinary real trig, use the accepted multiple-angle identities and |cos jtheta|, |sin jtheta|≤1 for j=1,2,3. The unscaled harmonic sum in the displayed helper is

    C_h=(7712896+1134072 cos(theta)+1646899 cos(2theta)
         +788380 cos(3theta)+1466441 sin(theta)
         −637224 sin(2theta)+919364 sin(3theta))/100000.

Retain the exact previously independently checked integer certificate:

| Operands | Expected exact result |
|---|---:|
| 1134072+1646899+788380+1466441+637224+919364 | 6592380 |
| 7712896−6592380 | 1120516 > 0 |
| 7712896+6592380 | 14305276 |

Units 1/100000. Triangle inequality gives 1120516/100000≤C_h≤14305276/100000. Thus conditional positivity iff supplied scale positive for N=C_h·scale; not sharp extrema, verified angle conversion, true cusp, actual preset/lookup or reach positivity. R>0 supplied. Values retained from accepted certificate, no computation rerun.

At M=0 or M'=0 source scalar guard returns the respective passed coordinate, zero and h before parameter math, even if nonzero conditions fail. Does not prove caller safety. J=0,T>0 or J=T=0, nonzero forward ratio T/J absent, inverse final ratio absent if reached (may fail earlier). For T=0,J>0 with other named parameters admitted, n=0,s=1,L=0,q=0. Nonzero forward positive exponent gives u=0; reflected input 0>ell_e=−epsilon bypasses before possible invalid parameter computation, ordinary compression at zero ell_c=0,d_c=k_c=1,B_c=1 gives zero, so output zero for all nonnegative M. Inverse with v>0: compression bypass; reflected y=−v, bypass if v<epsilon. For v≥epsilon (including equality), d_e=epsilon implies ell_e+d_e=0 absent, d_e>epsilon has valid parameter denominator but quotient singular at v=d_e; if prior operations admitted the final base zero to −gamma is absent. No positive M' inverse admitted. Zero guard still returns zero. No actual NaN/Inf or machine behavior asserted. Immediate caller tone then chroma in both directions, actual context restoration unknown; no new tone proof.

## 6. Ten designated exact witnesses and normal controls (CHC-04–05, CHC-08–09, CHC-12)

All ten are the accepted conditional model witnesses. Do not replace them with numerical samples or count them as software defects.

| Witness | Hypothesis / expression admission | Expected exact result |
|---|---|---|
| W01 y=−2d | k>d, y<−d | F(I(y))>−d>y, false universal raw right inverse |
| W02 y=0 and −k | k>d, both admitted, distinct | both I=0, raw inverse noninjective |
| W03 x=−2d and −d | k=d, both admitted, distinct | both F=−d; negative-tail plateau, not universal identity |
| W04 v=(S+v0)/2 | active, S<v<v0 | V<0 despite nonnegative transformed input |
| W05 v=0 and v0 | active, both admitted | both V=0, G(V(v0))=0≠v0 |
| W06 u=S and S+epsilon | degenerate, distinct nonnegative | both G=S; if both strengths zero not global identity |
| W07 v=S | either shape, y=−d_e | inverse expression absent (not a finite residual) |
| W08 v=S+epsilon | degenerate, v>S | V=v, G(V)=S<v |
| W09 J=0,T>0,M>0 | other named parameters admitted | T/J absent, nonzero forward not admitted |
| W10 M=N>0 and M=0 | T=0,J>0, other named parameters admitted | both forward M'=0; inverse zero guard cannot recover N |

Keep positive controls: toe at zero and ell with original guard ownership; positive nonnegative restriction for each shape; active actual image both inverse identities; degenerate above −d and continuous endpoint selection distinguished; epsilon/L expansion controls in all offset regimes; ordinary compression at L and above, hit and zero both directions, lower branch compositions, physical normalized same-context cancellation, T=0 forward early bypass and ordinary zero branch. Negative controls: raw inverse excluded −d and S, degenerate attained endpoints not written inverse, non-image raw branch defined, reached negative u analysis, nonzero J=0 and T=0 inverse absence. These classifications and witnesses are symbolic proofs with explicit assumptions, not finite-input execution. No novel witness or result introduced.

## 7. Scope and reproduction (CHC-14)

Read narrative §§0–1 for conditions and precise fixed source locators and attribution; then check §§2–5 with the accepted formulas and exact operands above, including branch ownership and both compositions. No private proof records or numerical approximations needed. The original separate AI-led review agreed on 52/52 dispositions; two editorial-only clarifications about supplied N/R versus real-angle assumptions and sufficient matching context were applied by the coordinating acceptance role with original preserved and exact delta verified. No new corrected-byte independent scientific review or exact public packet review asserted. Actual tests NOT_RUN; actual presets, lookup/scale/angle, actual FP/CTL/OCIO, reachability, binary/tag, normative compliance, complete transform, qualification, performance/perception/production UNKNOWN or outside scope. Related documentation is credited as design context, not proof; no priority, novelty or independent human peer-review claim. See narrative for evidence/rights limits.
