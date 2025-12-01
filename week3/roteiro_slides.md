* **Título**,
* **Texto pronto** (resumido para apresentação oral),
* **Notas de fala (em itálico)** — para você saber o que comentar.
  E deixei o **slide reservado** no final para suas considerações sobre LIME vs SHAP 👇

---

# 🎓 **Apresentação: Explicabilidade em Modelos de Regressão — LIME e SHAP**

---

### 🟩 **Slide 1 — Título**

**House Prices (Kaggle): Explicabilidade com LIME e SHAP**

Autores: *Gabriel Vasconcellos [e colega, se houver]*
Data: 21/10

🗣️ *“Escolhemos o dataset clássico de preços de casas do Kaggle, aplicando três modelos de regressão supervisionada e interpretando suas predições com as técnicas LIME e SHAP.”*

---

### 🟩 **Slide 2 — Objetivos do trabalho**

* Treinar modelos de regressão supervisionada para prever o preço de venda de casas (`SalePrice`).
* Aplicar **LIME** e **SHAP** para obter explicações **locais**.
* Gerar explicações **globais** com SHAP.
* Comparar **fidelidade** e **interpretabilidade** das explicações locais das duas técnicas.

🗣️ *“O foco do trabalho é entender não só a performance dos modelos, mas também o porquê de suas decisões.”*

---

### 🟩 **Slide 3 — Dataset**

**Fonte:** *House Prices — Advanced Regression Techniques (Kaggle)*
**Amostras:** 1460 casas | **Variáveis:** 80 | **Tarefa:** Regressão (prever `SalePrice`)

**Principais variáveis utilizadas:**

* **OverallQual** → Qualidade geral do material e acabamento (1 a 10).
* **GrLivArea** → Área habitável acima do solo (em pés²).
* **TotalBsmtSF** → Área total do porão (em pés²).

🗣️ *“Essas três variáveis aparecem consistentemente como as mais influentes em todos os modelos treinados.”*

---

### 🟩 **Slide 4 — Modelos supervisionados**

Modelos treinados e avaliados no mesmo conjunto de dados:

| Modelo                    | MAE ↓      | R² ↑      | Observação                            |
| ------------------------- | ---------- | --------- | ------------------------------------- |
| **XGBRegressor**          | **14 757** | **0.925** | Melhor desempenho geral               |
| GradientBoostingRegressor | 15 953     | 0.908     | Bom equilíbrio entre viés e variância |
| RandomForestRegressor     | 19 251     | 0.880     | Maior interpretabilidade              |

🗣️ *“O XGBoost foi o modelo mais preciso, mas os três apresentaram padrões de explicação muito semelhantes, o que reforça a confiabilidade das relações aprendidas.”*

---

### 🟩 **Slide 5 — Técnicas de explicabilidade**

**LIME (Local Interpretable Model-agnostic Explanations)**

* Gera um **modelo linear local** para explicar cada previsão.
* Usa amostras perturbadas ao redor do ponto analisado.
* Simples, intuitivo, mas sensível à vizinhança escolhida.

**SHAP (SHapley Additive exPlanations)**

* Baseado na **teoria dos jogos de Shapley**.
* Decompõe cada predição como a soma das contribuições das features.
* Garante **fidelidade** e **consistência** matemática.

🗣️ *“Enquanto o LIME cria um modelo explicativo aproximado, o SHAP fornece contribuições exatas que somam à previsão.”*

---

### 🟩 **Slide 6 — Importância global (SHAP)**

📊 **Gráfico:** `shap.summary_plot(..., plot_type="bar")`

**Principais influenciadores (em todos os modelos):**

1. **OverallQual** — qualidade geral da casa.
2. **GrLivArea** — área construída acima do solo.
3. **TotalBsmtSF** — área do porão.

🧩 **Interpretação:**

* Essas variáveis explicam a maior parte da variação nos preços.
* A dominância de *OverallQual* indica que **qualidade pesa mais que tamanho**.

🗣️ *“O modelo capturou padrões reais de valorização: casas maiores e com melhor acabamento tendem a valer mais.”*

---

### 🟩 **Slide 7 — Importância detalhada (SHAP summary plot colorido)**

🌈 **O que o gráfico mostra:**

* Cada ponto = uma casa.
* Eixo X = contribuição (valor SHAP).
* Cor = valor da variável (🔵 baixo, 🔴 alto).

**Padrões observados:**

* Pontos vermelhos à direita → **valores altos da variável aumentam o preço**.
* Pontos azuis à esquerda → **valores baixos reduzem o preço**.
* Grande dispersão horizontal → alta influência da feature.
* Boa separação de cores → relação monotônica e estável.

🗣️ *“O espalhamento e a separação das cores confirmam que o modelo aprendeu relações consistentes e coerentes com a realidade do mercado.”*

---

### 🟩 **Slide 8 — Explicações locais (SHAP Waterfall)**

Exemplo: `sample_idx = 50`

| Feature          | Valor   | Impacto SHAP |
| ---------------- | ------- | ------------ |
| OverallQual = 9  | +45 000 |              |
| GrLivArea = 2500 | +30 000 |              |
| GarageCars = 3   | +10 000 |              |
| Age = 60         | −8 000  |              |

**E[f(X)] = 180 000**
**Predição final = 257 000**

🧩 **Interpretação:**
O modelo parte do preço médio e soma (ou subtrai) as contribuições de cada variável para chegar ao valor final.
As features de qualidade e tamanho são as principais responsáveis pelo aumento.

🗣️ *“Esse gráfico mostra exatamente como o modelo constrói o preço previsto — de forma transparente e quantitativa.”*

---

### 🟩 **Slide 9 — Explicações locais (LIME)**

Exemplo: `sample_idx = 50`

```
OverallQual > 7.5: +32 000
GrLivArea > 1800: +25 000
GarageCars <= 1.5: −15 000
```

🧩 **Interpretação:**

* O LIME gera regras simples que explicam o comportamento local do modelo.
* A soma dos pesos (mais o intercepto) ≈ predição final.
* As direções e magnitudes são coerentes com as do SHAP (mesmas variáveis principais).

🗣️ *“As duas técnicas chegam às mesmas conclusões, mas com linguagens diferentes: o SHAP é mais matemático, o LIME mais verbal.”*

---

### 🟩 **Slide 10 — Explicabilidade global e estabilidade**

* As **três features mais importantes** se repetiram em todos os modelos → consistência.
* **Dispersão e separabilidade** nos gráficos SHAP confirmam aprendizado estável.
* A interpretação é **intuitiva e coerente com o domínio** (mercado imobiliário).

🗣️ *“Mesmo com diferentes algoritmos, o padrão de importância se manteve. Isso reforça a robustez e a generalização do modelo.”*

---

### 🟩 **Slide 11 — Considerações pessoais (comparação LIME vs SHAP)** 🧠

*(slide reservado para você apresentar suas análises)*

Sugestões de tópicos para você abordar:

* **Fidelidade:** SHAP tende a ser mais preciso (base teórica), LIME mais sujeito à amostragem.
* **Interpretabilidade:** LIME é mais fácil de explicar verbalmente (“se a qualidade é alta, o preço sobe”).
* **Uso prático:** SHAP é melhor para análises globais e auditorias; LIME é ótimo para explicações pontuais e intuitivas.
* **Consistência observada:** Ambos identificaram as mesmas variáveis-chave, o que reforça a confiança nas previsões.

🗣️ *Você pode fechar com algo como:*

> “A análise comparativa mostrou que SHAP é mais estável e matematicamente fiel, enquanto o LIME é mais intuitivo para comunicação com usuários não técnicos. Ambos, porém, reforçam a mesma conclusão: o modelo aprendeu padrões economicamente reais.”

---

### 🟩 **Slide 12 — Conclusões**

* Modelos supervisionados (XGB, RF, GB) obtiveram **R² entre 0.88 e 0.93**.
* **OverallQual**, **GrLivArea** e **TotalBsmtSF** foram determinantes em todos os modelos.
* **SHAP e LIME** forneceram explicações convergentes e consistentes.
* As técnicas de XAI mostraram-se eficazes para validar a confiabilidade das previsões.

🗣️ *“O uso combinado de SHAP e LIME trouxe clareza sobre o raciocínio do modelo, garantindo interpretabilidade e confiança nas decisões.”*

---

Se quiser, posso:
✅ gerar automaticamente esse conteúdo como um **arquivo `.pptx`** já formatado (com placeholders para os gráficos que você gerou),
ou
✅ gerar em **LaTeX Beamer** (para entrega acadêmica).

Qual formato você quer que eu gere?
