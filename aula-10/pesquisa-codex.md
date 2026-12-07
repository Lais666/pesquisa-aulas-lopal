# Aula 10 — Projeto final: Cantina da escola

## Objetivos da aula

Ao final desta aula, você deverá ser capaz de:

- planejar um programa antes de começar a codificar;
- dividir um problema em funções menores;
- construir e testar o programa em etapas;
- criar um menu interativo com `while True`;
- trabalhar com listas paralelas;
- validar entradas usando `try/except`;
- calcular o total de um pedido e aplicar desconto;
- identificar e corrigir erros;
- apresentar o projeto para a turma.

---

## 1. Desafio do projeto

Você desenvolverá um programa de terminal chamado **Cantina da escola**.

O programa deverá permitir que o usuário:

1. veja o cardápio;
2. adicione um item ao pedido;
3. veja o pedido e o valor total;
4. remova o último item adicionado;
5. feche a conta e saia.

Se o subtotal do pedido for **maior que R$ 30,00**, o programa deverá aplicar um desconto de **10%**.

### Restrições

O projeto deve utilizar apenas os conteúdos estudados no curso:

- variáveis e constantes;
- tipos de dados;
- `input()` e `print()`;
- f-strings;
- operadores;
- `if`, `elif` e `else`;
- `for`, `while`, `break` e `continue`;
- listas;
- funções com `def` e `return`;
- código limpo seguindo a PEP 8;
- tratamento de erros com `try/except`.

Não utilize:

- dicionários;
- classes;
- arquivos;
- bibliotecas externas;
- Git ou GitHub;
- recursos que precisem ser instalados.

O código será executado no notebook Colab da IDE DEV CODE. Como o ambiente aceita somente células de código, coloque títulos e separações como comentários:

```python
# Projeto final — Cantina da escola
```

---

## 2. Como planejar um projeto

Programar não começa pela digitação do código. Primeiro, precisamos entender o problema e planejar uma solução.

### 2.1 Entender o problema

Antes de programar, responda:

- Qual problema o programa resolve?
- Quem utilizará o programa?
- Quais operações estarão disponíveis?
- Quais dados precisam ser armazenados?
- Quais erros o usuário pode cometer?
- Quando o programa deverá terminar?

Neste projeto, o programa simula o atendimento de uma cantina. O usuário escolhe produtos de um cardápio, monta um pedido e fecha a conta.

### 2.2 Identificar as entradas

As entradas são os dados fornecidos pelo usuário.

Neste projeto, as principais entradas são:

- opção do menu principal;
- número do item escolhido no cardápio;
- confirmação das operações por meio das opções apresentadas.

### 2.3 Identificar as saídas

As saídas são as informações exibidas pelo programa.

O programa deverá mostrar:

- menu principal;
- cardápio com nomes e preços;
- mensagens de confirmação;
- itens adicionados ao pedido;
- itens já presentes no pedido;
- subtotal;
- desconto;
- total final;
- mensagens de erro;
- mensagem de encerramento.

### 2.4 Identificar os dados necessários

O cardápio será armazenado em duas listas paralelas:

```python
nomes = ["Pão de queijo", "Suco", "Sanduíche", "Bolo"]
precos = [5.00, 6.50, 12.00, 7.00]
```

O mesmo índice representa o mesmo produto nas duas listas:

| Índice | `nomes`           | `precos` |
|------:|-------------------|---------:|
| 0     | Pão de queijo     | 5,00     |
| 1     | Suco              | 6,50     |
| 2     | Sanduíche         | 12,00    |
| 3     | Bolo              | 7,00     |

Assim:

```python
print(nomes[2])
print(precos[2])
```

produz:

```text
Sanduíche
12.0
```

É importante manter as listas com o mesmo tamanho e na mesma ordem.

O pedido também poderá utilizar duas listas paralelas:

```python
pedido_nomes = []
pedido_precos = []
```

Sempre que um produto for adicionado, seu nome e seu preço deverão ser inseridos nas duas listas.

---

## 3. Divisão do projeto em partes

Um programa grande fica mais fácil quando é dividido em tarefas menores.

Podemos organizar o projeto nas seguintes funções:

```python
def exibir_menu():
    pass


def exibir_cardapio(nomes, precos):
    pass


def adicionar_item(nomes, precos, pedido_nomes, pedido_precos):
    pass


def calcular_subtotal(pedido_precos):
    pass


def calcular_valores(pedido_precos):
    pass


def exibir_pedido(pedido_nomes, pedido_precos):
    pass


def remover_ultimo_item(pedido_nomes, pedido_precos):
    pass


def fechar_conta(pedido_nomes, pedido_precos):
    pass
```

Cada função possui uma responsabilidade específica. Isso melhora:

- a organização;
- a leitura;
- os testes;
- a localização de erros;
- a reutilização do código.

---

## 4. Fluxograma do menu

```text
┌───────────────────────────────┐
│            INÍCIO             │
└───────────────┬───────────────┘
                │
                v
┌───────────────────────────────┐
│ Criar cardápio e pedido vazio │
└───────────────┬───────────────┘
                │
                v
┌───────────────────────────────┐
│ Exibir o menu principal       │◄─────────────────────────┐
└───────────────┬───────────────┘                          │
                │                                          │
                v                                          │
┌───────────────────────────────┐                          │
│ Ler e validar a opção         │                          │
└───────────────┬───────────────┘                          │
                │                                          │
                v                                          │
        ┌───────┴────────┐                                 │
        │ Qual é a opção?│                                 │
        └───────┬────────┘                                 │
                │                                          │
     ┌──────────┼──────────┬──────────┬──────────┐         │
     │          │          │          │          │         │
     v          v          v          v          v         │
┌─────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌─────────┐  │
│ 1: ver  │ │2: add. │ │3: ver  │ │4: rem. │ │0: fechar│  │
│cardápio │ │ item   │ │ pedido │ │ último │ │ e sair  │  │
└────┬────┘ └───┬────┘ └───┬────┘ └───┬────┘ └────┬────┘  │
     │          │          │          │             │       │
     └──────────┴──────────┴──────────┘             │       │
                │                                    v       │
                └───────────────────────────────────► FIM     │
                │                                            │
                └────────────────────────────────────────────┘
```

O `while True` mantém o menu em execução. Quando o usuário escolhe a opção `0`, o programa fecha a conta e utiliza `break` para encerrar a repetição.

---

## 5. Construção em etapas pequenas

Não tente escrever todo o projeto de uma vez. Construa uma parte, teste e somente depois avance.

### Etapa 1 — Criar as listas

```python
# Etapa 1 — Dados do cardápio e do pedido

nomes = ["Pão de queijo", "Suco", "Sanduíche", "Bolo"]
precos = [5.00, 6.50, 12.00, 7.00]

pedido_nomes = []
pedido_precos = []
```

Teste verificando se as listas possuem o mesmo tamanho:

```python
print(len(nomes))
print(len(precos))
```

### Etapa 2 — Mostrar o cardápio

```python
# Etapa 2 — Exibição do cardápio

def exibir_cardapio(nomes, precos):
    print("\n--- CARDÁPIO ---")

    for indice in range(len(nomes)):
        print(
            f"{indice + 1} - {nomes[indice]}: "
            f"R$ {precos[indice]:.2f}"
        )
```

Teste:

```python
exibir_cardapio(nomes, precos)
```

O usuário verá números começando em `1`, mas os índices das listas começam em `0`. Por isso, usamos `indice + 1` na exibição.

### Etapa 3 — Adicionar um item

```python
# Etapa 3 — Adição de item ao pedido

def adicionar_item(nomes, precos, pedido_nomes, pedido_precos):
    exibir_cardapio(nomes, precos)

    try:
        numero = int(input("Digite o número do item: "))
        indice = numero - 1

        if indice < 0 or indice >= len(nomes):
            print("Item inexistente.")
            return

        pedido_nomes.append(nomes[indice])
        pedido_precos.append(precos[indice])

        print(f"{nomes[indice]} foi adicionado ao pedido.")
    except ValueError:
        print("Digite somente um número inteiro.")
```

Teste:

- escolha o primeiro item;
- escolha o último item;
- digite `0`;
- digite um número acima do limite;
- digite letras;
- verifique as listas após cada tentativa.

### Etapa 4 — Calcular o subtotal

```python
# Etapa 4 — Cálculo do subtotal

def calcular_subtotal(pedido_precos):
    subtotal = 0.0

    for preco in pedido_precos:
        subtotal += preco

    return subtotal
```

Teste:

```python
print(calcular_subtotal([]))
print(calcular_subtotal([5.00]))
print(calcular_subtotal([12.00, 7.00, 6.50]))
```

### Etapa 5 — Calcular desconto e total

```python
# Etapa 5 — Cálculo dos valores da conta

def calcular_valores(pedido_precos):
    percentual_desconto = 0.10
    limite_desconto = 30.00

    subtotal = calcular_subtotal(pedido_precos)
    desconto = 0.0

    if subtotal > limite_desconto:
        desconto = subtotal * percentual_desconto

    total = subtotal - desconto

    return subtotal, desconto, total
```

A condição usa `>` porque o desconto é aplicado somente quando o subtotal é **acima de R$ 30,00**. Um pedido de exatamente R$ 30,00 não recebe desconto.

### Etapa 6 — Mostrar o pedido

```python
# Etapa 6 — Exibição do pedido

def exibir_pedido(pedido_nomes, pedido_precos):
    print("\n--- SEU PEDIDO ---")

    if len(pedido_nomes) == 0:
        print("O pedido está vazio.")
        return

    for indice in range(len(pedido_nomes)):
        print(
            f"{indice + 1} - {pedido_nomes[indice]}: "
            f"R$ {pedido_precos[indice]:.2f}"
        )

    subtotal, desconto, total = calcular_valores(pedido_precos)

    print(f"\nSubtotal: R$ {subtotal:.2f}")
    print(f"Desconto: R$ {desconto:.2f}")
    print(f"Total: R$ {total:.2f}")
```

### Etapa 7 — Remover o último item

```python
# Etapa 7 — Remoção do último item

def remover_ultimo_item(pedido_nomes, pedido_precos):
    if len(pedido_nomes) == 0:
        print("Não há itens para remover.")
        return

    nome_removido = pedido_nomes.pop()
    pedido_precos.pop()

    print(f"{nome_removido} foi removido do pedido.")
```

O método `pop()` sem um índice remove o último elemento da lista.

### Etapa 8 — Criar o menu principal

```python
# Etapa 8 — Menu principal

while True:
    print("\n--- CANTINA DA ESCOLA ---")
    print("1 - Ver cardápio")
    print("2 - Adicionar item ao pedido")
    print("3 - Ver pedido e total")
    print("4 - Remover último item")
    print("0 - Fechar conta e sair")

    try:
        opcao = int(input("Escolha uma opção: "))
    except ValueError:
        print("Opção inválida. Digite um número inteiro.")
        continue

    if opcao == 1:
        exibir_cardapio(nomes, precos)
    elif opcao == 2:
        adicionar_item(
            nomes,
            precos,
            pedido_nomes,
            pedido_precos
        )
    elif opcao == 3:
        exibir_pedido(pedido_nomes, pedido_precos)
    elif opcao == 4:
        remover_ultimo_item(pedido_nomes, pedido_precos)
    elif opcao == 0:
        exibir_pedido(pedido_nomes, pedido_precos)
        print("Conta fechada. Obrigado pela compra!")
        break
    else:
        print("Opção inexistente.")
```

---

## 6. Estratégias de teste

Testar significa executar o programa de maneira planejada para verificar se ele se comporta corretamente.

### Testes básicos

| Teste | Ação | Resultado esperado |
|---|---|---|
| 1 | Escolher `1` | Exibir todos os produtos e preços |
| 2 | Escolher `2` e um item válido | Adicionar o item ao pedido |
| 3 | Escolher `3` com pedido vazio | Informar que o pedido está vazio |
| 4 | Escolher `3` após adicionar itens | Mostrar itens, subtotal, desconto e total |
| 5 | Escolher `4` | Remover o último item |
| 6 | Escolher `0` | Mostrar a conta e encerrar |

### Testes de entradas inválidas

| Teste | Entrada | Resultado esperado |
|---|---|---|
| 1 | Letra no menu | Mostrar mensagem de número inválido |
| 2 | Número fora do menu | Mostrar “Opção inexistente” |
| 3 | Letra na escolha do produto | Mostrar mensagem de número inválido |
| 4 | Produto `0` | Mostrar “Item inexistente” |
| 5 | Produto acima do limite | Mostrar “Item inexistente” |

### Testes do desconto

| Subtotal | Desconto esperado |
|---:|---:|
| R$ 0,00 | R$ 0,00 |
| R$ 25,00 | R$ 0,00 |
| R$ 30,00 | R$ 0,00 |
| R$ 30,01 | R$ 3,00 aproximadamente |
| R$ 40,00 | R$ 4,00 |

---

## 7. Depuração

Depuração é o processo de encontrar e corrigir problemas no programa.

### 7.1 Leia a mensagem de erro

Quando ocorrer um erro, observe:

- o tipo do erro;
- a linha indicada;
- a operação realizada nessa linha;
- os valores usados;
- se a variável existe;
- se o índice é válido;
- se o tipo do dado está correto.

Exemplo:

```text
ValueError: invalid literal for int()
```

Esse erro indica que o programa tentou converter um texto não numérico para `int`.

### 7.2 Use `print()` para investigar

Você pode inserir mensagens temporárias para acompanhar os valores:

```python
print(f"DEBUG - número digitado: {numero}")
print(f"DEBUG - índice calculado: {indice}")
print(f"DEBUG - pedido: {pedido_nomes}")
print(f"DEBUG - preços: {pedido_precos}")
```

Depois de resolver o problema, remova os `print()` de depuração.

### 7.3 Teste uma função por vez

Se o total estiver incorreto, teste primeiro:

```python
print(calcular_subtotal([5.00, 6.50]))
```

Depois teste:

```python
print(calcular_valores([20.00, 20.00]))
```

Isso ajuda a descobrir em qual função está o problema.

### 7.4 Teste casos extremos

Casos extremos são situações próximas aos limites do programa:

- pedido vazio;
- somente um item;
- muitos itens repetidos;
- produto de número `1`;
- último produto do cardápio;
- número `0`;
- número negativo;
- número muito grande;
- subtotal exatamente igual a R$ 30,00;
- subtotal pouco acima de R$ 30,00;
- tentativa de remover item de um pedido vazio.

### 7.5 Erros comuns

#### Esquecer que as listas começam no índice zero

Incorreto:

```python
indice = numero
```

Correto:

```python
indice = numero - 1
```

#### Adicionar somente o nome ou somente o preço

Incorreto:

```python
pedido_nomes.append(nomes[indice])
```

Correto:

```python
pedido_nomes.append(nomes[indice])
pedido_precos.append(precos[indice])
```

#### Remover de somente uma lista

Incorreto:

```python
pedido_nomes.pop()
```

Correto:

```python
pedido_nomes.pop()
pedido_precos.pop()
```

#### Aplicar desconto a R$ 30,00

Incorreto para este projeto:

```python
if subtotal >= 30:
```

Correto:

```python
if subtotal > 30:
```

#### Encerrar o programa depois de uma entrada inválida

Use `continue` para voltar ao início do menu:

```python
except ValueError:
    print("Digite um número inteiro.")
    continue
```

---

## 8. Checklist de requisitos

Antes de entregar, verifique se o projeto possui todos os itens.

### Planejamento e organização

- [ ] O problema foi compreendido.
- [ ] As entradas e saídas foram identificadas.
- [ ] O código foi dividido em funções.
- [ ] Os nomes das variáveis são claros.
- [ ] O código segue uma organização próxima à PEP 8.
- [ ] Os títulos das células foram escritos como comentários.

### Cardápio e pedido

- [ ] O cardápio usa duas listas paralelas: nomes e preços.
- [ ] O pedido também mantém nomes e preços correspondentes.
- [ ] O usuário pode repetir produtos.
- [ ] Os preços são exibidos com duas casas decimais.

### Menu

- [ ] O menu utiliza `while True`.
- [ ] A opção `1` exibe o cardápio.
- [ ] A opção `2` adiciona um item.
- [ ] A opção `3` mostra o pedido e o total.
- [ ] A opção `4` remove o último item.
- [ ] A opção `0` fecha a conta e encerra o programa.
- [ ] O programa usa `break` para sair.
- [ ] O programa trata opções inválidas.

### Cálculos

- [ ] O subtotal soma todos os preços do pedido.
- [ ] O desconto é de 10%.
- [ ] O desconto ocorre somente acima de R$ 30,00.
- [ ] O total é o subtotal menos o desconto.
- [ ] Um pedido vazio tem total igual a R$ 0,00.

### Tratamento de erros e testes

- [ ] O programa usa `try/except`.
- [ ] Letras no menu não encerram o programa.
- [ ] Produtos inexistentes não são adicionados.
- [ ] Não é possível remover um item de um pedido vazio.
- [ ] O programa foi testado com subtotal igual a R$ 30,00.
- [ ] O programa foi testado com subtotal acima de R$ 30,00.

---

## 9. Critérios de avaliação

| Critério | Pontos |
|---|---:|
| Menu completo e funcionamento das opções | 2,0 |
| Uso correto das listas paralelas | 1,5 |
| Adição e remoção de itens | 1,5 |
| Cálculo do subtotal, desconto e total | 1,5 |
| Organização em funções | 1,5 |
| Tratamento de entradas inválidas | 1,0 |
| Clareza, comentários e PEP 8 | 0,5 |
| Apresentação e demonstração do projeto | 0,5 |
| **Total** | **10,0** |

### Níveis de desempenho

- **Excelente:** todos os requisitos funcionam e o código está claro e organizado.
- **Bom:** quase todos os requisitos funcionam, com pequenos problemas.
- **Em desenvolvimento:** o programa funciona parcialmente e precisa de correções.
- **Inicial:** o programa não executa ou não atende aos requisitos principais.

---

## 10. Apresentação do projeto para a turma

Cada estudante ou grupo deverá fazer uma apresentação curta.

### Roteiro sugerido

1. Explique o objetivo do programa.
2. Mostre as listas usadas no cardápio.
3. Explique por que o código foi dividido em funções.
4. Execute cada opção do menu.
5. Adicione alguns produtos.
6. Mostre um pedido sem desconto.
7. Mostre um pedido com desconto.
8. Remova o último item.
9. Demonstre o tratamento de uma entrada inválida.
10. Feche a conta e encerre o programa.
11. Comente uma dificuldade encontrada e como ela foi resolvida.

### Dicas para a apresentação

- teste o programa antes de apresentar;
- não leia todo o código linha por linha;
- explique as decisões mais importantes;
- use exemplos curtos;
- mostre pelo menos um erro tratado;
- fale com clareza;
- divida a apresentação entre os integrantes, se o trabalho for em grupo.

---

## 11. Código de resposta completo

Copie o código para uma célula de código do notebook.

```python
# Projeto final — Cantina da escola

# Constantes utilizadas no cálculo do desconto
LIMITE_DESCONTO = 30.00
PERCENTUAL_DESCONTO = 0.10


# Exibe as opções disponíveis no menu principal
def exibir_menu():
    print("\n" + "=" * 35)
    print("CANTINA DA ESCOLA")
    print("=" * 35)
    print("1 - Ver cardápio")
    print("2 - Adicionar item ao pedido")
    print("3 - Ver pedido e total")
    print("4 - Remover último item")
    print("0 - Fechar conta e sair")


# Exibe todos os produtos das listas paralelas
def exibir_cardapio(nomes, precos):
    print("\n--- CARDÁPIO ---")

    for indice in range(len(nomes)):
        numero = indice + 1
        nome = nomes[indice]
        preco = precos[indice]

        print(f"{numero} - {nome}: R$ {preco:.2f}")


# Adiciona ao pedido o produto escolhido pelo usuário
def adicionar_item(nomes, precos, pedido_nomes, pedido_precos):
    exibir_cardapio(nomes, precos)

    try:
        numero = int(input("\nDigite o número do item: "))
        indice = numero - 1

        # Verifica se o índice existe no cardápio
        if indice < 0 or indice >= len(nomes):
            print("Item inexistente.")
            return

        # Mantém as duas listas do pedido na mesma ordem
        pedido_nomes.append(nomes[indice])
        pedido_precos.append(precos[indice])

        print(f"{nomes[indice]} foi adicionado ao pedido.")
    except ValueError:
        print("Entrada inválida. Digite um número inteiro.")


# Soma os preços de todos os produtos do pedido
def calcular_subtotal(pedido_precos):
    subtotal = 0.0

    for preco in pedido_precos:
        subtotal += preco

    return subtotal


# Calcula o subtotal, o desconto e o total final
def calcular_valores(pedido_precos):
    subtotal = calcular_subtotal(pedido_precos)
    desconto = 0.0

    # Exatamente R$ 30,00 não recebe desconto
    if subtotal > LIMITE_DESCONTO:
        desconto = subtotal * PERCENTUAL_DESCONTO

    total = subtotal - desconto

    return subtotal, desconto, total


# Exibe os itens do pedido e os valores da conta
def exibir_pedido(pedido_nomes, pedido_precos):
    print("\n--- SEU PEDIDO ---")

    if len(pedido_nomes) == 0:
        print("O pedido está vazio.")
        return

    for indice in range(len(pedido_nomes)):
        numero = indice + 1
        nome = pedido_nomes[indice]
        preco = pedido_precos[indice]

        print(f"{numero} - {nome}: R$ {preco:.2f}")

    subtotal, desconto, total = calcular_valores(pedido_precos)

    print("-" * 35)
    print(f"Subtotal: R$ {subtotal:.2f}")
    print(f"Desconto: R$ {desconto:.2f}")
    print(f"Total: R$ {total:.2f}")


# Remove o último produto das duas listas do pedido
def remover_ultimo_item(pedido_nomes, pedido_precos):
    if len(pedido_nomes) == 0:
        print("Não há itens para remover.")
        return

    nome_removido = pedido_nomes.pop()
    pedido_precos.pop()

    print(f"{nome_removido} foi removido do pedido.")


# Exibe a conta final antes do encerramento
def fechar_conta(pedido_nomes, pedido_precos):
    print("\n--- FECHAMENTO DA CONTA ---")
    exibir_pedido(pedido_nomes, pedido_precos)
    print("\nConta fechada. Obrigado pela compra!")


# Listas paralelas do cardápio
nomes = [
    "Pão de queijo",
    "Suco de laranja",
    "Sanduíche natural",
    "Fatia de bolo",
    "Salgado"
]

precos = [
    5.00,
    6.50,
    12.00,
    7.00,
    8.50
]

# Listas paralelas do pedido
pedido_nomes = []
pedido_precos = []


# Laço principal do programa
while True:
    exibir_menu()

    try:
        opcao = int(input("\nEscolha uma opção: "))
    except ValueError:
        print("Opção inválida. Digite um número inteiro.")
        continue

    if opcao == 1:
        exibir_cardapio(nomes, precos)

    elif opcao == 2:
        adicionar_item(
            nomes,
            precos,
            pedido_nomes,
            pedido_precos
        )

    elif opcao == 3:
        exibir_pedido(pedido_nomes, pedido_precos)

    elif opcao == 4:
        remover_ultimo_item(
            pedido_nomes,
            pedido_precos
        )

    elif opcao == 0:
        fechar_conta(
            pedido_nomes,
            pedido_precos
        )
        break

    else:
        print("Opção inexistente. Escolha uma opção do menu.")
```

---

## 12. Quiz

### 1. Qual estrutura mantém o menu em execução até que o usuário escolha sair?

a) `if True`  
b) `while True`  
c) `for True`  
d) `try True`

### 2. Por que usamos `numero - 1` ao acessar um produto?

a) Para diminuir o preço.  
b) Porque o usuário começa a contar em `1`, mas os índices começam em `0`.  
c) Para remover o último produto.  
d) Porque o `input()` sempre soma `1`.

### 3. Qual é a finalidade do `try/except` no menu?

a) Repetir todos os produtos.  
b) Aplicar o desconto.  
c) tratar uma entrada que não pode ser convertida para número inteiro.  
d) encerrar o programa imediatamente.

### 4. Um pedido de exatamente R$ 30,00 recebe desconto?

a) Sim, porque a condição usa `>`.  
b) Sim, porque qualquer pedido recebe desconto.  
c) Não, porque o desconto é aplicado somente acima de R$ 30,00.  
d) Não, porque descontos são aplicados somente abaixo de R$ 30,00.

### 5. Qual método remove o último elemento de uma lista?

a) `append()`  
b) `input()`  
c) `return()`  
d) `pop()`

### 6. Por que nome e preço devem ser removidos das duas listas do pedido?

a) Para manter a correspondência entre os dados.  
b) Para duplicar o produto.  
c) Para encerrar o `while`.  
d) Para transformar os preços em texto.

### 7. Qual comando encerra o `while True` neste projeto?

a) `continue`  
b) `return`  
c) `break`  
d) `except`

### 8. Qual teste verifica corretamente o limite do desconto?

a) Testar somente um pedido vazio.  
b) Testar apenas entradas com letras.  
c) Testar somente um pedido de R$ 100,00.  
d) Testar valores abaixo, iguais e acima de R$ 30,00.

---

## 13. Gabarito do quiz

1. **b)** `while True`
2. **b)** O usuário começa a contar em `1`, mas os índices começam em `0`.
3. **c)** Tratar uma entrada que não pode ser convertida para número inteiro.
4. **c)** Não, porque o desconto é aplicado somente acima de R$ 30,00.
5. **d)** `pop()`
6. **a)** Para manter a correspondência entre os dados.
7. **c)** `break`
8. **d)** Testar valores abaixo, iguais e acima de R$ 30,00.

---

## 14. Extensões opcionais

As extensões devem ser feitas somente depois que todos os requisitos obrigatórios estiverem funcionando.

### Extensão 1 — Quantidade de itens

Ao adicionar um produto, pergunte quantas unidades o usuário deseja. Valide para aceitar somente quantidades inteiras maiores que zero.

### Extensão 2 — Remover uma quantidade

Permita remover mais de um item, sempre começando pelo último produto adicionado.

### Extensão 3 — Limite de itens

Defina uma quantidade máxima de produtos no pedido e mostre uma mensagem quando o limite for alcançado.

### Extensão 4 — Taxa de serviço

Pergunte se o cliente deseja acrescentar uma taxa de serviço. Faça o cálculo somente após o desconto.

### Extensão 5 — Diferentes formas de pagamento

Mostre opções como:

1. dinheiro;
2. cartão;
3. Pix.

A forma de pagamento precisa apenas aparecer no resumo final.

### Extensão 6 — Novo pedido

Depois de fechar a conta, pergunte se outro cliente deseja iniciar um novo pedido. Limpe as listas antes de começar o atendimento seguinte.

### Extensão 7 — Contagem de itens

Mostre quantos produtos existem no pedido usando `len()`.

### Extensão 8 — Cupom simples

Peça um texto de cupom e aplique um desconto adicional quando o usuário digitar um código definido no programa.

---

## 15. Glossário

**Algoritmo:** sequência organizada de passos usada para resolver um problema.

**Entrada:** dado fornecido ao programa, geralmente por meio de `input()`.

**Saída:** informação exibida pelo programa, geralmente por meio de `print()`.

**Variável:** nome que armazena um valor que pode mudar durante a execução.

**Constante:** valor que não deve mudar durante a execução. Por convenção, seu nome é escrito com letras maiúsculas.

**Lista:** estrutura que armazena vários valores em uma sequência.

**Listas paralelas:** listas nas quais elementos de mesmo índice representam informações relacionadas.

**Índice:** posição de um elemento em uma lista. Em Python, o primeiro índice é `0`.

**Função:** bloco de código reutilizável criado com `def`.

**Parâmetro:** variável declarada na definição de uma função para receber um valor.

**Argumento:** valor enviado para uma função durante sua chamada.

**Retorno:** valor devolvido por uma função por meio de `return`.

**Laço de repetição:** estrutura que executa um bloco de código várias vezes.

**`while True`:** laço que continua indefinidamente até ser interrompido.

**`break`:** comando que encerra um laço.

**`continue`:** comando que interrompe a repetição atual e inicia a próxima.

**Validação:** verificação que determina se uma entrada atende às regras do programa.

**Exceção:** erro que ocorre durante a execução do programa.

**`try/except`:** estrutura usada para tratar exceções e impedir que um erro previsto encerre o programa.

**Depuração:** processo de investigar, localizar e corrigir erros.

**Caso extremo:** situação próxima dos limites de funcionamento de um programa.

**Subtotal:** soma dos preços antes da aplicação do desconto.

**Desconto:** valor retirado do subtotal segundo uma regra.

**Total:** valor final que deverá ser pago.

**PEP 8:** conjunto de recomendações para escrever código Python de maneira clara e organizada.