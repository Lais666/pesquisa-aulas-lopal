# Aula 09 — Tratamento de erros em Python

## Objetivos da aula

Ao final desta aula, você deverá ser capaz de:

- diferenciar erro de sintaxe de erro em tempo de execução;
- identificar as partes principais de uma mensagem de erro;
- reconhecer exceções comuns do Python;
- usar `try`, `except`, `else` e `finally`;
- capturar tipos específicos de exceção;
- validar entradas com `while True`, `try` e `break`;
- gerar uma exceção com `raise`;
- aplicar boas práticas no tratamento de erros.

---

## 1. Por que os erros acontecem?

Erros fazem parte da programação. Eles podem ocorrer por vários motivos:

- uma instrução foi escrita incorretamente;
- o usuário digitou um valor inesperado;
- uma divisão foi feita por zero;
- o programa tentou acessar uma posição inexistente de uma lista;
- uma operação foi realizada com tipos incompatíveis.

O objetivo do tratamento de erros não é esconder problemas. É permitir que o programa reconheça situações previstas e responda de maneira adequada.

### Analogia do airbag

O `try/except` pode ser comparado ao airbag de um carro.

O airbag não impede todos os acidentes. Porém, quando uma situação perigosa acontece, ele reduz o impacto e evita consequências maiores.

Da mesma forma, o tratamento de erros não corrige automaticamente qualquer problema. Ele permite que o programa reaja a determinadas falhas sem encerrar de maneira inesperada.

### Analogia do plano B

Imagine este plano:

1. tentar fazer uma atividade ao ar livre;
2. se chover, fazer uma atividade em local fechado.

Em Python, a ideia seria:

```python
try:
    # Plano principal
    print("Fazer atividade ao ar livre")
except:
    # Plano B
    print("Fazer atividade em local fechado")
```

Esse exemplo mostra a ideia geral. Mais adiante veremos que um `except` sem o tipo da exceção deve ser evitado.

---

## 2. Erro de sintaxe

Um erro de sintaxe ocorre quando o código não segue as regras de escrita da linguagem Python.

É semelhante a escrever uma frase sem respeitar as regras básicas de um idioma.

### Exemplo

```python
idade = 18

if idade >= 18
    print("Maior de idade")
```

O código está sem os dois-pontos (`:`) depois da condição.

Uma possível mensagem será:

```text
SyntaxError: expected ':'
```

### Outro exemplo

```python
print("Olá"
```

Nesse caso, falta fechar o parêntese.

```text
SyntaxError: '(' was never closed
```

Quando existe um erro de sintaxe, o Python não consegue interpretar corretamente o código. Por isso, ele nem inicia a execução daquela instrução.

---

## 3. Erro em tempo de execução: exceção

Um erro em tempo de execução ocorre quando o código possui uma sintaxe válida, mas encontra um problema enquanto está sendo executado.

Esse tipo de erro é chamado de **exceção**.

### Exemplo

```python
numero = int("abc")
print(numero)
```

A sintaxe está correta, mas `"abc"` não pode ser convertido em um número inteiro.

```text
ValueError: invalid literal for int() with base 10: 'abc'
```

### Outro exemplo

```python
resultado = 10 / 0
print(resultado)
```

A instrução está escrita corretamente, mas uma divisão por zero não é permitida.

```text
ZeroDivisionError: division by zero
```

---

## 4. Erro de sintaxe x exceção

| Situação | Momento do problema | Exemplo |
|---|---|---|
| Erro de sintaxe | Antes da execução normal | Esquecer `:` depois de um `if` |
| Exceção | Durante a execução | Tentar calcular `10 / 0` |

O tratamento com `try/except` é usado principalmente para exceções em tempo de execução. Ele não deve ser visto como uma forma de consertar código escrito com sintaxe incorreta.

---

## 5. Como ler uma mensagem de erro

Quando ocorre uma exceção, o Python apresenta informações que ajudam a encontrar o problema.

Considere:

```python
def calcular_media(total, quantidade):
    return total / quantidade

media = calcular_media(100, 0)
print(media)
```

Uma mensagem semelhante a esta poderá aparecer:

```text
Traceback (most recent call last):
  File "<stdin>", line 4, in <module>
  File "<stdin>", line 2, in calcular_media
ZeroDivisionError: division by zero
```

### Partes principais

#### `Traceback`

O **Traceback** mostra o caminho percorrido pelo programa até chegar ao erro.

Em programas com funções, ele ajuda a entender:

- onde a função foi chamada;
- em qual função o problema aconteceu;
- qual instrução provocou a exceção.

#### Linha

A mensagem indica a linha relacionada ao erro:

```text
line 2
```

Em notebooks, a indicação pode aparecer como parte de uma célula, por exemplo:

```text
Cell In[3], line 2
```

#### Tipo da exceção

O tipo aparece no final:

```text
ZeroDivisionError
```

Ele identifica a categoria do problema.

#### Descrição

Depois dos dois-pontos aparece uma descrição:

```text
division by zero
```

Ela fornece mais detalhes sobre o que aconteceu.

### Ordem recomendada de leitura

Ao encontrar uma mensagem de erro:

1. leia a última linha;
2. identifique o tipo da exceção;
3. leia a descrição;
4. observe a linha indicada;
5. acompanhe o Traceback se o erro envolver funções.

---

## 6. Exceções comuns

### 6.1 `ValueError`

Ocorre quando o tipo de operação é válido, mas o valor recebido é inadequado.

```python
idade = int("abc")
```

Resultado:

```text
ValueError: invalid literal for int() with base 10: 'abc'
```

Um caso comum acontece quando o usuário digita um texto onde o programa espera um número:

```python
idade = int(input("Digite sua idade: "))
```

Se o usuário escrever `dez`, ocorrerá `ValueError`.

---

### 6.2 `ZeroDivisionError`

Ocorre quando o programa tenta dividir um número por zero.

```python
resultado = 20 / 0
```

Resultado:

```text
ZeroDivisionError: division by zero
```

---

### 6.3 `IndexError`

Ocorre quando o programa tenta acessar uma posição inexistente de uma lista.

```python
nomes = ["Ana", "Bia", "Caio"]

print(nomes[5])
```

A lista possui somente os índices `0`, `1` e `2`.

Resultado:

```text
IndexError: list index out of range
```

O mesmo problema pode acontecer em matrizes:

```python
matriz = [
    [1, 2],
    [3, 4]
]

print(matriz[3][0])
```

---

### 6.4 `NameError`

Ocorre quando o programa tenta usar um nome que não foi definido.

```python
print(nota_final)
```

Se `nota_final` ainda não existir, o resultado será semelhante a:

```text
NameError: name 'nota_final' is not defined
```

Também pode acontecer por erro de digitação:

```python
nome = "Carla"

print(nom)
```

---

### 6.5 `TypeError`

Ocorre quando uma operação é aplicada a tipos incompatíveis.

```python
resultado = "Idade: " + 18
```

Nesse caso, o programa tenta somar uma `str` com um `int`.

Resultado semelhante:

```text
TypeError: can only concatenate str (not "int") to str
```

Uma possível correção é usar uma f-string:

```python
idade = 18

print(f"Idade: {idade}")
```

Outro exemplo:

```python
resultado = 10 + [20, 30]
```

Não é possível somar diretamente um número inteiro com uma lista.

---

## 7. `try` e `except`

O bloco `try` contém o código que pode gerar uma exceção.

O bloco `except` contém o plano B: o que deverá acontecer se a exceção for capturada.

```python
try:
    idade = int(input("Digite sua idade: "))
    print(f"Sua idade é {idade}.")
except ValueError:
    print("Entrada inválida. Digite um número inteiro.")
```

Se o usuário digitar `20`, o código do `try` será concluído.

Se o usuário digitar `vinte`, ocorrerá `ValueError` e o bloco `except` será executado.

---

## 8. Capturando um tipo específico

É uma boa prática informar qual exceção será tratada.

```python
try:
    numero = int(input("Digite um número inteiro: "))
    print(f"Número informado: {numero}")
except ValueError:
    print("Você não digitou um número inteiro válido.")
```

Isso torna o código mais claro e evita esconder erros que não estavam previstos.

### Evite um `except` vazio

```python
try:
    numero = int(input("Digite um número: "))
except:
    print("Algo deu errado.")
```

Esse `except` captura praticamente qualquer exceção, inclusive problemas que o programador talvez precise investigar.

Prefira:

```python
try:
    numero = int(input("Digite um número: "))
except ValueError:
    print("Digite apenas números inteiros.")
```

---

## 9. Vários blocos `except`

Uma mesma operação pode gerar exceções diferentes.

```python
try:
    numero1 = int(input("Digite o primeiro número: "))
    numero2 = int(input("Digite o segundo número: "))

    resultado = numero1 / numero2

    print(f"Resultado: {resultado}")
except ValueError:
    print("Digite somente números inteiros.")
except ZeroDivisionError:
    print("Não é possível dividir por zero.")
```

Possibilidades:

- se o usuário digitar texto, ocorrerá `ValueError`;
- se o segundo número for zero, ocorrerá `ZeroDivisionError`;
- se as duas entradas forem válidas e o divisor não for zero, o resultado será exibido.

---

## 10. Usando `except ... as e`

É possível guardar o objeto da exceção em uma variável.

Por convenção, costuma-se usar o nome `e`.

```python
try:
    numero = int(input("Digite um número inteiro: "))
except ValueError as e:
    print(f"Não foi possível converter a entrada: {e}")
```

A variável `e` contém a mensagem original da exceção.

Isso pode ser útil durante os estudos e na investigação de problemas:

```python
try:
    valores = [10, 20, 30]
    print(valores[8])
except IndexError as e:
    print(f"Erro de índice: {e}")
```

Para mensagens mostradas a usuários, geralmente é melhor apresentar uma explicação clara:

```python
try:
    idade = int(input("Digite sua idade: "))
except ValueError:
    print("Idade inválida. Digite um número inteiro.")
```

---

## 11. `else`

O bloco `else` é executado somente quando nenhuma exceção acontece no `try`.

```python
try:
    numero = int(input("Digite um número inteiro: "))
except ValueError:
    print("Entrada inválida.")
else:
    dobro = numero * 2
    print(f"O dobro é {dobro}.")
```

O `else` ajuda a separar:

- o código que pode gerar a exceção;
- o código que deve executar depois que a operação foi bem-sucedida.

---

## 12. `finally`

O bloco `finally` é executado sempre:

- quando nenhuma exceção acontece;
- quando uma exceção é capturada.

```python
try:
    numero = int(input("Digite um número inteiro: "))
except ValueError:
    print("Entrada inválida.")
else:
    print(f"Você digitou {numero}.")
finally:
    print("Fim da tentativa.")
```

Se a entrada for válida:

```text
Você digitou 10.
Fim da tentativa.
```

Se a entrada for inválida:

```text
Entrada inválida.
Fim da tentativa.
```

Nesta etapa do curso, o `finally` pode ser entendido como um bloco usado para uma ação que deve acontecer ao final da tentativa, independentemente do resultado.

---

## 13. Estrutura completa

A estrutura completa pode conter `try`, um ou mais `except`, `else` e `finally`.

```python
try:
    dividendo = int(input("Digite o dividendo: "))
    divisor = int(input("Digite o divisor: "))
    resultado = dividendo / divisor
except ValueError:
    print("Digite somente números inteiros.")
except ZeroDivisionError:
    print("O divisor não pode ser zero.")
else:
    print(f"Resultado: {resultado}")
finally:
    print("Operação encerrada.")
```

A ordem é:

1. o Python tenta executar o `try`;
2. se ocorrer uma exceção prevista, executa o `except` correspondente;
3. se não ocorrer exceção, executa o `else`;
4. ao final, executa o `finally`.

Nem todos os blocos precisam estar presentes. Uma estrutura simples pode ter apenas `try` e `except`.

---

## 14. Validando uma entrada até ela ser correta

Podemos combinar:

- `while True`;
- `try`;
- `except`;
- `break`.

```python
while True:
    try:
        idade = int(input("Digite sua idade: "))
        break
    except ValueError:
        print("Entrada inválida. Digite um número inteiro.")

print(f"Idade registrada: {idade}")
```

### Como funciona

1. `while True` cria uma repetição;
2. o programa tenta converter a entrada para `int`;
3. se ocorrer `ValueError`, mostra uma mensagem e repete;
4. se a conversão funcionar, o `break` encerra o laço;
5. o programa continua depois do `while`.

### Validando também o valor

Converter corretamente não significa que o valor seja aceitável.

```python
while True:
    try:
        idade = int(input("Digite uma idade entre 0 e 120: "))

        if idade < 0 or idade > 120:
            print("A idade deve estar entre 0 e 120.")
        else:
            break
    except ValueError:
        print("Digite um número inteiro.")

print(f"Idade registrada: {idade}")
```

Nesse exemplo:

- `try/except` verifica se a entrada pode ser convertida;
- `if/else` verifica se o valor está dentro do intervalo permitido.

---

## 15. Gerando uma exceção com `raise`

A palavra-chave `raise` permite gerar uma exceção de propósito.

Isso é útil quando uma função recebe um valor que não deveria aceitar.

```python
def calcular_media(nota1, nota2):
    if nota1 < 0 or nota1 > 10:
        raise ValueError("A primeira nota deve estar entre 0 e 10.")

    if nota2 < 0 or nota2 > 10:
        raise ValueError("A segunda nota deve estar entre 0 e 10.")

    return (nota1 + nota2) / 2
```

Uso da função:

```python
try:
    media = calcular_media(8, 15)
except ValueError as e:
    print(f"Não foi possível calcular a média: {e}")
else:
    print(f"Média: {media}")
```

Nesse caso, a função identifica que `15` não é uma nota válida e gera uma `ValueError`.

### Outro exemplo simples

```python
def dividir(a, b):
    if b == 0:
        raise ValueError("O divisor deve ser diferente de zero.")

    return a / b
```

Uso:

```python
try:
    resultado = dividir(10, 0)
except ValueError as e:
    print(e)
else:
    print(resultado)
```

O `raise` comunica claramente que a função recebeu um valor inválido.

---

## 16. Boas práticas

### Capture exceções específicas

Evite:

```python
try:
    numero = int(input("Número: "))
except:
    print("Erro.")
```

Prefira:

```python
try:
    numero = int(input("Número: "))
except ValueError:
    print("Digite um número inteiro válido.")
```

### Mantenha o `try` pequeno

Quanto mais instruções estiverem dentro do `try`, mais difícil será identificar qual delas causou o problema.

Evite:

```python
try:
    numero = int(input("Digite um número: "))
    dobro = numero * 2
    mensagem = f"O dobro é {dobro}."
    print(mensagem)
except ValueError:
    print("Entrada inválida.")
```

Uma organização melhor é:

```python
try:
    numero = int(input("Digite um número: "))
except ValueError:
    print("Entrada inválida.")
else:
    dobro = numero * 2
    print(f"O dobro é {dobro}.")
```

### Escreva mensagens claras

Mensagem pouco útil:

```python
print("Erro.")
```

Mensagem mais clara:

```python
print("Entrada inválida. Digite um número inteiro.")
```

### Não use exceções para esconder defeitos

Se uma variável foi escrita com o nome errado, o melhor é corrigir o código.

```python
nome = "Lia"

try:
    print(nme)
except NameError:
    print("Não foi possível mostrar o nome.")
```

O tratamento acima apenas esconde o erro de digitação. A correção adequada é:

```python
nome = "Lia"

print(nome)
```

### Trate apenas situações que o programa sabe resolver

Entradas inválidas e divisões por zero podem ser situações esperadas em uma calculadora.

Já um erro inesperado causado pelo código deve ser investigado e corrigido.

---

## 17. Erros comuns ao usar `try/except`

### Esquecer os dois-pontos

Incorreto:

```python
try
    numero = int(input("Número: "))
```

Correto:

```python
try:
    numero = int(input("Número: "))
```

### Errar a indentação

Incorreto:

```python
try:
numero = int(input("Número: "))
except ValueError:
print("Entrada inválida.")
```

Correto:

```python
try:
    numero = int(input("Número: "))
except ValueError:
    print("Entrada inválida.")
```

### Colocar o `except` antes do `try`

Incorreto:

```python
except ValueError:
    print("Entrada inválida.")

try:
    numero = int(input("Número: "))
```

O `except` precisa estar associado a um `try` anterior.

### Capturar a exceção errada

```python
try:
    numero = int("abc")
except ZeroDivisionError:
    print("Não é possível dividir por zero.")
```

O código gera `ValueError`, não `ZeroDivisionError`. Portanto, esse `except` não tratará o problema.

### Usar `break` fora de um laço

```python
try:
    numero = int(input("Número: "))
    break
except ValueError:
    print("Entrada inválida.")
```

O `break` só pode ser usado dentro de `for` ou `while`.

### Colocar código demais no `try`

Um `try` muito grande dificulta a descoberta da instrução que provocou a exceção. Mantenha nele somente as operações que realmente podem causar o erro que será tratado.

### Criar repetição sem saída

```python
while True:
    try:
        numero = int(input("Número: "))
    except ValueError:
        print("Entrada inválida.")
```

Mesmo quando a entrada for válida, o laço continuará porque não existe `break`.

Correção:

```python
while True:
    try:
        numero = int(input("Número: "))
        break
    except ValueError:
        print("Entrada inválida.")
```

---

## 18. Exemplos rápidos

### Conversão segura

```python
try:
    quantidade = int(input("Quantidade: "))
except ValueError:
    print("A quantidade deve ser um número inteiro.")
else:
    print(f"Quantidade registrada: {quantidade}")
```

### Divisão segura

```python
try:
    resultado = 100 / int(input("Digite o divisor: "))
except ValueError:
    print("Digite um número inteiro.")
except ZeroDivisionError:
    print("O divisor não pode ser zero.")
else:
    print(f"Resultado: {resultado}")
```

### Acesso seguro a uma lista

```python
cores = ["azul", "verde", "vermelho"]

try:
    indice = int(input("Digite o índice da cor: "))
    cor = cores[indice]
except ValueError:
    print("O índice deve ser um número inteiro.")
except IndexError:
    print("Essa posição não existe na lista.")
else:
    print(f"Cor escolhida: {cor}")
```

> Observação: índices negativos, como `-1`, são válidos em Python e acessam elementos a partir do final da lista.

---

## 19. Quiz

### 1. Qual é a principal diferença entre erro de sintaxe e exceção?

A. O erro de sintaxe acontece somente em funções.  
B. A exceção sempre acontece antes da execução.  
C. O erro de sintaxe viola as regras da linguagem; a exceção acontece durante a execução.  
D. Não existe diferença.

### 2. Qual exceção é gerada por este código?

```python
numero = int("Python")
```

A. `TypeError`  
B. `ValueError`  
C. `IndexError`  
D. `NameError`

### 3. Qual exceção é gerada por este código?

```python
resultado = 50 / 0
```

A. `ZeroDivisionError`  
B. `ValueError`  
C. `NameError`  
D. `IndexError`

### 4. O que o Traceback mostra?

A. Apenas o resultado correto do programa.  
B. O caminho de execução até o erro.  
C. Uma lista de comandos disponíveis.  
D. Somente os valores digitados pelo usuário.

### 5. Quando o bloco `else` associado ao `try` é executado?

A. Sempre.  
B. Somente quando ocorre uma exceção.  
C. Somente quando não ocorre uma exceção no `try`.  
D. Apenas quando existe um `finally`.

### 6. Quando o bloco `finally` é executado?

A. Somente quando a entrada é válida.  
B. Somente quando ocorre `ValueError`.  
C. Sempre ao final da tentativa, com ou sem exceção capturada.  
D. Nunca em notebooks.

### 7. Por que é melhor escrever `except ValueError` em vez de apenas `except`?

A. Porque `except ValueError` captura todos os erros.  
B. Porque deixa claro qual problema está sendo tratado e evita esconder outras falhas.  
C. Porque o `except` sem tipo não existe em Python.  
D. Porque elimina a necessidade do `try`.

### 8. Qual é a função do `raise`?

A. Encerrar todos os laços do programa.  
B. Criar uma função.  
C. Gerar uma exceção de propósito.  
D. Converter um texto em número.

---

## 20. Gabarito do quiz

1. **C** — O erro de sintaxe viola as regras de escrita da linguagem; a exceção ocorre durante a execução.
2. **B** — `"Python"` não pode ser convertido para um número inteiro.
3. **A** — Não é possível dividir um número por zero.
4. **B** — O Traceback mostra o caminho percorrido até o ponto do erro.
5. **C** — O `else` é executado quando o `try` termina sem exceção.
6. **C** — O `finally` é executado ao final, independentemente do resultado da tentativa.
7. **B** — Capturar um tipo específico documenta a intenção e evita esconder outros problemas.
8. **C** — `raise` gera uma exceção intencionalmente.

---

## 21. Desafio prático — Calculadora de divisão segura

Crie um programa que:

1. peça dois números inteiros ao usuário;
2. tente dividir o primeiro número pelo segundo;
3. não encerre inesperadamente se o usuário digitar texto;
4. não encerre inesperadamente se o segundo número for zero;
5. mostre uma mensagem específica para cada problema;
6. mostre o resultado quando a divisão for possível;
7. informe ao final que a operação foi encerrada.

Use:

- `try`;
- `except ValueError`;
- `except ZeroDivisionError`;
- `else`;
- `finally`.

### Exemplos de execução

Entrada válida:

```text
Digite o primeiro número: 20
Digite o segundo número: 4
Resultado: 5.0
Operação encerrada.
```

Texto no lugar de número:

```text
Digite o primeiro número: vinte
Entrada inválida. Digite somente números inteiros.
Operação encerrada.
```

Divisão por zero:

```text
Digite o primeiro número: 20
Digite o segundo número: 0
Não é possível dividir por zero.
Operação encerrada.
```

### Uma possível solução

```python
try:
    numero1 = int(input("Digite o primeiro número: "))
    numero2 = int(input("Digite o segundo número: "))
    resultado = numero1 / numero2
except ValueError:
    print("Entrada inválida. Digite somente números inteiros.")
except ZeroDivisionError:
    print("Não é possível dividir por zero.")
else:
    print(f"Resultado: {resultado}")
finally:
    print("Operação encerrada.")
```

---

## 22. Glossário

**Erro de sintaxe:** problema causado quando o código não respeita as regras de escrita do Python.

**Exceção:** problema que ocorre durante a execução de um código com sintaxe válida.

**Traceback:** sequência de informações que mostra o caminho percorrido pelo programa até a exceção.

**`try`:** bloco que contém o código que será tentado.

**`except`:** bloco executado quando uma exceção compatível é capturada.

**`else`:** bloco executado quando nenhuma exceção acontece no `try`.

**`finally`:** bloco executado ao final da tentativa, ocorrendo ou não uma exceção capturada.

**`raise`:** comando usado para gerar uma exceção intencionalmente.

**`ValueError`:** exceção relacionada a um valor inadequado para uma operação, como `int("abc")`.

**`ZeroDivisionError`:** exceção gerada por uma tentativa de divisão por zero.

**`IndexError`:** exceção gerada ao acessar uma posição inexistente de uma lista ou matriz.

**`NameError`:** exceção gerada ao usar um nome que não foi definido.

**`TypeError`:** exceção gerada quando uma operação recebe tipos incompatíveis.

**Validação:** processo de verificar se uma entrada possui o tipo e o valor esperados.

**Objeto da exceção:** valor que contém informações sobre a exceção capturada, normalmente armazenado com `except ... as e`.