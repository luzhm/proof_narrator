# elementary_card_bound — PhD по математике

Утверждение: |P| ≤ (2·D(P) + 1)^d.
Пусть P ⊆ ℝ^d — конечное множество, |P| — его мощность. ⟦P⟧
Положим D(P) = |distances P|, где distances P = {dist(p, q) : p, q ∈ P, p ≠ q} (`distances`). ⟦distances⟧
Стандартно, r ∈ distances P ⇒ r > 0 (`distance_pos`) [Лемма 1]. ⟦distance_pos⟧
Стандартно, r ∈ distances P ↔ ∃ p q ∈ P, p ≠ q ∧ dist p q = r (`mem_distances`) [Лемма 2]. ⟦mem_distances⟧
Определим f_p(X) = Σ_i (X_i − p_i)² ∈ ℂ[X_1, …, X_d] (`squaredDistancePolynomial`). ⟦sqDist⟧
Определим G_{p,r}(X) = (f_p(X) − r²)(−r²)⁻¹; при r ≠ 0 имеем G_{p,r}(p) = 1 и G_{p,r} = 0 на сфере радиуса r (`separatorFactor`). ⟦sepFactor⟧
Определим F_p = ∏_{r ∈ distances P} G_{p,r} (`physicalSeparator`). ⟦physSep⟧
Стандартно, totalDegree f_p ≤ 2 (`degree_squaredDistancePolynomial`) [Лемма 3]. ⟦deg_sq⟧
Стандартно, totalDegree G_{p,r} ≤ 2 (`degree_separatorFactor`) [Лемма 4; использует 3]. ⟦deg_factor⟧
Отсюда totalDegree F_p ≤ 2·D(P) (`degree_physicalSeparator`) [Лемма 5; использует 4]. ⟦deg_sep⟧
F_p(p) = 1 (каждый множитель равен 1, поскольку r > 0) (`eval_physicalSeparator_self`) [Лемма 6; использует 1]. ⟦eval_self⟧
q ∈ P, q ≠ p ⇒ F_p(q) = 0, так как dist(p, q) ∈ distances P (`eval_physicalSeparator_ne`) [Лемма 7; использует 2]. ⟦eval_ne⟧
Имеем: семейство (F_p)_{p ∈ P} линейно независимо над ℂ (матрица значений F_p(q) единичная) (`linearIndependent_physicalSeparator`) [Лемма 8; использует 6 и 7]. ⟦lin_ind⟧
Положим V = restrictDegree (Fin d) ℂ (2·D(P)) — ограничение степени по каждой переменной, а не полной степени (`MvPolynomial.restrictDegree`). ⟦V⟧
По `MvPolynomial.restrictTotalDegree_le_restrictDegree`: restrictTotalDegree L ≤ restrictDegree L. ⟦td_le_rd⟧
Тогда F_p ∈ V для всех p ∈ P. ⟦mem_V⟧
Далее, dim_ℂ V = (2·D(P) + 1)^d (`finrank_restrictDegree`) [Лемма 9]. ⟦finrank⟧
По `LinearIndependent.fintype_card_le_finrank`: |ι| ≤ finrank V для линейно независимого семейства ι → V. ⟦card_le_finrank⟧
Следовательно, |P| ≤ (2·D(P) + 1)^d [Теорема 10; использует 8 и 9]. ∎ ⟦goal⟧
