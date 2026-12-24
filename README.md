# Trissecção Exata do Ângulo Central de Polígonos Regulares Inscritos ($n = 5$ e $n = 7$)

**Autoria:** [TerruelC17](https://github.com/TerruelC17)  
**Área:** Geometria Euclidiana / Construções com Régua Não Graduada e Compasso

---

## Visão Geral

Este repositório documenta um método geométrico unificado e minimalista para realizar a **trissecção exata do ângulo central** de um **heptágono regular ($n = 7$)** e de um **pentágono regular ($n = 5$)** previamente inscritos em uma circunferência, utilizando exclusivamente **régua não graduada e compasso**.

Embora o Teorema de Gauss-Wantzel estabeleça a impossibilidade de construir o heptágono regular a partir do zero com régua e compasso, uma vez que o polígono é fornecido, a combinação de sua simetria diametral com um único arco de abertura igual ao raio da circunferência circunscrita permite isolar exatamente $\frac{1}{3}$ do seu ângulo central.

---

## Algoritmo Unificado de Construção

Dado um polígono regular de $n$ lados ímpares ($n = 5$ ou $n = 7$) inscrito em uma circunferência de centro $O$ e raio $R$:

1. **Nomeação dos vértices:** Nomeie os vértices consecutivos em sentido anti-horário a partir do topo como $A, B, C, \dots$
2. **Eixo de simetria diametral:** Trace o diâmetro partindo do vértice $A$ tocando a circunferência no ponto **$H$**.
3. **Arco de raio unitário:** Com a ponta seca do compasso em **$H$** e abertura igual ao raio **$HO$**, trace um arco que passe pelo centro $O$ e intercepte a circunferência no ponto **$L$** (situado a $60^\circ$ de $H$, ou seja, a $120^\circ$ de $A$).
4. **Extração da terça parte:** A corda e o arco **$CL$** compreendidos entre o terceiro vértice $C$ e o ponto de interseção $L$ medem **rigorosamente $\frac{1}{3}$ do ângulo central** do polígono ($\frac{360^\circ}{3n}$).
5. **Transporte para o ângulo central:** Com abertura de compasso igual à corda $CL$, marque os pontos $P$ e $Q$ sobre o arco $AB$, dividindo o ângulo central $\angle AOB$ em três setores rigorosamente iguais.

---

## Demonstrações Matemáticas

![Trissecção do Ângulo Central do Heptágono Regular](./trissecao_heptagono_pentagono_TerruelC17.svg)

### Caso 1: Heptágono Regular ($n = 7$)

* **Ângulo central do heptágono:** $\theta_7 = \frac{360^\circ}{7} \approx 51,4286^\circ$
* **Terça parte desejada:** $\frac{\theta_7}{3} = \frac{360^\circ}{21} = \frac{120^\circ}{7} \approx 17,1429^\circ$
* **Posição angular do vértice $C$ (a partir de $A$):**
  $$\alpha_C = 2 \times \frac{360^\circ}{7} = \frac{720^\circ}{7}$$
* **Posição angular do ponto $L$ (a partir de $A$):** Como $\triangle OHL$ é equilátero ($OH = OL = HL = R$), $\angle HOL = 60^\circ$. Logo:
  $$\alpha_L = 180^\circ - 60^\circ = 120^\circ = \frac{840^\circ}{7}$$
* **Medida exata do arco $CL$:**
  $$\text{Arco } CL = \alpha_L - \alpha_C = \frac{840^\circ}{7} - \frac{720^\circ}{7} = \mathbf{\frac{120^\circ}{7}} = \frac{1}{3}\left(\frac{360^\circ}{7}\right)$$

---

### Caso 2: Pentágono Regular ($n = 5$)

* **Ângulo central do pentágono:** $\theta_5 = \frac{360^\circ}{5} = 72^\circ$
* **Terça parte desejada:** $\frac{\theta_5}{3} = \frac{72^\circ}{3} = 24^\circ$
* **Posição angular do vértice $C$ (a partir de $A$):**
  $$\alpha_C = 2 \times 72^\circ = 144^\circ$$
* **Posição angular do ponto $L$ (a partir de $A$):**
  $$\alpha_L = 180^\circ - 60^\circ = 120^\circ$$
* **Medida exata do arco $CL$:**
  $$\text{Arco } CL = \alpha_C - \alpha_L = 144^\circ - 120^\circ = \mathbf{24^\circ} = \frac{1}{3}(72^\circ)$$

---

## Generalização Teórica

Para qualquer polígono regular inscrito de $n$ lados tal que $\text{mdc}(n, 3) = 1$, a diferença angular entre o arco de $120^\circ$ (obtido diretamente pelo arco de centro $H$ e raio $HO$) e o múltiplo inteiro mais próximo de $\frac{360^\circ}{n}$ gera um ângulo múltiplo de $\frac{360^\circ}{3n}$, garantindo a construtibilidade da trissecção exata com régua e compasso.

## Resumo

## Generalização Teórica

O método aplica-se a **qualquer polígono regular inscrito de $n$ lados** cujo número de lados não seja múltiplo de $3$, ou seja, $\text{mdc}(n, 3) = 1$.

Ao nomear os vértices consecutivos em sentido anti-horário a partir de $V_0 = A$, a posição angular do vértice de índice $k$ em relação a $A$ é dada por:
$$\alpha_k = k \cdot \frac{360^\circ}{n}$$

Como o ponto $L$ sempre fixa um arco de $\alpha_L = 120^\circ = \frac{n \cdot 120^\circ}{n}$ a partir de $A$, a diferença angular entre $L$ e um vértice $V_k$ é:
$$\Delta\alpha = \left| \frac{n \cdot 120^\circ}{n} - \frac{3k \cdot 120^\circ}{n} \right| = |n - 3k| \cdot \frac{120^\circ}{n}$$

Para isolar **diretamente** a terça parte exata do ângulo central ($\frac{360^\circ}{3n} = \frac{120^\circ}{n}$), basta escolher o vértice $V_k$ tal que $|n - 3k| = 1$:

* **Caso $n \equiv 1 \pmod 3$** (ex.: $n = 4, 7, 10, 13\dots$): escolhe-se o vértice de índice $k = \frac{n - 1}{3}$, obtendo $\Delta\alpha = 120^\circ - \alpha_k = \frac{120^\circ}{n}$.
* **Caso $n \equiv 2 \pmod 3$** (ex.: $n = 5, 8, 11, 14\dots$): escolhe-se o vértice de índice $k = \frac{n + 1}{3}$, obtendo $\Delta\alpha = \alpha_k - 120^\circ = \frac{120^\circ}{n}$.

*(Nota: Quando $n$ é múltiplo de $3$, tem-se $n = 3k$, fazendo com que o ponto $L$ coincida exatamente com o vértice $V_k$ e resultando em $\Delta\alpha = 0^\circ$. Nesses casos, a trissecção do ângulo central de $3k$ lados não é construtível apenas com régua e compasso — como ocorre para o triângulo equilátero, $n = 3$, em que trisseccionar $120^\circ$ exigiria construir um ângulo de $40^\circ$, equivalente ao eneágono regular.)*

