# Aula 07 — Vetores (Listas) e Matrizes em Python

## Objetivos da aula

Ao final desta aula, você deverá ser capaz de:

- criar e utilizar listas;
- acessar elementos por índices;
- descobrir a quantidade de elementos com `len`;
- adicionar e alterar itens;
- percorrer listas usando `for`;
- calcular soma, maior valor e média;
- verificar se um valor está em uma lista com `in`;
- compreender e evitar o erro `IndexError`;
- representar matrizes como listas de listas;
- acessar e percorrer linhas e colunas;
- aplicar matrizes em um jogo da velha simples.

---

## 1. O que é um vetor?

Imagine uma fileira de gavetas numeradas. Cada gaveta guarda um valor.

Em Python, usamos uma **lista** para representar essa fileira:

```python
notas = [7.5, 8.0, 6.5, 9.0]

print(notas)
```

Saída:

```text
[7.5, 8.0, 6.5, 9.0]
```

Em muitos materiais, uma lista de uma dimensão também é chamada de **vetor**.

Cada valor da lista é um **elemento**. Os elementos podem ser números, textos, valores lógicos ou até outras listas.

```python
nomes = ["Ana", "Bruno", "Carlos"]
idades = [16, 17, 16]
respostas = [True, False, True]

print(nomes)
print(idades)
print(respostas)
```

Saída:

```text
['Ana', 'Bruno', 'Carlos']
[16, 17, 16]
[True, False, True]
```

---

## 2. Criando listas

Uma lista é criada usando colchetes:

```python
frutas = ["maçã", "banana", "uva"]
numeros = [10, 20, 30, 40]
vazia = []

print(frutas)
print(numeros)
print(vazia)
```

Saída:

```text
['maçã', 'banana', 'uva']
[10, 20, 30, 40]
[]
```

Para esta aula, trabalharemos principalmente com listas que guardam elementos do mesmo tipo.

---

## 3. Índices começam em zero

Cada elemento possui uma posição chamada **índice**.

Em Python, o primeiro índice é `0`:

| Índice | 0 | 1 | 2 | 3 |
|---:|---:|---:|---:|---:|
| Valor | 10 | 20 | 30 | 40 |

```python
numeros = [10, 20, 30, 40]

print(numeros[0])
print(numeros[1])
print(numeros[3])
```

Saída:

```text
10
20
40
```

A lista possui quatro elementos, mas seus índices vão de `0` até `3`.

Uma regra útil é:

```text
último índice = quantidade de elementos - 1
```

---

## 4. Índices negativos

Python também permite contar posições de trás para frente.

| Índice negativo | -4 | -3 | -2 | -1 |
|---:|---:|---:|---:|---:|
| Valor | 10 | 20 | 30 | 40 |

O índice `-1` representa o último elemento:

```python
numeros = [10, 20, 30, 40]

print(numeros[-1])
print(numeros[-2])
```

Saída:

```text
40
30
```

Analogia: se os índices positivos contam a fila da esquerda para a direita, os negativos contam da direita para a esquerda.

---

## 5. Quantidade de elementos com `len`

A função `len` informa o tamanho da lista:

```python
animais = ["gato", "cachorro", "coelho"]

quantidade = len(animais)

print(quantidade)
```

Saída:

```text
3
```

O último índice válido é `len(lista) - 1`:

```python
animais = ["gato", "cachorro", "coelho"]

ultimo_indice = len(animais) - 1

print(ultimo_indice)
print(animais[ultimo_indice])
```

Saída:

```text
2
coelho
```

---

## 6. Adicionando elementos com `append`

O método `append` adiciona um elemento ao final da lista:

```python
compras = []

compras.append("arroz")
compras.append("feijão")
compras.append("leite")

print(compras)
```

Saída:

```text
['arroz', 'feijão', 'leite']
```

Também podemos preencher uma lista com valores digitados pelo usuário:

```python
numeros = []

for i in range(3):
    valor = int(input("Digite um número: "))
    numeros.append(valor)

print(numeros)
```

Exemplo de execução:

```text
Digite um número: 8
Digite um número: 3
Digite um número: 12
[8, 3, 12]
```

---

## 7. Alterando um item

Para alterar um elemento, usamos seu índice:

```python
cores = ["azul", "verde", "amarelo"]

cores[1] = "vermelho"

print(cores)
```

Saída:

```text
['azul', 'vermelho', 'amarelo']
```

O comando não adicionou outro elemento. Ele substituiu o item que estava no índice `1`.

---

## 8. Percorrendo uma lista com `for`

Percorrer uma lista significa visitar seus elementos, um de cada vez.

### Percorrendo os valores

```python
nomes = ["Ana", "Beto", "Caio"]

for nome in nomes:
    print(nome)
```

Saída:

```text
Ana
Beto
Caio
```

A variável `nome` recebe um elemento diferente a cada repetição.

### Percorrendo os índices

Quando precisamos da posição, podemos combinar `range` e `len`:

```python
nomes = ["Ana", "Beto", "Caio"]

for i in range(len(nomes)):
    print(i, nomes[i])
```

Saída:

```text
0 Ana
1 Beto
2 Caio
```

Use o percurso pelos valores quando precisar apenas dos elementos. Use os índices quando a posição também for importante.

---

## 9. Soma dos valores de uma lista

Podemos começar um acumulador com zero e adicionar cada elemento:

```python
numeros = [5, 8, 2, 10]

soma = 0

for numero in numeros:
    soma = soma + numero

print("Soma:", soma)
```

Saída:

```text
Soma: 25
```

### Teste de mesa da soma

Lista:

```python
numeros = [5, 8, 2]
```

| Repetição | `numero` | `soma` antes | Operação | `soma` depois |
|---:|---:|---:|---|---:|
| Inicial | — | 0 | — | 0 |
| 1 | 5 | 0 | `0 + 5` | 5 |
| 2 | 8 | 5 | `5 + 8` | 13 |
| 3 | 2 | 13 | `13 + 2` | 15 |

Resultado:

```text
Soma: 15
```

---

## 10. Encontrando o maior valor

Uma estratégia segura é considerar inicialmente o primeiro elemento como o maior:

```python
numeros = [5, 12, 3, 9]

maior = numeros[0]

for numero in numeros:
    if numero > maior:
        maior = numero

print("Maior:", maior)
```

Saída:

```text
Maior: 12
```

### Teste de mesa do maior valor

| Repetição | `numero` | `maior` antes | `numero > maior` | `maior` depois |
|---:|---:|---:|---|---:|
| Inicial | — | 5 | — | 5 |
| 1 | 5 | 5 | `False` | 5 |
| 2 | 12 | 5 | `True` | 12 |
| 3 | 3 | 12 | `False` | 12 |
| 4 | 9 | 12 | `False` | 12 |

É importante que a lista tenha pelo menos um elemento antes de acessar `numeros[0]`.

---

## 11. Calculando a média

A média é a soma dividida pela quantidade de valores:

```python
notas = [7.0, 8.0, 6.0, 9.0]

soma = 0

for nota in notas:
    soma = soma + nota

media = soma / len(notas)

print("Média:", media)
```

Saída:

```text
Média: 7.5
```

A divisão só deve ser realizada quando a lista não estiver vazia:

```python
notas = []

if len(notas) > 0:
    soma = 0

    for nota in notas:
        soma = soma + nota

    media = soma / len(notas)
    print("Média:", media)
else:
    print("Não há notas.")
```

Saída:

```text
Não há notas.
```

---

## 12. Verificando a presença de um valor com `in`

O operador `in` verifica se um valor pertence à lista:

```python
alunos = ["Ana", "Bruno", "Carla"]

if "Bruno" in alunos:
    print("Aluno encontrado.")
else:
    print("Aluno não encontrado.")
```

Saída:

```text
Aluno encontrado.
```

Também podemos pesquisar um valor digitado:

```python
numeros = [4, 7, 10, 15]

procurado = int(input("Número procurado: "))

if procurado in numeros:
    print("O número está na lista.")
else:
    print("O número não está na lista.")
```

Exemplo de execução:

```text
Número procurado: 10
O número está na lista.
```

---

## 13. O erro `IndexError`

Um `IndexError` acontece quando tentamos acessar uma posição inexistente.

```python
frutas = ["maçã", "banana", "uva"]

print(frutas[3])
```

Mensagem do Python 3.12:

```text
Traceback (most recent call last):
  File "<stdin>", line 3, in <module>
IndexError: list index out of range
```

A lista tem três elementos, mas os índices válidos são `0`, `1` e `2`.

Outro exemplo:

```python
lista = []

print(lista[0])
```

Mensagem:

```text
Traceback (most recent call last):
  File "<stdin>", line 3, in <module>
IndexError: list index out of range
```

Antes de acessar uma posição informada pelo usuário, podemos validar o índice:

```python
frutas = ["maçã", "banana", "uva"]

indice = int(input("Digite o índice: "))

if indice >= 0 and indice < len(frutas):
    print(frutas[indice])
else:
    print("Índice inválido.")
```

Exemplo de execução:

```text
Digite o índice: 5
Índice inválido.
```

---

## 14. Erros comuns com listas

### Esquecer que o primeiro índice é zero

Código incorreto:

```python
nomes = ["Ana", "Beto", "Caio"]

print(nomes[1])
```

O programa imprime:

```text
Beto
```

Se a intenção era mostrar o primeiro nome, o correto seria:

```python
print(nomes[0])
```

### Usar `<= len(lista)`

Código incorreto:

```python
numeros = [10, 20, 30]

for i in range(len(numeros) + 1):
    print(numeros[i])
```

Saída antes do erro:

```text
10
20
30
```

Mensagem do Python 3.12:

```text
Traceback (most recent call last):
  File "<stdin>", line 4, in <module>
IndexError: list index out of range
```

O correto é:

```python
for i in range(len(numeros)):
    print(numeros[i])
```

### Usar parênteses no lugar de colchetes para acessar um item

Código incorreto:

```python
numeros = [10, 20, 30]

print(numeros(0))
```

Mensagem do Python 3.12:

```text
Traceback (most recent call last):
  File "<stdin>", line 3, in <module>
TypeError: 'list' object is not callable
```

O correto é:

```python
print(numeros[0])
```

### Dividir pela quantidade de elementos de uma lista vazia

```python
notas = []
media = 0 / len(notas)

print(media)
```

Mensagem do Python 3.12:

```text
Traceback (most recent call last):
  File "<stdin>", line 2, in <module>
ZeroDivisionError: division by zero
```

### Tentar usar um índice que não é inteiro

```python
nomes = ["Ana", "Beto", "Caio"]

print(nomes["0"])
```

Mensagem do Python 3.12:

```text
Traceback (most recent call last):
  File "<stdin>", line 3, in <module>
TypeError: list indices must be integers or slices, not str
```

O índice correto seria `0`, sem aspas.

---

## 15. O que é uma matriz?

Uma matriz pode ser comparada a:

- uma tabela;
- um tabuleiro;
- as cadeiras organizadas em linhas e colunas;
- uma planilha com células.

Em Python, uma matriz pode ser representada por uma **lista de listas**:

```python
matriz = [
    [1, 2, 3],
    [4, 5, 6]
]

print(matriz)
```

Saída:

```text
[[1, 2, 3], [4, 5, 6]]
```

A matriz possui duas linhas e três colunas:

```text
1  2  3
4  5  6
```

---

## 16. Acessando elementos com `m[linha][coluna]`

Usamos dois índices:

```python
matriz[linha][coluna]
```

Exemplo:

```python
matriz = [
    [1, 2, 3],
    [4, 5, 6]
]

print(matriz[0][0])
print(matriz[0][2])
print(matriz[1][1])
```

Saída:

```text
1
3
5
```

No acesso `matriz[1][2]`:

1. `matriz[1]` seleciona a segunda linha: `[4, 5, 6]`;
2. `[2]` seleciona o terceiro elemento dessa linha: `6`.

```python
print(matriz[1][2])
```

Saída:

```text
6
```

Também podemos alterar uma célula:

```python
matriz = [
    [1, 2],
    [3, 4]
]

matriz[1][0] = 30

print(matriz)
```

Saída:

```text
[[1, 2], [30, 4]]
```

---

## 17. Percorrendo uma matriz com `for` aninhado

Um `for` aninhado é um `for` dentro de outro.

```python
matriz = [
    [1, 2, 3],
    [4, 5, 6]
]

for linha in matriz:
    for valor in linha:
        print(valor)
```

Saída:

```text
1
2
3
4
5
6
```

O `for` externo percorre as linhas. O `for` interno percorre os valores de cada linha.

Para imprimir no formato de tabela:

```python
matriz = [
    [1, 2, 3],
    [4, 5, 6]
]

for linha in matriz:
    for valor in linha:
        print(valor, end=" ")
    print()
```

Saída:

```text
1 2 3
4 5 6
```

### Percorrendo por índices

```python
matriz = [
    [10, 20, 30],
    [40, 50, 60]
]

for l in range(len(matriz)):
    for c in range(len(matriz[l])):
        print("Linha:", l, "Coluna:", c, "Valor:", matriz[l][c])
```

Saída:

```text
Linha: 0 Coluna: 0 Valor: 10
Linha: 0 Coluna: 1 Valor: 20
Linha: 0 Coluna: 2 Valor: 30
Linha: 1 Coluna: 0 Valor: 40
Linha: 1 Coluna: 1 Valor: 50
Linha: 1 Coluna: 2 Valor: 60
```

### Teste de mesa do `for` aninhado

Para a matriz:

```python
matriz = [
    ["A", "B"],
    ["C", "D"]
]
```

| Passo | `l` | `c` | `matriz[l][c]` |
|---:|---:|---:|---|
| 1 | 0 | 0 | `"A"` |
| 2 | 0 | 1 | `"B"` |
| 3 | 1 | 0 | `"C"` |
| 4 | 1 | 1 | `"D"` |

O laço interno percorre todas as colunas antes que o laço externo avance para a próxima linha.

---

## 18. Jogo da velha simples

O tabuleiro do jogo da velha é uma matriz com três linhas e três colunas:

```python
tabuleiro = [
    [" ", " ", " "],
    [" ", " ", " "],
    [" ", " ", " "]
]
```

### Exibindo o tabuleiro

```python
tabuleiro = [
    ["X", " ", "O"],
    [" ", "X", " "],
    ["O", " ", "X"]
]

for l in range(3):
    print(tabuleiro[l][0], "|", tabuleiro[l][1], "|", tabuleiro[l][2])

    if l < 2:
        print("--+---+--")
```

Saída:

```text
X |   | O
--+---+--
  | X |  
--+---+--
O |   | X
```

### Uma jogada

O jogador informa linha e coluna entre `0` e `2`:

```python
tabuleiro = [
    [" ", " ", " "],
    [" ", " ", " "],
    [" ", " ", " "]
]

linha = int(input("Linha de 0 a 2: "))
coluna = int(input("Coluna de 0 a 2: "))

if linha >= 0 and linha <= 2 and coluna >= 0 and coluna <= 2:
    if tabuleiro[linha][coluna] == " ":
        tabuleiro[linha][coluna] = "X"
        print("Jogada realizada.")
    else:
        print("Essa posição já está ocupada.")
else:
    print("Linha ou coluna inválida.")

for l in range(3):
    print(tabuleiro[l][0], "|", tabuleiro[l][1], "|", tabuleiro[l][2])

    if l < 2:
        print("--+---+--")
```

Exemplo de execução:

```text
Linha de 0 a 2: 1
Coluna de 0 a 2: 2
Jogada realizada.
  |   |  
--+---+--
  |   | X
--+---+--
  |   |  
```

### Duas jogadas simples

```python
tabuleiro = [
    [" ", " ", " "],
    [" ", " ", " "],
    [" ", " ", " "]
]

jogador = "X"

for rodada in range(2):
    print("Jogador:", jogador)

    linha = int(input("Linha de 0 a 2: "))
    coluna = int(input("Coluna de 0 a 2: "))

    if linha < 0 or linha > 2 or coluna < 0 or coluna > 2:
        print("Posição inválida.")
        continue

    if tabuleiro[linha][coluna] != " ":
        print("Posição ocupada.")
        continue

    tabuleiro[linha][coluna] = jogador

    for l in range(3):
        print(tabuleiro[l][0], "|", tabuleiro[l][1], "|", tabuleiro[l][2])

        if l < 2:
            print("--+---+--")

    if jogador == "X":
        jogador = "O"
    else:
        jogador = "X"
```

Esse exemplo ainda não verifica um vencedor. Seu objetivo é praticar:

- matriz;
- acesso por linha e coluna;
- alteração de uma célula;
- validação de posições;
- alternância entre jogadores.

---

## 19. Resumo

### Listas

```python
lista = [10, 20, 30]
```

| Operação | Código | Resultado |
|---|---|---|
| Primeiro elemento | `lista[0]` | `10` |
| Último elemento | `lista[-1]` | `30` |
| Tamanho | `len(lista)` | `3` |
| Adicionar | `lista.append(40)` | `[10, 20, 30, 40]` |
| Alterar | `lista[1] = 25` | `[10, 25, 30]` |
| Verificar presença | `20 in lista` | `True` ou `False` |

### Matrizes

```python
m = [
    [1, 2],
    [3, 4]
]
```

| Operação | Código | Resultado |
|---|---|---|
| Primeira linha | `m[0]` | `[1, 2]` |
| Linha 0, coluna 1 | `m[0][1]` | `2` |
| Linha 1, coluna 0 | `m[1][0]` | `3` |
| Alterar uma célula | `m[1][1] = 9` | `[[1, 2], [3, 9]]` |

---

## 20. Quiz

### Questão 1

Qual é a saída?

```python
valores = [4, 8, 12]

print(valores[0])
```

A. `0`  
B. `4`  
C. `8`  
D. `12`

---

### Questão 2

Qual expressão acessa o último elemento?

```python
cores = ["azul", "verde", "vermelho"]
```

A. `cores[3]`  
B. `cores[0]`  
C. `cores[-1]`  
D. `cores[len(cores)]`

---

### Questão 3

Qual é o resultado?

```python
numeros = [2, 4]

numeros.append(6)
numeros[0] = 1

print(numeros)
```

A. `[2, 4, 6]`  
B. `[1, 4, 6]`  
C. `[1, 2, 4]`  
D. `[6, 4, 1]`

---

### Questão 4

Qual é a saída?

```python
nomes = ["Lia", "Rui", "Bia"]

print(len(nomes))
```

A. `2`  
B. `3`  
C. `4`  
D. Ocorre um erro.

---

### Questão 5

O que acontece?

```python
lista = [10, 20, 30]

print(lista[3])
```

A. Imprime `30`.  
B. Imprime `3`.  
C. Imprime uma lista vazia.  
D. Ocorre `IndexError: list index out of range`.

---

### Questão 6

Qual é a saída?

```python
numeros = [3, 7, 9]

if 7 in numeros:
    print("Sim")
else:
    print("Não")
```

A. `Sim`  
B. `Não`  
C. `7`  
D. Ocorre um erro.

---

### Questão 7

Qual valor será exibido?

```python
m = [
    [5, 6],
    [7, 8]
]

print(m[1][0])
```

A. `5`  
B. `6`  
C. `7`  
D. `8`

---

### Questão 8

Em um percurso de matriz com dois laços, qual é normalmente a função do laço interno?

A. Criar outra matriz.  
B. Percorrer as colunas de uma linha.  
C. Encerrar o programa.  
D. Calcular apenas a quantidade de linhas.

---

## Gabarito do quiz

1. B  
2. C  
3. B  
4. B  
5. D  
6. A  
7. C  
8. B

---

## 21. Desafio único — Mini placar de três jogadores

Crie um programa que:

1. crie uma lista vazia chamada `pontos`;
2. peça a pontuação de três jogadores;
3. adicione cada pontuação com `append`;
4. percorra a lista para calcular:
   - a soma dos pontos;
   - a maior pontuação;
   - a média;
5. peça uma pontuação para pesquisa;
6. use `in` para informar se ela aparece no placar;
7. mostre todos os resultados.

Exemplo de execução:

```text
Pontuação do jogador 1: 8
Pontuação do jogador 2: 15
Pontuação do jogador 3: 10
Soma: 33
Maior pontuação: 15
Média: 11.0
Pontuação para pesquisar: 10
Essa pontuação está no placar.
```

Código inicial:

```python
pontos = []

for i in range(3):
    valor = int(input("Pontuação do jogador: "))
    # Adicione o valor à lista.

# Calcule a soma.

# Encontre a maior pontuação.

# Calcule a média.

# Pesquise uma pontuação com in.

# Mostre os resultados.
```

Antes de executar, faça um teste de mesa usando as pontuações:

```text
8, 15, 10
```