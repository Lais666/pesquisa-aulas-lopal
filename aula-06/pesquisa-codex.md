# Aula 06 — Estruturas de repetição em Python

## 1. Objetivos de aprendizagem

Ao final da aula, o estudante deverá ser capaz de:

- explicar por que usamos estruturas de repetição;
- construir repetições com `for` e `range()`;
- interpretar início, fim exclusivo e passo de um `range`;
- construir um `while` controlado por condição;
- utilizar contador e acumulador;
- acompanhar um algoritmo por meio de teste de mesa;
- reconhecer e evitar laços infinitos;
- utilizar `break` e `continue`;
- identificar erros de recuo e de controle da repetição;
- desenvolver um jogo simples sem listas e sem números aleatórios.

## 2. Motivação: por que repetir?

Imagine que precisamos imprimir cinco vezes a mensagem “Bem-vindo”:

```python
print("Bem-vindo")
print("Bem-vindo")
print("Bem-vindo")
print("Bem-vindo")
print("Bem-vindo")
```

Funciona, mas não é uma boa solução. Se fossem cem repetições, precisaríamos escrever cem comandos.

Uma estrutura de repetição permite declarar:

> “Execute este bloco determinada quantidade de vezes ou enquanto uma condição for verdadeira.”

```python
for repeticao in range(5):
    print("Bem-vindo")
```

### Analogias do cotidiano

- **`for`:** “Para cada volta prevista na pista, complete uma volta.”
- **`while`:** “Enquanto o sinal estiver vermelho, continue esperando.”
- **contador:** o marcador de voltas de uma corrida.
- **acumulador:** um cofrinho que recebe novos valores.
- **`break`:** uma saída de emergência.
- **`continue`:** pular uma etapa e seguir para a próxima volta.

---

# 3. Repetição com `for`

O `for` é indicado quando sabemos quantas repetições devem acontecer ou quando conseguimos representar as repetições com `range()`.

```python
for numero in range(5):
    print(numero)
```

Saída:

```text
0
1
2
3
4
```

Em cada repetição, a variável `numero` recebe um valor produzido pelo `range()`.

## 3.1 `range(fim)`

```python
for numero in range(5):
    print(numero)
```

O valor inicial padrão é `0`. O final, `5`, não é incluído.

Portanto:

```text
range(5) → 0, 1, 2, 3, 4
```

## 3.2 `range(início, fim)`

```python
for numero in range(2, 6):
    print(numero)
```

Saída:

```text
2
3
4
5
```

O primeiro valor é incluído, mas o último é exclusivo:

```text
range(2, 6) → 2, 3, 4, 5
```

Uma forma útil de pensar é:

```text
início ≤ valor < fim
```

### Analogia

O fim exclusivo se parece com uma catraca de saída: quando o valor chega ao limite final, ele já está fora da repetição.

## 3.3 `range(início, fim, passo)`

```python
for numero in range(2, 11, 2):
    print(numero)
```

Saída:

```text
2
4
6
8
10
```

O passo determina quanto será acrescentado a cada repetição.

```text
range(2, 11, 2) → 2, 4, 6, 8, 10
```

### Contagem regressiva

Para diminuir os valores, o passo deve ser negativo:

```python
for numero in range(5, 0, -1):
    print(numero)

print("Já!")
```

Saída:

```text
5
4
3
2
1
Já!
```

Se o passo for negativo, o início normalmente precisa ser maior que o fim.

---

# 4. Exemplo: tabuada

```python
numero = int(input("Digite um número: "))

for multiplicador in range(1, 11):
    resultado = numero * multiplicador
    print(f"{numero} × {multiplicador} = {resultado}")
```

Para a entrada `3`, a saída começa assim:

```text
3 × 1 = 3
3 × 2 = 6
3 × 3 = 9
```

### Pergunta para a turma

Por que usamos `range(1, 11)` e não `range(1, 10)`?

Resposta: porque o fim é exclusivo. Para que o valor `10` participe, o limite precisa ser `11`.

---

# 5. Repetição com `while`

O `while` executa um bloco **enquanto uma condição for verdadeira**.

```python
contador = 1

while contador <= 5:
    print(contador)
    contador = contador + 1
```

Saída:

```text
1
2
3
4
5
```

O funcionamento pode ser dividido em três partes:

```python
contador = 1              # inicialização

while contador <= 5:      # condição
    print(contador)
    contador = contador + 1  # atualização
```

A condição é testada antes de cada repetição. Se ela já começar falsa, o corpo do `while` não será executado.

### Analogia do cotidiano

```text
Enquanto ainda houver louça suja:
    lave uma peça
```

Cada peça lavada altera a situação. Em algum momento, não haverá mais louça suja e a repetição terminará.

---

# 6. Contador e acumulador

Embora ambos sejam variáveis atualizadas dentro de repetições, eles possuem funções diferentes.

## Contador

Registra quantas vezes alguma coisa aconteceu. Normalmente aumenta de um em um.

```python
contador = 0

while contador < 3:
    print("Executando...")
    contador = contador + 1
```

## Acumulador

Armazena uma soma progressiva.

```python
soma = 0

for numero in range(1, 6):
    soma = soma + numero

print(f"Soma: {soma}")
```

Saída:

```text
Soma: 15
```

O acumulador funciona como um cofrinho:

```text
0 + 1 = 1
1 + 2 = 3
3 + 3 = 6
6 + 4 = 10
10 + 5 = 15
```

## Exemplo sem listas: somar números informados

```python
quantidade = int(input("Quantos números deseja somar? "))

contador = 1
soma = 0

while contador <= quantidade:
    numero = float(input(f"Digite o {contador}º número: "))
    soma = soma + numero
    contador = contador + 1

print(f"Soma final: {soma}")
```

---

# 7. Teste de mesa

O teste de mesa acompanha manualmente as variáveis a cada passo do algoritmo.

Considere:

```python
contador = 1
soma = 0

while contador <= 4:
    soma = soma + contador
    contador = contador + 1

print(soma)
```

| Repetição | `contador` antes | Condição | `soma` após a soma | `contador` após |
|---:|---:|:---:|---:|---:|
| 1 | 1 | `1 <= 4` → verdadeira | 1 | 2 |
| 2 | 2 | `2 <= 4` → verdadeira | 3 | 3 |
| 3 | 3 | `3 <= 4` → verdadeira | 6 | 4 |
| 4 | 4 | `4 <= 4` → verdadeira | 10 | 5 |
| — | 5 | `5 <= 4` → falsa | 10 | 5 |

Saída:

```text
10
```

### Estratégia didática

Peça que quatro estudantes representem:

- a condição;
- o contador;
- o acumulador;
- a saída.

A cada “volta”, cada estudante atualiza sua parte. Isso torna visível o estado do programa.

---

# 8. Validação de senha com `while`

```python
senha = ""

while senha != "python123":
    senha = input("Digite a senha: ")

print("Acesso permitido!")
```

O programa continua solicitando a senha enquanto o valor estiver incorreto.

## Com limite de tentativas

```python
senha_correta = "python123"
tentativas = 0
senha = ""

while senha != senha_correta and tentativas < 3:
    senha = input("Digite a senha: ")
    tentativas = tentativas + 1

if senha == senha_correta:
    print("Acesso permitido!")
else:
    print("Número de tentativas excedido.")
```

---

# 9. Laço infinito

Um laço infinito ocorre quando a condição nunca se torna falsa.

```python
contador = 1

while contador <= 5:
    print(contador)
```

A variável `contador` nunca muda. Portanto, a condição `contador <= 5` permanece verdadeira para sempre.

A versão correta é:

```python
contador = 1

while contador <= 5:
    print(contador)
    contador = contador + 1
```

Um laço infinito também pode ser criado intencionalmente:

```python
while True:
    comando = input("Digite 'sair' para encerrar: ")

    if comando == "sair":
        break
```

No terminal, normalmente podemos interromper um programa preso em repetição com `Ctrl+C`. O Python poderá mostrar:

```text
KeyboardInterrupt
```

---

# 10. `break`: interromper o laço

O `break` encerra imediatamente a repetição mais próxima.

```python
while True:
    senha = input("Senha: ")

    if senha == "python123":
        print("Acesso permitido!")
        break

    print("Senha incorreta.")
```

Fluxo:

```text
pedir senha
    ↓
senha correta? ── sim ──> break ──> sair do laço
    │
   não
    ↓
mostrar erro e repetir
```

O `break` é útil quando a condição de saída aparece no meio do processamento.

---

# 11. `continue`: pular a repetição atual

O `continue` abandona apenas a volta atual e inicia a próxima.

```python
for numero in range(1, 11):
    if numero == 5:
        continue

    print(numero)
```

O número `5` não será impresso, mas a repetição continuará com `6`.

Outro exemplo:

```python
for numero in range(1, 11):
    if numero % 2 != 0:
        continue

    print(f"{numero} é par")
```

## Cuidado com `continue` no `while`

```python
contador = 0

while contador < 5:
    contador = contador + 1

    if contador == 3:
        continue

    print(contador)
```

A atualização foi colocada antes do `continue`. Se ela ficasse depois, determinado caso poderia impedir o avanço da variável e provocar um laço infinito.

---

# 12. Erros comuns

## 12.1 Esquecer que o fim de `range()` é exclusivo

```python
for numero in range(1, 10):
    print(numero)
```

Esse código termina em `9`, não em `10`.

Correção:

```python
for numero in range(1, 11):
    print(numero)
```

Não há mensagem de erro: o programa funciona, mas produz um resultado diferente do esperado. É um **erro de lógica**.

## 12.2 Esquecer de atualizar a variável do `while`

```python
contador = 1

while contador <= 5:
    print(contador)
```

Também não há erro de sintaxe. O programa imprime `1` continuamente porque o estado nunca muda.

## 12.3 Recuo ausente

```python
for numero in range(3):
print(numero)
```

No Python 3.12, a mensagem é:

```text
IndentationError: expected an indented block after 'for' statement on line 1
```

Correção:

```python
for numero in range(3):
    print(numero)
```

## 12.4 Recuo inesperado

```python
numero = 10
    print(numero)
```

Mensagem:

```text
IndentationError: unexpected indent
```

## 12.5 Recuos incompatíveis

Misturar tabulação e espaços pode produzir:

```text
TabError: inconsistent use of tabs and spaces in indentation
```

A convenção mais comum é utilizar quatro espaços por nível de recuo.

## 12.6 Passo igual a zero

```python
for numero in range(1, 10, 0):
    print(numero)
```

Mensagem no Python 3.12:

```text
ValueError: range() arg 3 must not be zero
```

Um passo zero jamais faria a contagem avançar.

## 12.7 Número decimal em `range()`

```python
for numero in range(1, 5.0):
    print(numero)
```

Mensagem:

```text
TypeError: 'float' object cannot be interpreted as an integer
```

O `range()` exige valores inteiros.

## 12.8 `break` ou `continue` fora de um laço

```python
break
```

Mensagem:

```text
SyntaxError: 'break' outside loop
```

Para `continue`:

```text
SyntaxError: 'continue' not properly in loop
```

> As linhas completas do traceback, nomes de arquivo, indicadores `^` e números de linha variam conforme o arquivo e o local do erro. As linhas finais acima correspondem às mensagens do Python 3.12.

---

# 13. Jogo de adivinhação para dois jogadores

Neste jogo, o primeiro jogador escolhe o número secreto e o segundo tenta adivinhar. Não são usadas listas nem `random`.

```python
print("=== JOGO DE ADIVINHAÇÃO ===")

numero_secreto = int(input("Jogador 1, escolha um número de 1 a 100: "))

while numero_secreto < 1 or numero_secreto > 100:
    print("O número deve estar entre 1 e 100.")
    numero_secreto = int(input("Escolha outro número: "))

print("\n" * 30)
print("Jogador 2, tente descobrir o número!")

tentativas = 0

while True:
    palpite = int(input("Digite seu palpite: "))
    tentativas = tentativas + 1

    if palpite < 1 or palpite > 100:
        print("Digite um número entre 1 e 100.")
        continue

    if palpite == numero_secreto:
        print(f"Acertou em {tentativas} tentativas!")
        break
    elif palpite < numero_secreto:
        print("O número secreto é maior.")
    else:
        print("O número secreto é menor.")
```

### Conceitos presentes

- validação com `while`;
- laço intencional com `while True`;
- contador de tentativas;
- decisões com `if/elif/else`;
- `continue` para ignorar palpites fora do intervalo;
- `break` quando o jogador acerta;
- comparação de valores;
- f-string.

> `print("\n" * 30)` apenas afasta visualmente o número secreto. Não oferece sigilo real. Como extensão futura, pode-se estudar formas específicas do terminal para ocultar ou limpar a tela.

### Extensões possíveis

- determinar um máximo de tentativas;
- conceder pontuação conforme a quantidade de tentativas;
- permitir que o jogador digite `0` para desistir;
- informar se o palpite está “quente” ou “frio”;
- inverter os jogadores após a primeira rodada.

---

# 14. Ganchos interativos

## Gancho 1 — O robô obediente

Diga à turma:

> “Você é um robô. Dê três passos.”

Depois pergunte como escreveriam a instrução sem repetir a frase “dê um passo” três vezes. Apresente:

```python
for passo in range(3):
    print("Dê um passo")
```

## Gancho 2 — Preveja antes de executar

Mostre:

```python
for numero in range(2, 10, 3):
    print(numero)
```

Peça que os estudantes votem entre:

- `2, 5, 8`;
- `2, 5, 8, 11`;
- `3, 6, 9`;
- `2, 5, 8, 10`.

Depois execute o código.

## Gancho 3 — Encontre o laço infinito

```python
energia = 3

while energia > 0:
    print(f"Energia: {energia}")
```

Pergunta: qual comando está faltando?

```python
energia = energia - 1
```

## Gancho 4 — Teste de mesa humano

Entregue cartões com os valores de `contador` e `soma`. A turma executa cada linha e troca os cartões quando uma variável muda.

## Gancho 5 — Adivinhação coletiva

Um aluno escolhe o número secreto e a turma dá palpites. Antes de revelar a dica, todos devem decidir qual ramo será executado: `if`, `elif` ou `else`.

---

# 15. Quiz rápido

## Questão 1

Quais valores são produzidos?

```python
range(1, 5)
```

A. `1, 2, 3, 4, 5`  
B. `1, 2, 3, 4`  
C. `0, 1, 2, 3, 4`  
D. `1, 5`

## Questão 2

Qual é a saída?

```python
for numero in range(3):
    print(numero)
```

A. `1, 2, 3`  
B. `0, 1, 2`  
C. `0, 1, 2, 3`  
D. repete para sempre

## Questão 3

O que falta?

```python
contador = 1

while contador <= 10:
    print(contador)
```

A. um `input()`  
B. um `else`  
C. atualizar `contador`  
D. um segundo `while`

## Questão 4

Qual é a saída?

```python
for numero in range(10, 4, -2):
    print(numero)
```

A. `10, 8, 6`  
B. `10, 8, 6, 4`  
C. `4, 6, 8, 10`  
D. nenhuma saída

## Questão 5

Qual comando encerra completamente o laço atual?

A. `continue`  
B. `stop`  
C. `break`  
D. `exitloop`

## Questão 6

O que `continue` faz?

A. encerra o programa;  
B. reinicia todas as variáveis;  
C. encerra definitivamente o laço;  
D. pula o restante da repetição atual.

## Gabarito

1. B  
2. B  
3. C  
4. A  
5. C  
6. D

---

# 16. Desafio de encerramento

Escreva um programa que:

1. pergunte quantos valores serão digitados;
2. leia essa quantidade de números;
3. acumule a soma;
4. conte quantos números são positivos;
5. mostre a soma e a quantidade de positivos.

Restrição: não usar listas.

Uma possível solução:

```python
quantidade = int(input("Quantidade de valores: "))

contador = 1
soma = 0
positivos = 0

while contador <= quantidade:
    numero = float(input(f"Digite o {contador}º valor: "))
    soma = soma + numero

    if numero > 0:
        positivos = positivos + 1

    contador = contador + 1

print(f"Soma: {soma}")
print(f"Quantidade de positivos: {positivos}")
```

# Fontes

- [Python 3.12 — Mais ferramentas de controle de fluxo](https://docs.python.org/pt-br/3.12/tutorial/controlflow.html) — `for`, `range()`, `break` e `continue`.
- [Python 3.12 — Instruções compostas](https://docs.python.org/pt-br/3.12/reference/compound_stmts.html) — definição formal de `while` e `for`.
- [Python 3.12 — Erros e exceções](https://docs.python.org/pt-br/3.12/tutorial/errors.html) — erros de sintaxe, exceções e apresentação de mensagens.
- [Python 3.12 — Tipos sequência: `range`](https://docs.python.org/pt-br/3.12/library/stdtypes.html#ranges) — funcionamento de início, parada e passo.
- [PEP 8 — Indentation](https://peps.python.org/pep-0008/#indentation) — recomendação de quatro espaços por nível de recuo.