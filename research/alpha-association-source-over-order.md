# Exact-real alpha association and source-over order

Color Processing Research — proposed document version v0.9 | MATH

Responsible maintainer: is4mu. Research and critical review were primarily AI-led under human project governance. This is bounded mathematical exposition, not a standard, implementation test, production recommendation or priority claim. See [exact derivations](alpha-association-source-over-order-exact-derivations.md), [project overview](../README.md) and [license and attribution](../LICENSE.md).

## N1. Model and question

The order of a color transfer and alpha association is different from the order of a color transfer and compositing. We compare distinct maps and separate the validity of a raw associated output from equality.

All quantities are finite exact reals. Straight RGB x is in [0,1]^3, alpha a in [0,1], and one fixed continuous f:[0,1] → [0,1] acts componentwise. Association is Assoc(x,a)=(ax,a); the canonical associated domain is K={(p,a): 0≤a≤1 and 0≤p_i≤a for each channel}. Alpha is unchanged by the transforms. Define T_f(p,a)=(a f(p/a),a) for a>0 and T_f(0,0)=(0,0). The raw stored-RGB map N_f(p,a)=(f(p),a) is ambient and need not preserve K. For canonical s=(p_s,a_s), b=(p_b,a_b), stipulate only the two-input operation

    O(s,b)=(p_s+(1-a_s)p_b, a_s+(1-a_s)a_b).

No actual color space, physical meaning, named standard or unassociation policy is assumed. Equality means exact RGBA-coordinate equality.

## N2. Association, transparency and validity

Assoc is onto K. Straight RGB p/a is uniquely identifiable only for positive alpha. At zero alpha every straight color corresponds to the same canonical associated state (0,0). The associated transparent state is unique, not its straight representative. No division at zero or hidden-color recovery is defined.

T_f agrees with transforming straight RGB and then associating, independently of the representative. It preserves K and is continuous even at zero alpha: its RGB remains in [0,a] and tends to zero with a. This does not require f(0)=0.

Raw N_f is canonical at a given state exactly when all f(p_i)≤a. At a=0 this requires f(0)=0; at a=1 it is automatic. It universally preserves K exactly when f(u)≤u throughout [0,1]. Validity is distinct from equality.

## N3. Association order: linear through the origin

Compare raw N_f minus canonical T_f. For a>0 and straight scalar channel x,

    R_A(a,x)=f(ax)-a f(x).

At zero alpha the actual residual is f(0), and at a=1 it is zero. Exact equality requires every channel residual to vanish and implies canonical raw validity. Universal equality holds iff f(u)=ku, with k in [0,1]. Taking x=1 forces that form at positive alpha; direct evaluation at zero supplies the boundary. Conversely this linear map satisfies the identity everywhere.

An admitted affine f(u)=mu+c (c and m+c in [0,1]) has residual (1-a)c, including zero by direct evaluation. A nonzero offset defeats universal equality and universal raw validity, although particular raw outputs can be valid. W1 in D6 proves these distinctions.

## N4. Lifted source-over order: affine

Put w_s=a_s, w_b=(1-a_s)a_b, h=w_s+w_b. O is closed; h=0 iff both alphas vanish, so both compared lifted paths give canonical zero. All nonnegative effective-weight pairs of sum at most one occur. At h>0 normalize only positive weights r_j=w_j/h and use only their admitted straight colors x_j; the output straight RGB is z=Σ r_j x_j.

Compare T_f after O minus O after T_f on both operands. In each channel for positive h,

    R_O=h [f(z)-Σ r_j f(x_j)].

At h=0 the difference is zero. Pointwise equality is componentwise zero. A single active weight or equal active colors gives equality; transparent foreground, opaque foreground and transparent background are zero/single-active cases. Opaque background gives h=1 but can have two active weights; opaque output alone does not imply equality.

Universal lifted commutation holds iff f is affine with admitted endpoint values; its slope may be negative. Arbitrary normalized weights with h=1 and straight endpoint colors 1 and 0 force the endpoint chord identity, and every admitted affine map preserves normalized mixtures. Its associated RGB lift is mp+ac, not raw mp+c. Both universal criteria simultaneously hold iff the map is linear through the origin. No invalid raw output is an O operand.

## N5. Normalized continuous linear/power family

Reuse the established abstract normalized C1 linear/power parameterization, with 0<t<1, q>0. Set U=t^q, D=1-U+qU, A=q t^(q-1)/D, B=1/D, C=(q-1)U/D. F(u)=Au on the closed toe 0≤u≤t and Bu^q+C on t<u≤1 has the supplied normalized endpoints and continuous matched first derivative. Earlier join, inverse and rounding proofs are not repeated. This family is not an identification with any documented transfer function or standard.

For q=1, F is identity. For q>1 it is convex, strictly curved above t; for 0<q<1 it is concave, strictly curved above t. The whole closed toe is affine. D4 proves a strict chord-gap criterion: for distinct endpoints and interior weights with q≠1, chord equality occurs iff both endpoints lie in the toe.

For association, at zero or unit alpha or q=1 the residual is zero. For 0<a<1 and q≠1, scalar equality holds iff x≤t. For x>t it is strictly negative when q>1 and positive when q<1. Having ax≤t alone is insufficient. Universal raw validity is equivalent to q≥1; pointwise validity is separately F(p_i)≤a for all channels.

For lifted O, zero output alpha, a single active weight or q=1 gives zero. With two positive weights and q≠1, scalar equality holds iff the active channel values are equal or both lie in the closed toe. Otherwise R_O is strictly negative for q>1 and positive for q<1. Vector equality for either residual requires all channel conditions. Channelwise signs are not a visual or scalar aggregate criterion.

D6 contains all three exact witnesses: W1 valid nonidentity and invalid transparent raw output for an affine offset; W2 negative convex residual even with opaque O output; W3 positive concave residual and inadmissible raw association output but separately canonical lifted O paths. Identity, toe and degeneracy controls are retained. These are symbolic substitutions, not experiments.

## N6. Contribution, review and interpretation

Earlier scalar transfer research, [luminance-dependent RGB power scaling](luminance-dependent-rgb-power-scaling.md) and [linear conversion / RGB power-scaling order](linear-conversion-rgb-power-scaling-order.md) address different questions: scalar transfer domains/compositions, RGB scaling and inversion, or order with a linear coordinate map and transported weights. This theme distinguishes canonical alpha association, ambient validity and normalized effective source-over weights. It is a bounded mathematical reconfirmation; novelty and priority are unestablished. Related-work assessment is restricted to held context, not a new literature survey; no underlying-source acquisition was performed. The mathematical family is supplied here without private dependencies.

The underlying scientific study received separate AI-led analytic review under fixed premises. The reviewer reports reasoning before detailed author-report reading and checking W1–W3 after exposure. Shared service/model family, context and account, directive and witness-label exposure and unsealed session-order chronology limit independence. Verified blindness, independent human/model/runtime/oracle and formal reference custody were not established. The coordinating comparison was not a third full proof. The author reported an initial miss locating the already-held parameterization, corrected by targeted extraction; chronology was not independently witnessed. The proposed exact packet requires separate review and release authorization.

Applicability to an actual case is conditional on separately establishing its model, domain and operators. Mathematical accuracy is established within the declared premises; this is R0-like, not adopted or qualified R0. Normative R1, representation R2 and arithmetic R3 are UNKNOWN; observed R4 is NOT_RUN. Normative compliance, implementation-contract conformance, inter-implementation consistency, actual exception/data integrity, production impact and performance/resource efficiency are independently UNKNOWN. Mathematical canonical admission and closure are not actual exception/data-integrity results.

Excluded: signed, HDR or extended RGB, malformed states, matrices/coupled channels, other compositing, filtering or multilayer operations, actual standards, physical or perceptual interpretation, implementation or optimizer behavior, finite precision, exceptions, security, interoperability, performance, production, novelty/priority and actual defect claims. Formal qualification, tolerance evaluation, runtime tests and production/performance assessment are outside this study. Distinguish exact equality, valid nonidentity, inadmissible raw output and nonidentifiable straight color.

Reproduce from N1 and D1–D5, then check W1–W3 and ordinary controls in D6. No software, external source, numerical approximation, tolerance or private history is needed. See D7 for interpretation limits. Scientific acceptance is separate from public-packet approval.
