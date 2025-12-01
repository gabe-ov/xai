## 🧩 **Slide 1 — Contexto e motivação**

**Título:**

> Limitações dos modelos de linguagem em tarefas de raciocínio

**No slide (texto resumido):**

* LLMs como GPT-3 e PaLM atingem ótimo desempenho em compreensão e geração de texto.
* Mas falham em tarefas que exigem **raciocínio passo a passo** (matemático, lógico ou de senso comum).
* O artigo investiga se é possível **induzir raciocínio explícito** apenas alterando o formato do prompt.

---

**🗣️ Fala sugerida:**

> “Modelos de linguagem grandes são muito bons em reconhecer padrões e gerar texto,
> mas têm dificuldade quando a tarefa exige um raciocínio com várias etapas.
> O que esse trabalho propõe é algo simples: e se, em vez de pedir a resposta direta,
> a gente estimulasse o modelo a escrever o raciocínio antes da resposta final?”

---

## 💭 **Slide 2 — O que é Chain-of-Thought**

**Título:**

> A ideia do Chain-of-Thought prompting

**No slide:**

| Prompt padrão                                                                                    | Prompt com Chain-of-Thought                                                                                                                                            |
| ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Q:** Roger tem 5 bolas e compra 2 latas com 3 bolas cada. Quantas bolas ele tem? <br> **A:** 8 | **Q:** Roger tem 5 bolas e compra 2 latas com 3 bolas cada. Quantas bolas ele tem? <br> **A:** Ele começou com 5 bolas. 2 latas têm 6 bolas. 5 + 6 = 11. Resposta: 11. |

---

**🗣️ Fala sugerida:**

> “O Chain-of-Thought, ou CoT, é basicamente um tipo de prompt que inclui um raciocínio textual antes da resposta.
> No exemplo do artigo, em vez de responder ‘8’, o modelo é induzido a descrever o cálculo.
> Essa estrutura simples — pensar antes de responder — acaba melhorando muito a performance em tarefas que exigem lógica.”

---

## ⚙️ **Slide 3 — Metodologia**

**Título:**

> Como o CoT foi avaliado

**No slide:**

* **Modelos testados:** GPT-3 (175B), LaMDA (137B), PaLM (8B–540B).
* **Tarefas avaliadas:**

  * Raciocínio aritmético (GSM8K, SVAMP, AQuA)
  * Senso comum (CSQA, StrategyQA)
  * Raciocínio simbólico (BIG-Bench: *Last Letter*, *Coin Flip*)
* **Configuração:** prompts *few-shot*, com e sem raciocínio textual.
* **Métrica:** acurácia final + análise qualitativa das respostas.

---

**🗣️ Fala sugerida:**

> “Os autores testaram o CoT em três grupos de tarefas:
> raciocínio matemático, de senso comum e simbólico.
> Eles compararam os mesmos modelos e datasets, mudando apenas o tipo de prompt.
> Assim, foi possível medir se o ganho vinha realmente do raciocínio textual, e não do tamanho do modelo.”

---

## 📊 **Slide 4 — Resultados principais**

Você vai usar as **figuras originais (4 a 8)** aqui.
Pode deixá-las em sequência (num slide só com breves títulos)
ou apresentar em dois slides (4–5 juntas, 6–8 depois).

---

### 🔹 **Figura 4 — Raciocínio aritmético**

**🗣️ Fala sugerida:**

> “Na Figura 4, a gente vê o resultado para tarefas de aritmética, como o GSM8K.
> Modelos pequenos praticamente não se beneficiam do CoT.
> Mas, a partir de cerca de 100 bilhões de parâmetros, o ganho é muito claro —
> o PaLM 540B, por exemplo, praticamente dobra o desempenho.
> Isso mostra que o raciocínio em cadeia é uma habilidade que *emerge* com a escala.”

---

### 🔹 **Figura 5 — Estudos de ablação**

**🗣️ Fala sugerida:**

> “A Figura 5 confirma que o ganho não vem de gerar mais texto, mas do tipo de raciocínio.
> Eles testaram várias variações — escrever só a equação, explicar depois da resposta, aumentar o comprimento da saída —
> e apenas o verdadeiro Chain-of-Thought, com explicação antes da resposta, trouxe melhora consistente.”

---

### 🔹 **Figura 6 — Exemplos qualitativos**

**🗣️ Fala sugerida:**

> “Na Figura 6, os autores testam a robustez do Chain-of-Thought.
Eles variaram o estilo dos raciocínios — usando diferentes anotadores, raciocínios mais concisos e conjuntos de exemplos diferentes.
O resultado é que o desempenho se mantém praticamente inalterado,
o que mostra que o modelo realmente aprendeu a raciocinar em etapas,
e não apenas a imitar o estilo textual dos exemplos.”

---

### 🔹 **Figura 7 — Raciocínio de senso comum**

**🗣️ Fala sugerida:**

> “Aqui, o CoT também mostra ganhos em tarefas de senso comum,
> como o StrategyQA e o CSQA.
> O padrão é o mesmo: modelos pequenos não melhoram,
> mas nos grandes, o raciocínio passo a passo leva a respostas mais coerentes,
> chegando até a desempenho comparável ao humano em alguns casos.”

---

### 🔹 **Figura 8 — Raciocínio simbólico**

**🗣️ Fala sugerida:**

> “A Figura 8 mostra tarefas simbólicas, como concatenar letras ou simular giros de moeda.
> Sem CoT, o modelo perde coerência quando a sequência cresce.
> Com CoT, ele mantém o desempenho estável —
> o que indica que o método ajuda na generalização composicional e em sequências mais longas.”

---

## 🧭 **Slide 5 — Conclusões e impacto**

**Título:**

> Conclusões do estudo e implicações

**No slide:**

* O Chain-of-Thought melhora raciocínios multietapa sem alterar pesos do modelo.
* O efeito só aparece em modelos grandes → **habilidade emergente**.
* Gera respostas mais explicáveis e consistentes.
* Inspirou novas abordagens de raciocínio estruturado:

  * *Program-of-Thought*, *ReAct*, *Toolformer*, *Code Interpreter*.

---

**🗣️ Fala sugerida:**

> “Em resumo, o Chain-of-Thought mostrou que a forma de estruturar o prompt pode mudar completamente o comportamento do modelo.
> Ele revelou que o raciocínio é uma habilidade emergente em larga escala,
> e abriu caminho para técnicas mais recentes que combinam texto, código e ação.
> Hoje, praticamente todo trabalho sobre raciocínio em LLMs parte dessa ideia.”

---

## ✨ **Slide extra (opcional) — Síntese visual**

**Título:**

> Do texto ao raciocínio

**Visual:** (timeline simples)

```
Prompting padrão → Chain-of-Thought → Program-of-Thought → ReAct / Toolformer
```

**🗣️ Fala sugerida:**

> “O Chain-of-Thought foi o ponto de virada:
> a partir dele, os modelos deixaram de apenas gerar texto
> para realmente estruturar raciocínios, sejam eles linguísticos, simbólicos ou executáveis.”
