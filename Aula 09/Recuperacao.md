# Recuperação — Lógica de Programação e Linguagem C

## Orientações

Esta atividade de recuperação refere-se à **avaliação da Aula 05** e tem como objetivo verificar a capacidade de interpretar, desenvolver e implementar soluções utilizando lógica de programação.

Podem realizar esta recuperação:

- alunos que **não atingiram a nota** na avaliação da Aula 05;
- alunos que **desejam melhorar a nota**, mesmo que já tenham atingido a média.

> **Importante:** quem realizar esta recuperação também deverá fazer a [Atividade — Operadores E e OU com IF](./Atividade.md) em outro momento, conforme orientação do professor.

Para cada questão, observe atentamente o que está sendo solicitado.

### Conteúdos avaliados

- Variáveis;
- Entrada de dados;
- Saída de dados;
- Operadores matemáticos;
- Atribuição de valores;
- Cálculos e fórmulas;
- Estrutura sequencial;
- Algoritmos;
- Fluxogramas;
- Implementação em linguagem C.

> **Atenção:** nesta atividade não serão utilizadas estruturas de decisão (`if`, `else`) ou estruturas de repetição.

> **Dica:** sempre que o resultado de um cálculo puder ter casas decimais, utilize variáveis do tipo `float` e escreva as constantes com ponto decimal (ex.: `5.0`, `0.10`). Lembre-se: em C, `7 / 2` resulta em `3`, enquanto `7.0 / 2` resulta em `3.5`.

---

## Questão 1 — Fluxograma → Código em C

Observe o fluxograma abaixo.

```mermaid
flowchart TD
    A([início]) --> B@{ shape: curv-trap, label: "Informe a base" }
    B --> C@{ shape: manual-input, label: "base"}
    C --> D@{ shape: curv-trap, label: "Informe a altura" }
    D --> E@{ shape: manual-input, label: "altura"}
    E --> F["area = base * altura;"]
    F --> G["perimetro = 2 * (base + altura);"]
    G --> H@{ shape: curv-trap, label: "Exibir área e perímetro" }
    H --> I([fim])
```

A partir do fluxograma, desenvolva um programa em linguagem C que execute exatamente as operações representadas.

O programa deverá:

1. Solicitar o valor da base do retângulo;
2. Solicitar o valor da altura do retângulo;
3. Calcular a área;
4. Calcular o perímetro;
5. Apresentar os resultados na tela.

### Fórmulas utilizadas no fluxograma

| Cálculo | Fórmula |
|---|---|
| Área do retângulo | `area = base * altura` |
| Perímetro do retângulo | `perimetro = 2 * (base + altura)` |

As fórmulas deverão ser implementadas no código respeitando a sequência apresentada no fluxograma.

### Exemplo para teste

| Entrada | Saída esperada |
|---|---|
| base = `5` e altura = `3` | área = `15.00` e perímetro = `16.00` |

---

## Questão 2 — Código em C → Fluxograma

Observe o código em linguagem C abaixo.

```c
#include <stdio.h>

int main(){
    float celsius, fahrenheit;

    printf("Informe a temperatura em graus Celsius:\n");

    scanf("%f", &celsius);

    fahrenheit = celsius * 9.0 / 5.0 + 32;

    printf("%.1f graus Celsius equivalem a %.1f graus Fahrenheit\n", celsius, fahrenheit);

    return 0;
}
```

A partir da leitura e interpretação do código, desenvolva um **fluxograma que represente exatamente a sequência de execução do programa**.

O fluxograma deverá representar:

1. Início do programa;
2. Mensagem solicitando a temperatura;
3. Entrada da temperatura em graus Celsius;
4. Cálculo da temperatura em graus Fahrenheit;
5. Apresentação do resultado;
6. Fim do programa.

### Exemplo para teste

| Entrada | Saída esperada |
|---|---|
| `25` | `25.0 graus Celsius equivalem a 77.0 graus Fahrenheit` |

---

## Questão 3 — Algoritmo + Fluxograma + Código

Uma loja de eletrônicos oferece duas formas de pagamento para seus produtos:

- **Parcelado em 4 vezes sem juros**;
- **À vista com 10% de desconto**.

Desenvolva uma solução que leia o **preço de um produto** e apresente na tela **três valores**:

| Saída | O que significa | Como calcular |
|---|---|---|
| **Valor da parcela** | Quanto o cliente paga em cada uma das 4 parcelas | `parcela = preco / 4` |
| **Valor do desconto** | Quantos reais o cliente economiza pagando à vista | `desconto = preco * 0.10` |
| **Valor à vista** | Quanto o cliente paga no total se escolher pagar à vista | `avista = preco - desconto` |

### Exemplo para teste

Para um produto de **R$ 200,00**:

- Parcelado: 4 parcelas de **R$ 50,00** (200 ÷ 4);
- À vista: desconto de **R$ 20,00** (10% de 200), então o cliente paga **R$ 180,00** (200 − 20).

### Etapas da atividade

1. Identifique a entrada;
2. Identifique os processamentos;
3. Identifique as saídas;
4. Desenvolva o algoritmo;
5. Desenvolva o fluxograma;
6. Implemente a solução em linguagem C.

---

## Critérios de avaliação

| Questão | Atividade | Valor |
|---|---|---:|
| 1 | Fluxograma → Código em C | 3,0 |
| 2 | Código em C → Fluxograma | 3,0 |
| 3 | Algoritmo + Fluxograma + Código | 4,0 |
| **Total** | | **10,0** |

### Critérios observados

#### Questões 1 e 2

- Interpretação correta da solução apresentada;
- Identificação das entradas;
- Identificação dos processamentos;
- Identificação das saídas;
- Representação correta da sequência lógica;
- Utilização correta da sintaxe de C ou dos símbolos do fluxograma.

#### Questão 3

- Identificação correta da entrada;
- Organização do algoritmo;
- Aplicação correta das fórmulas;
- Construção correta do fluxograma;
- Sequência lógica das operações;
- Implementação correta em linguagem C;
- Apresentação dos resultados.

---

## Objetivo da atividade

Verificar a capacidade do aluno de realizar a transformação:

**Problema → Algoritmo → Fluxograma → Código em C**

e também realizar o processo inverso:

**Código em C → Fluxograma**

A atividade considera principalmente a capacidade de compreender a **estrutura sequencial** de um problema e representá-la por diferentes formas de solução.

---

## Formulário de Entrega

### [Link Form](https://forms.cloud.microsoft/r/4hPELZ3VRb)
