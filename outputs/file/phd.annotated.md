# OAI.ErdosDistinctDistances (весь файл) — PhD по математике

Результаты файла по разделам.
Положим Point d — точка евклидова пространства ℝ^d (`ErdosDistinctDistances.Point`). ⟦Point⟧
Положим D(P) = |distances P|, где distances P = {dist(p, q) : p, q ∈ P, p ≠ q} (`ErdosDistinctDistances.distances`). ⟦distances⟧
Стандартно, r ∈ distances P ↔ ∃ p q ∈ P, p ≠ q ∧ dist p q = r (`ErdosDistinctDistances.mem_distances`) [Лемма 1]. ⟦mem_distances⟧
Стандартно, r ∈ distances P ⇒ r > 0 (`ErdosDistinctDistances.distance_pos`) [Лемма 2; использует 1]. ⟦distance_pos⟧
Имеем: 0 ∉ distances P (`ErdosDistinctDistances.zero_not_mem_distances`) [Теорема 3; использует 2]. ⟦zero_not_mem_distances⟧
Имеем: ↑(distances P) = {r | ∃ p ∈ P, ∃ q ∈ P, p ≠ q ∧ ‖p − q‖ = r} (`ErdosDistinctDistances.coe_distances`) [Теорема 4]. ⟦coe_distances⟧
Имеем: P ⊆ Q → distances P ⊆ distances Q (`ErdosDistinctDistances.distances_mono`) [Теорема 5; использует 1]. ⟦distances_mono⟧
Положим complexPoint q : Fin d → ℂ — координаты q, вложенные в ℂ^d (`ErdosDistinctDistances.complexPoint`). ⟦complexPoint⟧
Положим f_p(X) = Σ_i (X_i − p_i)² ∈ ℂ[X_1, …, X_d] (`ErdosDistinctDistances.squaredDistancePolynomial`). ⟦squaredDistancePolynomial⟧
eval (complexPoint q) f_p = dist(p, q)² (`ErdosDistinctDistances.eval_squaredDistancePolynomial`) [Лемма 6]. ⟦eval_squaredDistancePolynomial⟧
Стандартно, totalDegree f_p ≤ 2 (`ErdosDistinctDistances.degree_squaredDistancePolynomial`) [Лемма 7]. ⟦degree_squaredDistancePolynomial⟧
Определим G_{p,r}(X) = (f_p(X) − r²)(−r²)⁻¹; при r ≠ 0 имеем G_{p,r}(p) = 1 и G_{p,r} = 0 на сфере радиуса r (`ErdosDistinctDistances.separatorFactor`). ⟦separatorFactor⟧
Определим F_p = ∏_{r ∈ distances P} G_{p,r} (`ErdosDistinctDistances.physicalSeparator`). ⟦physicalSeparator⟧
F_p(p) = 1 (каждый множитель равен 1, поскольку r > 0) (`ErdosDistinctDistances.eval_physicalSeparator_self`) [Лемма 8; использует 2 и 6]. ⟦eval_physicalSeparator_self⟧
Стандартно, totalDegree G_{p,r} ≤ 2 (`ErdosDistinctDistances.degree_separatorFactor`) [Лемма 9; использует 7]. ⟦degree_separatorFactor⟧
Тогда totalDegree F_p ≤ 2·D(P) (`ErdosDistinctDistances.degree_physicalSeparator`) [Лемма 10; использует 9]. ⟦degree_physicalSeparator⟧
q ∈ P, q ≠ p ⇒ F_p(q) = 0, так как dist(p, q) ∈ distances P (`ErdosDistinctDistances.eval_physicalSeparator_ne`) [Лемма 11; использует 6 и 1]. ⟦eval_physicalSeparator_ne⟧
Имеем: семейство (F_p)_{p ∈ P} линейно независимо над ℂ (матрица значений F_p(q) единичная) (`ErdosDistinctDistances.linearIndependent_physicalSeparator`) [Лемма 12; использует 11 и 8]. ⟦linearIndependent_physicalSeparator⟧
Определим isolationPolynomials P : Finset ℂ[X_1, …, X_d], построенный из F_p (`ErdosDistinctDistances.isolationPolynomials`). ⟦isolationPolynomials⟧
Отсюда f ∈ isolationPolynomials P → totalDegree f ≤ 2·D(P) + 1 (`ErdosDistinctDistances.degree_isolationPolynomials`) [Теорема 13; использует 10]. ⟦degree_isolationPolynomials⟧
Имеем: finrank ℂ (restrictDegree (Fin d) ℂ L) = (L + 1)^d (`ErdosDistinctDistances.finrank_restrictDegree`) [Лемма 14]. ⟦finrank_restrictDegree⟧
Тогда |P| ≤ (2·D(P) + 1)^d (`ErdosDistinctDistances.elementary_card_bound`) [Теорема 15; использует 10, 14 и 12]. ⟦elementary_card_bound⟧
p, q ∈ P → F_p(q) = if p = q then 1 else 0 (`ErdosDistinctDistances.eval_physicalSeparator`) [Теорема 16; использует 11 и 8]. ⟦eval_physicalSeparator⟧
(∀ f ∈ isolationPolynomials P, f(z) = 0) ↔ ∃ p ∈ P, z = p (`ErdosDistinctDistances.isolation_zero_iff`) [Теорема 17; использует 11 и 8]. ⟦isolation_zero_iff⟧
Положим lengthFiber S r = {(p, q) ∈ S | ‖p − q‖ = r} (`ErdosDistinctDistances.lengthFiber`). ⟦lengthFiber⟧
Имеем: S ⊆ P.offDiag → Σ_{r ∈ distances P} |lengthFiber S r| = |S| (`ErdosDistinctDistances.sum_lengthFiber_card`) [Лемма 18]. ⟦sum_lengthFiber_card⟧
Положим equalLengthPairs S ⊆ S × S — пары с равными длинами (`ErdosDistinctDistances.equalLengthPairs`). ⟦equalLengthPairs⟧
Имеем: S ⊆ P.offDiag → |equalLengthPairs S| = Σ_{r ∈ distances P} |lengthFiber S r|² (`ErdosDistinctDistances.equalLengthPairs_card`) [Лемма 19]. ⟦equalLengthPairs_card⟧
Следовательно, S ⊆ P.offDiag → |S|² ≤ D(P) · |equalLengthPairs S| (`ErdosDistinctDistances.equalLengthPairs_lower_bound`) [Лемма 20; использует 19 и 18]. ⟦equalLengthPairs_lower_bound⟧
Отсюда S ⊆ P.offDiag → |S|² / (1 + D(P)) ≤ |equalLengthPairs S| (в ℝ) (`ErdosDistinctDistances.equalLengthPairs_lower_bound_real`) [Теорема 21; использует 20]. ⟦equalLengthPairs_lower_bound_real⟧
Имеем: 2 ≤ |P| → (distances P).Nonempty (`ErdosDistinctDistances.distances_nonempty`) [Лемма 22; использует 1]. ⟦distances_nonempty⟧
Тогда 2 ≤ |P| → 1 ≤ D(P) (`ErdosDistinctDistances.one_le_card_distances`) [Лемма 23; использует 22]. ⟦one_le_card_distances⟧
Следовательно, d ≥ 3 ∧ ¬∃ c > 0, ∀ P, |P| ≥ 2 → c·|P|^{2/d} ≤ D(P) ⇒ ∃ (P_k), |P_k| ≥ 2, |P_k| → ∞, (1 + D(P_k)) / |P_k|^{2/d} → 0 (`ErdosDistinctDistances.failure_gives_regime`) [Теорема 24; использует 23]. ⟦failure_gives_regime⟧
Тогда (∀ k, |P_k| ≥ 2) ∧ (1 + D(P_k)) / |P_k|^{2/d} → 0 ⇒ ¬∃ c > 0, ∀ Q, |Q| ≥ 2 → c·|Q|^{2/d} ≤ D(Q) (`ErdosDistinctDistances.regime_precludes_bound`) [Теорема 25]. ⟦regime_precludes_bound⟧
