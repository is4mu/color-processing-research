# Exact certificates for HDR transfer-function invertibility and domain consistency

Document version v0.2 | MATH | Responsible maintainer: is4mu

Companion to [the research narrative](hdr-transfer-functions.md). The following is a standalone recipe for reproducing the accepted exact mathematical comparisons. It records previously computed and critically checked rational values and margins, not a new computation or executable. Use integer/rational arithmetic with positive denominators; the noninteger powers and transcendental functions in the model are handled by exact analytic identities, not numerical approximations. Notation resets between PQ and HLG; the same letter in the two sections is not the same quantity. The narrative supplies the input intervals, meanings and complete proofs.

## 1. PQ rational reductions and inverse certificates (HDR-02–06)

The recorded unreduced rational expressions for m1, m2, c1, c2, c3 are 2610/16384, (2523/4096)·128, 3424/4096, (2413/4096)·32 and (2392/4096)·32, respectively. For manual checking use 2610=2·1305, 16384=2·8192, 4096=128·32, 3424=107·32 and positive gcd reduction. The reduced values are 1305/8192, 2523/32, 107/128, 2413/128 and 2392/128=299/16. Reciprocals of m1 and m2 are 8192/1305 and 32/2523. All five constants and both reciprocal exponents are positive, 0<107<128 and 2413>2392>0.

| Identity / sign | Operands or expression | Expected exact result |
|---|---|---|
| d=c2−c3 | (2413−2392)/128 | 21/128>0 |
| 1−c1 | (128−107)/128 | 21/128=d |
| c1+c2=1+c3 | (107+2413)/128=(128+2392)/128 | 2520/128 on both sides |
| Δ=c2−c1 c3 | (2413·128−2392·107)/16384 | (308864−255944)/16384=52920/16384=6615/2048>0 |

These comparisons supply the strictly positive denominator and order certificates. Use z^p=exp(p ln z) at positive z and 0^p=0 for p>0. Positive powers are continuous and strictly increasing, including the zero boundary; reciprocal powers compose exactly. Hence b=c1^m2 is strictly between 0 and 1, and u=x^(1/m2)≤c1 iff x≤b, with equality iff x=b. No numerical value of b is required.

For verification use u=x^(1/m2), v=y^m1, A(u)=c2−c3u, B(v)=1+c3v, r(u)=(u−c1)/A(u) only on [c1,1], s(v)=(c1+c2v)/B(v) on [0,1]. Reproduce narrative §§3–5 as follows:

- On the unit intervals check d≤A(u)≤c2 and 1≤B(v)≤1+c3. In the positive-numerator branch subtract u−c1 from A(u), yielding (1+c3)(1−u); in the other branch the quotient is zero. This gives the complete range bound and unique top point.
- For c1≤u1<u2≤1 subtract the r fractions over A(u2)A(u1)>0. Expand (u2−c1)(c2−c3u1)−(u1−c1)(c2−c3u2)=Δ(u2−u1)>0. Check r(c1)=0 and r(1)=1. Continuity including the zero branch gives the inclusive black plateau, restricted bijection and fibers.
- Subtract c1 from s(v) and s(v) from 1 to obtain Δv/B(v) and d(1−v)/B(v), respectively. For v1<v2, the numerator (c1+c2v2)(1+c3v1)−(c1+c2v1)(1+c3v2)=Δ(v2−v1)>0, over B(v2)B(v1)>0. Check s(0)=c1 and s(1)=1; continuous strict order gives E's image.
- Rearrange vA(u)=u−c1 to B(v)u=c1+c2v. Expand A(s(v))=Δ/B(v), s(v)−c1=Δv/B(v), B(r(u))=Δ/A(u) and c1+c2r(u)=Δu/A(u). Therefore r(s(v))=v and s(r(u))=u, with strictly positive factors canceled, including v=0 and u=c1. Do not divide by either possibly zero numerator or use r below c1. All right inverses follow from the exact fibers; continuity forces the representative from the positive-side limit.
- For x≤b the first map returns zero and E(0)=b; for x≥b restricted inversion returns x, consistent at equality. For every y, E(y) belongs to [b,1], so D(E(y))=y. Exact positive nonzero scaling by 10000 gives the absolute-coordinate identities. Check the encoded inputs 0,b,1 and normalized inputs 0,1 and their absolute counterparts as in narrative §6. The signed difference b−x is strictly positive on [0,b), zero difference on [b,1]; no undefined input in either full composition. No numerical powers, additional residual analysis or grid count.

## 2. HLG strict upper endpoint (HDR-07–11)

Use a=17883277/100000000, 4a=71533108/100000000, b=28466892/100000000=7116723/25000000, c=1/2−a ln(4a), t=1/12, s=1/2. The comparisons use defining c, not a separately rounded label. Check a>0, 0<4a<1 and 0<b<1. The upper log argument at the comparison join is 4a>0 and at the top 11+4a; this gives finite positive arguments, actual join s and branch continuity/order. For the derivative check use the actual rationalized lower and logarithmic upper difference quotients in narrative §8, yielding 3 from both sides. The black right quotient diverges positively and the top left derivative is finite positive.

Write M=s+a ln R, R=(11+4a)/(4a)=292883277/17883277. The previously recorded comparison 292883277−16·17883277=6750845>0 proves R>16. Use ln R=4 ln 2+ln(R/16). The finite geometric identity integrated in narrative §9 proves strict rational lower and upper bounds for ln((1+z)/(1−z)). Take z1=1/3, N1=16 for ln 2 and z2=(R−16)/(R+16)=6750845/579015709, N2=4 for ln(R/16). Both z are strictly in (0,1). There is no infinite-series truncation heuristic.

For manual or exact integer/rational reproduction, write z=p/q with 0<p<q. Each summand of S_N is 2p^(2k+1)/((2k+1)q^(2k+1)), for k=0,…,N−1. The upper tail bound is T_N=2p^(2N+1)/((2N+1)q^(2N−1)(q²−p²)). Reduce by positive gcd with positive denominators; add 4S_16(z1)+S_4(z2) to obtain L and add 4T_16(z1)+T_4(z2) to L to obtain U. Use the fixed term counts, not a new search. Eight exact expected reduced fractions (including B and Q) from the accepted mathematical record are:

| Term | Expected exact numerator/denominator |
|---|---|
| S_16(z1) | 10222343103897452720952704/14747723702258348925112275 |
| T_16(z1) | 1/81532888309481004 |
| S_4(z2) | 10684868611978799502694694883125528866552495613369517110623840/458196450371070154946885799588967549497328841831698861213536249 |
| T_4(z2) | 29122136287158813264442126382319018573200847416065513923828125/32912933483711596099341383167610533038837776782113223569223803210811241131440288 |
| L | 331455136645761364349746922033541005573725160837879533531139395129768032686068066068512/118550081604001273327344317364578278377172834347209209100417614913129281982814598374675 |
| U | 55554137673881967620305634949798068821098605803798806889504680410236938768537696308046172845773466360211/19869800846433343298246868480686053746327401047068565535100347344806375836937832013772887318313801218400 |
| B | 139795407/50000000 |
| Q=1/(2a) | 50000000/17883277 |

All denominators positive. For any fraction Z in this table write Z_n and Z_d for its numerator and denominator. The recorded integer comparison operands and expected margins are:

    B_n U_d−U_n B_d = 12641995343733861618243075081636783494437235931410291822396729707892805044660701745940143077032773888800 >0.
    Q_n B_d−B_n Q_d = 13291261 >0.
    Q_n U_d−U_n Q_d = 9803500272653386929566182728523600240450286560880496774667577980217093092669977328124844882750164908553 >0.

The first two comparisons prove U<B<Q; the third proves U<Q directly. The strict remainder gives L<ln R<U. Hence ln R<Q=1/(2a) and s<M<1. B is only a separating rational witness, not an approximation to M, c, ln R or a tolerance. The eight fractions and three margins were previously independently reproduced and accepted; exact textual match of the retained values to both records was checked, not a new scientific calculation.

For the inverse and admission checks, solve the lower nonnegative root equation as y²/3 and the upper equation by exponentiating (y−c)/a. At y=s the upper comparison exponential is 4a; at y=M it is 12−b. The admitted upper inverse therefore returns x∈(t,1], with the lower branch owning equality at s. Continuity and strict order yield J(1)>1 and J(y)>1 exactly for M<y≤1 on the nominal interval. Use sqrt/square and exp/log identities only with admitted arguments as in narrative §§10–11. Check all black/join/actual-top controls and the nominal-top absent/unadmitted case. An unadmitted F∘J is not a numerical residual; the log expression is not extended past X.

## 3. Reproduction and evidence limits (HDR-12)

The narrative and this companion contain the definitions, proofs, rational reductions, fixed finite integral remainder, explicit operands and expected signs required for mathematical reproduction. A reader can check these without a private proof record, source download, approximate transcendental evaluation, grid enumeration, executable dependency or implementation. Source attribution is historical context; authenticity, permission and normative correspondence are separate questions. Prior separate AI-led reviewers reported exact checks under declared premises and shared expected outcomes; not verified human peer review or independent model/runtime/oracle. Source access failures and recovery are preserved in the narrative. This consolidation neither reruns the calculations nor claims actual testing. Actual NOT_RUN/UNKNOWN; no qualified reference, new claim, revised constant, actual numerical precision, tolerance or practical finding.
