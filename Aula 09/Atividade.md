# Atividade — Operadores E e OU com IF

## Orientações

Esta atividade deve ser realizada por **todos os alunos**. Quem fizer a [Recuperação](./Recuperacao.md) da Aula 05 nesta aula realizará esta atividade em outro momento, conforme orientação do professor.

Nela, vamos praticar o uso da estrutura `if` e `else` com os operadores lógicos **E (`&&`)** e **OU (`||`)**, estudados na **Aula 08**.

### Relembrando

| Operador | Em C | Quando o resultado é verdadeiro |
|---|---|---|
| **E** | `&&` | Quando **todas** as condições são verdadeiras |
| **OU** | `\|\|` | Quando **pelo menos uma** das condições é verdadeira |

### E e OU juntos

Também podemos usar **E** e **OU** na mesma condição. Nesse caso, usamos **parênteses** para indicar o que deve ser avaliado primeiro.

#### Exemplo — Iluminação automática do galpão

As lâmpadas de um galpão industrial acendem quando:

- o sensor de presença detectar alguém;
- **OU**
- o botão manual for pressionado;

**E**, em qualquer um dos casos,

- a luminosidade do ambiente for menor que **200 lux** (ambiente escuro).

```text
( Presença  OU  Botão manual )
              E
     Luminosidade < 200
              ↓
       LAMPADAS ACESAS

Caso contrário
              ↓
      LAMPADAS APAGADAS
```

#### Código

```c
#include <stdio.h>

int main() {

    int presenca;
    int botao;
    float luminosidade;

    printf("Sensor de presenca detectou alguem? (1 = sim / 0 = nao): ");
    scanf("%d", &presenca);

    printf("Botao manual pressionado? (1 = sim / 0 = nao): ");
    scanf("%d", &botao);

    printf("Digite a luminosidade do ambiente (lux): ");
    scanf("%f", &luminosidade);

    if ((presenca == 1 || botao == 1) && luminosidade < 200) {
        printf("LAMPADAS ACESAS\n");
    } else {
        printf("LAMPADAS APAGADAS\n");
    }

    return 0;
}
```

#### Observe

```c
if ((presenca == 1 || botao == 1) && luminosidade < 200)
```

1. Primeiro, o C resolve o que está **dentro dos parênteses**: existe presença **OU** o botão foi pressionado?
2. Depois, esse resultado precisa ser verdadeiro **E** a luminosidade precisa ser menor que 200.

#### Por que os parênteses são importantes?

Em C, o operador `&&` é resolvido **antes** do `||`. Sem os parênteses:

```c
if (presenca == 1 || botao == 1 && luminosidade < 200)
```

o C entende:

```c
if (presenca == 1 || (botao == 1 && luminosidade < 200))
```

Ou seja, bastaria detectar presença para acender as lâmpadas, **mesmo durante o dia**.

| Presença | Botão | Luminosidade | Com parênteses (correto) | Sem parênteses (errado) |
|---|---|---|---|---|
| `1` | `0` | `500` | LAMPADAS APAGADAS | LAMPADAS ACESAS |

> **Dica:** sempre que misturar `&&` e `||`, use parênteses para deixar clara a ordem das condições.


### Para cada exercício:

**1. Identifique as entradas.**

**2. Identifique o processamento.**

**3. Identifique as condições.**

**4. Identifique as saídas.**

**5. Desenvolva o algoritmo.**

**6. Desenvolva o fluxograma.**

**7. Implemente a solução em C utilizando `if` e `else`.**

---

# 1. Atividade 1 — Partida de uma máquina pneumática

Uma máquina pneumática de uma linha de produção só pode ser ligada quando:

- a pressão do ar comprimido for igual ou superior a **6,0 bar**;
- **E**
- a temperatura do motor for igual ou inferior a **80 °C**.

A máquina leva **12 segundos** para produzir cada peça.

Faça um programa que leia:

- a pressão do ar comprimido (em bar);
- a temperatura do motor (em °C);
- a quantidade de peças do lote a ser produzido.

Se a máquina estiver **liberada**, o programa deverá **calcular o tempo necessário para produzir o lote, em minutos**, e exibir:

```text
MAQUINA LIBERADA
Tempo de producao do lote: 10.0 minutos
```

Caso contrário, deverá exibir apenas:

```text
MAQUINA BLOQUEADA
```

### Regra

```text
Pressão >= 6.0
      E
Temperatura <= 80
      ↓
MAQUINA LIBERADA
tempo = pecas * 12 / 60.0

Caso contrário
      ↓
MAQUINA BLOQUEADA
```

### Atenção

A pressão e a temperatura podem ter casas decimais. Utilize variáveis do tipo `float` e leia os valores com `%f`.

Ao digitar os valores no programa, use **ponto** e não vírgula: `6.5`.

A quantidade de peças é um número inteiro (`int`), mas o tempo em minutos pode ter casas decimais. Por isso, divida por `60.0` e não por `60`.

### Exemplos para teste

| Pressão (bar) | Temperatura (°C) | Peças | Resultado esperado |
|---|---|---|---|
| `6.5` | `70` | `50` | MAQUINA LIBERADA — Tempo: `10.0` minutos |
| `5.5` | `70` | `50` | MAQUINA BLOQUEADA |
| `6.5` | `90` | `50` | MAQUINA BLOQUEADA |
| `6.0` | `80` | `25` | MAQUINA LIBERADA — Tempo: `5.0` minutos |
| `7.0` | `60` | `12` | MAQUINA LIBERADA — Tempo: `2.4` minutos |

### Para desenvolver

**1. Identifique as entradas.**

**2. Identifique o processamento.**

**3. Identifique a condição.**

**4. Identifique as saídas.**

**5. Desenvolva o algoritmo.**

**6. Desenvolva o fluxograma.**

**7. Implemente a solução em C utilizando `if`, `else` e `&&`.**

---

# 2. Atividade 2 — Parada de emergência da esteira

Uma esteira transportadora deve realizar uma **parada de emergência** quando:

- o botão de emergência for pressionado;
- **OU**
- a temperatura do motor for superior a **90 °C**.

Faça um programa que leia:

- a temperatura do motor (em °C);
- se o botão de emergência foi pressionado;
- a velocidade da esteira (em caixas por minuto).

Considere:

```text
1 = pressionado
0 = não pressionado
```

Se houver parada de emergência, o programa deverá exibir apenas:

```text
PARADA DE EMERGENCIA
```

Caso contrário, a esteira está em **operação normal**, e o programa deverá **calcular quantas caixas serão transportadas em um turno de 8 horas** e exibir:

```text
OPERACAO NORMAL
Caixas transportadas no turno: 9600
```

### Regra

```text
Botão de emergência pressionado
      OU
Temperatura > 90
      ↓
PARADA DE EMERGENCIA

Caso contrário
      ↓
OPERACAO NORMAL
caixas = velocidade * 60 * 8
```

### Atenção

Nesta atividade, o cálculo fica dentro do **`else`**, e não do `if`. Ele só deve acontecer quando a esteira estiver funcionando normalmente.

Lembre-se: o turno tem **8 horas** e cada hora tem **60 minutos**.

### Exemplos para teste

| Temperatura (°C) | Botão de emergência | Velocidade (caixas/min) | Resultado esperado |
|---|---|---|---|
| `70` | `1` | `20` | PARADA DE EMERGENCIA |
| `95` | `0` | `20` | PARADA DE EMERGENCIA |
| `95` | `1` | `20` | PARADA DE EMERGENCIA |
| `70` | `0` | `20` | OPERACAO NORMAL — `9600` caixas |
| `90` | `0` | `15` | OPERACAO NORMAL — `7200` caixas |

### Para desenvolver

**1. Identifique as entradas.**

**2. Identifique o processamento.**

**3. Identifique a condição.**

**4. Identifique as saídas.**

**5. Desenvolva o algoritmo.**

**6. Desenvolva o fluxograma.**

**7. Implemente a solução em C utilizando `if`, `else` e `||`.**

---

# 3. Atividade 3 — Célula robotizada de solda

Um robô de solda só pode **iniciar o ciclo** quando:

- a porta de proteção da célula estiver fechada;

**E**, além disso,

- o robô estiver em modo automático;
- **OU**
- o operador tiver confirmado o início no painel.

Cada peça recebe **6 pontos de solda**, e o robô leva **1,5 segundo** para fazer cada ponto.

Faça um programa que leia:

- se a porta de proteção está fechada;
- se o robô está em modo automático;
- se o operador confirmou o início no painel;
- a quantidade de peças a serem soldadas.

Considere:

```text
1 = sim
0 = não
```

Se o ciclo for **iniciado**, o programa deverá **calcular o total de pontos de solda e o tempo total do ciclo, em minutos**, e exibir:

```text
CICLO INICIADO
Total de pontos de solda: 240
Tempo do ciclo: 6.0 minutos
```

Se o ciclo **não** for iniciado, o programa deverá **calcular quantos pontos de solda ficarão pendentes**, e exibir:

```text
CICLO NAO INICIADO
Pontos de solda pendentes: 240
```

### Regra

```text
           Porta fechada
                 E
( Modo automático  OU  Confirmação no painel )
                 ↓
          CICLO INICIADO
          pontos = pecas * 6
          tempo = pontos * 1.5 / 60.0

Caso contrário
                 ↓
        CICLO NAO INICIADO
        pendentes = pecas * 6
```

### Atenção aos parênteses

Assim como no exemplo da iluminação do galpão, aqui usamos **E** e **OU** na mesma condição.

Os parênteses indicam que primeiro verificamos se **pelo menos uma** das condições de modo automático ou confirmação é verdadeira. Depois, esse resultado precisa ser verdadeiro **junto com** a condição da porta.

Nesta atividade, **há cálculos tanto no `if` quanto no `else`**. Cada caminho faz o seu próprio cálculo.

### Tabela de possibilidades

| Porta fechada | Modo automático | Confirmação | Resultado |
|---|---|---|---|
| Verdadeiro | Verdadeiro | Falso | Ciclo iniciado |
| Verdadeiro | Falso | Verdadeiro | Ciclo iniciado |
| Verdadeiro | Verdadeiro | Verdadeiro | Ciclo iniciado |
| Verdadeiro | Falso | Falso | Ciclo não iniciado |
| Falso | Verdadeiro | Verdadeiro | Ciclo não iniciado |
| Falso | Verdadeiro | Falso | Ciclo não iniciado |
| Falso | Falso | Verdadeiro | Ciclo não iniciado |
| Falso | Falso | Falso | Ciclo não iniciado |

### Exemplos para teste

| Porta | Automático | Confirmação | Peças | Resultado esperado |
|---|---|---|---|---|
| `1` | `1` | `0` | `40` | CICLO INICIADO — Pontos: `240` — Tempo: `6.0` minutos |
| `1` | `0` | `1` | `10` | CICLO INICIADO — Pontos: `60` — Tempo: `1.5` minutos |
| `1` | `0` | `0` | `40` | CICLO NAO INICIADO — Pendentes: `240` |
| `0` | `1` | `1` | `15` | CICLO NAO INICIADO — Pendentes: `90` |

### Para desenvolver

**1. Identifique as entradas.**

**2. Identifique o processamento.**

**3. Identifique a condição.**

**4. Identifique as saídas.**

**5. Desenvolva o algoritmo.**

**6. Desenvolva o fluxograma.**

**7. Implemente a solução em C utilizando `if`, `else`, `&&` e `||`.**

---

# Objetivo

Praticar o uso de operadores lógicos junto às estruturas de decisão.

```text
Condição simples
      ↓
    IF/ELSE
      ↓
Múltiplas condições
      ↓
   && / ||
      ↓
   IF/ELSE
```

## Conceitos trabalhados

- Variáveis
- Entrada de dados
- Saída de dados
- Operadores de comparação
- Operadores matemáticos e cálculos dentro do `if` e do `else`
- Operador lógico E (`&&`)
- Operador lógico OU (`||`)
- Estruturas de decisão
- `if`
- `else`
- Algoritmos
- Fluxogramas
- Implementação em C
- Combinação de condições

---

### [Formulário de envio](https://forms.cloud.microsoft/r/3pczcVqmeT) <!-- TODO: inserir o link do formulário de envio -->
