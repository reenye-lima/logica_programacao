# Exercícios de C — Laço de Repetição FOR

## Orientações

Nesta aula, vamos conhecer a primeira **estrutura de repetição**: o laço **`for`**.

Até agora, nossos programas executavam cada instrução **uma única vez**. Com o `for`, podemos **repetir** um bloco de instruções quantas vezes for necessário, sem precisar escrever o mesmo código várias vezes.

### Para cada exercício:

**1. Identifique as entradas.**

**2. Identifique o processamento.**

**3. Identifique a repetição (quantas vezes o bloco deve ser repetido).**

**4. Identifique as saídas.**

**5. Desenvolva o algoritmo.**

**6. Desenvolva o fluxograma.**

**7. Implemente a solução em C utilizando o laço `for`.**

---

# 1. Por que repetir?

Imagine que precisamos mostrar os números de 1 a 5 na tela. Sem uma estrutura de repetição, faríamos assim:

```c
printf("1\n");
printf("2\n");
printf("3\n");
printf("4\n");
printf("5\n");
```

Funciona, mas e se fossem **1000 números**? Seria inviável.

Com o laço `for`, escrevemos a instrução **uma única vez** e pedimos ao programa que a **repita**.

---

# 2. Estrutura do FOR

```c
for (inicializacao; condicao; incremento) {
    // instruções que serão repetidas
}
```

O `for` possui **três partes**, separadas por **ponto e vírgula (`;`)**:

| Parte | O que faz | Exemplo |
|---|---|---|
| **Inicialização** | Define o valor inicial do contador. Executa **uma única vez**, no início. | `i = 1` |
| **Condição** | Enquanto for **verdadeira**, o bloco é repetido. Quando ficar **falsa**, o laço termina. | `i <= 5` |
| **Incremento** | Atualiza o contador ao final de cada repetição. | `i++` |

### Como o FOR funciona

```text
   Inicialização (i = 1)
           ↓
  ┌──→ Condição (i <= 5)? ── Falso ──→ FIM DO LAÇO
  │        ↓ Verdadeiro
  │   Executa o bloco
  │        ↓
  └─── Incremento (i++)
```

### Incremento e decremento

| Operador | Significado | Equivale a |
|---|---|---|
| `i++` | Soma 1 ao contador | `i = i + 1` |
| `i--` | Subtrai 1 do contador | `i = i - 1` |
| `i += 2` | Soma 2 ao contador | `i = i + 2` |

### Cada volta do laço

Cada repetição do laço é chamada de **iteração**.

| Iteração | Valor de `i` | `i <= 5`? | O que acontece |
|---|---|---|---|
| 1ª | 1 | Verdadeiro | Executa o bloco |
| 2ª | 2 | Verdadeiro | Executa o bloco |
| 3ª | 3 | Verdadeiro | Executa o bloco |
| 4ª | 4 | Verdadeiro | Executa o bloco |
| 5ª | 5 | Verdadeiro | Executa o bloco |
| — | 6 | **Falso** | **Sai do laço** |

---

# 3. Exemplo 1 — Contando de 1 a 10

Faça um programa que mostre na tela os números de **1 a 10**.

### Saída esperada

```text
1
2
3
4
5
6
7
8
9
10
```

### Código base

```c
#include <stdio.h>

int main() {

    int i;

    for ( ;  ;  ) {
        printf("%d\n", i);
    }

    return 0;
}
```

### Observe

Neste código:

```c
for (i = 1; i <= 10; i++)
```

temos **três partes**:

```text
i = 1      → o contador começa em 1
i <= 10    → repete enquanto i for menor ou igual a 10
i++        → a cada volta, i aumenta 1
```

O `printf` é escrito **uma única vez**, mas é executado **10 vezes**.

### Para pensar

- O que acontece se trocarmos `i <= 10` por `i < 10`?
- O que precisamos mudar para mostrar os números de **1 a 100**?
- E para mostrar apenas os números **pares** de 2 a 20?

---

# 4. Exemplo 2 — Tabuada

Faça um programa que leia um número inteiro e mostre a sua **tabuada de 1 a 10**.

### Exemplo de execução

```text
Digite um numero: 7

7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
7 x 4 = 28
7 x 5 = 35
7 x 6 = 42
7 x 7 = 49
7 x 8 = 56
7 x 9 = 63
7 x 10 = 70
```

### Código base

```c
#include <stdio.h>

int main() {

    int numero;
    int i;
    int resultado;

    printf("Digite um numero: ");
    scanf("%d", &numero);

    printf("\n");

    for ( ;  ;  ) {
        resultado = ;
        printf("%d x %d = %d\n", numero, i, resultado);
    }

    return 0;
}
```

### Observe

Neste código:

```c
for (i = 1; i <= 10; i++)
```

o contador `i` vai de **1 a 10**, e a cada volta calculamos:

```c
resultado = numero * i;
```

Repare que o **contador** do laço também é usado **dentro do cálculo**. Em cada iteração, `i` tem um valor diferente, por isso cada linha da tabuada tem um resultado diferente.

| Iteração | `i` | `numero * i` | Saída |
|---|---|---|---|
| 1ª | 1 | 7 * 1 | `7 x 1 = 7` |
| 2ª | 2 | 7 * 2 | `7 x 2 = 14` |
| 3ª | 3 | 7 * 3 | `7 x 3 = 21` |
| ... | ... | ... | ... |
| 10ª | 10 | 7 * 10 | `7 x 10 = 70` |

---

# 5. Atividade 1 — Contagem regressiva para partida do robô

Antes de iniciar o ciclo de trabalho, um **braço robótico** executa uma contagem regressiva de segurança, avisando os operadores para se afastarem da célula.

Faça um programa que leia o **tempo da contagem**, em segundos, e mostre a contagem regressiva até **1**. Ao final, exiba a mensagem **ROBO EM OPERACAO**.

### Exemplo de execução

```text
Digite o tempo da contagem (s): 5

Afaste-se! Partida em 5
Afaste-se! Partida em 4
Afaste-se! Partida em 3
Afaste-se! Partida em 2
Afaste-se! Partida em 1

ROBO EM OPERACAO
```

### Dica

Desta vez o contador deve **diminuir** a cada volta. Pense:

```text
Onde o contador começa?
Até quando ele deve repetir?
Ele deve aumentar (i++) ou diminuir (i--)?
```

### Para desenvolver

**1. Identifique as entradas.**

**2. Identifique o processamento.**

**3. Identifique a repetição.**

**4. Identifique as saídas.**

**5. Desenvolva o algoritmo.**

**6. Desenvolva o fluxograma.**

**7. Implemente a solução em C utilizando o laço `for`.**

---

# 6. Atividade 2 — Inspeção de peças na esteira

Em uma linha de produção, as peças passam por uma **balança** antes da embalagem. Uma peça é considerada **APROVADA** quando o seu peso estiver:

- **maior ou igual a 480 g**;
- **E**
- **menor ou igual a 520 g**.

Caso contrário, a peça é **REPROVADA**.

Faça um programa que leia a **quantidade de peças** do lote e, em seguida, leia o **peso de cada peça**, informando se ela foi **APROVADA** ou **REPROVADA**.

### Exemplo de execução

```text
Digite a quantidade de pecas do lote: 4

Peso da peca 1 (g): 500
Peca 1: APROVADA

Peso da peca 2 (g): 470
Peca 2: REPROVADA

Peso da peca 3 (g): 519
Peca 3: APROVADA

Peso da peca 4 (g): 530
Peca 4: REPROVADA
```

### Regra

```text
Peso >= 480
     E
Peso <= 520
     ↓
  APROVADA

Caso contrário
     ↓
  REPROVADA
```

### Atenção

Nesta atividade, vamos usar um **`if` dentro do `for`**. A cada volta do laço, o programa deve:

```text
1. Ler o peso da peça
2. Verificar a condição (if / else)
3. Mostrar o resultado
```

### Desafio (opcional)

Ao final da inspeção, mostre também **quantas peças foram aprovadas** e **quantas foram reprovadas**.

```text
Total aprovadas: 2
Total reprovadas: 2
```

### Para desenvolver

**1. Identifique as entradas.**

**2. Identifique o processamento.**

**3. Identifique a repetição e a condição.**

**4. Identifique as saídas.**

**5. Desenvolva o algoritmo.**

**6. Desenvolva o fluxograma.**

**7. Implemente a solução em C utilizando `for`, `if`, `else` e `&&`.**

---

# Objetivo

Compreender como utilizar o laço `for` para repetir instruções um número determinado de vezes.

```text
Instruções executadas uma vez
          ↓
   Estrutura sequencial
          ↓
  Repetir N vezes
          ↓
         FOR
          ↓
  FOR + IF/ELSE
```

## Conceitos trabalhados

- Variáveis
- Entrada de dados
- Saída de dados
- Operadores de comparação
- Operador lógico E (`&&`)
- Estruturas de decisão (`if` e `else`)
- Estrutura de repetição
- Laço `for`
- Contador
- Incremento (`i++`) e decremento (`i--`)
- Iteração
- Algoritmos
- Fluxogramas
- Implementação em C
