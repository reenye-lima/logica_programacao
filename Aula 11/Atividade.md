# Atividade — Desenvolvendo um Jogo em C

## Orientações

Escolha **um** dos jogos abaixo e desenvolva-o em linguagem C.

A IA pode ser utilizada como apoio, mas **serão aceitos apenas códigos com os comandos estudados em aula**. Você deverá saber explicar o seu código.

O jogo deve utilizar:

- laço `for`;
- `if` e `else`;
- operador `&&` ou `||`;
- contador ou acumulador;
- validação dos valores digitados.

### Para desenvolver

**1. Identifique as entradas.**

**2. Identifique o processamento.**

**3. Identifique a repetição e as condições.**

**4. Identifique as saídas.**

**5. Desenvolva o algoritmo.**

**6. Desenvolva o fluxograma.**

**7. Implemente o jogo em C.**

---

# 1. Disputa de Pênaltis

Faça um jogo de **5 cobranças de pênalti** entre um **batedor** e um **goleiro**.

Em cada cobrança, o batedor escolhe o lado do chute e o goleiro escolhe o lado do pulo:

```text
1 = Esquerda     2 = Meio     3 = Direita
```

- Se o goleiro pular para o mesmo lado do chute: **DEFENDEU**;
- Se pular para o lado errado: **GOL**;
- Se o batedor digitar um valor diferente de 1, 2 ou 3: **CHUTOU PARA FORA**.

Ao final, mostre a quantidade de gols e o aproveitamento. Se o batedor fizer **3 gols ou mais**, ele vence. Caso contrário, vence o goleiro.

### Exemplo de execução

```text
--- Cobranca 1 ---
Batedor, escolha o lado: 1
Goleiro, escolha o lado: 2
GOL!

--- Cobranca 2 ---
Batedor, escolha o lado: 2
Goleiro, escolha o lado: 2
DEFENDEU!

...

Gols: 3
Aproveitamento: 60.0 %
O BATEDOR VENCEU!
```

### Regra

Dentro do laço:

```text
chute < 1  OU  chute > 3
        ↓
CHUTOU PARA FORA

chute >= 1  E  chute <= 3  E  chute == defesa
        ↓
DEFENDEU

chute >= 1  E  chute <= 3  E  chute != defesa
        ↓
GOL
gols = gols + 1
```

Depois do laço:

```text
aproveitamento = gols * 100.0 / 5

gols >= 3      →  O BATEDOR VENCEU
Caso contrário →  O GOLEIRO VENCEU
```

### Atenção

Depois da jogada do batedor, imprima linhas em branco para o goleiro não ver o chute.

### Exemplos para teste

| Cobrança | Chute | Defesa | Resultado esperado |
|---|---|---|---|
| 1 | `1` | `2` | GOL |
| 2 | `2` | `2` | DEFENDEU |
| 3 | `3` | `1` | GOL |
| 4 | `3` | `3` | DEFENDEU |
| 5 | `2` | `1` | GOL |
| **Final** | | | Gols: `3` — `60.0 %` — O BATEDOR VENCEU |

| Cobrança | Chute | Defesa | Resultado esperado |
|---|---|---|---|
| 1 | `5` | `1` | CHUTOU PARA FORA |
| 2 | `1` | `1` | DEFENDEU |
| 3 | `3` | `2` | GOL |
| 4 | `0` | `3` | CHUTOU PARA FORA |
| 5 | `2` | `2` | DEFENDEU |
| **Final** | | | Gols: `1` — `20.0 %` — O GOLEIRO VENCEU |

---

# 2. Número Secreto

O **jogador 1** digita um **número secreto de 1 a 100**. O **jogador 2** tem até **6 tentativas** para descobrir o número.

A cada palpite, o programa informa:

- **O numero secreto e MAIOR**;
- **O numero secreto e MENOR**;
- **ACERTOU!**

Se o jogador 2 acertar, o jogo termina e mostra em quantas tentativas ele acertou. Se não acertar em 6 tentativas, o jogador 1 vence.

### Exemplo de execução

```text
Jogador 1, digite o numero secreto: 37

Tentativa 1: 50
O numero secreto e MENOR

Tentativa 2: 25
O numero secreto e MAIOR

Tentativa 3: 37
ACERTOU!

O JOGADOR 2 VENCEU em 3 tentativas!
```

### Regra

Antes do laço:

```text
secreto < 1  OU  secreto > 100
        ↓
NUMERO INVALIDO
secreto = 50
```

Dentro do laço:

```text
tentativas = tentativas + 1

palpite < secreto   →  O numero secreto e MAIOR
palpite > secreto   →  O numero secreto e MENOR
palpite == secreto  →  ACERTOU!
                       acertou = 1
```

Depois do laço:

```text
acertou == 1   →  O JOGADOR 2 VENCEU em X tentativas
Caso contrário →  O JOGADOR 1 VENCEU! O numero era X
```

### Atenção

Para o laço parar quando o jogador acertar, use o `&&` na condição do `for`:

```c
for (i = 1; i <= 6 && acertou == 0; i++)
```

A variável `acertou` começa em `0`. Quando o jogador acerta, ela recebe `1` e o laço termina.

### Exemplos para teste

| Secreto | Palpites | Resultado esperado |
|---|---|---|
| `37` | `50` `25` `37` | MENOR, MAIOR, ACERTOU — JOGADOR 2 VENCEU em 3 tentativas |
| `80` | `10` `20` `30` `40` `50` `60` | MAIOR (6 vezes) — JOGADOR 1 VENCEU! O numero era 80 |
| `150` | `50` | Número inválido, secreto = 50 — ACERTOU — JOGADOR 2 VENCEU em 1 tentativa |

---

# 3. Desafio da Tabuada

O jogador escolhe uma **tabuada de 1 a 10** e responde à multiplicação desse número por **6, 7, 8, 9 e 10**.

A cada resposta, o programa informa se está **CERTO** ou **ERRADO**, mostrando a resposta correta quando errar.

Ao final, mostre a quantidade de acertos, o percentual e a classificação.

### Exemplo de execução

```text
Escolha a tabuada: 7

7 x 6 = 42
CERTO!

7 x 7 = 47
ERRADO! Resposta: 49

7 x 8 = 56
CERTO!

7 x 9 = 63
CERTO!

7 x 10 = 70
CERTO!

Acertos: 4
Percentual: 80.0 %
MUITO BOM!
```

### Regra

Antes do laço:

```text
tabuada < 1  OU  tabuada > 10
        ↓
TABUADA INVALIDA
tabuada = 5
```

Dentro do laço:

```text
resposta == tabuada * i
        ↓
CERTO!
acertos = acertos + 1

Caso contrário
        ↓
ERRADO! Resposta: tabuada * i
```

Depois do laço:

```text
percentual = acertos * 100.0 / 5

acertos == 5                   →  MESTRE DA TABUADA!
acertos >= 3  E  acertos <= 4  →  MUITO BOM!
acertos <= 2                   →  CONTINUE TREINANDO!
```

### Atenção

O laço começa em 6 e termina em 10:

```c
for (i = 6; i <= 10; i++)
```

### Exemplos para teste

| Tabuada | Respostas | Acertos | Percentual | Resultado esperado |
|---|---|---|---|---|
| `7` | `42` `47` `56` `63` `70` | `4` | `80.0 %` | MUITO BOM! |
| `9` | `54` `63` `72` `81` `90` | `5` | `100.0 %` | MESTRE DA TABUADA! |
| `15` | `30` `35` `41` `44` `50` | `3` | `60.0 %` | Tabuada inválida, usa a 5 — MUITO BOM! |
| `3` | `18` `20` `25` `26` `33` | `1` | `20.0 %` | CONTINUE TREINANDO! |

---

# 4. Jogo livre

Você também pode criar o seu próprio jogo, desde que:

- a ideia seja apresentada e aprovada pelo professor antes de começar;
- utilize os mesmos conteúdos pedidos nesta atividade;
- tenha regras e exemplos para teste, como nos jogos acima.

---

# Entrega

Envie:

1. Entradas, processamento, repetição/condições e saídas;
2. Algoritmo;
3. Fluxograma;
4. Código em C;
5. Print da execução de pelo menos **2 testes**.

O professor poderá pedir que você **explique o seu código**.

---

# Objetivo

Aplicar os conteúdos estudados no curso no desenvolvimento de um jogo, desde o algoritmo e o fluxograma até a implementação e os testes em C.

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
- Algoritmos
- Fluxogramas
- Implementação em C

---

### Formulário de envio <!-- TODO: inserir o link do formulário de envio -->
