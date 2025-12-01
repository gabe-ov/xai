## 🖼️ SLIDE 1 — **Introdução e Motivação**

**Título:**

> Quantifying Attention Flow in Transformers (Abnar & Zuidema, 2020)

**Conteúdo:**

* O artigo investiga se os **pesos de atenção** dos Transformers realmente indicam **importância dos tokens de entrada**.
* Propõe duas novas maneiras de **rastrear o fluxo de informação**:

  * **Attention Rollout**
  * **Attention Flow**

**Fala sugerida:**

> “O objetivo deste trabalho é entender melhor como a informação flui dentro dos Transformers.
> Os autores mostram que os pesos de atenção brutos nem sempre refletem a importância real dos tokens — e propõem duas novas formas de medir isso, chamadas *rollout* e *flow*.”

---

## 🧱 SLIDE 2 — **O Problema com “Atenção como Explicação”**

**Título:**

> A atenção bruta pode enganar

**Conteúdo:**

* Atenções nas camadas superiores já são **misturas de muitos tokens**.
* Pesos altos nem sempre indicam **relação causal real**.
* É difícil saber **quais tokens realmente influenciaram a saída final**.

**Figura sugerida:**
➡️ Use **Figura 2 do paper** (“Raw Attention Maps for the CLS Token”).
Mostra o `<CLS>` prestando atenção uniformemente nas camadas superiores.

**Fala sugerida:**

> “Nas camadas iniciais, o token `<CLS>` presta atenção em partes específicas da frase.
> Mas nas camadas finais, a atenção parece se espalhar — e perde interpretabilidade.
> Os autores mostram que apenas olhar a última camada não diz muita coisa.”

---

## ⚙️ SLIDE 3 — **Método 1: Attention Rollout**

**Título:**

> Propagando a atenção através das camadas

**Conteúdo:**

* Cada camada tem matriz ( A^{(l)} ) de tamanho (n \times n).
* Adiciona-se a identidade (skip connections):
  [
  A'^{(l)} = 0.5A^{(l)} + 0.5I
  ]
* Multiplica-se camada por camada:
  [
  R = A'^{(L)} \times A'^{(L-1)} \times ... \times A'^{(1)}
  ]
* A linha correspondente ao `<CLS>` mostra **quanto cada token original contribuiu** para a saída final.

**Figura sugerida:**
➡️ Use a **parte (b) da Figura 3** — “Attention Rollout”.

**Fala sugerida:**

> “O rollout é como seguir o rastro da informação multiplicando as atenções entre camadas.
> Assim, conseguimos ver quanto de cada token inicial chega ao `<CLS>` no final.
> É uma forma linear de medir influência acumulada.”

---

## 🌊 SLIDE 4 — **Método 2: Attention Flow**

**Título:**

> Modelando o Transformer como uma rede de fluxo

**Conteúdo:**

* Cada token em cada camada é um **nó**.
* Cada conexão de atenção é uma **aresta com capacidade** (peso).
* O `<CLS>` final é o **nó de origem (source)**.
* Os tokens de entrada são os **nós de destino (sinks)**.
* Calcula-se o **fluxo máximo** de informação até cada token de entrada.

**Figura sugerida:**
➡️ Use a **parte (c) da Figura 3** — “Attention Flow”.

**Fala sugerida:**

> “Aqui o modelo é tratado como um grafo.
> O Attention Flow calcula quanto da informação do `<CLS>` pode fluir de volta até cada token original, considerando as capacidades das conexões.
> É como simular o caminho da informação pela rede.”



* Cada camada do Transformer é tratada como um **grafo direcionado**
  ( G = (V, E) ), onde:

  * **V:** tokens (nós)
  * **E:** atenções entre tokens (arestas)
  * **c₍ᵤᵥ₎:** capacidade = peso de atenção
  * **f₍ᵤᵥ₎:** fluxo = informação que realmente passa
  * **s:** token de saída (ex: `[CLS]`), **t:** token de entrada

* Restrições:

  * Capacidade: ( f_{uv} ≤ c_{uv} )
  * Conservação: fluxo que entra = fluxo que sai (exceto em s e t)

* Objetivo:
  Calcular **quanto da informação do token de saída pode ser rastreada até cada token de entrada**,
  aplicando um **algoritmo de fluxo máximo** (Cormen et al., 2009).


---

## 📊 SLIDE 5 — **Resultados e Interpretação das Figuras**

**Título:**

> Visualizando o fluxo de informação

**Conteúdo:**

* As figuras mostram a **atenção do `<CLS>`** em cada camada.
* As cores indicam a **intensidade (0 a 1)**.
* O rollout e o flow geram mapas **mais interpretáveis** do que a atenção bruta.
* No BERT-base (24 camadas), o método identifica corretamente **relações semânticas** (ex: pronomes → nomes).

**Figuras sugeridas:**

* Figura 3 (comparação raw × rollout × flow)
* Figura 4 (exemplo de pronoun resolution)

**Fala sugerida:**

> “Os resultados mostram que, enquanto a atenção bruta é confusa, o rollout e o flow destacam tokens relevantes.
> No BERT, por exemplo, o modelo foca no nome correto quando resolve pronomes, o que demonstra que esses métodos capturam melhor o fluxo de informação real.”

---

## 🧠 SLIDE 6 — **Conclusões**

**Título:**

> Conclusões e impacto

**Conteúdo:**

* **Problema:** atenção bruta não é explicação confiável.
* **Soluções propostas:**

  * *Rollout* → propaga atenções multiplicando camadas.
  * *Flow* → modela a rede como fluxo máximo.
* **Contribuição:**

  * Melhora a **interpretabilidade** dos Transformers.
  * Ferramenta útil para **diagnóstico e visualização**.
* **Não melhora performance**, mas **ajuda a entender o modelo.**

**Fala sugerida:**

> “Esses dois métodos mostram que é possível enxergar o Transformer como um sistema de fluxo de informação.
