# Aula 04 — Operadores em Python

## 1. Visão geral

Nesta aula, os estudantes aprenderão a transformar dados em resultados usando operadores. A ideia central é apresentar o Python como uma “calculadora que também sabe comparar e raciocinar”.

### Objetivos de aprendizagem

Ao final da aula, o estudante deverá ser capaz de:

- realizar cálculos com operadores aritméticos;
- prever a ordem de avaliação de uma expressão;
- diferenciar divisão comum, divisão inteira e resto;
- construir comparações que resultam em `True` ou `False`;
- combinar comparações com `and`, `or` e `not`;
- atualizar variáveis usando `+=` e `-=`;
- escrever um pequeno programa interativo sem decisões ou repetições.

---

## 2. Gancho inicial: “O Python consegue adivinhar?”

Apresente estas expressões antes de explicar os operadores:

```python
print(2 + 3 * 4)
print(17 / 5)
print(17 // 5)
print(17 % 5)
print(10 > 5 and 3 > 8)
```

Pergunte:

1. Qual será a saída de cada linha?
2. Por que `/`, `//` e `%` produzem resultados diferentes?
3. A última expressão é verdadeira ou falsa?
4. O computador “entendeu” a frase ou apenas seguiu regras?

### Saída

```text
14
3.4
3
2
False
```

Use as divergências entre os palpites como ponto de partida para a aula.

---

# 3. Operadores aritméticos

Operadores aritméticos permitem realizar cálculos com valores numéricos.

| Operador | Operação | Exemplo | Resultado |
|---|---|---:|---:|
| `+` | adição | `8 + 2` | `10` |
| `-` | subtração | `8 - 2` | `6` |
| `*` | multiplicação | `8 * 2` | `16` |
| `/` | divisão comum | `8 / 2` | `4.0` |
| `//` | divisão pelo piso | `9 // 2` | `4` |
| `%` | resto da divisão | `9 % 2` | `1` |
| `**` | potenciação | `2 ** 3` | `8` |

## 3.1 Adição, subtração e multiplicação

```python
preco = 12.50
quantidade = 3
total = preco * quantidade
print(f"Total: R$ {total:.2f}")
```

Saída:

```text
Total: R$ 37.50
```

### Analogia cotidiana

Imagine uma compra:

- `+`: colocar mais produtos no carrinho;
- `-`: retirar um desconto;
- `*`: comprar várias unidades do mesmo produto.

---

## 3.2 Divisão comum: `/`

O operador `/` calcula a divisão e retorna um `float`, mesmo quando o resultado é exato.

```python
print(10 / 2)
print(7 / 2)
```

Saída:

```text
5.0
3.5
```

### Analogia

Uma pizza pode ser dividida em partes fracionárias. Se três pessoas dividirem oito pedaços igualmente, cada uma receberá aproximadamente `2.67` pedaços.

```python
print(8 / 3)
```

Saída aproximada:

```text
2.6666666666666665
```

---

## 3.3 Divisão pelo piso: `//`

O operador `//` encontra quantos grupos inteiros cabem na divisão, arredondando o resultado para baixo.

```python
alunos = 17
alunos_por_equipe = 4

equipes_completas = alunos // alunos_por_equipe
print(equipes_completas)
```

Saída:

```text
4
```

É possível formar quatro equipes completas de quatro alunos.

> Para números positivos, pode-se explicar inicialmente como “descartar a parte decimal”. Tecnicamente, o Python arredonda o resultado para baixo. Por isso, com números negativos, `-7 // 2` resulta em `-4`, e não em `-3`.

---

## 3.4 Resto da divisão: `%`

O operador `%` informa quanto sobra depois de formar todos os grupos completos possíveis.

```python
alunos = 17
alunos_por_equipe = 4

alunos_sem_equipe = alunos % alunos_por_equipe
print(alunos_sem_equipe)
```

Saída:

```text
1
```

### Analogia das caixas

Se há 17 produtos e cada caixa comporta quatro:

```python
caixas = 17 // 4
sobra = 17 % 4

print(f"Caixas completas: {caixas}")
print(f"Produtos que sobraram: {sobra}")
```

Saída:

```text
Caixas completas: 4
Produtos que sobraram: 1
```

A relação pode ser conferida assim:

```text
17 = 4 × 4 + 1
```

Isto é:

```python
dividendo = divisor * quociente + resto
```

### Descobrindo se um número é par

Um número inteiro é par quando o resto de sua divisão por dois é zero.

```python
numero = 14
print(numero % 2 == 0)
```

Saída:

```text
True
```

---

## 3.5 Potenciação: `**`

```python
lado = 5
area = lado ** 2
print(f"Área do quadrado: {area}")
```

Saída:

```text
Área do quadrado: 25
```

### Analogia

Potenciação representa multiplicações repetidas:

```text
2³ = 2 × 2 × 2 = 8
```

Em Python:

```python
print(2 ** 3)
```

---

# 4. Precedência dos operadores

Precedência é a ordem usada pelo Python para avaliar uma expressão.

## Ordem simplificada para esta aula

Da maior para a menor prioridade:

1. parênteses: `()`;
2. potenciação: `**`;
3. multiplicação e divisões: `*`, `/`, `//`, `%`;
4. adição e subtração: `+`, `-`;
5. comparações: `==`, `!=`, `>`, `<`, `>=`, `<=`;
6. `not`;
7. `and`;
8. `or`.

## Exemplo

```python
resultado = 2 + 3 * 4
print(resultado)
```

Saída:

```text
14
```

A multiplicação acontece antes da adição:

```text
2 + 3 × 4
2 + 12
14
```

Com parênteses:

```python
resultado = (2 + 3) * 4
print(resultado)
```

Saída:

```text
20
```

## Estratégia didática: “coloque uma cerca”

Os parênteses funcionam como uma cerca: dizem qual parte deve ser resolvida primeiro.

Mesmo quando os parênteses não são obrigatórios, eles podem tornar a intenção mais clara:

```python
media = (nota1 + nota2) / 2
```

## Exemplo com operadores diferentes

```python
print(2 + 3 ** 2 * 4)
```

Resolução:

```text
2 + 3² × 4
2 + 9 × 4
2 + 36
38
```

Saída:

```text
38
```

> Curiosidade para o professor: `-3 ** 2` resulta em `-9`, enquanto `(-3) ** 2` resulta em `9`. Para iniciantes, o mais seguro é usar parênteses ao elevar números negativos.

---

# 5. Operadores relacionais

Operadores relacionais comparam dois valores. O resultado é sempre um valor booleano: `True` ou `False`.

| Operador | Significado | Exemplo | Resultado |
|---|---|---|---|
| `==` | igual a | `5 == 5` | `True` |
| `!=` | diferente de | `5 != 3` | `True` |
| `>` | maior que | `8 > 4` | `True` |
| `<` | menor que | `8 < 4` | `False` |
| `>=` | maior ou igual a | `7 >= 7` | `True` |
| `<=` | menor ou igual a | `6 <= 5` | `False` |

## Analogia da balança

Imagine uma balança comparando dois objetos:

- `>`: o lado esquerdo é mais pesado;
- `<`: o lado esquerdo é mais leve;
- `==`: os dois lados têm o mesmo peso;
- `!=`: os pesos são diferentes.

## Exemplos

```python
idade = 16

print(idade >= 16)
print(idade == 18)
print(idade != 10)
```

Saída:

```text
True
False
True
```

## Comparando texto

```python
senha_digitada = "python"
print(senha_digitada == "python")
```

Saída:

```text
True
```

As comparações de texto diferenciam letras maiúsculas e minúsculas:

```python
print("Python" == "python")
```

Saída:

```text
False
```

---

# 6. Operadores lógicos

Operadores lógicos permitem combinar ou inverter condições.

## 6.1 `and`: todas as condições devem ser verdadeiras

Analogia: para entrar em determinado brinquedo, uma pessoa precisa ter ingresso **e** altura mínima.

```python
tem_ingresso = True
altura_suficiente = True

print(tem_ingresso and altura_suficiente)
```

Saída:

```text
True
```

### Tabela-verdade do `and`

| A | B | `A and B` |
|---|---|---|
| `False` | `False` | `False` |
| `False` | `True` | `False` |
| `True` | `False` | `False` |
| `True` | `True` | `True` |

Uma forma de lembrar:

> `and` é exigente: só aceita quando tudo é verdadeiro.

---

## 6.2 `or`: pelo menos uma condição deve ser verdadeira

Analogia: uma pessoa pode obter desconto apresentando carteira de estudante **ou** tendo um cupom.

```python
tem_carteira = False
tem_cupom = True

print(tem_carteira or tem_cupom)
```

Saída:

```text
True
```

### Tabela-verdade do `or`

| A | B | `A or B` |
|---|---|---|
| `False` | `False` | `False` |
| `False` | `True` | `True` |
| `True` | `False` | `True` |
| `True` | `True` | `True` |

Uma forma de lembrar:

> `or` é flexível: basta uma condição verdadeira.

---

## 6.3 `not`: inverte o valor lógico

Analogia: uma placa com a mensagem “não está fechado” inverte a ideia de “está fechado”.

```python
porta_aberta = True
print(not porta_aberta)
```

Saída:

```text
False
```

### Tabela-verdade do `not`

| A | `not A` |
|---|---|
| `False` | `True` |
| `True` | `False` |

---

## 6.4 Combinando comparações

```python
idade = 17
tem_autorizacao = True

pode_participar = idade >= 16 and tem_autorizacao
print(pode_participar)
```

Saída:

```text
True
```

Exemplo com `or`:

```python
dia = "sábado"
entrada_gratuita = dia == "sábado" or dia == "domingo"
print(entrada_gratuita)
```

Saída:

```text
True
```

Exemplo com `not`:

```python
sistema_bloqueado = False
pode_acessar = not sistema_bloqueado
print(pode_acessar)
```

Saída:

```text
True
```

---

# 7. Atribuição composta

A atribuição composta realiza uma operação e atualiza a variável.

## Adição com atribuição: `+=`

```python
pontos = 10
pontos += 5

print(pontos)
```

Saída:

```text
15
```

A linha:

```python
pontos += 5
```

tem efeito semelhante a:

```python
pontos = pontos + 5
```

## Subtração com atribuição: `-=`

```python
saldo = 100
saldo -= 30

print(saldo)
```

Saída:

```text
70
```

### Analogia da carteira

```python
carteira = 50

carteira += 20  # recebeu dinheiro
carteira -= 15  # realizou uma compra

print(carteira)
```

Saída:

```text
55
```

> A variável precisa existir antes de ser atualizada com `+=` ou `-=`.

---

# 8. Erros comuns de iniciantes

## 8.1 Confundir `=` com `==`

`=` atribui um valor a uma variável:

```python
idade = 18
```

`==` compara dois valores:

```python
print(idade == 18)
```

Saída:

```text
True
```

### Frase de memorização

- Um sinal: “recebe”.
- Dois sinais: “é igual a?”.

Código incorreto:

```python
print(idade = 18)
```

Esse código não realiza a comparação pretendida e gera erro nesse contexto.

---

## 8.2 Confundir `/` com `//`

```python
print(7 / 2)
print(7 // 2)
```

Saída:

```text
3.5
3
```

- `/` preserva a parte fracionária;
- `//` encontra o quociente pelo piso.

Pergunta útil:

> Preciso saber o valor fracionário ou quantos grupos completos cabem?

---

## 8.3 Pensar que `%` calcula porcentagem

Em expressões Python, `%` é o operador de resto, não um operador automático de porcentagem.

```python
print(20 % 6)
```

Saída:

```text
2
```

Para calcular 10% de 200:

```python
porcentagem = 10
valor = 200
resultado = valor * porcentagem / 100

print(resultado)
```

Saída:

```text
20.0
```

---

## 8.4 Ignorar a precedência

Código:

```python
nota1 = 8
nota2 = 6
media = nota1 + nota2 / 2

print(media)
```

Saída:

```text
11.0
```

O Python calculou primeiro `nota2 / 2`.

Forma correta para calcular a média:

```python
media = (nota1 + nota2) / 2
print(media)
```

Saída:

```text
7.0
```

---

## 8.5 Esquecer a conversão do `input()`

O `input()` devolve texto. Para calcular com números, é necessário converter:

```python
idade = int(input("Digite sua idade: "))
print(idade + 1)
```

Se o usuário digitar `16`, a saída será:

```text
17
```

Sem `int()`, a expressão `"16" + 1` causaria erro por misturar texto e número.

---

## 8.6 Escrever operadores inexistentes

Estes formatos não representam comparações válidas em Python:

```python
# =>   =<   <>
```

Use:

```python
>=
<=
!=
```

---

# 9. Ganchos interativos

## 9.1 Batalha `/`, `//` e `%`

Mostre:

```python
quantidade = 23
tamanho_grupo = 5
```

Divida a turma em três grupos:

- grupo `/`: calcula `23 / 5`;
- grupo `//`: calcula `23 // 5`;
- grupo `%`: calcula `23 % 5`.

Cada grupo deve explicar o resultado usando uma situação cotidiana.

---

## 9.2 Operadores humanos

Escolha estudantes para representar:

- dois valores;
- um operador;
- o resultado.

Exemplo:

```text
[8] [>] [5] → [True]
```

Depois combine duas comparações:

```text
[8 > 5] [and] [3 == 3] → [True]
```

---

## 9.3 Levante a placa

Cada estudante recebe duas placas: `True` e `False`.

Projete expressões como:

```python
10 > 7
8 == 9
5 != 2
4 > 1 and 2 > 8
3 == 3 or 10 < 2
not (7 > 3)
```

Os estudantes levantam a resposta antes da execução do código.

---

## 9.4 Detetive da precedência

Apresente uma expressão por etapas:

```python
5 + 2 * 3 ** 2 > 50 or 10 % 3 == 1
```

Peça que a turma marque a ordem das operações:

1. `3 ** 2`;
2. `2 * 9`;
3. `5 + 18`;
4. `23 > 50`;
5. `10 % 3`;
6. `1 == 1`;
7. `False or True`.

Resultado:

```text
True
```

---

# 10. Quiz rápido

## Questão 1

Qual é a saída?

```python
print(10 - 2 * 3)
```

- A) `24`
- B) `4`
- C) `8`
- D) `18`

## Questão 2

Qual expressão descobre quantas caixas completas de seis itens podem ser formadas com 29 itens?

- A) `29 / 6`
- B) `29 // 6`
- C) `29 % 6`
- D) `29 ** 6`

## Questão 3

Qual expressão descobre quantos itens sobram?

- A) `29 / 6`
- B) `29 // 6`
- C) `29 % 6`
- D) `29 - 6`

## Questão 4

Qual é a saída?

```python
print(5 == 5 and 8 < 3)
```

- A) `True`
- B) `False`
- C) `5`
- D) erro

## Questão 5

Qual é a saída?

```python
print(not (10 != 10))
```

- A) `True`
- B) `False`
- C) `10`
- D) erro

## Questão 6

Qual linha aumenta `pontos` em três?

- A) `pontos =+ 3`
- B) `pontos == 3`
- C) `pontos += 3`
- D) `pontos +== 3`

## Gabarito comentado

1. **B:** a multiplicação ocorre antes da subtração.
2. **B:** `//` encontra a quantidade de grupos completos.
3. **C:** `%` encontra o resto.
4. **B:** `True and False` resulta em `False`.
5. **A:** `10 != 10` é `False`; `not False` é `True`.
6. **C:** `+=` soma e atualiza a variável.

---

# 11. Desafio prático — Central de Lançamento Espacial

## Enredo

A equipe está preparando o lançamento de uma missão espacial. O programa deve calcular recursos, verificar os protocolos de segurança e exibir um painel final.

O lançamento está autorizado somente quando:

- o combustível é maior ou igual a 80%;
- a quantidade de tripulantes está entre 2 e 6;
- o peso da carga é menor ou igual a 500 kg;
- o código informado é igual a `2026`;
- não existe alerta meteorológico.

O programa não deve usar `if`, laços, listas ou funções próprias. O resultado da autorização será mostrado como `True` ou `False`.

## Código-base

```python
print("=== CENTRAL DE LANÇAMENTO ===")

combustivel = float(input("Combustível disponível (%): "))
tripulantes = int(input("Quantidade de tripulantes: "))
peso_carga = float(input("Peso da carga (kg): "))
caixas = int(input("Quantidade de caixas de suprimentos: "))
capacidade_compartimento = int(input("Caixas por compartimento: "))
codigo = int(input("Código de autorização: "))
alerta_digitado = input("Existe alerta meteorológico? (sim/não): ")

compartimentos_completos = caixas // capacidade_compartimento
caixas_restantes = caixas % capacidade_compartimento

alerta_ativo = alerta_digitado == "sim"

combustivel_ok = combustivel >= 80
tripulacao_ok = tripulantes >= 2 and tripulantes <= 6
carga_ok = peso_carga <= 500
codigo_ok = codigo == 2026
clima_ok = not alerta_ativo

lancamento_autorizado = (
    combustivel_ok
    and tripulacao_ok
    and carga_ok
    and codigo_ok
    and clima_ok
)

pontuacao_seguranca = 0
pontuacao_seguranca += combustivel_ok
pontuacao_seguranca += tripulacao_ok
pontuacao_seguranca += carga_ok
pontuacao_seguranca += codigo_ok
pontuacao_seguranca += clima_ok

pendencias = 5
pendencias -= pontuacao_seguranca

print("\n=== PAINEL DA MISSÃO ===")
print(f"Combustível adequado: {combustivel_ok}")
print(f"Tripulação adequada: {tripulacao_ok}")
print(f"Carga adequada: {carga_ok}")
print(f"Código correto: {codigo_ok}")
print(f"Clima adequado: {clima_ok}")
print(f"Compartimentos completos: {compartimentos_completos}")
print(f"Caixas restantes: {caixas_restantes}")
print(f"Protocolos aprovados: {pontuacao_seguranca}/5")
print(f"Pendências: {pendencias}")
print(f"Lançamento autorizado: {lancamento_autorizado}")
```

## Exemplo de execução

Entradas:

```text
Combustível disponível (%): 92
Quantidade de tripulantes: 4
Peso da carga (kg): 430
Quantidade de caixas de suprimentos: 23
Caixas por compartimento: 5
Código de autorização: 2026
Existe alerta meteorológico? (sim/não): não
```

Saída:

```text
=== PAINEL DA MISSÃO ===
Combustível adequado: True
Tripulação adequada: True
Carga adequada: True
Código correto: True
Clima adequado: True
Compartimentos completos: 4
Caixas restantes: 3
Protocolos aprovados: 5/5
Pendências: 0
Lançamento autorizado: True
```

## Conceitos mobilizados

- variáveis e tipos;
- `input()` e conversão com `int()` e `float()`;
- `print()` e f-strings;
- `/`, `//` e `%`;
- operadores relacionais;
- `and` e `not`;
- `+=` e `-=`;
- valores booleanos.

### Observação didática

Em Python, `True` pode participar de cálculos como `1`, e `False` como `0`. Por isso, o programa consegue somar os protocolos aprovados sem usar `if`. Apresente isso como recurso do desafio, sem antecipar estruturas condicionais.

### Extensões opcionais, ainda sem `if`

- calcular a porcentagem de protocolos aprovados;
- adicionar uma verificação de combustível máximo de 100%;
- verificar se o número de caixas é par;
- criar uma segunda expressão para “missão perfeita”;
- alterar uma entrada por vez e observar qual resultado muda.

---

# 12. Fechamento da aula

Peça que cada estudante complete oralmente uma frase:

- “Eu usaria `//` quando…”
- “Eu usaria `%` quando…”
- “A diferença entre `=` e `==` é…”
- “O operador `and` resulta em `True` quando…”
- “Os parênteses são úteis porque…”

Finalize com a ideia:

> Operadores são as regras que transformam dados em cálculos, comparações e respostas lógicas.

---

# Fontes

- [Python — Uma introdução informal: números, divisão, resto e potenciação](https://docs.python.org/pt-br/3/tutorial/introduction.html)
- [Python — Expressões, comparações, operadores booleanos e precedência](https://docs.python.org/pt-br/3/reference/expressions.html)
- [Python — Instruções de atribuição aumentada](https://docs.python.org/pt-br/3/reference/simple_stmts.html#augmented-assignment-statements)
- [Python for Everybody — Order of operations](https://runestone.academy/ns/books/published/py4e-int/variables/order-of-operations.html)
- [Foundations of Python Programming — Precedence of Operators](https://runestone.academy/ns/books/published/fopp/Conditionals/PrecedenceofOperators.html)