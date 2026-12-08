# Exact diagonal-response white-point adaptation: support, composition and response-basis dependence

Color Processing Research — v0.6 | MATH | Responsible maintainer: is4mu.

This study concerns a deliberately abstract family of exact-real linear maps, not the definition, performance or physical validity of any actual chromatic adaptation algorithm. We ask when a prescribed white-vector mapping exists in the family, when it is unique or invertible, when successive maps agree with a direct map, and when changing the response basis changes the map. The [exact certificate companion](diagonal-response-white-point-adaptation-exact-certificates.md) supplies the single accepted rational witness W01, both counterexample propositions and positive controls. All mathematical premises, derivations and reproduction data are here and in that companion.

## 1. Declared model and canonical admission

Work in one fixed ordered coordinate system V = R³. All vectors x, w_s, w_d and any intermediate w_m are finite real columns in V. B is any fixed invertible real 3×3 response matrix. The response coordinates r_s = B w_s and r_d = B w_d need not be positive, nor do the white vectors have to be nonzero, normalized, physically realized or expressed in XYZ. Nothing below is machine arithmetic.

For real d_i, set D = diag(d_1,d_2,d_3), and let F_B be the family of maps A = B⁻¹ D B. Conjugation by B is bijective on these diagonal parameters: B A B⁻¹ = D. Each chosen A is a total linear map V → V; applying a chosen map is distinct from admission of a parameter formula.

Write S_s = {i : r_s,i ≠ 0}, and similarly S_d and S_m; P_s, P_d, P_m mean that the respective support is all three indices. The canonical map is defined exclusively by

    A_B(w_s,w_d) = B⁻¹ diag(r_d,i/r_s,i) B.

It is admitted exactly when P_s holds; destination components may be zero. Nonzero w_s does not guarantee P_s. If P_s fails, this canonical expression is absent, even if some other diagonal solution exists. No value is assigned to 0/0.

The general white constraint is A w_s = w_d within F_B. Multiplication by B, and conversely B⁻¹, gives D r_s = r_d, equivalently three independent equations d_i r_s,i = r_d,i. Solving these equations is not extending the ratio formula at zero.

## 2. Support classification and inverses

### 2.1 Existence and uniqueness in the fixed family

| Source component | Destination component | Allowed d_i |
|---|---|---|
| Nonzero | Nonzero | Forced nonzero ratio r_d,i/r_s,i |
| Nonzero | Zero | Forced zero |
| Zero | Nonzero | Impossible |
| Zero | Zero | Arbitrary real (free) |

Existence is equivalent to S_d being a subset of S_s. Necessity follows from the impossible third case; sufficiency follows by taking the forced ratios on S_s and independently choosing each remaining entry. Given existence, the solution is unique exactly when P_s holds. Otherwise the affine solution family has dimension 3 − card(S_s), with infinitely many different maps by the bijection D ↔ A. An infeasible constraint has no solution, not a nonunique existing solution. When the unique map exists it is precisely the admitted canonical one.

The qualification “within F_B” is essential. For nonzero w_s, a nonzero real linear functional f annihilating w_s exists (the annihilator has dimension two). For nonzero v in V, L(x) = v f(x) is a nonzero linear map with L w_s = 0. Thus any existing arbitrary linear solution A can be replaced by a distinct A + L without changing the white equation, though A + L need not belong to F_B. If both whites are zero, every linear map satisfies the equation; zero source to nonzero destination is impossible. No broader classification of arbitrary linear maps is intended.

### 2.2 Rank, determinant, kernel and invertible choices

For any chosen D, similarity gives det A = product of d_i, rank A = number of nonzero d_i, ker A = B⁻¹ ker D and image A = B⁻¹ image D. In response coordinates e_i are the coordinate units; B⁻¹ e_i for zero entries span the kernel, and those for nonzero entries span the image. Thus A is invertible exactly when every d_i is nonzero, in which case

    A⁻¹ = B⁻¹ diag(1/d_i) B,

and multiplication in either order yields I. A zero entry instead supplies a nonzero vector in the kernel. Determinant signs are not restricted.

For an existing white solution, S_d consists of forced nonzero entries; S_s minus S_d consists of forced zero entries, and the complement of S_s consists of free entries. The rank is card(S_d) plus the number of free entries chosen nonzero. Consequently an invertible solution exists exactly when S_s = S_d: strict inclusion S_d ⊂ S_s forces a zero, while equality allows every free entry to be chosen nonzero. Equal full support gives the unique invertible canonical map. Equal partial supports (including both empty) admit both invertible and singular choices. Strict inclusion gives only singular solutions; infeasibility is not a singular map.

Under P_s the canonical determinant is the product of destination responses divided by the product of source responses, rank is card(S_d), invertibility is equivalent to P_d, and the zero map occurs exactly when w_d = 0. This follows directly from the forced ratios and invertibility of B. A singular admitted canonical map may have nonzero rank.

### 2.3 Reverse constraint versus actual inverse

Solving the reverse white equation in the same family is feasible exactly when S_s is a subset of S_d. Both constraints are feasible exactly when the supports are equal. That fact does not make an arbitrary forward choice invertible: equal partial supports permit a singular forward map and a feasible reverse constraint. If S_d is strictly contained in S_s, all forward solutions are singular and reverse constraint infeasible.

If a chosen forward map is invertible, its actual inverse belongs to F_B and maps w_d to w_s. But arbitrary reverse choices are not necessarily that inverse. For forward diagonal D and reverse diagonal E = diag(e_i), their two products are B⁻¹ E D B and B⁻¹ D E B. Both equal I exactly when every e_i d_i = 1. On common support the nonzero ratios are forced reciprocal; on shared-zero components reciprocal nonzero choices are required. Equal support makes such a pair possible, not automatic. Canonical reverse admission is P_d, a distinct question. No generalized inverse is substituted.

## 3. White line, ray and zero cases

Every feasible A satisfies A(k w_s) = k w_d for all real k, by the white equation and linearity. The source line is the set of all k w_s for real k; its positive ray uses k > 0 (the nonnegative convention includes k = 0). The image of each set equals the corresponding destination set, because every allowed parameter k occurs. With both whites nonzero, both parametrizations are injective; the restrictions to the line and positive ray are bijective even when A is singular on V. Negative k gives the opposite ray algebraically and k = 0 maps to zero.

If w_s = 0, feasibility is equivalent to w_d = 0. In the both-zero case all diagonals are allowed, each line/ray set is the singleton zero, and the canonical formula is absent; singular and invertible choices exist. This is not a genuine one-dimensional neutral axis. Zero to nonzero is impossible. For nonzero source to zero, every solution collapses the line and ray to zero and is singular because S_s is nonempty. The zero map is always one solution; with full source support it is the unique canonical map, otherwise free entries can give nonzero maps. None of these statements describes appearance, physical neutrality or chromaticity at zero or negative values.

## 4. Identity, reversal and composition

### 4.1 Self mapping and canonical reversal

A canonical self map A_B(w,w) is admitted exactly with full support, then all ratios are one and the map is I. Otherwise the canonical self map is absent; the general constraint fixes d_i = 1 on the support and leaves the other entries free. I is one solution, not unique, and singular choices exist. For an admitted canonical pair, A = I iff D = I iff r_d = r_s iff w_d = w_s. Equality of rays or normalized representatives alone is not equality of raw whites.

| P_s | P_d | Forward canonical map | Reverse canonical map | Both canonical round trips |
|---|---|---|---|---|
| True | True | Invertible | Invertible | I |
| True | False | Singular | Absent | Absent |
| False | True | Absent | Singular | Absent |
| False | False | Absent | Absent | Absent |

In the first case the ratios are reciprocal, so both full-map products are I and the reverse is the actual inverse. In the other cases the products of the two canonical legs do not exist. An absent product is not a defined nonidentity.

### 4.2 Same basis, exactly matched intermediate vector

Let r_m = B w_m, using the same basis, coordinates and identical middle vector for both legs. The first map A_sm = A_B(w_s,w_m) and direct A_sd = A_B(w_s,w_d) require P_s; A_md = A_B(w_m,w_d) requires P_m. All three are admitted iff P_s and P_m, regardless of P_d. With these premises, chronological order is rightmost first:

    A_md A_sm = B⁻¹ D_md D_sm B
              = B⁻¹ diag((r_d,i/r_m,i)(r_m,i/r_s,i)) B
              = B⁻¹ diag(r_d,i/r_s,i) B = A_sd.

Cancellation uses only nonzero source/middle denominators. This is equality on all V, not just the white line. If P_d holds all three maps are invertible and the reverse chain uses actual inverses in opposite order. Otherwise the first leg is still invertible, but the second, direct and product are singular of rank card(S_d); their forward equality remains exact and the canonical reverses of second/direct are absent.

If P_s holds and P_m fails, first and direct are defined, first singular, and second absent even at shared-zero components. If P_s fails and P_m holds, first/direct are absent and second defined. If both fail, all three are absent. None of those cases provides a defined canonical product to compare. When admitted the product equals I iff w_d = w_s, otherwise it is a defined nonidentity that still equals the direct map.

### 4.3 Composition of general feasible choices

If two chosen general diagonal solutions exist with the same B and common middle, S_d ⊆ S_m ⊆ S_s. Their product B⁻¹ D_2 D_1 B lies in the family and maps source white to destination white. For full source support the direct solution is unique, so the product equals it even if the second leg is an exceptional general solution rather than an admitted canonical map. With partial source support, equality to a selected direct diagonal D_0 holds iff d_2,i d_1,i = d_0,i at every index; the white equation alone does not force agreement on free entries. This neither admits missing ratios nor asserts that every partial-support product differs from every direct choice.

## 5. Scale, normalization and coordinate meaning

### 5.1 Independent scales, common scale and zero factors

Suppose P_s holds and alpha, beta are nonzero real scalars. Multiplying the source and destination whites by them preserves response supports and gives

    A_B(alpha w_s,beta w_d) = (beta/alpha) A_B(w_s,w_d).

Indeed every diagonal ratio is multiplied by beta/alpha. The scaled map sends alpha w_s to beta w_d; applied instead to raw w_s, it gives (beta/alpha) w_d. Thus scaled and raw maps are equal iff alpha = beta or the raw map is zero (w_d = 0). A common nonzero factor cancels, even a negative one. Nonzero factors preserve rank and invertibility; the determinant scales by (beta/alpha)³. For a nonzero vector positive scaling preserves its positive ray, negative scaling reverses it, and both preserve the full line; the zero set is trivial. No physical brightness interpretation follows.

When alpha = 0, the canonical map is absent for every beta. The general constraint exists iff beta w_d = 0, then every diagonal is feasible. When alpha ≠ 0 and beta = 0, a full-support source admits the singular zero canonical map with absent reverse. With a source lacking full support the canonical map is absent; the constraint is feasible with forced zeros on S_s and free entries elsewhere, and an invertible solution exists iff S_s is empty. Nonzero scaling cannot rescue a missing source denominator; if both factors are nonzero, general support inclusion is unchanged. The nonzero-factor proof is not used at a zero denominator.

### 5.2 Normalization by an explicitly chosen functional

Fix a nonzero real linear functional ell: V → R. The representative N(w) = w/ell(w) exists only if ell(w) ≠ 0. It satisfies ell(N(w)) = 1 and N(lambda w) = N(w) for nonzero real lambda. If ell(w) is positive the positive ray is unchanged; if negative it is reversed, with the same line. This is not a default luminance or XYZ Y convention.

With P_s and both ell_s = ell(w_s), ell_d = ell(w_d) nonzero, apply §5.1 using alpha = 1/ell_s and beta = 1/ell_d:

    A_B(N(w_s),N(w_d)) = (ell_s/ell_d) A_B(w_s,w_d).

The normalized map sends normalized source to normalized target, and raw source to (ell_s/ell_d) w_d. The target is nonzero here, so equality with the raw map is equivalent to ell_s = ell_d. Normalization preserves support and cannot fix a zero response denominator. If either evaluation is zero, the respective normalized representative and comparison are absent.

### 5.3 Same middle ray is not necessarily the same middle vector

Assume P_s, P_m, and nonzero real alpha, beta, gamma, delta. The first map is from alpha w_s to gamma w_m, the second from delta w_m to beta w_d. The direct map is from alpha w_s to beta w_d. Using §5.1 and §4.2:

    A_B(delta w_m,beta w_d) A_B(alpha w_s,gamma w_m)
      = (beta/delta)(gamma/alpha) A_md A_sm
      = (gamma/delta) A_B(alpha w_s,beta w_d).

Equality to the direct map holds exactly when gamma = delta or w_d = 0. With unequal nonzero middle factors and nonzero target, even the output on alpha w_s differs: it is (gamma/delta) beta w_d, not beta w_d. A shared normalized middle representative with ell(w_m) ≠ 0 cancels; merely sharing a ray is insufficient.

Zero-factor cases are classified by admission, not division: with alpha ≠ 0 and P_s, gamma = 0 gives the zero first map; if delta ≠ 0 and P_m the second exists and the product is zero (direct is nonzero iff beta w_d ≠ 0). This is not a common-middle path. If delta = 0, the second canonical map and product are absent, including gamma = delta = 0. If alpha = 0 the first/direct are absent. If beta = 0 with other factors nonzero and P_s, P_m, second/direct and product are zero, without an inverse of that zero map. Missing source admissions remain missing. These cases do not invoke the nonzero-factor expression beyond its domain.

### 5.4 Passive same-white coordinate conversion is distinct

Consider the held same-white coordinate conversion distinction: invertible coordinate-to-common maps N_0,N_1 with common white/scale, u = (1,1,1)ᵀ and N_0 u = N_1 u = W. With K_i = N_i⁻¹, K_1 N_0 maps the coordinates of the same underlying vector between two systems, since N_1 K_1 N_0 = N_0. It preserves u, has reciprocal conversion K_0 N_1 and common nonzero common-coordinate scale cancels. Unequal whites, bases or scales need separate justified mappings. In contrast A_B above is an endomorphism in fixed vector coordinates, generally changing the underlying vector to map one white to another. The same-white coordinate result does not choose a particular adaptation model or imply an appearance or normative claim.

## 6. Equality across response bases versus covariance

### 6.1 Necessary and sufficient fixed-pair criterion

Let B and C be invertible response matrices in the same V, with the same w_s,w_d, and full source-response support in both bases. Let D_B,D_C be their respective canonical ratio diagonals, and T = C B⁻¹. Destination ratios may include zeros. Since left multiplication by C and right multiplication by B⁻¹ are invertible transformations,

    A_B = A_C iff C A_B B⁻¹ = C A_C B⁻¹
                 iff T D_B = D_C T.

Equivalently (d_B,j − d_C,i) T_ij = 0 for every i,j. If T_ij ≠ 0 the corresponding diagonal values must coincide; if it is zero there is no constraint from that entry. No inverse of D or division by its entries is used; repeated and zero ratios are included. If either source admission fails there are not two canonical maps to compare. This is a fixed-pair criterion, not a general classification of bases.

If w_d = k w_s for any real k (including zero) and both maps are admitted, each D equals kI and each map kI; equality for identical bases is also immediate. These are sufficient cases, not a necessary proportionality assertion. Both canonical maps agree on the source white and its entire line, but that line does not span V; agreement there is insufficient for full-map equality, as W01 shows.

### 6.2 Consistent passive coordinate change

For an invertible S, let z = Sx represent the same underlying vector. Transform every white w′ = Sw, B′ = B S⁻¹, C′ = C S⁻¹. Then B′w′ = Bw, C′w′ = Cw, so responses, supports, admissions and ratio diagonals stay the same. The resulting map is

    A_B′(w′_s,w′_d) = S A_B(w_s,w_d) S⁻¹,

and analogously for C. Applied to z this gives S A_B x. Conjugation preserves equality, identity, invertibility, reversal and chronological products (the intervening S⁻¹ S cancels). T′ = C′(B′)⁻¹ = T. For normalization use ell′(z) = ell(S⁻¹z); ell′(w′) = ell(w) and N′(w′) = S N(w) when defined. All middle vectors and conventions must change consistently. Replacing B by C while holding vector coordinates and whites fixed instead substitutes a response model; it need not satisfy §6.1. Covariance under relabeling is not independence of response model.

## 7. One exact rational witness and its positive controls

The [companion](diagonal-response-white-point-adaptation-exact-certificates.md) supplies all operands and twelve exact certificate groups for W01. With B = I and C the shear matrix with rows (1,1,0), (0,1,0), (0,0,1), take source, middle and target columns (1,1,1)ᵀ, (2,1,1)ᵀ, (3,1,2)ᵀ, respectively. Both bases are invertible; all responses are positive and all relevant canonical maps invertible. The whites are pairwise nonproportional and already normalized under ell(x) = x_2, whose value is 1 on each white.

### 7.1 Mixed-basis route versus specified direct B

The direct B map is diag(3,1,2). First applying B for the source-to-middle map and then C for middle-to-target yields

    A_mix = (1/3) [8 1 0; 0 3 0; 0 0 6].

It maps w_s to w_d just as the direct B map does. Yet on the common-coordinate unit vector e_1 their outputs are (8/3,0,0)ᵀ and (3,0,0)ᵀ respectively. The scaled difference is [-1 1 0; 0 0 0; 0 0 0], nonzero and annihilating w_s. The determinants of the second leg and mixed product are 8/3 and 16/3, versus the direct determinant 6; no absent denominator, singularity or inconsistent middle scale causes the difference. This refutes the universal assertion that a mixed B-then-C route with a consistent middle always equals the specified direct B map. It does not assert that all mixed routes differ. The mixed product is invertible and can be reversed with actual inverse legs in opposite order. Same-B composition on exactly these whites is a positive control: diag(3/2,1,2) diag(2,1,1) = diag(3,1,2).

### 7.2 Fixed-pair B versus C

The same witness has direct C map [2 1 0; 0 1 0; 0 0 2], determinant 4. It maps w_s to w_d but differs from direct B on e_1, with outputs (2,0,0)ᵀ versus (3,0,0)ᵀ. Here T = C, and T D_B − D_C T = [1 -1 0; 0 0 0; 0 0 0]. The criterion fails at i = j = 1. Thus arbitrary response-basis substitution does not always preserve the full canonical map even when the entire white line is preserved. This is the second universal refutation from the same witness, not a second searched example. Direct C also differs from the mixed product on e_1. Same-C composition in the companion is the retained review-side intermediate positive check. Neither refutation is an evaluation of any named CAT.

## 8. Contribution, evidence and explicit limits

### 8.1 Reproduction, relation to earlier work and review

The contribution is an integrated exact exposition and reconfirmation of elementary diagonal linear algebra, including exceptional support/admission conditions, scale semantics, covariance versus model substitution, and two negative universal results certified by one exact witness. The same-white passive conversion distinction in §5.4 and the previously released mathematical studies' separation of exact domains, inverse definedness, composed maps and absent versus defined inequality provide methodological context. See [sRGB](srgb-transfer-functions.md), [HDR](hdr-transfer-functions.md), [tone scale](aces2-tone-scale.md), [chroma compression](aces2-chroma-compression.md) and [gamut compression-axis](aces2-gamut-compression-axis.md). Those earlier studies do not choose this response model or supply additional numerical premises. No external literature, specification, protected source, named-method coefficients or code was acquired for the accepted abstract study. This is not a literature survey or proof that no prior work exists. Originality or priority of the mathematical propositions is unestablished and is not asserted.

For the algebraic results, reproduce the support equivalences from the scalar equations, rank/inverse results by diagonal similarity, scale and composition identities by cancellation only on admitted denominators, and fixed-pair criterion by invertible left/right multiplication. For the counterexamples, reproduce the exact integer/rational comparisons in the companion. No private record or external dependency is necessary. A finite witness refutes its universal proposition; it is not proof of the corresponding universal equality or inequality on every case. Positive controls are retained.

The underlying study was accepted after separate AI-led critical review under the declared premises. The reviewer reported reconstructing the algebra and reduced-rational calculations before reading the detailed report, with expected witness inputs and results already disclosed, then checking the scaled-integer certificates. The role was separate, but blindness, chronology and independent models, runtimes or oracles were not verified. This is not independent human peer review. The initial author's pre-write table formatting guard failed due to unescaped cardinality bars; the notation was changed to card(S) before submission and no mathematical change was reported. That administrative failure and correction were reported, not witnessed by the reviewer. The accepted report and reviewer reported no failed current mathematical comparison; the twelve retained certificate groups were checked. The public exposition does not assert a new independent scientific derivation or execution.

### 8.2 Maturity and interpretation

MATH under declared exact-real premises only. A correspondence to an actual adaptation algorithm is conditional on matching coordinates and scale semantics, response model, domain and separately verified representations, arithmetic and observations. That correspondence is not established. This abstract R0-like mathematics is not an adopted or qualified reference. No normative R1 requirement, actual representation R2, executed arithmetic R3 or measured R4 result is supplied. No numerical tolerances or perceptual metrics are adopted.

Normative compliance, physical/psychophysical validity, neutral appearance, actual numerical accuracy and exception handling, data integrity, interoperability, security, performance/resource efficiency, gamut and production implications remain unknown. No actual defect, immunity, standard equivalence, novelty or priority is asserted. Named CAT methods and specific coefficients, actual software and floating-point evaluation, source acquisition, protected source reuse, implementation, experiments and formal qualification are outside scope. Existence, canonical definedness, chosen invertibility, reverse feasibility, line/ray equality, full-map equality, coordinate meaning and actual quality axes are distinct. No new scientific research or actual implementation verification is claimed by this publication preparation. See [license and attribution](../LICENSE.md) for the limited terms applying only upon authorized release.
