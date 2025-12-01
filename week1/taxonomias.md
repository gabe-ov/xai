## 🧭 TAXONOMIA DAS TÉCNICAS DE XAI

O artigo *SurveyXAI (2024)* apresenta quatro grandes eixos de classificação:

| Eixo                      | Explica o quê                                                         | Exemplos de técnicas                |
| ------------------------- | --------------------------------------------------------------------- | ----------------------------------- |
| 1️⃣ Escopo                | O **quanto** da decisão o método explica (tudo ou um caso específico) | Local × Global                      |
| 2️⃣ Momento de aplicação  | **Quando** a explicação é feita (durante ou depois do treino)         | Ante-hoc × Post-hoc                 |
| 3️⃣ Dependência do modelo | Se a técnica depende da **arquitetura interna**                       | Model-specific × Model-agnostic     |
| 4️⃣ Abordagem algorítmica | **Como** a explicação é calculada                                     | Perturbation-based × Gradient-based |

Vamos agora ver **cada eixo com exemplos e situações reais** 👇

---

### 🧩 1️⃣ Escopo — *Local vs Global*

| Tipo       | Explica o quê                                                        | Exemplo prático                                              |
| ---------- | -------------------------------------------------------------------- | ------------------------------------------------------------ |
| **Local**  | Explica **uma decisão específica** do modelo (um único exemplo)      | “Por que o modelo negou o crédito do João?”                  |
| **Global** | Explica o **comportamento geral** do modelo (padrões e pesos médios) | “Quais fatores influenciam a aprovação de crédito em geral?” |

**🧠 Exemplos técnicos:**

* **LIME** → local → gera explicação caso a caso.
* **SHAP** → pode ser local (para uma predição) ou global (média das contribuições).
* **Decision Tree feature importance** → global → mostra a importância média de cada variável.

**📊 Analogia:**
Local é “por que esse paciente teve diagnóstico X”;
Global é “quais sintomas o modelo mais valoriza para todos os pacientes”.

---

### ⏱️ 2️⃣ Momento de aplicação — *Ante-hoc vs Post-hoc*

| Tipo         | Quando ocorre                                                    | Exemplo prático                              |
| ------------ | ---------------------------------------------------------------- | -------------------------------------------- |
| **Ante-hoc** | O modelo **já nasce explicável**, a explicação é parte do design | Uma árvore de decisão: já é transparente.    |
| **Post-hoc** | A explicação é **gerada depois**, sobre um modelo “caixa-preta”  | Aplicar LIME em uma rede neural já treinada. |

**🧠 Exemplos técnicos:**

* **Ante-hoc:** Decision Tree, Linear Regression, Generalized Additive Models (GAMs).
* **Post-hoc:** LIME, SHAP, Grad-CAM, Counterfactuals.

**📊 Analogia:**
Ante-hoc é projetar um carro com capô de vidro (você vê o motor funcionando).
Post-hoc é abrir o carro pronto e colocar sensores para tentar entender o motor.

---

### 🧱 3️⃣ Dependência do modelo — *Model-agnostic vs Model-specific*

| Tipo               | Depende da arquitetura?                                  | Exemplo prático                                                                       |
| ------------------ | -------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **Model-agnostic** | Funciona com qualquer modelo (árvore, rede, SVM, etc.)   | LIME e SHAP                                                                           |
| **Model-specific** | Só funciona para um tipo específico de rede ou algoritmo | Grad-CAM (para CNNs), LRP (para redes neurais), Attention Rollout (para Transformers) |

**🧠 Exemplos técnicos:**

* **Model-agnostic:** LIME cria um modelo simples local para qualquer black box.
* **Model-specific:** CAM analisa os pesos de camadas convolucionais — só faz sentido em CNNs.

**📊 Analogia:**
Model-agnostic é como um **raio-x universal** que funciona em qualquer corpo;
Model-specific é como um **exame especializado** (como um EEG) — só serve para cérebros, não para o corpo todo.

---

### ⚙️ 4️⃣ Abordagem algorítmica — *Perturbation-based vs Gradient-based*

| Tipo                   | Como calcula a explicação                                     | Exemplo prático                          |
| ---------------------- | ------------------------------------------------------------- | ---------------------------------------- |
| **Perturbation-based** | Faz pequenas alterações no input e observa como a saída muda  | LIME, SHAP, Counterfactuals              |
| **Gradient-based**     | Calcula o gradiente da saída em relação à entrada (derivadas) | Saliency Maps, Integrated Gradients, LRP |

**🧠 Exemplos técnicos:**

* **Perturbation:** Tira uma feature (ex: “idade”) e vê o quanto a predição muda.
* **Gradient:** Mede “o quanto a saída muda” quando a entrada é alterada infinitesimalmente.

**📊 Analogia:**
Perturbation é como testar um carro desligando sensores e vendo o impacto.
Gradient é como medir **a sensibilidade** do carro a cada sensor com um multímetro.

---

### 💬 Exemplo prático unindo tudo

**Caso real:** IA para prever câncer em imagens de raio-X.

| Técnica           | Tipo                                                   | Explicação                                                                      |
| ----------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------- |
| **Decision Tree** | Ante-hoc, Global                                       | O modelo mostra regras simples (“se densidade > X, então câncer”).              |
| **LIME**          | Post-hoc, Local, Model-agnostic, Perturbation          | Mostra por que *essa imagem específica* foi classificada como positiva.         |
| **Grad-CAM**      | Post-hoc, Local, Model-specific, Gradient              | Destaca a região da imagem onde a CNN focou (ex: nódulo no pulmão).             |
| **SHAP**          | Post-hoc, Global e Local, Model-agnostic, Perturbation | Mostra quanto cada pixel/feature contribui para o resultado médio e individual. |

---

### 🧩 Conclusão

> As **taxonomias de XAI** não são apenas classificações teóricas —
> elas ajudam a escolher **a ferramenta certa para o problema certo**.

* Quer entender **um caso específico**? → Use **LIME, SHAP local, CAM**.
* Quer entender **como o modelo pensa em geral**? → Use **SHAP global, feature importance**.
* Quer que o modelo já seja **transparente por design**? → Use **modelos ante-hoc** como árvores ou regressões.
* Trabalha com **redes neurais complexas**? → Use **técnicas baseadas em gradiente**.

---

Se quiser, posso montar um **quadro comparativo completo (em Markdown ou LaTeX)** com todas essas categorias, exemplos, vantagens e limitações — ótimo pra usar em paper, relatório ou aula.
Quer que eu monte?
