# Exact-real luminance-dependent RGB power scaling: domain, inversion and signed boundary limits

Color Processing Research | Proposed document version v0.7 | MATH

Responsible maintainer: is4mu. The [exact derivations companion](luminance-dependent-rgb-power-scaling-exact-derivations.md) contains the complete symbolic arguments P1-P17; [license and attribution](../LICENSE.md) applies only within its stated scope.

## Question and contribution

When a fixed positive weighted sum of a real RGB vector controls a common power-law scale, what are the exact admitted domains, image, inverse, preserved coordinate ratios and zero-boundary limits? This is a rigorous re-confirmation and domain/boundary classification of a stipulated abstract model, not a claim of novelty or priority. The distinct value is the vector inverse, all-rate signed origin classification and separation of algebraic inversion from homeomorphism, alongside the ordinary nonnegative-cone result.

## Model, exact image and inverse

Fix a finite real column x in R^3, strictly positive fixed weights w_i with sum w_i=1, and a finite fixed exponent g>0. Let t=L(x)=w^T x. Define real powers only for positive bases, t^a=exp(a log t). The raw map F_g(x)=t^(g-1)x is defined only for t>0; neither t=0 nor t<0 is admitted, including when g=1. No zero- or negative-base policy is specified.

C is the componentwise nonnegative cone; C+ is C without zero; H+ is the open half-space L(x)>0 (including signed vectors); P is the plane L(x)=0; H0 is the closed half-space L(x)>=0; D is H+ union {0}. C intersect P={0}. On each raw domain C+ and H+, L(F_g(x))=t^g and the scale is finite positive. Writing x=t u, L(u)=1, yields F_g(t u)=t^g u. The scalar map is a bijection of positive reals, so the exact images are C+ and H+ respectively, not the corresponding closed spaces.

For y in either exact raw image and s=L(y)>0, the unique inverse uses the same weights and coordinates: G_g(y)=F_(1/g)(y)=s^(1/g-1)y. C+ additionally requires nonnegative components. Both compositions are exact identities on their respective admitted domains for every g>0, including their intermediate arguments. Outside those domains a raw composition is unadmitted, not a defined nonidentity. An admitted fixed point of F_g itself occurs iff g=1 or t=1. See P1-P5.

## Scaling and ratios

For every a>0, F_g(ax)=a^g F_g(x); degree-one equality holds iff a=1 or g=1. The positive ray and normalized coordinate N(x)=x/L(x) are preserved, and equality of N for admitted vectors is equivalent to positive proportionality. Every component sign and zero support is preserved. Component ratios agree whenever the denominator is nonzero; a zero numerator is allowed with a nonzero denominator, a zero denominator is never assigned a ratio, and N is absent at every P point. At black all component ratios are absent. Signed N need not be nonnegative. No actual colorimetric chromaticity, physical luminance or perceptual appearance is established. See P6-P8.

## Nonnegative and signed black are distinct

For nonnegative x, min(w_i)>0 gives ||F_g(x)||_infty<=t^g/min(w_i). Therefore there is a unique continuous cone-relative black extension B_g(0)=0 on C for every g>0. B_g and B_(1/g) are continuous two-sided inverses on C; positive homogeneity extends to black, normalized direction and ratios do not.

Assigning the same black value on D gives an algebraic bijection for every g>0 with reciprocal-exponent inverse, but continuity differs. The forward extension is continuous at 0 iff g>=1 and the inverse iff g<=1, so D is mapped homeomorphically to itself iff g=1. Neither assignment evaluates the raw power formula at zero. See P9-P11 and P16.

## Signed approaches to the zero plane

For x approaching p in P from H+, the exact identity ||F_g(x)||_infty=t^(g-1)||x||_infty classifies the boundary. If g>1 all limits are zero, giving a unique continuous extension E_g on H0 collapsing P to zero. If g=1 the unique continuous extension is identity on H0. If 0<g<1 and p is nonzero, every approach has divergent output norm, with normalized norm-direction tending to p/||p||_infty. There is no finite continuous extension there.

For the signed origin when 0<g<1, let e=(1,1,1)^T and z=x-t e in P. Every approach corresponds to t->0+ and z->0. The exact formula F_g(x)=t^g e+z/t^(1-g) gives a finite limit q iff the scaled z tends to q in P; a zero limit iff ||z||_infty=o(t^(1-g)); and norm divergence iff the scaled z norm diverges. Nonconvergent or oscillating paths need not diverge and are not assigned a limit. Every q in P occurs via x=t e+t^(1-g)q. With v=(w_2,-w_1,0)^T nonzero in P, q=0 and q=v refute universal path-independent origin limits; x=t e+t^((1-g)/2)v refutes universal boundedness. Thus the finite cluster set is exactly P and no continuous extension exists at any P point for 0<g<1. This does not contradict the cone-relative black limit. See P12-P15.

On H0 for g>1, E_g has image D, is not onto H0 and is noninjective even onto D: its entire zero fiber is P (0 and v refute injectivity). The already defined reciprocal-exponent inverse on D is a right inverse over D, but the reverse composition is identity on H+ and at zero, and defined nonidentity (returns zero) at every nonzero P point. No left or two-sided inverse exists; the right inverse is not continuous at signed black. At g=1 both compositions of E_1 are identity on H0, although N remains absent on P. At 0<g<1 no continuous extension pair on H0 exists. See P17.

## Scope and evidence

The underlying fixed mathematical study was accepted following separate AI-led analytic review under the declared premises. Its 42 dispositions are retained: 36 PROVED, three COUNTEREXAMPLE, one CONDITIONAL, one UNKNOWN and one NOT_APPLICABLE; 29 had no separate limitation marker and 13 carry substantive LIMIT markers (not software defect severity). The three symbolic counterexamples are not observed failures of any actual implementation. Normal correct cases, domain restrictions and boundary nonidentities are equally retained.

Application to any other process is CONDITIONAL on independent evidence establishing exactly this model, fixed weights/exponent, coordinates and admitted domain. No actual process or HLG OOTF, named standard, coefficient set, physical luminance/chromaticity or appearance model is identified. Normative compliance, actual implementation contract, cross-implementation consistency, represented arithmetic, floating-point exception/NaN/Inf/clipping policy, data integrity, actual reachability, production impact, security, interoperability and performance are UNKNOWN. Experimental metrics, tolerances, source-conformity judgment and runtime qualification are NOT_APPLICABLE to the proof-only task; actual experiments and measurements were NOT_RUN. Exact mathematics is R0-like only, not a qualified R0 reference; no R1 specification, R2 represented reference, R3 arithmetic graph or R4 observation is established. No zero measured residual, actual implementation defect, physical or perceptual claim follows. No negative-base formula is analyzed.

The held comparison context was restricted to earlier scalar HDR encoding (actual versus nominal image and raw admission; OOTF expressly excluded), diagonal-response adaptation (positive rays and admitted denominators), scalar tone scale (image versus inverse admission and extension), scalar chroma compression (conditional inversion and right-inverse selection) and gamut-axis geometry (geometric versus written inverse). See [HDR](hdr-transfer-functions.md), [diagonal-response adaptation](diagonal-response-white-point-adaptation.md), [tone scale](aces2-tone-scale.md), [chroma compression](aces2-chroma-compression.md) and [gamut-axis geometry](aces2-gamut-compression-axis.md) for related released themes, not premises or indispensable sources for this proof. No external or protected source was newly acquired, and no prior study formula, named model, coefficients or geometry is assumed. No conflicting premise or material duplication was identified within the bounded held context; this is not a comprehensive literature or historical-proof audit and novelty is not established.

## Review limits, corrections and reproduction

Separate AI-led derivation and critical review were conducted under human governance. The reviewer reported deriving independently from fixed premises before reading the detailed author argument; shared context, directive exposure and possible correlated errors remain. Chronology, blindness, independent human peer review and different model/runtime/oracle independence were not verified. The coordinating acceptance was based on the reviewed proof, not another full independent derivation. Exact public-packet review and release clearance are separate.

A reported pre-submission author check found a mistyped aggregate limitation count (28 NONE/14 LIMIT rather than 29/13); the aggregate and a norm-direction table-delimiter notation were corrected. All individual statuses, premises, mathematical proofs and criteria were unchanged. The reviewer matched the corrected ledger; the earlier chronology and bytes were not independently witnessed. This is a reported administrative/editorial correction, not an experimental failure.

Reproduce all results from the stipulated premises using the [exact derivations](luminance-dependent-rgb-power-scaling-exact-derivations.md), checking P1-P17 and the indicated scope distinctions. The proof includes exact inequalities, arbitrary-rate equivalences, all three symbolic counterexamples and normal cases. No private source, actual execution, numerical parameter example or formal proof-assistant certification is necessary or asserted. Manifest checks support byte integrity, not scientific validity or legal clearance.
