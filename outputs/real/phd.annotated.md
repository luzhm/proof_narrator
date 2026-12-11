# OAI.ErdosDistinctDistances.elementary_card_bound — PhD по математике

Утверждение: |P| ≤ (2·D(P) + 1)^d.
Пусть d ∈ ℕ. ⟦d⟧
Пусть P ⊆ ℝ^d — конечное множество, |P| — его мощность. ⟦P⟧
Положим Point d — точка евклидова пространства ℝ^d (`Point`). ⟦Point⟧
Положим D(P) = |distances P|, где distances P = {dist(p, q) : p, q ∈ P, p ≠ q} (`distances`). ⟦distances⟧
Положим complexPoint q : Fin d → ℂ — координаты q, вложенные в ℂ^d (`complexPoint`). ⟦complexPoint⟧
Положим f_p(X) = Σ_i (X_i − p_i)² ∈ ℂ[X_1, …, X_d] (`squaredDistancePolynomial`). ⟦squaredDistancePolynomial⟧
Определим G_{p,r}(X) = (f_p(X) − r²)(−r²)⁻¹; при r ≠ 0 имеем G_{p,r}(p) = 1 и G_{p,r} = 0 на сфере радиуса r (`separatorFactor`). ⟦separatorFactor⟧
Определим F_p = ∏_{r ∈ distances P} G_{p,r} (`physicalSeparator`). ⟦physicalSeparator⟧
Стандартно, totalDegree f_p ≤ 2 (`degree_squaredDistancePolynomial`) [Лемма 1]. ⟦degree_squaredDistancePolynomial|+mul_le_mul_left,totalDegree_finsetSum_le,totalDegree_pow,totalDegree_sub⟧
Стандартно, totalDegree G_{p,r} ≤ 2 (`degree_separatorFactor`) [Лемма 2; использует 1]. ⟦degree_separatorFactor|+max_eq_left,totalDegree_C,totalDegree_mul,zero_le⟧
По `Finset.sum_le_sum`: (∀ i ∈ s, f i ≤ g i) → ∑ f ≤ ∑ g. ⟦sum_le_sum⟧
По `MvPolynomial.totalDegree_finsetProd`: totalDegree (∏ f) ≤ ∑ totalDegree (f i). ⟦totalDegree_finsetProd⟧
Тогда totalDegree F_p ≤ 2·D(P) (`degree_physicalSeparator`) [Лемма 3; использует 2]. ⟦degree_physicalSeparator|+mul_comm⟧
Положим V := restrictDegree (Fin d) ℂ (2·D(P)) — ограничение степени по каждой переменной (`elementary_card_bound / V`). ⟦V⟧
По `MvPolynomial.mem_restrictTotalDegree`: p ∈ restrictTotalDegree m ↔ totalDegree p ≤ m. ⟦mem_restrictTotalDegree⟧
По `MvPolynomial.restrictTotalDegree_le_restrictDegree`: restrictTotalDegree L ≤ restrictDegree L. ⟦restrictTotalDegree_le_restrictDegree⟧
Следовательно, F_p ∈ V для всех p ∈ P. ⟦hv⟧
Положим v : P → V, v(p) = F_p (`elementary_card_bound / v`). ⟦v⟧
Стандартно, r ∈ distances P ↔ ∃ p q ∈ P, p ≠ q ∧ dist p q = r (`mem_distances`) [Лемма 4]. ⟦mem_distances⟧
Стандартно, r ∈ distances P ⇒ r > 0 (`distance_pos`) [Лемма 5; использует 4]. ⟦distance_pos|+dist_pos⟧
eval (complexPoint q) f_p = dist(p, q)² (`eval_squaredDistancePolynomial`) [Лемма 6]. ⟦eval_squaredDistancePolynomial|+dist_sq_eq,eval_C,eval_X,map_pow,map_sub,map_sum,sub_sq_comm⟧
По `Finset.prod_eq_one`: (∀ x ∈ s, f x = 1) → ∏_{x ∈ s} f x = 1. ⟦prod_eq_one⟧
F_p(p) = 1 (каждый множитель равен 1, поскольку r > 0) (`eval_physicalSeparator_self`) [Лемма 7; использует 5 и 6]. ⟦eval_physicalSeparator_self|+map_prod,ne_of_gt⟧
По `Finset.prod_eq_zero`: i ∈ s → f i = 0 → ∏_{j ∈ s} f j = 0. ⟦prod_eq_zero⟧
q ∈ P, q ≠ p ⇒ F_p(q) = 0, так как dist(p, q) ∈ distances P (`eval_physicalSeparator_ne`) [Лемма 8; использует 6 и 4]. ⟦eval_physicalSeparator_ne⟧
Имеем: семейство (F_p)_{p ∈ P} линейно независимо над ℂ (матрица значений F_p(q) единичная) (`linearIndependent_physicalSeparator`) [Лемма 9; использует 8 и 7]. ⟦linearIndependent_physicalSeparator|+Subtype.ext,linearIndependent_iff',map_zero,smul_eval,sum_eq_single⟧
По `LinearIndependent.of_comp`: LinearIndependent R (f ∘ v) → LinearIndependent R v. ⟦of_comp⟧
Отсюда v линейно независимо над ℂ. ⟦hlin⟧
По `LinearIndependent.fintype_card_le_finrank`: |ι| ≤ finrank V для линейно независимого семейства ι → V. ⟦fintype_card_le_finrank⟧
Следовательно, |P| ≤ finrank ℂ V. ⟦hcard⟧
По `Module.finrank_eq_card_basis`: finrank R M = |ι| для базиса ι → M. ⟦finrank_eq_card_basis⟧
Имеем: finrank ℂ (restrictDegree (Fin d) ℂ L) = (L + 1)^d (`finrank_restrictDegree`) [Лемма 10]. ⟦finrank_restrictDegree|+Finsupp.ext,card_congr,ext,funext,lt_succ_iff⟧
Следовательно, |P| ≤ (2·D(P) + 1)^d [Теорема 11; использует 3, 10 и 9]. ∎ ⟦elementary_card_bound⟧
