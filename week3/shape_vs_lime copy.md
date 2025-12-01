Perfeito 👍 Aqui vai um resumo formatado em **slides em LaTeX (beamer)** — um para cada artigo que você enviou (“LIME” e “SHAP”) — focando nas ideias-chave e comparações:

---

### **Slide 1 — LIME: “Why Should I Trust You?” (Ribeiro et al., 2016)**

**Contexto:**
Modelos complexos (e.g. redes neurais, ensembles) são caixas-pretas. Usuários precisam entender *por que* uma predição foi feita para poder confiar nela.

**Proposta:**

* **LIME (Local Interpretable Model-agnostic Explanations)**

  * Explica qualquer modelo de ML de forma local e interpretável.
  * Treina um modelo simples ( g ) (ex.: linear esparso) para aproximar o modelo original ( f ) **na vizinhança** de uma instância.

**Formulação:**
[
\xi(x) = \arg\min_{g \in G} L(f, g, \pi_x) + \Omega(g)
]

* ( L(f,g,\pi_x) ): fidelidade local ponderada pela proximidade ( \pi_x )
* ( \Omega(g) ): penalidade pela complexidade da explicação

**Características:**

* Modelo-agnóstico (não depende da estrutura de ( f ))
* Interpretação por *componentes compreensíveis* (palavras, super-pixels)
* Trade-off entre fidelidade local e interpretabilidade

**Extensão:**

* **SP-LIME (Submodular Pick):** Seleciona subconjunto de instâncias com explicações representativas para explicar o comportamento global do modelo.

**Resultados:**

* Explicações fiéis (>90% recall em features relevantes)
* Usuários não-especialistas conseguem:

  * Escolher o modelo que generaliza melhor
  * Detectar *data leakage* e *dataset shift*
  * Fazer *feature engineering* para melhorar o modelo

---

### **Slide 2 — SHAP: “A Unified Approach to Interpreting Model Predictions” (Lundberg & Lee, 2017)**

**Motivação:**
Diversos métodos de explicação existiam (LIME, DeepLIFT, LRP, Shapley Sampling…), mas sem uma estrutura unificada e com diferentes propriedades de consistência.

**Proposta:**

* **SHAP (SHapley Additive exPlanations):**

  * Unifica métodos de atribuição de importância de features.
  * Baseado na teoria dos valores de Shapley (cooperative game theory).

**Definição Geral:**
[
g(z') = \phi_0 + \sum_{i=1}^{M} \phi_i z'_i
]
onde ( z' \in {0,1}^M ) indica presença/ausência de features.

**Propriedades que definem SHAP (única solução):**

1. **Local accuracy:** ( f(x) = g(x') )
2. **Missingness:** se ( z'_i = 0 \Rightarrow \phi_i = 0 )
3. **Consistency:** se uma feature contribui mais no novo modelo, sua importância não deve diminuir.

**Principais métodos derivados:**

* **Kernel SHAP:** versão model-agnostic (regressão ponderada → valores de Shapley).
* **Deep SHAP:** combinação de DeepLIFT + Shapley para redes neurais.
* **Linear SHAP:** solução direta para modelos lineares.

**Resultados e vantagens:**

* Único método com garantia teórica de consistência e fidelidade local.
* Melhora eficiência e estabilidade das explicações comparado ao LIME.
* Mais alinhado com a intuição humana em estudos de usuário.

---

Quer que eu gere o **código em LaTeX beamer** completo (com slides prontos para compilar)? Posso incluir títulos, bullets e formatação visual (cores, blocos e referências).
