## **1️⃣ LIME (Local Interpretable Model-agnostic Explanations)**

**Objetivo:** explicar o comportamento do modelo **localmente**, ou seja, para **uma previsão específica**.

**Como funciona:**

1. Escolhe uma amostra (uma linha do seu dataset).
2. Gera **variações (perturbações)** dessa amostra – pequenas mudanças nas features.
3. Usa o modelo original para predizer essas novas amostras.
4. Ajusta um **modelo simples e interpretável** (como regressão linear ou árvore rasa) nessas amostras perturbadas.
5. As **features mais importantes para aquela previsão** são as que mais influenciam o modelo simples.

**Características:**

* Explicações **locais**: apenas para a amostra em questão.
* Modelo **agnóstico**: funciona com qualquer modelo (regressão, árvore, rede neural, etc.).
* Sensível a **como as perturbações são geradas** – resultados podem variar.
* Não garante consistência global: duas amostras próximas podem ter explicações diferentes.

**Vantagem:** rápido e fácil de implementar, bom para explicar uma previsão específica.
**Desvantagem:** só explica **localmente**, não garante consistência global do modelo.

---

## **2️⃣ SHAP (SHapley Additive exPlanations)**

**Objetivo:** explicar previsões do modelo de forma **consistente**, usando conceitos da **Teoria dos Jogos**.

**Como funciona:**

1. Trata cada feature como um “jogador” que contribui para o valor da predição.
2. Calcula o **valor marginal médio** de cada feature considerando **todas as combinações possíveis** de features.
3. A soma das contribuições (valores SHAP) + o valor esperado do modelo = predição do modelo.

**Características:**

* Explicações podem ser **locais ou globais**.
* Baseado em **Shapley values** da Teoria dos Jogos – matematicamente consistente.
* Pode capturar **interações entre features**.
* Mais custoso computacionalmente, principalmente para muitos atributos ou modelos complexos.

**Vantagem:** consistência garantida, explica cada feature de forma “justa”, aplicável para análises globais ou locais.
**Desvantagem:** pode ser lento em modelos grandes ou datasets grandes.

---

## **3️⃣ Principais diferenças LIME vs SHAP**

| Característica          | LIME                                 | SHAP                                                        |
| ----------------------- | ------------------------------------ | ----------------------------------------------------------- |
| Tipo de explicação      | Local (uma previsão específica)      | Local ou global                                             |
| Base teórica            | Regressão local em dados perturbados | Teoria dos Jogos (Shapley values)                           |
| Consistência            | Não garante consistência global      | Consistente, soma das contribuições = predição              |
| Interpretação           | Fácil e rápida                       | Mais matemática, mas mais precisa                           |
| Sensível a perturbações | Sim                                  | Menos sensível                                              |
| Custo computacional     | Baixo a médio                        | Médio a alto                                                |
| Suporta modelos         | Qualquer (model-agnostic)            | Qualquer (model-agnostic) e alguns específicos mais rápidos |

---

### **Resumo intuitivo:**

* **LIME:** “Vamos entender só essa previsão, aproximando o modelo complicado por um modelo simples localmente.”
* **SHAP:** “Vamos calcular quanto cada feature **realmente contribuiu** para essa previsão, de forma justa, considerando todas as combinações possíveis.”

> Se você quiser **uma analogia visual**, imagine uma predição como uma pizza:
>
> * LIME escolhe uma fatia da pizza e finge que ela representa tudo (local).
> * SHAP divide a pizza em todas as fatias considerando como cada ingrediente contribuiu para o sabor total (justo e consistente).
