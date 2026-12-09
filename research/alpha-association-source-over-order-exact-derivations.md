# Exact derivations: alpha association and source-over order

Color Processing Research — proposed document version v0.9 | MATH

Companion to [the research narrative](alpha-association-source-over-order.md). All equations are exact-real statements. This is an exposition of previously critically reviewed bounded results, not a new experiment. The following mathematical specification is sufficient for reproduction without private material.

## D1. Canonical domain, association and validity

Let X=[0,1]^3, a in [0,1], f:[0,1] → [0,1] fixed and continuous, applied componentwise. All quantities are finite exact reals. Let K={(p,a): 0≤a≤1, 0≤p_i≤a for i=1,2,3}. Assoc(x,a)=(ax,a). Define T_f(p,a)=(a f(p/a),a) for a>0 and T_f(0,0)=(0,0). Define raw N_f(p,a)=(f(p),a) in ambient coordinates, not necessarily K. Both preserve alpha.

### D1.1 Fibers and well-defined lift

For any admitted x,a, 0≤ax_i≤a. Given (p,a) in K with a>0, x=p/a belongs to X and is its unique straight preimage. At a=0, p=0 is forced; its fiber is X×{0}. Thus association is surjective, with one canonical zero-alpha state but no unique straight representative.

T_f(Assoc(x,a))=Assoc(f(x),a) for every representative. At a>0 cancel a; at a=0 the right side is zero independent of x. Since 0≤f≤1, each lifted RGB lies in [0,a]; hence T_f is well-defined and closed on K. Continuity at positive alpha follows from composition of continuous functions. At (0,0), approaching within K, all transformed RGB is squeezed between zero and a→0, and alpha also tends to zero. No f(0)=0 assumption or hidden-color recovery is needed.

### D1.2 Raw pointwise and universal validity

N_f is defined since p_i in [0,1]; its RGB is nonnegative. It belongs to K iff f(p_i)≤a for all channels. At zero this is iff f(0)=0; at unit alpha it is automatic. Universal validity implies f(u)≤u by choosing a=u and p=(u,u,u) for arbitrary u in [0,1]. Conversely f(u)≤u throughout gives f(p_i)≤p_i≤a. This is separate from equality. A raw result outside K is not an admitted O operand.

## D2. Association-order residual and iff criterion

At a>0 write x=p/a and compare one channel of raw minus lift:

    R_A=f(p)-a f(p/a)=f(ax)-a f(x).

At a=0 use the actual maps, giving R_A=f(0); no quotient or recovered x is defined. At a=1 the residual is zero. Exact equality iff each channel residual is zero, including the zero-alpha condition f(0)=0. Equality implies raw validity because the lift is canonical.

Assume equality on all K. For 0<a≤1 choose x=1 so p=a. This forces f(a)=a f(1); zero-alpha equality forces f(0)=0. Hence f(u)=ku on [0,1], where k=f(1) in [0,1]. Conversely f(u)=ku gives f(ax)=kax=a f(x) and f(0)=0. This proves universal equality, not an inference from finite cases.

An admitted affine f(u)=mu+c has c,m+c in [0,1]. At positive alpha

    R_A=m ax+c-a(mx+c)=(1-a)c.

At zero direct residual is c, agreeing with the expression. Nonzero c must be positive, so universal equality fails and the zero-alpha raw result is inadmissible. Particular valid raw results may still be unequal, as W1 demonstrates.

## D3. Lifted two-input source-over order

Stipulate O(s,b)=(p_s+(1-a_s)p_b,a_s+(1-a_s)a_b) for s,b in K. Compare T_f(O(s,b)) and O(T_f(s),T_f(b)); both use only canonical O operands.

### D3.1 Closure and weight realizability

Define w_s=a_s, w_b=(1-a_s)a_b, h=w_s+w_b=1-(1-a_s)(1-a_b). Then 0≤h≤1 and each 0≤p_s+(1-a_s)p_b≤h. O preserves K. h=0 implies a_s=0 from w_s=0 and then a_b=0 from w_b=0; converse immediate. Both paths yield canonical (0,0), without a normalized straight color.

For arbitrary w_s,w_b≥0 with sum at most one, choose a_s=w_s. If w_s<1 set a_b=w_b/(1-w_s) in [0,1]; if w_s=1 then w_b=0 and any a_b in [0,1] works. Thus all such weights are realizable. For any h in (0,1] and λ in [0,1], choose w_s=hλ, w_b=h(1-λ). In particular h=1 is realized by a_s=λ, a_b=1; when 0<λ<1 arbitrary straight x_s,x_b in X are independently admitted.

### D3.2 Active-only mixture and residual

At h>0 take I={j in {s,b}: w_j>0}, r_j=w_j/h. Active indices have positive original alpha, so x_j=p_j/a_j exists in X. Inactive w_s=0 forces p_s=0; inactive w_b=0 means a_s=1 or a_b=0, both making its RGB contribution zero. No unassociation of an inactive operand is needed, even if its alpha is positive.

    z=(p_s+(1-a_s)p_b)/h=Σ_(j in I) r_j x_j,
    Σ_(j in I) r_j=1.

This convex mixture is admitted. T_f after O gives RGB h f(z); O after T_f gives Σ_(j in I) w_j f(x_j), because inactive contributions remain zero by lift closure. Both alphas equal h. Their scalar RGB difference in the stated orientation is

    R_O=h [f(z)-Σ_(j in I) r_j f(x_j)].

At h=0 the difference is zero by D3.1. At positive h equality iff every channel residual vanishes. A single active weight r=1 makes z=x_j, giving zero; both active with equal straight scalar values also give zero. Equal active RGB vectors give exact equality. Transparent foreground a_s=0 leaves only background if present; opaque foreground a_s=1 leaves only foreground; transparent background a_b=0 leaves only foreground if present. Opaque background a_b=1 yields h=1 but both active for 0<a_s<1. Unlike unit input alpha in D2, h=1 does not force equality, as W2 and W3 show.

### D3.3 Universal equivalence and affine offsets

Assume equality for all canonical pairs. For arbitrary 0<λ<1 choose a_s=λ, a_b=1, x_s=1, x_b=0 in a channel, so h=1 and z=λ. Then

    f(λ)=λ f(1)+(1-λ)f(0).

It holds at endpoints by evaluation. Therefore f(u)=mu+c throughout, m=f(1)-f(0), c=f(0), both endpoints admitted. The slope may be negative. Conversely for any such affine map and h>0,

    f(Σ r_j x_j)=m Σ r_j x_j+c=Σ r_j (m x_j+c)=Σ r_j f(x_j),

using only active colors and Σ r_j=1. At h=0 both paths are canonical zero. Thus the lifted O criterion is exactly affine. Its associated RGB is mp+ac including a=0 (p=0), not raw mp+c. Both universal equalities simultaneously hold iff f(u)=ku, 0≤k≤1, by D2.

## D4. Curvature and strict chord gap

Reuse the established normalized continuous C1 linear/power family as an explicitly supplied premise. Let 0<t<1, q>0, U=t^q, D=1-U+qU,

    A=q t^(q-1)/D, B=1/D, C=(q-1)U/D,
    F(u)=Au       for 0≤u≤t,
    F(u)=Bu^q+C   for t<u≤1.

C is the scalar offset, not the canonical domain K. Normalized continuity, matched first derivative at t, F(0)=0 and F(1)=1 are reused properties of this sole specialized family; the earlier join/inverse/rounding proofs are not repeated. This is not an actual named curve.

Since 0<U<1 and q>0, D>0 and A,B>0. The positive derivative on both branches and matched join give an increasing F with admitted range [0,1]. q=1 gives D=1,A=B=1,C=0, the identity. Otherwise F' is constant on the closed toe, and on the upper open interval

    F''(u)=B q(q-1)u^(q-2).

The derivative strictly increases above t for q>1 and strictly decreases there for 0<q<1. The matched slope gives convexity/concavity over [0,1], not global strict curvature.

Let u<v, z=(1-r)u+rv, 0<r<1, with secant slopes

    L=(F(z)-F(u))/(z-u),
    H=(F(v)-F(z))/(v-z).

Substituting r=(z-u)/(v-u) and collecting terms yields

    (1-r)F(u)+r F(v)-F(z)=[(z-u)(v-z)/(v-u)] (H-L).

The prefactor is positive. By integration of the continuous derivative, L,H are averages of F' on [u,z] and [z,v]. In the convex regime L≤F'(z)≤H. If v≤t, F' is constant on the whole interval and H=L. If v>t, the interval (max(t,z),v) has positive length, and there F' is strictly greater than F'(z) by upper-branch strict increase and matching at t. Hence H>F'(z)≥L. The chord gap is strictly positive. In the concave regime inequalities reverse; if v>t then H<F'(z)≤L and the gap is strictly negative. For v≤t the gap is zero. At q=1 it is always zero. Equal endpoints or endpoint weights give equality directly.

Thus for q≠1 with distinct endpoints and interior weight, chord equality iff max(u,v)≤t. This proves the exact strict sign and equality criterion for segments crossing the toe as well as those above it.

## D5. Exact sign and equality conditions

### D5.1 Association

Since F(0)=0, at positive a the residual F(ax)-a F(x) is the value at the mixture of 0 and x minus the chord. At a=0 direct residual F(0)=0, and a=1 gives zero. q=1 gives zero everywhere. For 0<a<1 and q≠1, equality iff x≤t, including x=0. For x>t, D4 implies R_A<0 when q>1 and R_A>0 when q<1. ax≤t alone is not sufficient. Vector equality for interior a and q≠1 requires every straight channel in the closed toe.

Raw validity is a different condition from equality. For endpoints 0,1 the strict chord gap gives F(u)<u for q>1 and F(u)>u for q<1 at interior u; both endpoints equal and q=1 identity. Thus by D1.2 N_F universally preserves K iff q≥1. In the concave regime p_i=a=u at any interior u violates validity. Pointwise validity iff F(p_i)≤a in all channels. No invalid state is an O operand.

### D5.2 Lifted source-over

For h>0 with two positive weights, R_O/h is the curve value at the mixture minus its chord. At h=0 both paths zero; a single active weight gives zero; q=1 identity gives zero. With two positive weights and q≠1, scalar zero iff x_s=x_b or max(x_s,x_b)≤t. Otherwise the sign is strictly negative for q>1 and positive for q<1, since h>0. Vector equality requires the conjunction of scalar zeros; weakly uniform channelwise signs are not a visual or aggregate criterion. D3.2 boundary cases apply; h=1 alone is insufficient.

## D6. Exact witnesses and ordinary controls

The three fixed witnesses below use exact arithmetic, with scalar colors replicated across RGB if desired. No numerical experiment or finite case enumeration is required.

### D6.1 W1 — affine offset

Take f(u)=(u+1)/2, endpoints 1/2 and 1 admitted. At a=3/4, x=0, p=0, N_f RGB=1/2, T_f RGB=3/8. Both are at most 3/4, but N_f-T_f=1/8. This is a counterexample to validity implying equality. At a=0 the raw output is 1/2, outside K, while the lift is zero: a counterexample to universal raw preservation at transparency. At a=1 equality holds. This affine map universally commutes with lifted O by D3.3, a separate ordinary control. No invalid raw result is fed to O.

### D6.2 W2 — convex nonlinear case

Take t=1/2, q=2. U=1/4, D=5/4, A=B=4/5, C=1/5, F(t)=2/5, F(0)=0,F(1)=1. For a=1/2,x=1, raw RGB=2/5≤a, lift RGB=1/2, R_A=-1/10. Independently take a_s=1/2,a_b=1,x_s=1,x_b=0. Weights 1/2 each, h=1, z=1/2. Lift after O gives 2/5; O after lifts gives 1/2, so R_O=-1/10. Both O paths canonical. This disproves universal convex nonlinear order equality and opaque output sufficiency.

### D6.3 W3 — concave nonlinear case

Take t=1/4,q=1/2. Exact square root gives U=1/2,D=3/4,A=B=4/3,C=-1/3,F(t)=1/3,F(0)=0,F(1)=1. For a=1/4,x=1, raw RGB=1/3>a, lift RGB=1/4, R_A=1/12. Raw output inadmissible. Separately take a_s=1/4,a_b=1,x_s=1,x_b=0, weights 1/4,3/4,h=1,z=1/4. Lift after O gives 1/3; O after lifts gives 1/4, R_O=1/12. Both O paths canonical. This disproves universal concave nonlinear order equality; it does not composite the invalid raw result.

### D6.4 Ordinary equality controls

q=1 gives identity. In either nonidentity q regime, x≤t at interior alpha gives R_A=0; distinct active endpoints within the closed toe give R_O=0 for all normalized weights. Equal active channel values, a=0/1 for F association, h=0 and single active weight (zero/one normalized pair) for O give the proved zeros. W1 supplies the admitted affine-offset O control and separate association nonidentity. These are proof consequences, not finite-sample generalizations.

## D7. Reproduction and limits

Check D1 by bounds, explicit preimages and squeeze; D2 by substitution, x=1 and zero evaluation; D3 by weight construction and active mixture, then opaque background and endpoint colors; D4 by derivative signs and exact chord identity; D5 by substituting the appropriate mixture endpoints and checking degeneracies and both residual orientations. Check W1–W3 by exact substitutions and ordinary controls by the identities. No earlier proof repetition, tolerance, actual run, approximation or private dependency is needed.

Actual applicability requires separate evidence of the model, admitted domain and operators. Mathematical canonical closure and nonidentifiability do not establish actual runtime exceptions or data integrity. R0-like only, not adopted or qualified R0; R1–R3 UNKNOWN, R4 NOT_RUN. Normative, representation, arithmetic, actual implementation, interoperation, production and performance evidence are absent. Formal qualification, tolerance evaluation, runtime tests and production/performance assessment are outside the study. No signed/HDR/extended RGB, malformed states, coupled channels/matrices, other blending/filtering/multilayer, actual named curve/standard, physical/perceptual, finite precision, optimizer, actual defect, security or novelty assertion. See [narrative](alpha-association-source-over-order.md) for the separate quality axes, held related context and AI-led review limitations, and [license](../LICENSE.md).
