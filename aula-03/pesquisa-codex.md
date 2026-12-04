# Aula 03 — Variáveis, tipos de dados, entrada e saída em Python

**Público:** turma técnica SENAI  
**Ambiente:** Google Colab  
**Questão norteadora:** como um programa recebe, armazena, transforma e apresenta dados?

## 1. Objetivos de aprendizagem

Ao final da aula, o estudante deverá ser capaz de:

- criar variáveis com nomes válidos e significativos;
- explicar a diferença entre variável e constante por convenção;
- reconhecer e utilizar `int`, `float`, `str` e `bool`;
- inspecionar valores com `type()`;
- converter dados usando `int()`, `float()` e `str()`;
- compreender que `input()` sempre devolve uma string;
- apresentar resultados com `print()` e f-strings;
- interpretar `TypeError`, `ValueError` e `NameError`;
- aplicar regras de nomes e recomendações da PEP 8.

O Google Colab é adequado para a aula porque permite escrever e executar Python diretamente no navegador, sem instalação local, e compartilhar notebooks de maneira semelhante ao Google Docs. [Google Colab — FAQ oficial](https://research.google.com/colaboratory/faq.html)

---

## 2. Gancho interativo: “O programa adivinha ou recebe?”

Comece exibindo esta célula, sem explicar os tipos:

```python
idade = input("Digite sua idade: ")

print(idade + idade)
```

Se alguém digitar `16`, o resultado será:

```text
1616
```

Pergunte à turma:

1. Por que o Python não calculou `16 + 16 = 32`?
2. O computador deveria “adivinhar” que aquilo era um número?
3. Como podemos investigar o que foi armazenado?

Então acrescente:

```python
print(type(idade))
```

Saída:

```text
<class 'str'>
```

A descoberta central da aula é: **um valor pode parecer um número para uma pessoa, mas continuar sendo texto para o computador**.

---

## 3. Analogia principal: caixas com etiquetas

Uma variável pode ser apresentada como uma **caixa com etiqueta**:

```python
idade = 16
```

- `idade` é a etiqueta;
- `16` é o valor associado à etiqueta;
- `=` significa atribuição: “associe este valor a este nome”.

Não se deve ler `=` como “é igual a” no sentido matemático, mas como **“recebe”**:

```python
pontos = 10
pontos = pontos + 5
```

Leitura:

> A caixa `pontos` começa com 10. Depois, recebe seu valor anterior mais 5.

Resultado:

```python
print(pontos)
```

```text
15
```

A analogia da caixa é didaticamente útil, embora tecnicamente simplificada: em Python, uma variável é um **nome associado a um objeto**, e não necessariamente um compartimento físico que contém o objeto.

### Demonstração rápida

```python
produto = "Sensor"
preco = 79.90
quantidade = 3
em_estoque = True

print(produto)
print(preco)
print(quantidade)
print(em_estoque)
```

---

## 4. Variáveis e constantes

### Variável

É um nome cujo valor pode ser associado novamente durante a execução:

```python
temperatura = 22.5
temperatura = 24.0
```

### Constante por convenção

Python não possui uma palavra-chave que torne uma variável comum imutável. A PEP 8 recomenda escrever constantes em letras maiúsculas, separando palavras por sublinhados:

```python
TAXA_DESCONTO = 0.10
LIMITE_TEMPERATURA = 80
NOME_EMPRESA = "Indústria Alfa"
```

Isso comunica:

> “Este valor não deveria ser alterado durante o programa.”

Entretanto, a linguagem não impede a alteração:

```python
LIMITE_TEMPERATURA = 80
LIMITE_TEMPERATURA = 90  # Python permite, mas viola a intenção da convenção
```

A PEP 8 especifica `UPPER_CASE_WITH_UNDERSCORES` para constantes e `lower_case_with_underscores` para variáveis e funções. [PEP 8 — Naming Conventions](https://peps.python.org/pep-0008/#naming-conventions)

---

## 5. Tipos fundamentais

| Tipo | Representa | Exemplos |
|---|---|---|
| `int` | números inteiros | `10`, `0`, `-25` |
| `float` | números com parte decimal | `3.14`, `-2.5`, `10.0` |
| `str` | texto | `"SENAI"`, `"18"`, `""` |
| `bool` | valor lógico | `True`, `False` |

### `int`

```python
quantidade = 12
ano = 2026
saldo_de_pecas = -3

print(type(quantidade))
```

```text
<class 'int'>
```

### `float`

```python
altura = 1.75
temperatura = 36.5
preco = 49.90

print(type(preco))
```

```text
<class 'float'>
```

Em Python, o separador decimal é o **ponto**, e não a vírgula:

```python
preco = 49.90    # correto
# preco = 49,90  # não representa um único float
```

### `str`

Strings representam sequências de caracteres:

```python
nome = "Ana"
codigo = "A102"
idade_digitada = "18"

print(type(idade_digitada))
```

Mesmo contendo apenas algarismos, `"18"` é texto porque está entre aspas.

### `bool`

```python
maquina_ligada = True
alarme_ativo = False

print(type(maquina_ligada))
```

Os valores são escritos exatamente como `True` e `False`, com inicial maiúscula.

A documentação oficial descreve os tipos internos e as operações disponíveis para cada um. [Python — Built-in Types](https://docs.python.org/3/library/stdtypes.html)

---

## 6. Investigando com `type()`

`type()` informa o tipo de um objeto:

```python
print(type(25))
print(type(25.0))
print(type("25"))
print(type(True))
```

Saída:

```text
<class 'int'>
<class 'float'>
<class 'str'>
<class 'bool'>
```

### Miniatividade: previsão antes da execução

Peça aos alunos que preencham mentalmente a saída:

```python
codigo = "101"
quantidade = 101
peso = 101.0
aprovado = True

print(type(codigo))
print(type(quantidade))
print(type(peso))
print(type(aprovado))
```

O objetivo é separar **aparência do conteúdo** e **tipo do valor**.

---

## 7. `input()` sempre retorna `str`

A função `input()`:

1. mostra opcionalmente uma mensagem;
2. aguarda a digitação;
3. lê uma linha;
4. devolve essa linha como string.

Isso ocorre mesmo quando o usuário digita apenas números. [Python — `input()`](https://docs.python.org/3/library/functions.html#input)

```python
idade = input("Idade: ")

print(idade)
print(type(idade))
```

Se a entrada for `17`, a saída será:

```text
17
<class 'str'>
```

### Consequência prática

```python
numero = input("Digite um número: ")
print(numero + numero)
```

Entrada:

```text
12
```

Saída:

```text
1212
```

Para efetuar soma numérica:

```python
numero = int(input("Digite um número: "))
print(numero + numero)
```

Saída:

```text
24
```

---

## 8. Conversão de tipos

### `int()`

Converte um valor compatível para inteiro:

```python
idade_texto = "18"
idade = int(idade_texto)

print(idade)
print(type(idade))
```

```text
18
<class 'int'>
```

Também é possível converter diretamente a entrada:

```python
quantidade = int(input("Quantidade produzida: "))
```

### `float()`

```python
altura = float(input("Altura em metros: "))
temperatura = float("36.5")
```

A entrada esperada deve usar ponto:

```text
36.5
```

A entrada `36,5` não é aceita diretamente por `float()`.

### `str()`

Transforma um valor em texto:

```python
numero_os = 1042
mensagem = "Ordem de serviço: " + str(numero_os)

print(mensagem)
```

Com f-string, a conversão explícita normalmente não é necessária:

```python
print(f"Ordem de serviço: {numero_os}")
```

As funções `int()`, `float()`, `str()`, `type()`, `input()` e `print()` fazem parte das funções e tipos internos disponíveis diretamente no interpretador. [Python — Built-in Functions](https://docs.python.org/3/library/functions.html)

### Atenção: converter não altera automaticamente a variável original

```python
idade = "18"
int(idade)

print(type(idade))
```

A saída ainda será:

```text
<class 'str'>
```

É necessário guardar o resultado:

```python
idade = int(idade)
```

---

## 9. Saída com `print()`

`print()` envia valores para a saída textual:

```python
nome = "Carlos"
idade = 17

print(nome)
print(idade)
print("Nome:", nome, "Idade:", idade)
```

Ele aceita vários valores e, por padrão, separa-os por espaço e termina com uma quebra de linha. [Python — `print()`](https://docs.python.org/3/library/functions.html#print)

Exemplo com opções:

```python
print("A", "B", "C", sep=" | ", end=".\n")
```

Saída:

```text
A | B | C.
```

---

## 10. F-strings

F-strings permitem inserir expressões em strings usando `{}`:

```python
nome = "Bianca"
nota = 8.5

print(f"A estudante {nome} obteve nota {nota}.")
```

Saída:

```text
A estudante Bianca obteve nota 8.5.
```

Elas são criadas acrescentando `f` ou `F` antes das aspas. [Python Tutorial — Formatted String Literals](https://docs.python.org/3/tutorial/inputoutput.html#formatted-string-literals)

### Expressões dentro das chaves

```python
preco = 50.0
quantidade = 3

print(f"Total: R$ {preco * quantidade}")
```

### Formatação decimal

```python
preco = 49.9

print(f"Preço: R$ {preco:.2f}")
```

Saída:

```text
Preço: R$ 49.90
```

### Depuração didática

```python
idade = 18
print(f"{idade=}")
```

Saída:

```text
idade=18
```

O especificador `=` em f-strings está disponível desde o Python 3.8 e é útil para visualizar nome, expressão e valor durante testes. [Python — Formatted String Literals](https://docs.python.org/3/library/stdtypes.html#formatted-string-literals)

---

## 11. Nomes de variáveis: regras da linguagem

Um identificador pode usar:

- letras;
- algarismos, exceto no primeiro caractere;
- sublinhado `_`;
- determinados caracteres Unicode.

Maiúsculas e minúsculas têm significado diferente: Python é **case sensitive**. [Python Language Reference — Names](https://docs.python.org/3/reference/lexical_analysis.html#names)

```python
idade = 17
Idade = 20
IDADE = 30

print(idade, Idade, IDADE)
```

São três nomes diferentes.

### Exemplos válidos

```python
nome_aluno = "Lia"
nota2 = 8.0
_total = 150
temperatura_motor = 72.5
```

### Exemplos inválidos

```python
# 2nota = 8.0          # começa com número
# nome aluno = "Lia"   # contém espaço
# valor-total = 10     # hífen é operador de subtração
```

Embora Python aceite vários caracteres Unicode, em projetos técnicos costuma ser prudente evitar acentos em identificadores para facilitar integração com ferramentas e equipes:

```python
pressao_maxima = 120   # recomendável
```

---

## 12. Palavras reservadas e nomes internos

Palavras reservadas fazem parte da sintaxe da linguagem e não podem ser usadas como nomes comuns:

```text
False  None  True  and  as  assert  async  await
break  class  continue  def  del  elif  else  except
finally  for  from  global  if  import  in  is
lambda  nonlocal  not  or  pass  raise  return
try  while  with  yield
```

Lista oficial: [Python Language Reference — Keywords](https://docs.python.org/3/reference/lexical_analysis.html#keywords).

Exemplo inválido:

```python
# class = "Turma A"
# for = 10
```

### Não sobrescrever nomes internos

Tecnicamente isto pode ser aceito:

```python
str = "texto"
```

Mas agora `str` deixou de apontar para o conversor interno:

```python
str(123)
```

Pode resultar em:

```text
TypeError: 'str' object is not callable
```

Evite nomes como:

```python
# input = "valor"
# print = 10
# int = 25
# str = "abc"
# type = "texto"
```

Esses nomes não são necessariamente palavras reservadas, mas ocultam recursos internos importantes.

---

## 13. Boas práticas da PEP 8

### Use `snake_case`

```python
nome_completo = "Ana Souza"
temperatura_atual = 28.5
quantidade_de_pecas = 120
```

Evite:

```python
n = "Ana Souza"
x1 = 28.5
q = 120
```

Nomes curtos são aceitáveis em contextos muito pequenos e óbvios, mas nomes descritivos reduzem dúvidas.

### Coloque espaços ao redor da atribuição

```python
idade = 18       # recomendado
idade=18         # funciona, mas é menos legível
```

### Constantes em maiúsculas

```python
TAXA_JUROS = 0.015
LIMITE_DE_CARGA = 500
```

### Evite letras visualmente ambíguas isoladas

A PEP 8 recomenda não usar `l`, `O` ou `I` como nomes de uma única letra, pois podem ser confundidos com `1` e `0`. [PEP 8 — Names to Avoid](https://peps.python.org/pep-0008/#names-to-avoid)

### O nome deve explicar a intenção

```python
# Fraco
x = 75

# Melhor
temperatura_motor = 75
```

---

## 14. Erros comuns de iniciantes

As mensagens abaixo correspondem às formas usuais do Python 3. O traceback do Colab pode acrescentar linhas, cores e indicadores de posição, e pequenos detalhes podem variar entre versões.

### 14.1 `TypeError` ao somar `input()` com inteiro

```python
idade = input("Digite sua idade: ")
idade_futura = idade + 1
```

Se o usuário digitar `16`:

```text
TypeError: can only concatenate str (not "int") to str
```

**Diagnóstico:** `idade` é `str`, enquanto `1` é `int`. O operador `+` não pode concatenar uma string com um inteiro.

**Correção:**

```python
idade = int(input("Digite sua idade: "))
idade_futura = idade + 1

print(f"No próximo ano você terá {idade_futura} anos.")
```

A própria documentação oficial usa `'2' + 2` para demonstrar esse `TypeError`. [Python Tutorial — Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html#exceptions)

---

### 14.2 `ValueError` em `int("abc")`

```python
numero = int("abc")
```

Mensagem típica:

```text
ValueError: invalid literal for int() with base 10: 'abc'
```

**Diagnóstico:** o tipo de entrada é aceitável — uma string —, mas seu conteúdo não representa um inteiro decimal válido.

Compare:

```python
int("25")     # funciona
int("-25")    # funciona
int("25.0")   # ValueError
int("abc")    # ValueError
```

Para `"25.0"`, uma possibilidade seria:

```python
numero = float("25.0")
```

A documentação distingue os erros desta forma:

- `TypeError`: operação aplicada a um objeto de tipo inadequado;
- `ValueError`: tipo aceitável, mas valor inadequado.

[Python — Built-in Exceptions](https://docs.python.org/3/library/exceptions.html#ValueError)

---

### 14.3 `NameError`

```python
nome = "Rafaela"
print(nom)
```

Mensagem:

```text
NameError: name 'nom' is not defined
```

Possíveis causas:

- erro de digitação;
- diferença entre maiúsculas e minúsculas;
- uso antes da atribuição;
- célula do Colab não executada;
- reinicialização do ambiente.

Exemplo de case sensitivity:

```python
temperatura = 25
print(Temperatura)
```

```text
NameError: name 'Temperatura' is not defined
```

`NameError` é gerado quando um nome local ou global não é encontrado. [Python — Built-in Exceptions](https://docs.python.org/3/library/exceptions.html#NameError)

### Estratégia de leitura do erro

Ensine a turma a examinar o traceback de baixo para cima:

1. identificar a classe do erro;
2. ler a última mensagem;
3. localizar a linha indicada;
4. inspecionar os valores e seus tipos;
5. corrigir apenas uma hipótese por vez.

---

## 15. Curiosidades para enriquecer a aula

### `bool` tem relação histórica com `int`

Em Python:

```python
print(int(True))
print(int(False))
```

Saída:

```text
1
0
```

E:

```python
print(True + True)
```

Saída:

```text
2
```

Isso não significa que seja recomendável usar booleanos como números em todo programa; serve para mostrar que os tipos possuem relações internas.

### `int()` descarta a parte fracionária

```python
print(int(9.9))
print(int(-9.9))
```

Saída:

```text
9
-9
```

Ele trunca em direção a zero; não realiza arredondamento comum.

### Nem todo decimal é representado exatamente

```python
print(0.1 + 0.2)
```

Uma saída comum é:

```text
0.30000000000000004
```

Isso acontece porque muitos decimais não possuem representação binária finita. Não é um erro específico do Python. [Python Tutorial — Floating-Point Arithmetic](https://docs.python.org/3/tutorial/floatingpoint.html)

Para apresentação monetária simples:

```python
total = 0.1 + 0.2
print(f"R$ {total:.2f}")
```

```text
R$ 0.30
```

### `"False"` não é `False`

```python
print(bool("False"))
```

Saída:

```text
True
```

Uma string não vazia é considerada verdadeira. Portanto, não se deve converter respostas textuais para booleano apenas com `bool(input())`.

### Variáveis podem mudar de tipo

```python
valor = 10
print(type(valor))

valor = "dez"
print(type(valor))
```

Python utiliza tipagem dinâmica: o nome pode ser associado a objetos de tipos diferentes durante a execução.

---

## 16. Ideias de interação durante a aula

### 1. “Humano ou Python?”

Mostre cada valor e peça à turma que levante uma placa com o tipo:

```python
10
10.0
"10"
True
"True"
```

### 2. “Preveja antes de executar”

```python
a = "5"
b = 2
print(a * b)
```

Resposta:

```text
55
```

Explique que multiplicar uma string por um inteiro produz repetição.

### 3. Detetive de tipos

```python
codigo = input("Código: ")
quantidade = int(input("Quantidade: "))
preco = float(input("Preço: "))
ativo = True
```

Os grupos devem prever o resultado de `type()` para cada variável.

### 4. Corrida de depuração

Distribua três células:

```python
total = input("Total: ") + 10
```

```python
pecas = int("dez")
```

```python
nome_aluno = "Caio"
print(nomeAluno)
```

Cada equipe deve indicar:

- o tipo do erro;
- sua causa;
- uma correção;
- como evitar o erro em programas futuros.

### 5. “Nome aprovado ou reprovado?”

Apresente:

```text
nome_completo
2nota
class
TEMPERATURA_MAXIMA
valor-total
print
media_final
```

A turma classifica cada um como:

- inválido pela linguagem;
- válido, mas má escolha;
- válido e recomendado.

---

# 17. Desafio prático único no Colab

## Desafio: simulador de orçamento de uma ordem de produção

### Situação-problema

Uma indústria precisa gerar um resumo inicial para uma ordem de produção. O programa deverá receber dados do operador, calcular custos e apresentar uma ficha organizada.

### Entradas

O programa deve solicitar:

- nome do operador;
- código da peça;
- quantidade de peças;
- custo unitário;
- percentual de perda previsto;
- confirmação de que a máquina está liberada, usando `s` ou `n`.

### Constantes

```python
TAXA_IMPOSTO = 0.12
CUSTO_FIXO_OPERACAO = 80.00
```

### Cálculos

```text
subtotal = quantidade × custo unitário
custo de perda = subtotal × percentual de perda / 100
imposto = subtotal × taxa de imposto
total = subtotal + custo de perda + imposto + custo fixo
```

### Requisitos técnicos

O estudante deverá:

- utilizar pelo menos uma variável de cada tipo: `int`, `float`, `str` e `bool`;
- usar constantes em maiúsculas;
- converter todas as entradas numéricas;
- inspecionar pelo menos quatro valores com `type()`;
- apresentar o relatório com f-strings;
- formatar valores monetários com duas casas decimais;
- empregar nomes em `snake_case`;
- incluir comentários que expliquem as etapas;
- provocar e corrigir, em uma célula separada, um dos erros estudados.

### Estrutura sugerida do notebook

#### Célula 1 — Título e identificação

Texto Markdown:

```markdown
# Simulador de orçamento industrial
Nome:
Turma:
Data:
```

#### Célula 2 — Constantes

```python
TAXA_IMPOSTO = 0.12
CUSTO_FIXO_OPERACAO = 80.00
```

#### Célula 3 — Entrada e conversão

```python
operador = input("Nome do operador: ")
codigo_peca = input("Código da peça: ")
quantidade = int(input("Quantidade de peças: "))
custo_unitario = float(input("Custo unitário: R$ "))
percentual_perda = float(input("Perda prevista (%): "))

resposta_liberacao = input("Máquina liberada? [s/n]: ")
maquina_liberada = resposta_liberacao.lower() == "s"
```

A expressão final já produz um `bool`.

#### Célula 4 — Inspeção dos tipos

```python
print(type(operador))
print(type(codigo_peca))
print(type(quantidade))
print(type(custo_unitario))
print(type(percentual_perda))
print(type(maquina_liberada))
```

#### Célula 5 — Processamento

```python
subtotal = quantidade * custo_unitario
custo_perda = subtotal * percentual_perda / 100
imposto = subtotal * TAXA_IMPOSTO

total = subtotal + custo_perda + imposto + CUSTO_FIXO_OPERACAO
```

#### Célula 6 — Relatório

```python
print("=" * 45)
print("ORDEM DE PRODUÇÃO")
print("=" * 45)
print(f"Operador: {operador}")
print(f"Peça: {codigo_peca}")
print(f"Quantidade: {quantidade}")
print(f"Máquina liberada: {maquina_liberada}")
print("-" * 45)
print(f"Subtotal: R$ {subtotal:.2f}")
print(f"Custo de perda: R$ {custo_perda:.2f}")
print(f"Imposto: R$ {imposto:.2f}")
print(f"Custo fixo: R$ {CUSTO_FIXO_OPERACAO:.2f}")
print(f"TOTAL: R$ {total:.2f}")
print("=" * 45)
```

### Extensão para quem terminar antes

Sem introduzir estruturas condicionais formais, o aluno pode pesquisar e testar:

```python
status = "LIBERADA" if maquina_liberada else "BLOQUEADA"
print(f"Situação da máquina: {status}")
```

### Critérios de avaliação

| Critério | Pontos |
|---|---:|
| Entradas e conversões corretas | 2,0 |
| Uso adequado dos quatro tipos | 1,5 |
| Constantes em maiúsculas | 1,0 |
| Cálculos corretos | 2,0 |
| Nomes seguindo a PEP 8 | 1,0 |
| Relatório com f-strings | 1,5 |
| Investigação e correção de erro | 1,0 |
| **Total** | **10,0** |

---

## 18. Fechamento da aula

Finalize retomando a metáfora:

> Uma variável é uma etiqueta que permite encontrar um valor. O tipo informa o que podemos fazer com esse valor. A conversão troca a forma de interpretação do dado, e não apenas sua aparência.

### Perguntas de saída

1. Qual é o tipo retornado por `input()`?
2. Qual a diferença entre `"20"` e `20`?
3. Por que `int("abc")` causa `ValueError`?
4. O que a escrita `LIMITE_CARGA` comunica?
5. `idade`, `Idade` e `IDADE` representam o mesmo nome?
6. Quando usar `int()` e quando usar `float()`?
7. Qual a vantagem de `f"Total: {total:.2f}"`?

---

## Fontes principais

- [Python — Built-in Functions](https://docs.python.org/3/library/functions.html)
- [Python — Built-in Types](https://docs.python.org/3/library/stdtypes.html)
- [Python Tutorial — Input and Output](https://docs.python.org/3/tutorial/inputoutput.html)
- [Python Tutorial — Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html)
- [Python — Built-in Exceptions](https://docs.python.org/3/library/exceptions.html)
- [Python Language Reference — Identifiers and Keywords](https://docs.python.org/3/reference/lexical_analysis.html#identifiers)
- [PEP 8 — Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [Python Tutorial — Floating-Point Arithmetic](https://docs.python.org/3/tutorial/floatingpoint.html)
- [Google Colab — FAQ oficial](https://research.google.com/colaboratory/faq.html)