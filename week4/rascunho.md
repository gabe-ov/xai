### 🧩 **Slides 1–3: Saliency Maps (Simonyan et al., 2014)**

---

#### **Slide 1 — Ideia e motivação**

**Título:** *Saliency Map — Visualizando a influência dos pixels na decisão da rede*

**Conteúdo:**

* Técnica pioneira em *Explainable AI* baseada em gradiente.
* Mostra **quais pixels da imagem afetam mais o score de uma classe específica**.
* Utiliza o gradiente do score da classe ( S_c ) em relação aos pixels de entrada.
* Resultado: uma imagem em tons de cinza, onde **regiões claras indicam maior influência**.

**Sugestão de fala:**

> “O Saliency Map foi uma das primeiras tentativas de abrir a caixa-preta das redes neurais.
> Ele mostra, pixel a pixel, o quanto cada parte da imagem contribui para a classificação.
> Basicamente, se eu mexer um pouco nesse pixel, quanto o modelo muda a confiança naquela classe?”

---

#### **Slide 2 — Como funciona**

**Título:** *Cálculo e interpretação do Saliency Map*

**Conteúdo:**

1. A imagem passa pela rede (forward pass) → gera-se o score ( S_c ).
2. Calcula-se o gradiente ( \frac{\partial S_c}{\partial I} ) (backward pass).
3. Cada pixel recebe um valor proporcional à sua influência.
4. O mapa é normalizado → tons de cinza ou cores para visualização.
5. **Branco = pixels críticos**, **preto = pixels neutros**.

**Sugestão de fala:**

> “Aqui, o modelo calcula a derivada do score em relação à imagem.
> Essa derivada mostra o quanto o score muda se cada pixel mudar um pouco.
> Assim, criamos uma espécie de ‘mapa de sensibilidade’, que indica onde a rede mais depende da imagem.”

---

#### **Slide 3 — Aplicações e limitações**

**Título:** *O que o Saliency Map revela (e o que não revela)*

**Conteúdo:**

* 🧩 Aplicações:

  * Diagnóstico de erros e vieses (ver onde o modelo olha).
  * Segmentação fraca de objetos.
  * Interpretação de CNNs sem alterar arquitetura.
* ⚠️ Limitações:

  * Mapas **difusos** (pouco localizados).
  * **Sensíveis ao ruído**.
  * **Não class-discriminativos** — podem destacar regiões comuns a várias classes.

**Sugestão de fala:**

> “O Saliency Map é ótimo para ver sensibilidade global, mas tem limitações.
> Ele pode iluminar áreas irrelevantes, como o fundo, e é muito sensível a ruídos.
> Por isso, ele é útil para entender *o que afeta o modelo*, mas não necessariamente *o que define uma classe específica*.”

---

### 🔥 **Slides 4–6: Grad-CAM (Selvaraju et al., 2017)**

---

#### **Slide 4 — Ideia e propósito**

**Título:** *Grad-CAM — Onde a rede está olhando*

**Conteúdo:**

* Técnica de explicabilidade baseada nas **camadas convolucionais**.
* Identifica **regiões da imagem que mais contribuíram para uma classe específica**.
* Usa o gradiente do score ( S_c ) em relação às **ativ. da última camada convolucional**.
* Resultado: um **heatmap colorido** indicando as regiões mais importantes.

**Sugestão de fala:**

> “O Grad-CAM não olha pixel a pixel, mas região por região.
> Ele identifica *onde* a rede concentrou sua atenção, ou seja, as partes da imagem que mais ativaram os detectores internos — as chamadas feature maps.”

---

#### **Slide 5 — Como funciona**

**Título:** *Fluxo do Grad-CAM*

**Conteúdo:**

1. Calcula-se o gradiente ( \frac{\partial S_c}{\partial A_k} ), onde ( A_k ) é o k-ésimo feature map.
2. Faz-se a média global dos gradientes → peso ( \alpha_k ) (importância do mapa).
3. Combina-se os mapas ponderados:
   [
   L_{Grad-CAM} = ReLU\left(\sum_k \alpha_k A_k\right)
   ]
4. Interpola-se o mapa para o tamanho da imagem original.
5. Sobrepõe-se à imagem como um **heatmap de atenção**.

**Sugestão de fala:**

> “O Grad-CAM mede o quanto cada mapa de características da CNN influencia o score da classe.
> Depois, ele faz uma média ponderada, combinando esses mapas — quanto mais vermelho, mais relevante para a classe.
> Assim, vemos as partes da imagem que mais sustentam a decisão do modelo.”

---

#### **Slide 6 — Aplicações, Guided Grad-CAM e limitações**

**Título:** *Por que o Grad-CAM é tão usado*

**Conteúdo:**

* ✅ **Vantagens:**

  * Class-discriminativo (explica uma classe específica).
  * Fácil de interpretar visualmente.
  * Não precisa alterar o modelo.
* ✨ **Guided Grad-CAM:**

  * Combina Grad-CAM (localização) + Guided Backprop (detalhes finos).
  * Gera mapas precisos e ricos em textura.
* ⚠️ **Limitações:**

  * Resolução limitada (depende da última camada conv).
  * Resultados variam com a camada escolhida.

**Sugestão de fala:**

> “O Grad-CAM é o método mais intuitivo para ver onde a rede olhou.
> E com o Guided Grad-CAM, podemos unir detalhe e localização.
> A única limitação é a resolução — as últimas camadas são pequenas, então o mapa final é ampliado.”

---

### ⚖️ **Slide 7 — Comparativo final: Saliency Map vs Grad-CAM**

**Título:** *Comparando Saliency Map e Grad-CAM*

| Aspecto              | **Saliency Map**         | **Grad-CAM**                             |
| -------------------- | ------------------------ | ---------------------------------------- |
| Base                 | Gradiente nos **pixels** | Gradiente nas **camadas convolucionais** |
| Tipo de explicação   | Sensibilidade global     | Atenção localizada                       |
| Resolução            | Alta, porém difusa       | Baixa, porém semântica                   |
| Class-discriminativo | ❌ Nem sempre             | ✅ Sim                                    |
| Interpretação visual | Complexa e ruidosa       | Clara e focada                           |
| Melhor para          | Diagnóstico detalhado    | Interpretação humana e visualização      |
| Exemplo visual       | Contorno do corpo        | Cabeça do animal / foco do objeto        |

**Sugestão de fala:**

> “Os dois métodos são complementares:
> O Saliency Map mostra a sensibilidade geral — o que afeta a rede em nível de pixel.
> O Grad-CAM mostra onde a rede realmente olhou para reconhecer a classe.
> Juntos, eles permitem entender tanto *como* quanto *onde* a rede toma suas decisões.”
