# Exact certificates for sRGB transfer-function consistency and ideal rounding

Document version v0.1 | MATH | Responsible maintainer: is4mu

Companion to [the research narrative](srgb-transfer-functions.md). This document reproduces the necessary accepted mathematical certificate operands and expected exact signed integers, not an executable implementation or a new experiment. All arithmetic for reproduction is integer/rational (positive denominators); no approximate power or logarithm evaluation is necessary. Interpret each comparison margin as a sign certificate, not a transfer residual or tolerance. The formulas, mathematical proofs and input domains are in the narrative; this companion supplies the independent exact checks. Symbols E,D,H,P(y),a,b,k,p,q,t,s,L,U,v,w,r,m,h and T_i have precisely the definitions in narrative §§2–5. In grid expressions P_f is integer precision, not P(y); D in a rational denominator is not the decoder D(y). Every count concerns distinct numerical values.

## 1. Boundary order (SRGB-02 through SRGB-05)

Exact a=323/25,b=211/200,k=11/200,p=5/12,q=12/5,t=7827/2500000,s=809/20000; b=1+k, pq=1. L=at=2528121/62500000, v=s/a=809/258400. Compute (L+k)/b=5965621/65937500, (s+k)/b=1909/21100, bp/a=1055/31008, k/b=11/211. Thus U=b t^p−k, r=(5965621/65937500)^(12/5), w=(1909/21100)^(12/5), m=bp t^(−7/12). All denominators and bases used in the comparisons positive. Raising positive reals to a positive integer preserves strict order; clearing positive denominators preserves sign.

For C1, U>0 iff t^(5/12)>k/b; raise to 12. For C2, U<L iff t^(5/12)<(L+k)/b. For C3, m<a iff t^(7/12)>bp/a. C4 is the rational L<s comparison; s−L=4/62500000. C5 compares v^5 with ((s+k)/b)^12, C6 compares r^5=((L+k)/b)^12 with v^5. Evaluate the following integer differences (left operand minus right operand), retaining exact integer values.

| ID | Claim | Left operand | Right operand | Expected positive difference |
|---|---|---|---|---:|
| C1 | U>0 | 7827^5 · 211^12 | 11^12 · 2500000^5 | 228446162217205926618374141658752499589534577747 |
| C2 | U<L | 5965621^12 · 2500000^5 | 7827^5 · 65937500^12 | 711346821207752499529845244773075676953925880572924625856240788909280860659521484375000000000000000000000000 |
| C3 | m<a | 7827^7 · 31008^12 | 1055^12 · 2500000^7 | 261440518694364528081570903887237990138000411867911009661466635669758900655095808 |
| C4 | L<s | 809 · 3125 | 323 · 7827 | 4 |
| C5 | v<w | 1909^12 · 258400^5 | 809^5 · 21100^12 | 10039470033349158248400765665147732431177979910717440000000000 |
| C6 | r<v | 809^5 · 65937500^12 | 5965621^12 · 258400^5 | 10125066593468171032880863719158195220484495171875966171948034016634775538588147620545609564160000000000 |

C1,C2,C4 and s<1 give 0<U<L<s<1. H strictly increases on [t,1], P strictly increases on [U,1] with positive bases. P(U)=t, P(L)=r, P(s)=w, P(1)=1, hence t<r<w<1; C4 implies t<v, C5 v<w, C6 r<v. Thus 0<t<r<v<w<1; C3 gives m<a. Apply narrative §§2,4–5 exactly as written. This certifies actual endpoints, interval ownership and h sign without testing a finite sample or assigning H(t) to E(t).

## 2. Maximum-residual certificates (SRGB-06)

The narrative derives the unique positive maximum absolute residuals A_x=w−v and A_y=s−H(v). Define exact comparison functions on rational targets:
    W(N,D)=1909^12 D^5−21100^12 N^5.
For N,D>0, sign W=sign(w−N/D): raise both positive quantities to fifth power and clear positive denominators. Equality iff zero.

    F(A,B,N,D)=A^5(211D)^12−B^5(200N+11D)^12.
For A,B,D>0 and (200N+11D)/(211D)>0, sign F=sign(H(A/B)−N/D), with H as branch/comparison expression where used. Rearrange H−N/D=b[(A/B)^(5/12)−(200N+11D)/(211D)]; raise positive bases to 12 and clear denominators. All actual comparisons meet positivity; no use at A=0 or negative comparison base.

Let B0=10^12. Define X(j)=W(N,D) where N/D is reduced rational v+j/B0 and Y(j)=−F(809,258400,N,D) where N/D is reduced rational s−j/B0. Their signs match A_x−j/B0 and A_y−j/B0 respectively. Reduce rationals with a positive gcd, denominators positive. For X use integer bracket [0,3906250000], upper increment 1/256>A_x (w<1/256 in §3). For Y use [0,64000], upper increment s−L=64000/B0>A_y. All y targets in [L,s] positive. Both lower signs positive and upper negative by proved bounds. Predicates sign≥0 are monotone initial segments. Exact reproducible instructions: maintain lower integer lo with true predicate and upper hi with false predicate. While hi−lo>1 take integer floor((lo+hi)/2); if sign≥0 replace lo, else hi. Each step shrinks the bracket. After 32 steps for X and 16 for Y, final adjacent endpoints are the following; check strict signs independently at the endpoints (sufficient without trusting search trace).

| Quantity | j_lo | j_hi | N/D at lo | N/D at hi |
|---|---:|---:|---|---|
| A_x | 2329 | 2330 | 1011250752267/323000000000000 | 101125075259/32300000000000 |
| A_y | 29591 | 29592 | 40449970409/1000000000000 | 5056246301/125000000000 |

Expected signed integers (reduced target rationals as in table):

    X(2329) = 6672239896360896338827324942554024982625059976216201840086741455167096178180053000000000000000000000000
    X(2330) = -64799303314306182825449771086350358721671235707918044586007077623840913179000000000000000000000000
    Y(29591) = 297868868009255107052563379370332991693253248724442335272540899455106667038936405736922067899873986721503881717828316722621354031657722828554240000000000000000000000000000000000
    Y(29592) = -602375511929814500435161013181057173098833456237264766216739453868527759734299307504653288392481963323065097323071745078892387368960000000000000000000000000000000000

Both strict enclosures follow, 2329/10^12<A_x<2330/10^12 and 29591/10^12<A_y<29592/10^12. Each interval width 10^−12; not the input discrepancy widths, measured errors or adopted tolerance. The review's initial overly broad Y comparison bracket included a negative target and helper gcd sign-normalization failed; that attempt was abandoned, no result used. Corrected positive gcd and bracket [0,64000], with a wider X bracket [0,10^12] (40 steps in the independent review), yielded matching signs and endpoints; the original 32/16-step searches were also rechecked. The wider X bracket only compares positive rational targets with w, not E/D outside the declared domain. This is a recorded proof-helper setup correction, not a failed mathematical theorem. The bounds above are from the accepted corrected evidence; not a new run.

## 3. Exact floors, numerical-grid intersections and counts (SRGB-07)

With precision P_f and exponents as defined in narrative §7, the grid contains zero; subnormal j·2^(e_min−P_f+1), 1≤j<2^(P_f−1); normal j·2^(e−P_f+1), 2^(P_f−1)≤j≤2^P_f−1, e_min≤e≤e_max, intersected with [0,1]. No signed-zero patterns counted separately. The following strict positive binade certificates localize the entire mismatch intervals.

| ID | Claim | Integer expression | Expected positive value |
|---|---|---|---:|
| B1 | t>2^-9 | 7827·512−2500000 | 1507424 |
| B2 | w<2^-8 | −W(1,256) | 5211790038680343967659402841119560092831411070828544 |
| B3 | L>2^-5 | 2528121·32−62500000 | 18399872 |
| B4 | s<2^-4 | 20000−16·809 | 7056 |

By §1, t<w and L<s. Consequently normal binades e_x=−9 and e_y=−5 apply to all three grids; actual index range m_P=2^(P_f−1) to M_P=2^P_f−1. Spacing 2^−n, n=P_f+8 or P_f+4, not uniform over the full domain. For interval (l,u], with l=t or L and u=w or s, lower floor j0=floor(l·2^n), first j_lo=j0+1, last j_hi=floor(u·2^n); clip to [m_P,M_P] if needed. Counts max(0, j_hi−j_lo+1) after clipping, and first/last if nonempty. The strict-lower formula excludes exact lower endpoint equality; inclusive upper includes equality. For l=A/B rational, r0=A·2^n−B·j0; 0≤r0<B certifies floor and strict >0 excludes equality. For y upper, r1=809·2^n−20000·j_hi and r1−20000 at next integer. For x upper, W(j,2^n) decreases strictly in positive j and sign matches w−j·2^−n. Start lo=m_P, hi=2^P_f, signs strict by binade bounds; use same midpoint bisection as §2, exactly P_f−1 (10/23/52) steps because initial interval width 2^(P_f−1). Final adjacent signs certify floor regardless of search procedure. All table arguments within integer/rational sign premises, no approximate threshold conversion.

| Direction/format | n | m_P | M_P | j0 | j_lo | j_hi | Expected lower remainder r0 |
|---|---:|---:|---:|---:|---:|---:|---:|
| x/binary16 | 19 | 1024 | 2047 | 1641 | 1642 | 1641 | 1102176 |
| y/binary16 | 15 | 1024 | 2047 | 1325 | 1326 | 1325 | 28968928 |
| x/binary32 | 32 | 8388608 | 16777215 | 13446683 | 13446684 | 13446714 | 1525792 |
| y/binary32 | 28 | 8388608 | 16777215 | 10858197 | 10858198 | 10858214 | 958176 |
| x/binary64 | 61 | 4503599627370496 | 9007199254740991 | 7219133293246233 | 7219133293246234 | 7219150086856934 | 62304 |
| y/binary64 | 57 | 4503599627370496 | 9007199254740991 | 5829450134296333 | 5829450134296334 | 5829459357668370 | 10476512 |

All lower remainders positive and <2500000 for x, <62500000 for y; j_lo>m_P, j_hi≤M_P, no clipping needed. For y upper:

| Format | 809·2^n−20000·j_hi | 809·2^n−20000·(j_hi+1) |
|---|---:|---:|
| binary16 | 9312 | -10688 |
| binary32 | 3904 | -16096 |
| binary64 | 448 | -19552 |

For x upper (unreduced j/2^n):

    W(1641,524288) = 125627692773963754242256235280111593228320531033857476393758097408
    W(1642,524288) = -157070542054951578687378308773083190063430468966142523606241902592
    W(13446714,4294967296) = 1134046553119292073054148130212023982322032070513084513460641291307146225863622656
    W(13446715,4294967296) = -138941137320071491309242504611817501577191892930923808710358708692853774136377344
    W(7219150086856934,2305843009213693952) = 27354773960364735667179444946113047458446937941511312847336780154030509241443743956164157362893131632345133499809792
    W(7219150086856935,2305843009213693952) = -78400918111943763218487228027476439293528024805908956884584798486739207719671505041442416708106868367654866500190208

First of each pair strictly positive, second strictly negative. Thus all four thresholds nonmembers of corresponding grid and both binary16 intersections empty. Reproduce counts with integer subtraction plus one (or zero if reversed).

| Format / direction | n | j range (inclusive integer endpoints) | Count |
|---|---:|---|---:|
| binary16 / x | 19 | empty: 1642>1641 | 0 |
| binary16 / y | 15 | empty: 1326>1325 | 0 |
| binary32 / x | 32 | 13446684…13446714 | 31 |
| binary32 / y | 28 | 10858198…10858214 | 17 |
| binary64 / x | 61 | 7219133293246234…7219150086856934 | 16793610701 |
| binary64 / y | 57 | 5829450134296334…5829459357668370 | 9223372037 |

Every input in a nonempty row is exactly j·2^−n, first and last given by endpoints; for empty row no first or last. These are sets, not a sample, enumeration, frequency or measured distribution.

## 4. Ideal final-rounding strict margins (SRGB-08)

The grid and nearest-even rules in narrative §8 prove actual consecutive-neighbor parity and uniqueness; for z>0 and T_i(z)≤z, use actual predecessor p_z and gap g=z−p_z, not a generic ULP. A mismatch persists iff d=z−T_i(z)>g/2 or exact tie and z odd. All nonempty intersections have j>m_P so predecessor (j−1)·2^−n and half-gap 2^−(n+1). On the mismatch sets, strict h decrease gives d_x>(L−U)/a, d_y>L−U; lower endpoints excluded, actual residual at t,L zero.

Use L−1/100000000=20224963/500000000>0. The exact positive certificate for L−U>10^−8 is

    −F(7827,2500000,20224963,500000000)
      = 130014046712255845327340484274838004681343548832185355660401958994540438647899425974112400000000000000000000000000000000000000000000000000000000000 > 0.

This is H(t) comparison value U, not the actual E(t). Consequently d_x>25/(323·100000000)=1/1292000000, d_y>1/100000000 throughout mismatch sets. Binary32 x half-gap 2^−33; y 2^−29:
    25·2^33−323·100000000=182448364800>0.
    2^29−100000000=436870912>0.
Binary64 x half-gap 2^−62, y 2^−58, strictly smaller. Thus every represented mismatch survives in four nonempty rows; no ties, no masked members, rounded result strictly below input. For binary16 both rows empty (not masking); all exact and one-final identities. No actual rounded output displacement or representation calculated. Counts reconcile exactly with §3.

## 5. Staged binary16 comparison and endpoint certificates (SRGB-09 through SRGB-11)

Use G=G16 and Q=Q16, integer retained parity (zero even). With actual neighbors p_z<z<n_z, compare v with l_z=(p_z+z)/2 and u_z=(z+n_z)/2; include both midpoints iff z even, exclude both iff odd. At endpoints A_0=[0,2^−25], A_1=[4095/4096,1]. For subnormals j·2^−24, j=1…1023, predecessor (j−1)·2^−24 and successor (j+1)·2^−24 (including the minimum normal at j=1024). Normal z=j d_e, d_e=2^(e−10), 1024≤j≤2047, −14≤e≤−1: predecessor (j−1)d_e when j>1024; min-normal predecessor 1023·2^−24; for first index j=1024 of later e>−14 predecessor 2047·d_(e−1) giving gap d_e/2. Successor (j+1)d_e for j<2047, 1024·d_(e+1) for j=2047 incl transition to 1; gap d_e. Hence both midpoint distances need actual neighbors; later first binade lower midpoint distance d_e/4, upper d_e/2. Cells partition [0,1] by exact Q, not a measured implementation.

For rational inputs A/B and targets N/D, B,D>0, define R(A,B,N,D)=AD−BN. This is sign of A/B−N/D; linear E use R(323A,25B,N,D), linear D use R(25A,323B,N,D). For E upper use F in §2 under positive-base assumptions. For D upper define
    V(A,B,N,D)=(200A+11B)^12 D^5−(211B)^12 N^5.
For A/B>s, B,D>0,N≥0, base positive; sign V=sign(P(A/B)−N/D) by raising nonnegative quantities to fifth power and clearing denominators, equality iff zero. For all actual cell comparisons targets in [0,1], H input >0 on its branch; P input admitted upper, targets nonnegative. Do not evaluate H or P at zero as actual upper branch. Rational comparisons cover zero. For any candidate u∈G, verify first exact output in A_u using both bounds and inclusion; u unique. For second evaluate branch using u≤s for D or u≤t for E (lower equality included), then check A_z with correct signs. These exact inequalities are necessary and sufficient for identity in each direction, with no enumeration needed.

From §3 and §1, x−=1641/524288<t<w<x+=1642/524288 and y−=1325/32768<L<s<y+=1326/32768. Upper indices even, lower odd. alpha=3283/1048576 and beta=2651/65536, nearest-even decision boundaries: Q(v)≤t iff v<alpha, Q(v)≤s iff v<beta. Exact rational E(x−)=323·1641/(25·524288), D(y−)=25·1325/(323·32768); upper E(x+)=H(1642/524288), D(y+)=P(1326/32768). The following ten signed values use unreduced operands as displayed. Evaluate each sign and compare exactly to the expected integer.

| ID | Compared real difference | Exact integer formula | Expected signed value |
|---|---|---|---:|
| J01 | s−β | R(809,20000,2651,65536) | -1376 |
| J02 | t−α | R(7827,2500000,3283,1048576) | -295648 |
| J03 | E(x−)−β | R(323·1641,25·524288,2651,65536) | -10289152 |
| J04 | E(x+)−β | F(1642,524288,2651,65536) | 909066601290900373977486452258804423824632578520120785053476412262119358431824141825923490852634624 |
| J05 | D(y−)−α | R(25·1325,323·32768,3283,1048576) | -13402112 |
| J06 | D(y+)−α | V(1326,32768,3283,1048576) | 8572236483571167767314797158367527633025484163695334942600782588663236380090086925634519189946368 |
| J07 | E(x−)−2649/65536 | R(323·1641,25·524288,2649,65536) | 15925248 |
| J08 | E(x+)−2653/65536 | F(1642,524288,2653,65536) | -1329920789421119363916031834556477425989109084910638417971213113774005638792420931747703853496139776 |
| J09 | D(y−)−3281/1048576 | R(25·1325,323·32768,3281,1048576) | 7766016 |
| J10 | D(y+)−3285/1048576 | V(1326,32768,3285,1048576) | -5308143566134728892581908492864082410283012395422423134946049987705319275948536712139644604514304 |

J01,J02 strictly negative prove s<beta,t<alpha. J03,J04,J05,J06 show the adjacent exact outputs straddle midpoints strictly. Partition all G as in narrative §10 to prove second-branch changes absent globally; do not infer this from four samples. Both cell boundaries at join:

| Grid target | Cell lower | Cell upper | Ownership |
|---|---|---|---|
| y− (1325 odd) | 2649/65536 | 2651/65536=β | both open |
| y+ (1326 even) | 2651/65536=β | 2653/65536 | both closed |
| x− (1641 odd) | 3281/1048576 | 3283/1048576=α | both open |
| x+ (1642 even) | 3283/1048576=α | 3285/1048576 | both closed |

J07>0,J03<0 certify E(x−) inside A_y−; J04>0,J08<0 certify E(x+) inside A_y+; J09>0,J05<0 certify D(y−) inside A_x−; J06>0,J10<0 certify D(y+) inside A_x+. Thus exact two adjacent mutual pairs and all four local staged identities, no tie.

Top witness x=2047/2048=2047·2^−11, immediate predecessor of 1 (odd). x>2^−8>w>t, H strictly increasing and H(x)<H(1)=1. Certificate for lower bound of A_1:
    W01: F(2047,2048,4095,4096)
         = 2092304689037203096078738933872637007135973171291195039627021464197481720733765730304 >0.
Hence Q(E(x))=1, D(1)=1, Q(1)=1. S_x(x)=1, signed difference +2^−11, collision with x=1. Exact and final-only baselines identity; exact and rounded second D upper.

Zero witness y=2^−24, smallest positive subnormal (odd), below s and L. Exact D(y)=25/(323·2^24)>0. Certificate:
    W02: R(25,323·2^24,1,2^25)
         = −4580179968 <0,
equivalently 50<323. Strict interior of A_0, Q(D(y))=0, E(0)=0, Q(0)=0. S_y(y)=0, signed difference −2^−24, collision with y=0. Exact and final-only baselines identity; exact and rounded second E lower.

For exact D16 zero preimage, 7·2^−24<s by 7·20000<809·2^24 and 7·2^−24<2^−5<L. Every j=0…7 lower D gives 25j/(323·2^24)≥0. A_0 upper condition iff 50j≤323; j=6 margin 323−300=23, j=7 margin 350−323=27, strict. Consecutive subnormal indices incl zero, and D strictly increasing globally excludes every G value at least j=7. Exact preimage under D16 therefore j=0…6. All six positive values give S_y=0<y. This is an at-least-six mismatch subset, not exact full count or S_y zero preimage. Both universal identities refuted without any branch change. No complete staged map/count/extrema proved, no experiment.

## 6. Reproduction checklist and limits

1. Fix the exact constants/domains/branch ownership; read narrative §§2–5 and verify C1–C6 and the positive-power conditions. Check actual images and both exhaustive branch partitions, not just equality at endpoints.
2. Verify the residual extrema by h decrease and upper-endpoint attainment. Check both exact magnitude brackets, strictly signed endpoint integers and optional bisection using §2. Verify strict binade inequalities, rational floor remainders, algebraic floor signs and counts in §3.
3. Check actual grid-neighbor parity and Q definition, predecessor rule and strict half-gap margins in §4; the identity/mismatch/masked classification follows for all six intersections without evaluating a grid sweep.
4. Check the two-sided cells, rational/positive-power sign rules, exact midpoint comparisons and global branch partitions, local controls and both endpoint witnesses in §5. Verify the zero-preimage margins. No claim for excluded domains or full staged mismatch maps.
5. Preserve exact versus one-final versus staged distinction. These instructions and all certificate inputs/expected margins are present here or in the linked narrative; the public source locator provides historical attribution only. No private record is required to reproduce the mathematical claim set. Use hand arithmetic or exact integer/rational tools of the reader's choosing, not finite-precision estimates of algebraic thresholds. The previously accepted proof/review calculations are the evidence; this packet preparation transcribed certificates and checked file consistency, did not execute a new research reproduction. An earlier exact editorial packet underwent separate AI-led fidelity and mathematical reproduction review; see narrative §12 for its results and limitations.

No external source text/code or raw document included, no software, actual observations, performance or normative conformance conclusions. See narrative §12 for contribution, prior review limits and correction history.
