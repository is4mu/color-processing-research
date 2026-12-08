# Exact certificates for diagonal-response white-point adaptation

Color Processing Research — v0.6 | MATH | Responsible maintainer: is4mu.

Companion to [the narrative and proofs](diagonal-response-white-point-adaptation.md). The sole witness W01 is the previously accepted rational witness; no additional witness, domain search, numerical experiment or named-method coefficient is introduced. Matrices below act on columns; rows are separated by semicolons. All equalities and inequalities are exact.

## 1. Inputs, bases and admission

    B = I = [1 0 0; 0 1 0; 0 0 1]
    C = [1 1 0; 0 1 0; 0 0 1]
    C⁻¹ = [1 -1 0; 0 1 0; 0 0 1]
    w_s = (1,1,1)ᵀ, w_m = (2,1,1)ᵀ, w_d = (3,1,2)ᵀ
    e_1 = (1,0,0)ᵀ in common vector coordinates
    ell(x) = x_2

Both determinants equal 1 by triangular multiplication, and CC⁻¹ = C⁻¹C = I (off-diagonal 1−1 = 0). The whites are pairwise nonproportional: their second coordinates equal 1, so proportionality would require equality, but each pair differs. All ell evaluations on the whites are 1. The source, middle and target use the same coordinates and exact middle vector.

| White | B response | C response |
|---|---|---|
| w_s | (1,1,1)ᵀ | (2,1,1)ᵀ |
| w_m | (2,1,1)ᵀ | (3,1,1)ᵀ |
| w_d | (3,1,2)ᵀ | (4,1,2)ᵀ |

All entries are strictly positive. Every relevant forward/reverse canonical ratio is admitted and nonzero, hence the maps are invertible; this is an algebraic admission statement, not a physical color claim.

## 2. Exact mixed route and same-B control

Use the chronological product A_mix = A_2 A_1, with A_1 = A_B(w_s,w_m), A_2 = A_C(w_m,w_d) and comparator A_Bd = A_B(w_s,w_d). Exact response ratios and integer-scaled products:

    A_1 = diag(2,1,1), det A_1 = 2
    A_Bd = diag(3,1,2), det A_Bd = 6
    D_C(m,d) = diag(4/3,1,2)
    3 D_C(m,d) = diag(4,3,6)
    3 D_C(m,d) C = [4 4 0; 0 3 0; 0 0 6]
    3 A_2 = C⁻¹(3 D_C(m,d) C) = [4 1 0; 0 3 0; 0 0 6]
    3 A_mix = (3 A_2) A_1 = [8 1 0; 0 3 0; 0 0 6]
    3 A_Bd = [9 0 0; 0 3 0; 0 0 6]
    det(3 A_2) = 72, det(3 A_mix) = 144, det(3 A_Bd) = 162.

Dividing each determinant numerator by 3³ = 27 gives 8/3, 16/3, 6, respectively. The product determinant is also (8/3)·2 = 16/3. The difference and vector comparisons are

    3(A_mix−A_Bd) = [-1 1 0; 0 0 0; 0 0 0]
    3 A_mix e_1 = (8,0,0)ᵀ, 3 A_Bd e_1 = (9,0,0)ᵀ
    A_1 w_s = w_m
    3 A_2 w_m = (9,3,6)ᵀ = 3 w_d
    3 A_mix w_s = (9,3,6)ᵀ = 3 w_d
    A_Bd w_s = w_d
    3(A_mix−A_Bd) w_s = (0,0,0)ᵀ.

Thus e_1 outputs differ (8/3 versus 3), while the white line is mapped identically. This refutes universal equality to the specified direct B, not all mixed routes. The product is invertible; its actual inverse is obtained by reversing the order of actual inverse legs.

Positive control in the same B and exactly the same W01 inputs:

    A_B(w_m,w_d) = diag(3/2,1,2)
    2 A_B(w_m,w_d) = diag(3,2,4)
    2 A_B(w_m,w_d) A_1 = 2 A_Bd
    det(2 A_B(w_m,w_d)) = 24, det A_B(w_m,w_d) = 24/8 = 3.

Division by two gives the exact direct map. This is the admitted same-B composition, not a different witness.

## 3. Fixed-pair equality criterion and same-C intermediate control

For the same source/target pair,

    D_C(s,d) = diag(2,1,2)
    D_C(s,d) C = [2 2 0; 0 1 0; 0 0 2]
    A_Cd = C⁻¹ D_C(s,d) C = [2 1 0; 0 1 0; 0 0 2]
    det A_Cd = 4
    A_Cd w_s = A_Bd w_s = w_d
    A_Cd e_1 = (2,0,0)ᵀ, A_Bd e_1 = (3,0,0)ᵀ.

With T = C B⁻¹ = C and D_B = diag(3,1,2),

    T D_B = [3 1 0; 0 1 0; 0 0 2]
    D_C T = [2 2 0; 0 1 0; 0 0 2]
    T D_B − D_C T = [1 -1 0; 0 0 0; 0 0 0].

At i = j = 1, T_11 = 1 and d_B,1 − d_C,1 = 1, so the entrywise criterion fails. The direct C map also differs from the mixed product on e_1 (2 versus 8/3). The fixed-pair universal response-basis equality proposition is false despite identical white-line mapping. This uses the same W01, not a new example.

The accepted review's same-C intermediate check used

    D_C(s,m) = diag(3/2,1,1)
    A_C(w_s,w_m) = [3/2 1/2 0; 0 1 0; 0 0 1]
    det A_C(w_s,w_m) = 3/2
    A_C(w_m,w_d) A_C(w_s,w_m) = A_Cd.

For exact integer reproduction multiply the first matrix by two and the second by three, so their chronological product equals 6 A_Cd. This is an intermediate positive control within the same stipulated data.

## 4. Twelve retained exact certificate groups

The expected values below preserve the accepted review's twelve grouped exact comparisons. The underlying review reported all twelve PASS; this table is the reproducible expected certificate, not an assertion of a new independent scientific experiment.

| Group | Check using the operands above | Exact expected result |
|---|---|---|
| W01-01 | Basis determinants and inverse products | det B = det C = 1; CC⁻¹ = C⁻¹C = I |
| W01-02 | Matrix-vector responses, signs and normalization | Responses as in §1; all positive; ell = 1 on whites; pairwise nonproportional |
| W01-03 | B first and direct ratios/products | A_1 = diag(2,1,1), A_Bd = diag(3,1,2); dets 2, 6 |
| W01-04 | Scaled C second diagonal and conjugation | 3 D_C(m,d) C = [4 4 0; 0 3 0; 0 0 6]; 3 A_2 = [4 1 0; 0 3 0; 0 0 6] |
| W01-05 | Chronological product versus direct | 3 A_mix = [8 1 0; 0 3 0; 0 0 6]; 3 A_Bd = [9 0 0; 0 3 0; 0 0 6] |
| W01-06 | Scaled determinants | 72, 144, 162; divide by 27 to obtain 8/3, 16/3, 6 |
| W01-07 | Difference and discriminating vector | 3(A_mix−A_Bd) = [-1 1 0; 0 0 0; 0 0 0]; 3 A_mix e_1 = (8,0,0)ᵀ, 3 A_Bd e_1 = (9,0,0)ᵀ |
| W01-08 | White products | 3 A_2 w_m = 3 A_mix w_s = (9,3,6)ᵀ; 3(A_mix−A_Bd) w_s = 0 |
| W01-09 | Same-B positive control | 2 A_B(m,d) = diag(3,2,4); 2 A_B(m,d) A_1 = 2 A_Bd; det second B = 24/8 = 3 |
| W01-10 | Direct C conjugation | D_C(s,d) C = [2 2 0; 0 1 0; 0 0 2]; A_Cd = [2 1 0; 0 1 0; 0 0 2]; det = 4 |
| W01-11 | Direct C discrimination | A_Cd w_s = A_Bd w_s = w_d; A_Cd e_1 = (2,0,0)ᵀ, A_Bd e_1 = (3,0,0)ᵀ |
| W01-12 | Intertwinement | T D_B = [3 1 0; 0 1 0; 0 0 2]; D_C T = [2 2 0; 0 1 0; 0 0 2]; difference = [1 -1 0; 0 0 0; 0 0 0] |

## 5. Reproduction steps and limits

1. Multiply B,C by their displayed white columns; determine the supports and admission before dividing. Form diagonal entries from the exact response ratios. Verify C inverse products and ell evaluations.
2. Multiply matrices by the exact rule (MN)_ij = sum over k of M_ik N_kj, or use reduced rational pairs with positive denominators. For C second use scale 3; for the B positive control use scale 2. Compute scaled integer matrices, compare exactly, and divide by the indicated positive scale. For the same-C intermediate check multiply the scaled matrices in chronological order.
3. Compute each 3×3 determinant by the signed minors formula, or the triangular product for the displayed triangular matrices. A matrix scaled by integer q has determinant scaled by q³. Divide by 27 or 8 where specified. Compare the integer differences and matrix-vector products before dividing; e_1 discriminates the full maps, while w_s alone does not.
4. Check the two intertwinement products and their difference, the same-B equality and the retained same-C positive control. The witness satisfies all relevant source/middle admissions, common scale and normalization and invertibility premises. The two refuted universal equalities and the positive controls are logically distinct.
5. For general results use the algebraic proofs in the narrative, not inference from a finite sample. No private input, external source, floating-point approximation, installation, actual implementation or experiment is needed.

The original study and separate AI-led review reported exact integer/reduced-rational checks of the specified evidence. Expected witness outcomes were disclosed before detailed report exposure; blindness, independent models/runtimes/oracles and chronology were not verified. The original author reported a corrected pre-write table formatting failure, not a mathematical discrepancy. There is no verified human peer review, named CAT assessment, normative interpretation, actual software behavior, error bound, physical/psychophysical or production conclusion. See the narrative §8 and [scoped license](../LICENSE.md).
