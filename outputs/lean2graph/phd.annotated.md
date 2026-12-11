# OAI.ErdosDistinctDistances.elementary_card_bound — PhD по математике

Утверждение: |P| ≤ (2·D(P) + 1)^d.
Пусть d ∈ ℕ. ⟦d⟧
Пусть P ⊆ ℝ^d — конечное множество, |P| — его мощность. ⟦P⟧
Положим D(P) = |distances P|, где distances P = {dist(p, q) : p, q ∈ P, p ≠ q} (`distances`). ⟦distances⟧
Положим f_p(X) = Σ_i (X_i − p_i)² ∈ ℂ[X_1, …, X_d] (`squaredDistancePolynomial`). ⟦squaredDistancePolynomial⟧
Определим G_{p,r}(X) = (f_p(X) − r²)(−r²)⁻¹; при r ≠ 0 имеем G_{p,r}(p) = 1 и G_{p,r} = 0 на сфере радиуса r (`separatorFactor`). ⟦separatorFactor⟧
Определим F_p = ∏_{r ∈ distances P} G_{p,r} (`physicalSeparator`). ⟦physicalSeparator⟧
Стандартно, r ∈ distances P ⇒ r > 0 (`distance_pos`) [Лемма 1]. ⟦distance_pos⟧
F_p(p) = 1 (каждый множитель равен 1, поскольку r > 0) (`eval_physicalSeparator_self`) [Лемма 2; использует 1]. ⟦eval_physicalSeparator_self⟧
Стандартно, r ∈ distances P ↔ ∃ p q ∈ P, p ≠ q ∧ dist p q = r (`mem_distances`) [Лемма 3]. ⟦mem_distances⟧
q ∈ P, q ≠ p ⇒ F_p(q) = 0, так как dist(p, q) ∈ distances P (`eval_physicalSeparator_ne`) [Лемма 4; использует 3]. ⟦eval_physicalSeparator_ne⟧
Имеем: семейство (F_p)_{p ∈ P} линейно независимо над ℂ (матрица значений F_p(q) единичная) (`linearIndependent_physicalSeparator`) [Лемма 5; использует 4 и 2]. ⟦linearIndependent_physicalSeparator⟧
Тогда hli : LinearIndependent ℂ (F_p)_{p ∈ P}. ⟦hli⟧
Имеем: finrank ℂ (restrictDegree (Fin d) ℂ L) = (L + 1)^d (`finrank_restrictDegree`) [Лемма 6]. ⟦finrank_restrictDegree⟧
Стандартно, totalDegree f_p ≤ 2 (`degree_squaredDistancePolynomial`) [Лемма 7]. ⟦degree_squaredDistancePolynomial⟧
Стандартно, totalDegree G_{p,r} ≤ 2 (`degree_separatorFactor`) [Лемма 8; использует 7]. ⟦degree_separatorFactor⟧
Следовательно, totalDegree F_p ≤ 2·D(P) (`degree_physicalSeparator`) [Лемма 9; использует 8]. ⟦degree_physicalSeparator⟧
Тогда F_p ∈ V := restrictDegree (Fin d) ℂ (2·D(P)) для всех p ∈ P (ограничение степени по каждой переменной). ⟦hmem⟧
По `LinearIndependent.fintype_card_le_finrank`: |ι| ≤ finrank V для линейно независимого семейства ι → V. ⟦fintype_card_le_finrank⟧
Следовательно, |P| ≤ (2·D(P) + 1)^d [Теорема 10; использует 6]. ∎ ⟦elementary_card_bound⟧
