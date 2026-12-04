# Aula 05 — Estruturas de decisão em Python

## 1. Visão geral

Até agora, os programas executavam instruções em sequência. A partir desta aula, eles poderão **tomar decisões**.

Uma estrutura de decisão permite que o programa escolha o que fazer com base em uma condição:

> “Se determinada condição for verdadeira, execute este bloco. Caso contrário, siga outro caminho.”

Exemplos cotidianos:

- **Se** estiver chovendo, leve um guarda-chuva.
- **Se** a senha estiver correta, permita o acesso; **senão**, exiba uma mensagem de erro.
- **Se** a nota for maior ou igual a 7, o aluno está aprovado.
- **Se** o semáforo estiver verde, avance; **se** estiver amarelo, tenha atenção; **senão**, pare.

## 2. Objetivos de aprendizagem

Ao final da aula, espera-se que o estudante consiga:

- compreender uma condição como uma expressão que resulta em `True` ou `False`;
- usar `if`, `if/else` e `if/elif/else`;
- construir decisões aninhadas;
- organizar blocos com indentação de quatro espaços;
- relacionar estruturas de decisão a fluxogramas;
- identificar erros de sintaxe e erros de lógica;
- desenvolver pequenos programas sem estruturas de repetição.

---

# 3. Condições: perguntas feitas ao programa

Uma condição é uma expressão cujo resultado é verdadeiro ou falso.

```python
idade = 18

print(idade >= 18)
```

Saída:

```text
True
```

A expressão pode ser lida como uma pergunta:

> “A idade é maior ou igual a 18?”

Também podemos combinar condições:

```python
idade = 20
tem_ingresso = True

print(idade >= 18 and tem_ingresso)
```

O resultado será `True` somente quando as duas condições forem verdadeiras.

## Operadores que serão mais usados

| Operador | Significado | Exemplo |
|---|---|---|
| `==` | igual a | `nota == 10` |
| `!=` | diferente de | `senha != "python"` |
| `>` | maior que | `idade > 18` |
| `<` | menor que | `temperatura < 20` |
| `>=` | maior ou igual a | `nota >= 7` |
| `<=` | menor ou igual a | `velocidade <= 80` |
| `and` | todas as condições devem ser verdadeiras | `idade >= 18 and tem_ingresso` |
| `or` | pelo menos uma condição deve ser verdadeira | `dia == "sábado" or dia == "domingo"` |
| `not` | inverte o valor lógico | `not bloqueado` |

---

# 4. Estrutura `if`

O `if` executa um bloco somente quando a condição é verdadeira.

```python
nota = float(input("Digite a nota: "))

if nota >= 7:
    print("Você foi aprovado!")

print("Fim do programa.")
```

Se a nota for menor que 7, a mensagem de aprovação será ignorada. Entretanto, `Fim do programa.` será exibido sempre, pois está fora do bloco.

## Analogia: o porteiro

Imagine o `if` como um porteiro:

1. ele recebe uma regra;
2. verifica se a regra foi atendida;
3. permite a entrada no bloco somente quando a resposta é verdadeira.

```python
idade = int(input("Qual é a sua idade? "))

if idade >= 18:
    print("Entrada permitida.")
```

Não existe um caminho alternativo nesse exemplo. Se a condição for falsa, o programa simplesmente continua depois do bloco.

---

# 5. Indentação: quatro espaços

Em Python, a indentação não é apenas estética: ela define quais instruções pertencem a cada bloco.

```python
temperatura = 32

if temperatura > 30:
    print("Está quente.")
    print("Lembre-se de beber água.")

print("Esta mensagem está fora do if.")
```

As duas primeiras chamadas de `print()` possuem quatro espaços e pertencem ao `if`. A última não possui recuo e está fora dele.

A recomendação da PEP 8 é usar:

- **quatro espaços por nível**;
- espaços, não tabulações;
- o mesmo recuo para todas as instruções do mesmo bloco.

## Analogia: gavetas

Podemos imaginar cada bloco como uma gaveta:

```text
if
└── bloco com 4 espaços
    ├── instrução
    └── instrução
```

Quando existe outro `if` dentro do primeiro, surge uma segunda gaveta:

```text
if
└── 4 espaços
    └── if
        └── 8 espaços
```

---

# 6. Estrutura `if/else`

O `else` cria um caminho para quando a condição do `if` for falsa.

```python
nota = float(input("Digite a nota: "))

if nota >= 7:
    print("Aprovado!")
else:
    print("Reprovado!")
```

Exatamente um dos dois blocos será executado.

## Analogia: bifurcação

Pense em uma estrada que se divide:

- condição verdadeira: caminho do `if`;
- condição falsa: caminho do `else`.

O `else` significa simplesmente **“caso contrário”**. Por isso, ele não recebe condição.

---

# 7. Fluxograma do losango de decisão

Nos fluxogramas, o **losango** representa uma decisão. Dentro dele é escrita uma pergunta ou condição. Normalmente saem dois caminhos, identificados como **Sim/Não** ou **Verdadeiro/Falso**.

```mermaid
flowchart TD
    A([Início]) --> B[/Digitar nota/]
    B --> C{nota >= 7?}
    C -- Sim --> D[Exibir Aprovado]
    C -- Não --> E[Exibir Reprovado]
    D --> F([Fim])
    E --> F
```

Correspondência com Python:

```python
nota = float(input("Digite a nota: "))

if nota >= 7:          # losango
    print("Aprovado")  # caminho Sim
else:
    print("Reprovado") # caminho Não
```

Uma boa prática é escrever no losango uma pergunta que possa ser respondida claramente:

```text
nota >= 7?
```

Evite descrições vagas, como:

```text
Verificar a nota
```

---

# 8. Estrutura `if/elif/else`

Quando existem três ou mais caminhos possíveis, usamos `elif`, abreviação de *else if*.

```python
nota = float(input("Digite a nota: "))

if nota >= 7:
    print("Aprovado!")
elif nota >= 5:
    print("Em recuperação.")
else:
    print("Reprovado.")
```

O Python testa as condições de cima para baixo:

1. testa o `if`;
2. se ele for falso, testa o primeiro `elif`;
3. continua até encontrar uma condição verdadeira;
4. ao encontrar uma, executa aquele bloco e ignora os demais;
5. se nenhuma for verdadeira, executa o `else`.

A estrutura escolhe **apenas um caminho**.

## Exemplo: classificação de IMC

```python
peso = float(input("Peso em kg: "))
altura = float(input("Altura em metros: "))

imc = peso / altura ** 2

if imc < 18.5:
    classificacao = "baixo peso"
elif imc < 25:
    classificacao = "peso adequado"
elif imc < 30:
    classificacao = "sobrepeso"
else:
    classificacao = "obesidade"

print(f"IMC: {imc:.1f}")
print(f"Classificação: {classificacao}")
```

Os limites foram escritos em ordem crescente. Quando o programa chega a `elif imc < 25`, já sabemos que `imc < 18.5` era falso.

> Este exemplo serve para praticar decisões. O IMC é um indicador simplificado e não substitui avaliação profissional.

---

# 9. A ordem dos `elif` importa

Considere este código:

```python
nota = 9

if nota >= 5:
    print("Em recuperação.")
elif nota >= 7:
    print("Aprovado.")
else:
    print("Reprovado.")
```

O programa imprime:

```text
Em recuperação.
```

Não aparece nenhuma exceção. O código é sintaticamente válido, mas contém um **erro de lógica**.

Como `9 >= 5` é verdadeiro, o primeiro bloco é escolhido e o Python não testa o `elif`.

Correção:

```python
if nota >= 7:
    print("Aprovado.")
elif nota >= 5:
    print("Em recuperação.")
else:
    print("Reprovado.")
```

Regra didática útil:

> Em classificações por faixa, geralmente começamos pelo limite mais restritivo ou organizamos os limites de forma consistente.

---

# 10. `if` aninhado

Um `if` aninhado é uma decisão colocada dentro de outra decisão.

```python
idade = int(input("Idade: "))
tem_ingresso = input("Possui ingresso? (s/n): ")

if idade >= 18:
    if tem_ingresso == "s":
        print("Entrada permitida.")
    else:
        print("Você precisa de um ingresso.")
else:
    print("Entrada permitida apenas para maiores de idade.")
```

A segunda decisão só será testada se a pessoa for maior de idade.

## Fluxo mental

```text
A pessoa tem 18 anos ou mais?
├── Não → negar entrada
└── Sim → possui ingresso?
    ├── Sim → permitir entrada
    └── Não → solicitar ingresso
```

O mesmo problema pode, em alguns casos, ser resolvido com operadores lógicos:

```python
if idade >= 18 and tem_ingresso == "s":
    print("Entrada permitida.")
else:
    print("Entrada não permitida.")
```

Entretanto, a versão aninhada permite apresentar mensagens mais específicas.

Evite muitos níveis de aninhamento. Vários blocos muito profundos tornam o código difícil de acompanhar.

---

# 11. Exemplo curto: calculadora

```python
numero1 = float(input("Primeiro número: "))
operacao = input("Operação (+, -, *, /): ")
numero2 = float(input("Segundo número: "))

if operacao == "+":
    resultado = numero1 + numero2
elif operacao == "-":
    resultado = numero1 - numero2
elif operacao == "*":
    resultado = numero1 * numero2
elif operacao == "/":
    if numero2 != 0:
        resultado = numero1 / numero2
    else:
        resultado = "não é possível dividir por zero"
else:
    resultado = "operação inválida"

print(f"Resultado: {resultado}")
```

Conceitos presentes:

- decisão com vários caminhos;
- comparação de strings;
- decisão aninhada;
- proteção contra divisão por zero;
- f-string para mostrar o resultado.

---

# 12. Erros comuns e mensagens do Python 3.12

As mensagens abaixo correspondem ao CPython 3.12. A linha indicada e a posição da seta podem variar conforme o arquivo e o ambiente usado.

## 12.1 Esquecer os dois-pontos

Código incorreto:

```python
idade = 20

if idade >= 18
    print("Maior de idade")
```

Mensagem principal:

```text
SyntaxError: expected ':'
```

Correção:

```python
if idade >= 18:
    print("Maior de idade")
```

`if`, `elif` e `else` precisam terminar com `:`.

---

## 12.2 Usar `=` no lugar de `==`

Código incorreto:

```python
nota = 7

if nota = 7:
    print("Nota igual a sete")
```

No CPython 3.12, a mensagem principal é:

```text
SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?
```

Correção:

```python
if nota == 7:
    print("Nota igual a sete")
```

Diferença:

- `=` atribui um valor;
- `==` compara dois valores.

Uma frase para memorizar:

> “Um igual guarda; dois iguais comparam.”

---

## 12.3 Não indentar o bloco

Código incorreto:

```python
idade = 20

if idade >= 18:
print("Maior de idade")
```

Mensagem principal:

```text
IndentationError: expected an indented block after 'if' statement on line 3
```

Correção:

```python
if idade >= 18:
    print("Maior de idade")
```

O número da linha será diferente conforme o arquivo.

---

## 12.4 Usar um recuo inesperado

Código incorreto:

```python
idade = 20
    print(idade)
```

Mensagem principal:

```text
IndentationError: unexpected indent
```

O `print()` foi recuado sem que algum bloco tivesse sido aberto.

Correção:

```python
idade = 20
print(idade)
```

---

## 12.5 Voltar para um nível de recuo inexistente

Um recuo desalinhado pode produzir:

```text
IndentationError: unindent does not match any outer indentation level
```

Misturar tabulações e espaços também pode produzir:

```text
TabError: inconsistent use of tabs and spaces in indentation
```

Prevenção:

- configurar o editor para inserir quatro espaços;
- ativar a exibição de espaços e tabulações;
- selecionar o bloco e aplicar a formatação automática;
- não alinhar blocos “no olho” com diferentes quantidades de espaços.

---

## 12.6 Colocar condição no `else`

Código incorreto:

```python
if nota >= 7:
    print("Aprovado")
else nota < 7:
    print("Reprovado")
```

Mensagem principal:

```text
SyntaxError: expected ':'
```

O `else` não recebe condição. Ele já representa todos os casos que sobraram.

Correção com `else`:

```python
if nota >= 7:
    print("Aprovado")
else:
    print("Reprovado")
```

Se for necessário testar outra condição, use `elif`:

```python
if nota >= 7:
    print("Aprovado")
elif nota >= 5:
    print("Em recuperação")
else:
    print("Reprovado")
```

---

## 12.7 Ordem incorreta dos `elif`

Código problemático:

```python
idade = 70

if idade >= 18:
    print("Adulto")
elif idade >= 60:
    print("Idoso")
```

Saída:

```text
Adulto
```

Não existe mensagem de erro porque o programa é válido. Trata-se de um **erro lógico**.

Correção:

```python
if idade >= 60:
    print("Idoso")
elif idade >= 18:
    print("Adulto")
else:
    print("Menor de idade")
```

---

# 13. Estratégia para construir decisões

Antes de programar, o estudante pode preencher este roteiro:

1. Qual informação será recebida?
2. Qual pergunta deve ser feita?
3. Qual expressão Python representa essa pergunta?
4. O que acontece se ela for verdadeira?
5. O que acontece se ela for falsa?
6. Existem outros caminhos?
7. A ordem das condições interfere no resultado?
8. Todos os valores possíveis são tratados?

Exemplo:

```text
Entrada: nota
Pergunta 1: nota >= 7?
Sim: aprovado
Não: perguntar se nota >= 5
Sim: recuperação
Não: reprovado
```

Depois, transformar o planejamento em código.

---

# 14. Ganchos interativos para a aula

## Gancho 1 — “Você é o Python”

Mostre uma condição e peça que a turma levante uma placa `True` ou `False`.

```python
idade = 16
tem_autorizacao = True

idade >= 18 or tem_autorizacao
```

Depois, altere apenas um valor e pergunte novamente.

## Gancho 2 — Semáforo humano

Escolha três estudantes para representar:

- `if`;
- `elif`;
- `else`.

Apresente valores de `cor` e peça que apenas o primeiro ramo válido responda:

```python
if cor == "verde":
    print("Avance")
elif cor == "amarelo":
    print("Atenção")
else:
    print("Pare")
```

O objetivo é mostrar que os testes ocorrem em ordem e apenas um bloco é executado.

## Gancho 3 — Preveja antes de executar

```python
pontos = 85

if pontos >= 60:
    print("Bronze")
elif pontos >= 80:
    print("Prata")
elif pontos >= 100:
    print("Ouro")
```

Perguntas:

- Qual será a saída?
- Existe erro de sintaxe?
- Como corrigir a ordem?
- Qual é a diferença entre código “executável” e código “correto”?

## Gancho 4 — Caça ao erro

Projetar códigos curtos com um erro por vez:

```python
if senha = "abc":
    print("Acesso permitido")
```

```python
if temperatura > 30
    print("Calor")
```

```python
if nota >= 7:
print("Aprovado")
```

As equipes devem identificar:

1. o tipo de erro;
2. a provável mensagem;
3. a correção.

## Gancho 5 — Caminhe pelo fluxograma

Marque no chão:

- início;
- entrada;
- losango;
- caminho “Sim”;
- caminho “Não”;
- resultados.

Um estudante representa o valor de entrada e percorre fisicamente o caminho correspondente.

---

# 15. Quizzes rápidos

## Quiz 1

Qual é o resultado?

```python
idade = 17

if idade >= 18:
    print("A")
else:
    print("B")
```

- A) `A`
- B) `B`
- C) `True`
- D) Nenhuma saída

<details>
<summary>Resposta</summary>

**B.** A condição é falsa, portanto o bloco do `else` é executado.

</details>

## Quiz 2

Qual operador compara se dois valores são iguais?

- A) `=`
- B) `==`
- C) `!=`
- D) `>=`

<details>
<summary>Resposta</summary>

**B — `==`.** O operador `=` é usado para atribuição.

</details>

## Quiz 3

O que está errado?

```python
if temperatura > 30:
print("Calor")
```

<details>
<summary>Resposta</summary>

O bloco do `if` não foi indentado. O `print()` deve receber quatro espaços.

</details>

## Quiz 4

Qual será a saída?

```python
nota = 9

if nota >= 5:
    print("Recuperação")
elif nota >= 7:
    print("Aprovado")
else:
    print("Reprovado")
```

<details>
<summary>Resposta</summary>

`Recuperação`. A primeira condição já é verdadeira. O problema é a ordem das condições.

</details>

## Quiz 5

Por que isto está incorreto?

```python
else idade < 18:
```

<details>
<summary>Resposta</summary>

Porque `else` não recebe condição. Deve ser `else:` ou, caso seja necessário testar uma condição, `elif idade < 18:`.

</details>

## Quiz 6

Quantos blocos podem ser executados em uma única passagem por um `if/elif/else`?

<details>
<summary>Resposta</summary>

No máximo um. Após encontrar a primeira condição verdadeira, o Python ignora os demais ramos da estrutura.

</details>

---

# 16. Desafio prático — Central de embarque interplanetário

## Enredo

Em 2045, a escola inaugurou uma excursão para Marte. Sua equipe foi contratada para desenvolver o sistema que decide se um passageiro pode embarcar e qual cabine receberá.

## Entradas

O programa deve solicitar:

- nome do passageiro;
- idade;
- se possui bilhete (`s` ou `n`);
- se realizou o treinamento (`s` ou `n`);
- massa da bagagem em quilogramas;
- código da missão.

Código correto da missão:

```text
MARTE45
```

## Regras de embarque

O passageiro só pode embarcar se:

- possuir bilhete;
- tiver realizado o treinamento;
- informar o código correto;
- levar bagagem de, no máximo, 20 kg.

Além disso:

- menores de 16 anos não podem embarcar;
- passageiros de 16 ou 17 anos podem embarcar somente com autorização;
- passageiros com 18 anos ou mais não precisam de autorização.

Se um passageiro de 16 ou 17 anos cumprir as primeiras regras, o programa deverá perguntar se possui autorização.

## Classificação da cabine

Quando o embarque for autorizado:

- bagagem de até 5 kg: **Cabine Órion**;
- bagagem acima de 5 kg e até 12 kg: **Cabine Lunar**;
- bagagem acima de 12 kg e até 20 kg: **Cabine Solar**.

## Saída esperada

O programa deve apresentar uma mensagem personalizada, por exemplo:

```text
Lia, embarque autorizado!
Destino: Marte
Cabine: Lunar
```

Ou explicar o principal motivo da recusa:

```text
Caio, embarque recusado: treinamento obrigatório não realizado.
```

## Restrições

- não usar `for` ou `while`;
- usar pelo menos um `if/elif/else`;
- usar pelo menos um `if` aninhado;
- usar operadores relacionais e lógicos;
- usar f-string;
- manter quatro espaços em cada nível de indentação;
- não permitir bagagem negativa;
- tratar respostas diferentes de `s` e `n` como entrada inválida.

## Etapas sugeridas

1. desenhar o fluxograma antes de programar;
2. identificar a ordem adequada das verificações;
3. escrever o código;
4. testar pelo menos estes casos:
   - adulto com todos os requisitos;
   - menor de 16 anos;
   - passageiro de 17 anos sem autorização;
   - código incorreto;
   - excesso de bagagem;
   - bagagem negativa;
   - resposta inválida;
5. comparar o resultado do programa com o fluxograma.

## Critérios de avaliação

| Critério | Pontos |
|---|---:|
| Regras de embarque corretas | 3 |
| Decisões e ordem das condições | 2 |
| Uso de decisão aninhada | 1 |
| Validação das entradas solicitadas | 1 |
| Indentação e legibilidade | 1 |
| Mensagens claras e personalizadas | 1 |
| Fluxograma coerente com o código | 1 |
| **Total** | **10** |

---

# 17. Síntese da aula

```python
# Uma condição
if condicao:
    instrucoes
```

```python
# Dois caminhos
if condicao:
    caminho_verdadeiro
else:
    caminho_falso
```

```python
# Vários caminhos
if condicao1:
    caminho1
elif condicao2:
    caminho2
else:
    caminho_restante
```

```python
# Decisão aninhada
if condicao1:
    if condicao2:
        instrucoes
```

Ideias essenciais:

- as condições resultam em `True` ou `False`;
- `=` atribui e `==` compara;
- `if`, `elif` e `else` terminam com dois-pontos;
- `else` não recebe condição;
- os blocos usam quatro espaços;
- um `if/elif/else` escolhe o primeiro ramo verdadeiro;
- uma mensagem de erro indica problema de sintaxe, mas um erro lógico pode executar sem apresentar mensagem;
- no fluxograma, o losango representa a pergunta que divide o fluxo.

# Fontes

- [Tutorial oficial do Python 3.12 — Instruções `if`](https://docs.python.org/pt-br/3.12/tutorial/controlflow.html)
- [Referência do Python 3.12 — Estruturas compostas e gramática do `if`](https://docs.python.org/3.12/reference/compound_stmts.html)
- [Referência do Python 3.12 — Indentação](https://docs.python.org/3.12/reference/lexical_analysis.html#indentation)
- [Python 3.12 — Exceções `SyntaxError`, `IndentationError` e `TabError`](https://docs.python.org/3.12/library/exceptions.html)
- [Tutorial do Python 3.12 — Erros de sintaxe e exceções](https://docs.python.org/3.12/tutorial/errors.html)
- [PEP 8 — Recomendação de quatro espaços por nível](https://peps.python.org/pep-0008/#indentation)
- [American College of Cardiology — Símbolos de fluxograma e losango de decisão](https://cvquality.acc.org/docs/default-source/qi-toolkit/14e_flow-charting_12-10-13new.pdf#page=2)