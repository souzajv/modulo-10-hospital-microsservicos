# Módulo 10 — Teoria de Grafos: microsserviços hospitalares

Atividade ponderada de Matemática (Engenharia de Software, 3º ano).

---

## Enunciado

Sistema de gestão hospitalar com 5 microsserviços que se comunicam via APIs REST:

| Símbolo | Microsserviço |
|---------|---------------|
| A | Atendimento (Recepção) |
| B | Triagem (Enfermagem) |
| C | Consultório Médico |
| D | Laboratório de Exames |
| E | Faturamento |

**Regras de comunicação:**

1. **A** chama **B** e **E** em paralelo.
2. **B** envia para **C** e pode chamar **D** (exames urgentes).
3. **C** chama a si mesmo (**C**), **D** e **E**.
4. **D** envia custos para **E** e devolve resultados para **C**.
5. **E** notifica **A** em caso de pendências financeiras.

---

## a) Grafo direcionado (3,0 pts)

Modelei a arquitetura como um **dígrafo** $D = (V, A)$, em que cada arco de $X$ para $Y$ representa uma chamada REST de $X$ para $Y$.

**Conjunto de vértices:**

$$
V = \{A, B, C, D, E\}
$$

Extraí os arcos das cinco regras:

| Origem | Arcos |
|--------|-------|
| A | A→B, A→E |
| B | B→C, B→D |
| C | C→C, C→D, C→E |
| D | D→C, D→E |
| E | E→A |

**Conjunto de arcos:**

$$
A = \{A\!\to\!B,\ A\!\to\!E,\ B\!\to\!C,\ B\!\to\!D,\ C\!\to\!C,\ C\!\to\!D,\ C\!\to\!E,\ D\!\to\!C,\ D\!\to\!E,\ E\!\to\!A\}
$$

Total: **10 arcos** (incluindo o laço C→C de auto-salvamento).

![Dígrafo dos microsserviços hospitalares](assets/01-digrafo-microsservicos.png)

---

## b) Matriz de adjacência (2,5 pts)

Montei a matriz na ordem alfabética **A, B, C, D, E**. Cada **linha** é a origem e cada **coluna** é o destino: entrada 1 se existe arco $i \to j$.

![Matriz de adjacência do dígrafo](assets/02-matriz-adjacencia.png)

**Linha A:**

$$
(0,\ 1,\ 0,\ 0,\ 1)
$$

**Linha B:**

$$
(0,\ 0,\ 1,\ 1,\ 0)
$$

**Linha C:**

$$
(0,\ 0,\ 1,\ 1,\ 1)
$$

**Linha D:**

$$
(0,\ 0,\ 1,\ 0,\ 1)
$$

**Linha E:**

$$
(1,\ 0,\ 0,\ 0,\ 0)
$$

**Matriz completa:**

$$
\begin{pmatrix}
0 & 1 & 0 & 0 & 1 \\
0 & 0 & 1 & 1 & 0 \\
0 & 0 & 1 & 1 & 1 \\
0 & 0 & 1 & 0 & 1 \\
1 & 0 & 0 & 0 & 0
\end{pmatrix}
$$

A matriz **não é simétrica** (grafo direcionado). Na diagonal, apenas $a_{CC} = 1$ (laço em C).

---

## c) Grau de entrada e grau de saída (2,5 pts)

Calculei:

- **Grau de saída** $d^{+}(v)$ = soma da **linha** de $v$ (arcos que saem)
- **Grau de entrada** $d^{-}(v)$ = soma da **coluna** de $v$ (arcos que chegam, incluindo laços)

![Graus de entrada e saída](assets/03-graus-in-out.png)

| Vértice | Microsserviço | d⁻ (in) | d⁺ (out) | Origens | Destinos |
|---------|---------------|---------|----------|---------|----------|
| A | Atendimento | 1 | 2 | E | B, E |
| B | Triagem | 1 | 2 | A | C, D |
| C | Consultório | 3 | 3 | B, D, C (laço) | C, D, E |
| D | Laboratório | 2 | 2 | B, C | C, E |
| E | Faturamento | 3 | 1 | A, C, D | A |

**Conferência:**

$$
\sum d^{+} = \sum d^{-} = 10
$$

O valor 10 coincide com o número de arcos do dígrafo.

### Gargalo

No **grau de entrada formal**, **C e E empatam com** $d^{-} = 3$ (o laço C→C conta em $d^{-}(C)$).

Analisando apenas **requisições de outros microsserviços**:

- **E** recebe 3 chamadas externas (de A, C e D)
- **C** recebe 2 chamadas externas (de B e D), além do laço interno

Portanto, **E (Faturamento)** é o microsserviço com **maior risco de gargalo** por concentrar o maior volume de APIs entre serviços distintos.

---

## d) Ciclos e Distributed Monolith (2,0 pts)

### Ciclos identificados

| # | Sequência |
|---|-----------|
| 1 | C → C |
| 2 | C → D → C |
| 3 | E → A → E |
| 4 | E → A → B → C → E |
| 5 | E → A → B → D → E |
| 6 | E → A → B → D → C → E |
| 7 | C → E → A → B → C |

![Ciclos e riscos de arquitetura](assets/04-ciclos-arquitetura.png)

### Significado em Engenharia de Software

Fluxos **cíclicos** entre microsserviços indicam **dependências circulares**: os serviços do ciclo ficam logicamente acoplados. Quando são implantados separadamente, mas não podem evoluir de forma independente por causa dessas chamadas síncronas em loop, a arquitetura se aproxima de um **Distributed Monolith** (monólito distribuído).

### Riscos

1. **Falhas em cascata** — erro em E pode propagar pelo ciclo E → A → … → E
2. **Deploy acoplado** — mudança em um serviço do ciclo exige coordenação com os demais
3. **Timeouts e retries** — chamadas síncronas em ciclo podem gerar espera circular
4. **Hotspot** — E concentra 3 requisições externas recebidas
5. **Testes e observabilidade** — fluxos que “voltam” dificultam rastreamento e mocks

---

## Resumo

| Item | Resultado |
|------|-----------|
| a — Dígrafo | 5 vértices, 10 arcos direcionados |
| b — Matriz | $5 \times 5$, ordem A–E, não simétrica |
| c — Graus | $d^{-}(C) = d^{-}(E) = 3$; gargalo entre serviços: **E** |
| d — Ciclos | 7 ciclos; risco de **Distributed Monolith** |
