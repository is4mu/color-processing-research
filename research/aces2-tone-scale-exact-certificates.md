# Exact certificates for ACES 2 scalar tone-scale domains and inverse admission

Document version v0.3 | MATH | Responsible maintainer: is4mu

Companion to the [research narrative](aces2-tone-scale.md). These are reproduction instructions for the already accepted proofs and exact comparison data, not a new mathematical investigation or an executable test. All notation, definitions, signal meanings, source locators and assumptions are in the narrative. Use exact rational/integer comparisons, continuous monotone real maps, positive-base power identities, nonnegative roots and positive-denominator algebra. No numerical log, power or square-root approximation, source download, code, implementation or grid is required. No tolerance or rounding is assumed.

## 1. Forward expression and mathematical inverse (TS-02–04)

Admit finite r,m,s,t,p>0, with r=n_r, m=m_2, s=s_2, t=t_1 and p=g, not the intermediate initializer m. The narrative §2 provides the expressions for a(x), f(x), phi(v), H(x) and P(x)=rH(x). Reproduce the domain and signs by splitting x=-s, x≤0 excluding -s, x>0. At -s the written division is 0/0, absent, with a removable hole by continuous extension to zero; no value assigned by the written expression. At each other nonpositive point numerator zero and denominator nonzero give zero, t>0 permits the flare division. For positive x the ratio is strictly between 0 and 1. The forward outer max leaves a nonnegative value unchanged; no signed-zero or nonfinite behavior is assumed.

For 0≤x1<x2 subtract x1/(x1+s) from x2/(x2+s); expected numerator s(x2−x1)>0 and positive denominator (x2+s)(x1+s). For 0≤v1<v2 subtract phi(v1) from phi(v2), expected numerator (v2−v1)(v1 v2+t(v1+v2))>0 over (v2+t)(v1+t)>0. The strictly increasing positive powers and these comparisons prove strict positive-branch order and relative continuity. Verify the limits at 0, -s and ±∞, with A=m²/(m+t), 0<A and not attained at finite x. Full zero fiber is (-∞,0] excluding {-s}, all y∈(0,A) have one positive preimage, the images are [0,A) and [0,rA). Use the exact counterexample -s/2 and 0, both admitted and distinct, same value zero. Do not turn the absent x=-s into a numerical mismatch.

Solve v²−yv−yt=0 with y≥0, v≥0. Use h(y)=(y+sqrt(y(4t+y)))/2; when y>0 the other root is negative, at y=0 the root is zero. Verify phi(h(y))=y and h(phi(v))=v; h(A)=m, order and continuity from phi. For 0<y<A, h positive and below m. Solve x/(x+s)=(h/m)^(1/p) to obtain k(y)=s/((m/h(y))^(1/p)−1)>0. Use only admitted positive denominators and bases, not division by h(0). Substitute to check both inverse identities and limits k(0+)=0, k(A−)=+∞. All right inverse selections on the actual image have the same k for y>0, with any admitted nonpositive representative at zero; the only continuous choice is 0. The extension is not source evaluation. Positive scaling yields k(L/r) on (0,rA).

## 2. Clamped expression and exact composition witnesses (TS-05–07)

Introduce independent finite n,u_2>0, C=n/(u_2 r), Z=max(0,min(C,z)). In the raw inverse, h(Z) is finite real but z≤0 forces h=0, so division by zero is absent. When z>0, Z>0, h positive, and the final denominator is positive for Z<A, zero for Z=A, strictly between -1 and 0 for Z>A. These equivalences follow from h(A)=m, strict order and positive exponent 1/p. For Z<A the expression equals k(Z)>0; for Z>A the output is below -s, so H evaluates to zero, not undefined. On each admitted uncapped side, increasing Z strictly decreases the denominator and hence strictly increases the reciprocal expression on its sign interval. For Z approaching A, left positive limit +∞, right negative limit -∞ if admitted. The comparison expression on Z>A approaches -s from below as Z tends to infinity; the actual clamp is finite.

Use the narrative §3.2 table to check each raw-domain/image case. For C<A, X_C=k(C)>0, continuous strictly increasing until C, constant thereafter; domain (0,∞), image (0,X_C]. For C=A, domain (0,A) and image (0,∞); all z≥A absent. For C>A, let B_C=s/((m/h(C))^(1/p)−1)<-s; raw domain (0,A) union (A,∞), image (0,∞) union (-∞,B_C], with strict separate uncapped branches and negative saturation. Positive-to-negative transition prevents global nondecrease. No claim that this last case holds for the three initialized peaks.

Check both compositions by admission before substitution. For x>0, H(x)∈(0,A); if C≥A the cap is inactive, otherwise crossing C yields I(H(x))=min(x,X_C). All admitted nonpositive inputs produce inverse absence at z=0, x=-s forward absence. H(I(z))=Z when 0<Z<A, zero when Z>A, absent for z≤0 or Z=A. Read exact identity/nonidentity/absence sets in §3.3; this is not a measured residual.

| Previously accepted symbolic witness or control | Exact check and expected result |
|---|---|
| x=-s | numerator=denominator=0; forward absent |
| x=-s/2 and x=0 | both admitted, H=0; noninjective |
| z=0 | h(0)=0, m/h absent |
| C>A, z=(A+C)/2 | A<z<C, h>m, I<-s, H(I)=0≠z |
| C<A, x=2X_C | H(x)>C, I(H(x))=X_C≠2X_C |
| C<A, z=2C | Z=C, H(I(z))=C≠2C |
| C<A, x=X_C and z=C | H(X_C)=C, I(C)=X_C, both identities |
| C≥A, positive x; 0<z<A | cap inactive, both admitted compositions identities |
| z=A | absent if C≥A; defined with output C if C<A |

The last controls and cases are the accepted classifications, not additional test data. Negative raw inputs have no written inverse value. Extension at zero is possible but is not an executed or specified floating-point branch. The normalized compositions, actual inverse and forward extension are distinct questions.

## 3. Exact initializer conditions and integer certificate (TS-08–10)

Use precisely the literal rational constants and derived relations in narrative §4.1, including r=100, p=23/20, c=9/50, c_d=10013/1000, w_g=7/50, t=1/25, r_min=128, r_max=896. Check sufficiency under n>0, R_h>0, c_t>0 and g_ip<m_init: log arguments positive, m_1=h(m_0)>0, g_ip=h(c_t)>0, positive bases for u and q, 0<u<1, m_init=m_1/u>m_1, 0<q<1. The source's original denominator q−1 is strictly negative, g_ipp2=m_1 q/(1−q)>0, w_2=c/g_ipp2>0, s_2=w_2 m_1>0, 0<u_2<1 and m_2=m_1/u_2>0. Both original ratios R_h/m_1 and their denominator sums are positive. All square-root radicands and logarithms have the prescribed positive arguments; no cancellation of an unadmitted division. These are sufficient for the analyzed positive family, not necessary conditions for every other initialization.

The fixed cases n=100,1000,4000 give k_0=m_0=1,10,40 respectively. Check ln100=2 ln10, 1<10<16 and 1<40<100, 40<64=2^6. The accepted bounds are R_h=128,512, or 128<R_h<896, and respectively w_i=0, 0<w_i<4, 0<w_i<6. Therefore 0≤w_i<6 in all cases. From c_t=(10013/100000)(1+(7/50)w_i), the upper comparison uses 1+6·7/50=46/25. The exact expected integer certificate previously independently reproduced and checked is:

| Operand / comparison | Expected exact result |
|---|---:|
| 10013·46 | 460598 |
| 100000·25 | 2500000 |
| 2500000−460598 | 2039402 > 0 |

All denominators positive. These establish 0<c_t<460598/2500000<1≤m_0. Check h strict: 0<g_ip=h(c_t)<m_1=h(m_0)<m_init, so q∈(0,1), satisfying the sufficient conditions for all three peaks. The bounds m_0<m_1<m_0+t_1 follow by comparing positive square roots and (m_0+2t_1)²−(m_0²+4m_0t_1)=4t_1²>0. No logarithm or power numerical value is needed. The integer values are copied from accepted evidence and not recomputed in this preparation.

Next use phi(m_1)=m_0, m_2=m_1/u_2, C=m_0/u_2. Reproduce the positive-denominator comparison exactly:

    C=m_1²/[u_2(m_1+t_1)],
    A=m_1²/[u_2(m_1+u_2 t_1)],
    A−C=m_1² t_1(1−u_2)/
         [u_2(m_1+u_2 t_1)(m_1+t_1)] >0.

Every factor in the denominator is positive; numerator positive since 0<u_2<1 and t_1>0. Thus 0<m_0<C<A. Do not infer the sign from approximate arithmetic or assume the cap equals the forward asymptote. Use u_2=(R_h/(R_h+s_2))^g: f(R_h)=m_2 u_2=m_1, H(R_h)=m_0, P(R_h)=n, I(m_0)=R_h. X_C=k(C)>R_h finite by strict order, H(X_C)=C and I(C)=X_C. The prior observed assignments forward_limit=8R_h, inverse_limit=C and log_peak=log10(m_0) are distinct from helper usage; no broader enforcement claim. No actual display above peak or pipeline reachability conclusion.

## 4. Coordinate normalization and positive controls (TS-11)

Use the observed direct caller reference scale R_ref=100 and r=n_r=100 in the exact initialized model, not the inverse argument's descriptive label. Write J_L(L)=I(L/R_ref). Generally J_L(P(x))=I((r/R_ref)H(x)), P(J_L(L))=rH(I(L/R_ref)); when R_ref=r these reduce to the normalized compositions. For all three initialized cases 0<C<A, x>0 gives min(x,X_C); L>0 gives min(L,rC). The physical identity interval is (0,rC], defined nonidentity above it; L≤0 absent. Forward-start nonpositive classification remains as in §2. At x=R_h and L=n the two exact compositions give R_h and n, respectively. The cap control x=X_C, L=rC gives exact equality.

For the formal unscaled numeric substitution I(P(x)), distinct from the direct caller, use v=min(C,rH(x)). For positive x with v<A the result k(v) equals x iff v=H(x); v=A is absent; v>A gives a negative result below -s, not identity. With r=100 and C<A, H(x)<C yields v>H(x), equality at H=C, and H(x)>C yields v<H(x). Hence only x=X_C gives positive identity. The previously accepted counterexample x=R_h gives min(C,r m_0)>m_0 because C>m_0 and r>1, so I(P(R_h))>R_h, while I(P(R_h)/100)=R_h. No actual unscaled caller behavior is alleged. For P(I(z)), multiply the normalized result by r only where admitted; equality with the raw numeric z requires rZ=z on the positive branch. This is not a unit contract.

## 5. Reproduction and limits (TS-12)

All essential definitions and proofs appear in the narrative and this companion. The fixed operands, exact algebraic comparisons, seven counterexample witnesses and positive controls are supplied for independent checking under the declared premises. The original separate AI-led critical review and exact integer certificate checks were accepted; this editorial packet reused them rather than conducting a new proof. Source identity, tag correspondence and permissions are separate; actual execution NOT_RUN, actual floating behavior, reachability and practical consequences UNKNOWN. No normative, numerical precision, implementation, performance, production, whole-transform or all-peak inference. See the narrative for prior documentation and issue discussion, license and review limitations; no claim of novelty, human peer review or verified model/runtime/oracle independence.
