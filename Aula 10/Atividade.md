# Atividade — Laço FOR com IF/ELSE

## Orientações

Nesta atividade, vamos praticar o laço **`for`** junto com a estrutura de decisão **`if` / `else`**, em situações do dia a dia da **mecatrônica**.

Em todos os exercícios, a ideia é a mesma: o `for` **repete** a leitura de um equipamento, e o `if` / `else` **decide** o que fazer com cada leitura.

```text
for (repete para cada equipamento) {
    lê o valor
    if (condição) {
        ...
    } else {
        ...
    }
}
```

### Para cada exercício:

**1. Identifique as entradas.**

**2. Identifique o processamento.**

**3. Identifique a repetição e a condição.**

**4. Identifique as saídas.**

**5. Desenvolva o algoritmo.**

**6. Implemente a solução em C utilizando `for`, `if` e `else`.**

---

# 1. Atividade 1 — Teste de cilindros pneumáticos

Durante a manutenção preventiva de uma máquina, o técnico mede o **tempo de avanço** de cada cilindro pneumático. Um cilindro está em bom estado quando o tempo de avanço for **menor ou igual a 2,0 segundos**. Acima disso, o cilindro está **lento** e pode haver vazamento de ar.

A máquina possui **4 cilindros**. Faça um programa que leia o **tempo de avanço de cada um dos 4 cilindros**, informando:

- **CILINDRO OK**, se o tempo for menor ou igual a 2,0 s;
- **CILINDRO LENTO - VERIFICAR VAZAMENTO**, caso contrário.

### Exemplo de execução

```text
Tempo de avanco do cilindro 1 (s): 1.5
Cilindro 1: CILINDRO OK

Tempo de avanco do cilindro 2 (s): 2.0
Cilindro 2: CILINDRO OK

Tempo de avanco do cilindro 3 (s): 2.8
Cilindro 3: CILINDRO LENTO - VERIFICAR VAZAMENTO

Tempo de avanco do cilindro 4 (s): 1.2
Cilindro 4: CILINDRO OK
```

### Regra

```text
Tempo <= 2.0
     ↓
CILINDRO OK

Caso contrário
     ↓
CILINDRO LENTO - VERIFICAR VAZAMENTO
```

### Atenção

A quantidade de cilindros é **fixa**: o laço deve repetir exatamente **4 vezes**. Não é necessário pedir a quantidade ao usuário.

O tempo pode ter casas decimais. Utilize uma variável do tipo `float` e leia o valor com `%f`.

Use o **contador do laço** (`i`) para mostrar o número de cada cilindro na tela.

### Exemplos para teste

| Cilindro | Tempo (s) | Resultado esperado |
|---|---|---|
| 1 | `1.5` | CILINDRO OK |
| 2 | `2.0` | CILINDRO OK |
| 3 | `2.8` | CILINDRO LENTO - VERIFICAR VAZAMENTO |
| 4 | `1.2` | CILINDRO OK |

### Para desenvolver

**1. Identifique as entradas.**

**2. Identifique o processamento.**

**3. Identifique a repetição e a condição.**

**4. Identifique as saídas.**

**5. Desenvolva o algoritmo.**

**6. Implemente a solução em C utilizando `for`, `if` e `else`.**

---

# 2. Atividade 2 — Monitoramento dos motores da linha

Uma linha de montagem possui **3 motores elétricos**. O sistema de supervisão verifica cada motor e o coloca em **ALERTA** quando:

- a corrente elétrica for maior que **12 A**;
- **OU**
- a temperatura do motor for maior que **80 °C**.

Caso contrário, o motor está em funcionamento **NORMAL**.

Faça um programa que, para cada um dos **3 motores**, leia a **corrente** e a **temperatura**, informando se ele está **NORMAL** ou em **ALERTA**.

Ao final, o programa deve mostrar **quantos motores ficaram em alerta** e:

- se **nenhum** motor estiver em alerta, exibir **LINHA LIBERADA**;
- caso contrário, exibir **LINHA PARADA PARA MANUTENCAO**.

### Exemplo de execução

```text
Motor 1
Corrente (A): 10
Temperatura (C): 65
Motor 1: NORMAL

Motor 2
Corrente (A): 13.5
Temperatura (C): 70
Motor 2: ALERTA

Motor 3
Corrente (A): 11
Temperatura (C): 85
Motor 3: ALERTA

Motores em alerta: 2
LINHA PARADA PARA MANUTENCAO
```

### Regra

```text
Corrente > 12
      OU
Temperatura > 80
      ↓
    ALERTA
alertas = alertas + 1

Caso contrário
      ↓
    NORMAL
```

Depois do laço:

```text
alertas == 0  →  LINHA LIBERADA
Caso contrário →  LINHA PARADA PARA MANUTENCAO
```

### Atenção — Contador

A quantidade de motores é **fixa**: o laço deve repetir exatamente **3 vezes**.

Para saber quantos motores ficaram em alerta, usamos uma variável **contadora**:

```c
int alertas = 0;
```

1. Ela começa em **zero**, **antes** do laço.
2. Dentro do `if`, sempre que um motor entra em alerta, somamos 1: `alertas = alertas + 1;` (ou `alertas++;`).
3. O resultado final só é mostrado **depois** do laço, quando todos os motores já foram verificados.

> **Cuidado:** se a variável `alertas = 0` for colocada **dentro** do `for`, ela será zerada a cada volta e a contagem ficará errada.

### Exemplos para teste

| Motor | Corrente (A) | Temperatura (°C) | Resultado esperado |
|---|---|---|---|
| 1 | `10` | `65` | NORMAL |
| 2 | `13.5` | `70` | ALERTA |
| 3 | `11` | `85` | ALERTA |
| **Final** | | | Motores em alerta: `2` — LINHA PARADA PARA MANUTENCAO |

| Motor | Corrente (A) | Temperatura (°C) | Resultado esperado |
|---|---|---|---|
| 1 | `8` | `50` | NORMAL |
| 2 | `12` | `80` | NORMAL |
| 3 | `11.5` | `78` | NORMAL |
| **Final** | | | Motores em alerta: `0` — LINHA LIBERADA |

### Para desenvolver

**1. Identifique as entradas.**

**2. Identifique o processamento.**

**3. Identifique a repetição e as condições.**

**4. Identifique as saídas.**

**5. Desenvolva o algoritmo.**

**6. Implemente a solução em C utilizando `for`, `if`, `else` e `||`.**

---

# 3. Atividade 3 — Controle de qualidade de eixos usinados no CNC

Um torno **CNC** produz eixos com diâmetro nominal de **25,00 mm**. Um eixo é considerado **APROVADO** quando o diâmetro medido com o micrômetro estiver:

- **maior ou igual a 24,95 mm**;
- **E**
- **menor ou igual a 25,05 mm**.

Caso contrário, o eixo é **REPROVADO**.

Cada lote de inspeção possui **5 eixos**. Faça um programa que leia o **diâmetro de cada um dos 5 eixos**, informando se ele foi **APROVADO** ou **REPROVADO**.

Ao final, o programa deve calcular e mostrar:

- a **quantidade de eixos aprovados**;
- o **percentual de aprovação** do lote;
- a **média dos diâmetros** medidos.

E decidir:

- se o percentual de aprovação for **maior ou igual a 90 %**, exibir **LOTE LIBERADO**;
- caso contrário, exibir **LOTE RETIDO - AJUSTAR A MAQUINA**.

### Exemplo de execução

```text
Diametro do eixo 1 (mm): 25.00
Eixo 1: APROVADO

Diametro do eixo 2 (mm): 24.98
Eixo 2: APROVADO

Diametro do eixo 3 (mm): 25.07
Eixo 3: REPROVADO

Diametro do eixo 4 (mm): 25.05
Eixo 4: APROVADO

Diametro do eixo 5 (mm): 24.95
Eixo 5: APROVADO

Eixos aprovados: 4
Percentual de aprovacao: 80.0 %
Media dos diametros: 25.01 mm
LOTE RETIDO - AJUSTAR A MAQUINA
```

### Regra

Dentro do laço:

```text
soma = soma + diametro

Diâmetro >= 24.95
       E
Diâmetro <= 25.05
       ↓
   APROVADO
aprovados = aprovados + 1

Caso contrário
       ↓
   REPROVADO
```

Depois do laço:

```text
percentual = aprovados * 100.0 / 5
media      = soma / 5

percentual >= 90  →  LOTE LIBERADO
Caso contrário    →  LOTE RETIDO - AJUSTAR A MAQUINA
```

### Atenção — Contador e acumulador

A quantidade de eixos é **fixa**: o laço deve repetir exatamente **5 vezes**.

Nesta atividade usamos **dois tipos** de variáveis que "guardam" valores ao longo do laço:

| Variável | Tipo de uso | Começa em | A cada volta |
|---|---|---|---|
| `aprovados` | **Contador** — conta quantas vezes algo aconteceu | `0` | soma **1** (só quando o eixo é aprovado) |
| `soma` | **Acumulador** — soma os valores lidos | `0` | soma o **diâmetro** lido (em **todas** as voltas) |

Repare que a `soma` fica **fora** do `if`, pois todos os diâmetros entram na média, aprovados ou não.

Para mostrar o resultado com casas decimais, use `%.1f` no percentual e `%.2f` na média.

> **Dica:** `aprovados` é inteiro. Por isso, no cálculo do percentual, multiplique por `100.0` (e não por `100`) para que o resultado tenha casas decimais.

### Exemplos para teste

| Diâmetros (mm) | Aprovados | Percentual | Média (mm) | Resultado esperado |
|---|---|---|---|---|
| `25.00` `24.98` `25.07` `25.05` `24.95` | `4` | `80.0 %` | `25.01` | LOTE RETIDO - AJUSTAR A MAQUINA |
| `25.00` `25.02` `24.98` `25.04` `24.96` | `5` | `100.0 %` | `25.00` | LOTE LIBERADO |
| `25.10` `24.90` `25.06` `24.94` `25.00` | `1` | `20.0 %` | `25.00` | LOTE RETIDO - AJUSTAR A MAQUINA |

### Para desenvolver

**1. Identifique as entradas.**

**2. Identifique o processamento.**

**3. Identifique a repetição e as condições.**

**4. Identifique as saídas.**

**5. Desenvolva o algoritmo.**

**6. Implemente a solução em C utilizando `for`, `if`, `else` e `&&`.**

---

# Objetivo

Praticar o uso do laço `for` em conjunto com as estruturas de decisão, verificando vários equipamentos ou peças em sequência.

```text
       FOR
        ↓
Repete para cada leitura
        ↓
     IF/ELSE
        ↓
Decide sobre cada leitura
        ↓
Contador / Acumulador
        ↓
Resultado final após o laço
```

## Conceitos trabalhados

- Variáveis
- Entrada de dados
- Saída de dados
- Operadores de comparação
- Operador lógico E (`&&`)
- Operador lógico OU (`||`)
- Estruturas de decisão (`if` e `else`)
- Estrutura de repetição (`for`)
- Contador
- Acumulador
- Cálculo de percentual e média
- Algoritmos
- Implementação em C

---

### Formulário de envio <!-- TODO: inserir o link do formulário de envio -->
