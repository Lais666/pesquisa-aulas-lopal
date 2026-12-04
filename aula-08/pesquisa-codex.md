# Aula 08 — Código limpo, recursos da IDE, dependências e arquivos

## Tema da aula

Nesta aula, aprenderemos a organizar programas Python para que sejam mais fáceis de ler, corrigir e ampliar. Também conheceremos recursos da IDE DEV CODE, entenderemos como um projeto registra suas dependências e aprenderemos a salvar e recuperar informações em arquivos `.txt`.

> Nesta turma, o projeto Colab já vem preparado. Não será necessário instalar programas ou dependências no computador.

---

## Objetivos de aprendizagem

Ao final da aula, você deverá ser capaz de:

- aplicar regras básicas da PEP 8;
- criar nomes significativos para variáveis, funções e constantes;
- distinguir comentários úteis de comentários desnecessários;
- criar funções simples usando `def` e `return`;
- reduzir repetições no código;
- utilizar o explorador de arquivos, a busca e os avisos da IDE;
- explicar a finalidade de `.venv`, `requirements.txt` e `pip install`;
- criar, acrescentar e ler informações em arquivos `.txt`;
- tratar o erro `FileNotFoundError`.

---

# 1. O que é código limpo?

Um programa não precisa apenas funcionar. Ele também deve ser compreensível.

Código limpo é um código:

- fácil de ler;
- organizado;
- sem repetições desnecessárias;
- com nomes claros;
- dividido em pequenas partes;
- simples de corrigir e modificar.

## Analogia: uma cozinha organizada

Imagine duas cozinhas.

Na primeira, os ingredientes não têm etiquetas, as facas estão misturadas com os pratos e cada objeto fica em um lugar diferente a cada dia.

Na segunda, os ingredientes estão identificados e cada utensílio possui um lugar definido.

As duas cozinhas podem preparar a mesma receita, mas a segunda permite trabalhar com mais rapidez e cometer menos erros. O mesmo acontece com o código.

---

# 2. PEP 8: o guia de estilo do Python

A PEP 8 é um guia com recomendações para escrever código Python de forma padronizada.

Seguir a PEP 8 não altera o resultado do programa, mas melhora sua legibilidade.

## 2.1 Recuo de quatro espaços

O recuo, também chamado de indentação, indica quais comandos pertencem a uma estrutura.

Em Python, utilizamos normalmente **quatro espaços**.

```python
idade = 18

if idade >= 18:
    print("Acesso permitido")
```

Saída:

```text
Acesso permitido
```

Código mal recuado:

```python
idade = 18

if idade >= 18:
  print("Acesso permitido")
```

O programa pode até funcionar com dois espaços, mas não segue o padrão recomendado.

Sem recuo:

```python
idade = 18

if idade >= 18:
print("Acesso permitido")
```

Mensagem do Python 3.12:

```text
IndentationError: expected an indented block after 'if' statement
```

---

## 2.2 Espaços ao redor dos operadores

Prefira:

```python
preco = 50
quantidade = 3
total = preco * quantidade

print(total)
```

Evite:

```python
preco=50
quantidade=3
total=preco*quantidade
```

Saída dos dois exemplos:

```text
150
```

Os espaços não mudam o resultado, mas facilitam a leitura.

---

## 2.3 Nomes em `snake_case`

Em Python, nomes de variáveis e funções normalmente usam letras minúsculas, com palavras separadas por `_`.

Prefira:

```python
nome_completo = "Ana Lima"
media_final = 8.5
quantidade_alunos = 30
```

Evite:

```python
nomecompleto = "Ana Lima"
MediaFinal = 8.5
quantidadeAlunos = 30
```

O formato recomendado é chamado de `snake_case` porque os sublinhados lembram uma cobra ligando as palavras.

---

## 2.4 Constantes em letras maiúsculas

Uma constante representa um valor que não deveria mudar durante a execução do programa.

```python
LIMITE_FALTAS = 10
NOTA_MINIMA = 7.0

faltas = 6
nota = 8.5

if faltas <= LIMITE_FALTAS and nota >= NOTA_MINIMA:
    print("Aprovado")
```

Saída:

```text
Aprovado
```

Python permite alterar uma constante, mas as letras maiúsculas comunicam ao programador:

> “Este valor foi definido para permanecer fixo.”

---

## 2.5 Linhas curtas

Linhas muito extensas são difíceis de ler e podem exigir rolagem horizontal.

Antes:

```python
if idade >= 18 and possui_documento == "sim" and cadastro_ativo == "sim":
    print("Entrada autorizada")
```

Depois:

```python
pode_entrar = (
    idade >= 18
    and possui_documento == "sim"
    and cadastro_ativo == "sim"
)

if pode_entrar:
    print("Entrada autorizada")
```

A PEP 8 recomenda evitar linhas excessivamente longas. O mais importante para iniciantes é perceber quando uma linha ficou difícil de compreender.

---

# 3. Nomes significativos

Um bom nome explica o que o dado representa.

## Nomes pouco claros

```python
n = "Marina"
x = 3
v = 25.0
t = x * v

print(t)
```

Saída:

```text
75.0
```

## Nomes significativos

```python
nome_cliente = "Marina"
quantidade_produtos = 3
preco_unitario = 25.0
valor_total = quantidade_produtos * preco_unitario

print(valor_total)
```

Saída:

```text
75.0
```

Os dois programas fazem a mesma coisa, mas o segundo permite compreender a regra sem precisar adivinhar.

## Quando um nome curto é aceitável?

Em repetições muito simples, nomes como `i` podem aparecer. Entretanto, um nome específico costuma ser melhor:

```python
nomes = ["Ana", "Bruno", "Carlos"]

for nome in nomes:
    print(nome)
```

Saída:

```text
Ana
Bruno
Carlos
```

---

# 4. Comentários úteis e inúteis

Comentários começam com `#` e não são executados pelo Python.

## Comentário inútil

```python
# Soma 1 à quantidade
quantidade = quantidade + 1
```

O comentário apenas repete o que o código já informa.

## Comentário útil

```python
# O primeiro atendimento recebe a senha 100 por regra da empresa.
proxima_senha = 100
```

Esse comentário explica uma decisão que não seria evidente apenas pela leitura do código.

## Comentário usado para esconder um nome ruim

Evite:

```python
# Calcula o valor total da compra
x = q * p
```

Prefira:

```python
valor_total = quantidade * preco_unitario
```

Um nome claro pode eliminar a necessidade de vários comentários.

## Regra prática

Use comentários para explicar:

- por que uma decisão foi tomada;
- uma regra de negócio;
- uma limitação importante;
- um comportamento que possa surpreender o leitor.

Não use comentários apenas para traduzir cada linha do Python para português.

---

# 5. Primeiros passos com funções

Até agora, nossos programas foram escritos principalmente como uma sequência de comandos. Uma função permite agrupar comandos relacionados e dar um nome a essa tarefa.

## Analogia: uma máquina

Imagine uma máquina de suco:

1. recebe frutas;
2. realiza um processamento;
3. devolve o suco.

Uma função trabalha de forma semelhante:

1. recebe valores;
2. executa comandos;
3. pode devolver um resultado.

---

## 5.1 Criando uma função com `def`

```python
def exibir_boas_vindas():
    print("Bem-vindo ao curso de Python!")


exibir_boas_vindas()
```

Saída:

```text
Bem-vindo ao curso de Python!
```

A palavra `def` inicia a definição da função. O código dentro dela deve ter recuo de quatro espaços.

A função não é executada apenas por ser definida. Para executá-la, precisamos chamá-la usando:

```python
exibir_boas_vindas()
```

---

## 5.2 Funções com parâmetros

Parâmetros são os dados que a função recebe.

```python
def exibir_saudacao(nome):
    print(f"Olá, {nome}!")


exibir_saudacao("Carlos")
exibir_saudacao("Marina")
```

Saída:

```text
Olá, Carlos!
Olá, Marina!
```

---

## 5.3 Devolvendo um resultado com `return`

`return` devolve um valor para o local em que a função foi chamada.

```python
def calcular_dobro(numero):
    return numero * 2


resultado = calcular_dobro(6)
print(resultado)
```

Saída:

```text
12
```

Podemos imaginar `return` como a saída da máquina.

```text
6 → calcular_dobro → 12
```

## `print` não é igual a `return`

Com `print`:

```python
def mostrar_dobro(numero):
    print(numero * 2)


resultado = mostrar_dobro(6)
print(resultado)
```

Saída:

```text
12
None
```

A função mostrou `12`, mas não devolveu nenhum valor. Quando uma função não possui `return`, seu retorno é `None`.

Com `return`:

```python
def calcular_dobro(numero):
    return numero * 2


resultado = calcular_dobro(6)
print(resultado)
```

Saída:

```text
12
```

---

## 5.4 Funções curtas

Uma função deve, de preferência, realizar uma tarefa clara.

```python
def calcular_media(nota_1, nota_2):
    return (nota_1 + nota_2) / 2


def verificar_situacao(media):
    if media >= 7:
        return "Aprovado"

    return "Reprovado"


media_final = calcular_media(8, 6)
situacao = verificar_situacao(media_final)

print(media_final)
print(situacao)
```

Saída:

```text
7.0
Aprovado
```

Cada função possui uma responsabilidade:

- `calcular_media` calcula a média;
- `verificar_situacao` decide a situação.

---

# 6. Evitando repetição

Código repetido aumenta o trabalho de manutenção. Se uma regra mudar, será necessário encontrar e alterar todas as cópias.

## Antes da refatoração

Refatorar significa melhorar a organização interna do código sem alterar seu comportamento esperado.

```python
preco_1 = 100
desconto_1 = preco_1 * 0.10
total_1 = preco_1 - desconto_1
print(f"Total: R$ {total_1:.2f}")

preco_2 = 250
desconto_2 = preco_2 * 0.10
total_2 = preco_2 - desconto_2
print(f"Total: R$ {total_2:.2f}")

preco_3 = 80
desconto_3 = preco_3 * 0.10
total_3 = preco_3 - desconto_3
print(f"Total: R$ {total_3:.2f}")
```

Saída:

```text
Total: R$ 90.00
Total: R$ 225.00
Total: R$ 72.00
```

## Depois da refatoração

```python
TAXA_DESCONTO = 0.10


def calcular_preco_com_desconto(preco):
    desconto = preco * TAXA_DESCONTO
    return preco - desconto


precos = [100, 250, 80]

for preco in precos:
    total = calcular_preco_com_desconto(preco)
    print(f"Total: R$ {total:.2f}")
```

Saída:

```text
Total: R$ 90.00
Total: R$ 225.00
Total: R$ 72.00
```

A versão refatorada apresenta:

- uma constante para a taxa;
- uma função com nome significativo;
- uma lista para os preços;
- um `for` para evitar comandos repetidos.

---

# 7. Recursos da IDE DEV CODE

A IDE é o ambiente em que escrevemos e organizamos o código. Ela funciona como uma oficina com ferramentas para localizar arquivos, encontrar trechos e identificar possíveis erros.

## 7.1 Explorador de arquivos

O explorador apresenta os arquivos e as pastas do projeto.

Um projeto pode ter uma organização semelhante a esta:

```text
projeto/
├── aula08.py
├── dados/
│   └── alunos.txt
└── requirements.txt
```

Com o explorador, podemos:

- abrir arquivos;
- verificar seus nomes;
- entender a organização das pastas;
- localizar arquivos `.py` e `.txt`;
- confirmar se `requirements.txt` existe.

> O endereço de um arquivo depende da pasta em que ele está. Se `alunos.txt` estiver dentro de `dados`, seu caminho será `dados/alunos.txt`.

---

## 7.2 Busca

A busca ajuda a encontrar palavras em um arquivo ou em todo o projeto.

Ela pode ser usada para:

- localizar uma variável;
- encontrar todas as chamadas de uma função;
- procurar código repetido;
- verificar onde uma constante é utilizada;
- encontrar um texto exibido ao usuário.

Por exemplo, se a taxa de desconto aparece várias vezes como `0.10`, uma busca por esse valor pode revelar repetições que deveriam ser substituídas por uma constante.

---

## 7.3 Sublinhado de erros pelo `basedpyright`

O `basedpyright` é um analisador que examina o código enquanto escrevemos.

Ele pode sublinhar:

- nomes que não foram definidos;
- tipos incompatíveis;
- chamadas incorretas de funções;
- possíveis erros antes da execução.

Exemplo:

```python
nome = "Ana"
print(nom)
```

O analisador pode sublinhar `nom` porque esse nome não foi definido.

Ao executar, o Python 3.12 apresenta:

```text
NameError: name 'nom' is not defined
```

Outro exemplo:

```python
def calcular_dobro(numero):
    return numero * 2


calcular_dobro()
```

Mensagem do Python 3.12:

```text
TypeError: calcular_dobro() missing 1 required positional argument: 'numero'
```

O analisador não substitui a execução do programa, mas ajuda a encontrar problemas antecipadamente.

## Aviso não é sempre erro de execução

A IDE pode alertar sobre estilo, tipos ou situações suspeitas mesmo quando o código ainda executa. Por isso, devemos:

1. ler a mensagem;
2. observar o trecho sublinhado;
3. verificar os nomes e os valores utilizados;
4. executar e testar o programa quando for seguro.

---

# 8. Dependências do projeto

Uma dependência é uma biblioteca externa utilizada pelo projeto.

## Analogia: ingredientes de uma receita

O programa é uma receita. As dependências são ingredientes que não fazem parte da cozinha básica.

Para que outra pessoa prepare a mesma receita, ela precisa saber quais ingredientes adicionais serão necessários.

Nesta aula, o projeto já vem pronto. Portanto, os alunos não precisam instalar nada no computador.

---

## 8.1 O que é `.venv`?

`.venv` é um nome comum para uma pasta que contém um **ambiente virtual do Python**.

O ambiente virtual mantém as dependências de um projeto separadas das dependências de outros projetos.

```text
projeto/
├── .venv/
├── aula08.py
└── requirements.txt
```

Analogia: cada projeto possui sua própria caixa de ferramentas. Assim, uma ferramenta usada em um projeto não interfere nos demais.

Normalmente, não editamos manualmente os arquivos internos de `.venv`.

---

## 8.2 O que é `requirements.txt`?

`requirements.txt` é um arquivo de texto que registra dependências do projeto.

Exemplo:

```text
requests==2.32.3
pandas==2.2.3
```

Nesse exemplo:

- `requests` e `pandas` são bibliotecas;
- os números indicam as versões esperadas.

Esse arquivo ajuda a reproduzir o mesmo ambiente em outro local.

---

## 8.3 O que significa `pip install`?

`pip` é o gerenciador de pacotes do Python. O comando `pip install` solicita a instalação de uma biblioteca.

Exemplo conceitual:

```text
pip install requests
```

Para instalar as dependências registradas em um arquivo:

```text
pip install -r requirements.txt
```

Esses exemplos são comandos de terminal, não instruções Python comuns. Nesta disciplina, o projeto Colab já está configurado, então não será necessário executá-los nem instalar nada no computador.

Não escreva isto em uma célula Python comum:

```python
pip install requests
```

Mensagem do Python 3.12:

```text
SyntaxError: invalid syntax
```

---

# 9. Arquivos de texto

Variáveis existem enquanto o programa está sendo executado. Quando o programa termina, seus valores normalmente deixam de existir.

Arquivos permitem armazenar informações para uso posterior.

Exemplos:

- nomes de alunos;
- resultados de atividades;
- anotações;
- registros de operações;
- listas de tarefas.

Usaremos arquivos com extensão `.txt`.

---

# 10. Abrindo arquivos com `open()`

A função `open()` abre um arquivo.

```python
arquivo = open("mensagem.txt", "w", encoding="utf-8")
```

Os argumentos principais são:

- `"mensagem.txt"`: nome ou caminho do arquivo;
- `"w"`: modo de abertura;
- `encoding="utf-8"`: codificação adequada para acentos e caracteres do português.

Embora seja possível abrir e fechar o arquivo manualmente, utilizaremos `with`, que fecha o arquivo automaticamente.

---

# 11. Modo `w`: escrever ou substituir

O modo `"w"` significa *write*, ou escrita.

```python
with open("mensagem.txt", "w", encoding="utf-8") as arquivo:
    arquivo.write("Primeira aula sobre arquivos.\n")

print("Arquivo gravado.")
```

Saída do programa:

```text
Arquivo gravado.
```

Conteúdo de `mensagem.txt`:

```text
Primeira aula sobre arquivos.
```

## Atenção

Se o arquivo já existir, o modo `"w"` apaga seu conteúdo anterior antes de escrever o novo conteúdo.

```python
with open("mensagem.txt", "w", encoding="utf-8") as arquivo:
    arquivo.write("Novo conteúdo.\n")
```

Agora o arquivo contém apenas:

```text
Novo conteúdo.
```

---

# 12. Modo `a`: acrescentar conteúdo

O modo `"a"` significa *append*, ou acrescentar.

```python
with open("mensagem.txt", "a", encoding="utf-8") as arquivo:
    arquivo.write("Linha acrescentada depois.\n")

print("Conteúdo acrescentado.")
```

Saída:

```text
Conteúdo acrescentado.
```

Se o arquivo continha:

```text
Novo conteúdo.
```

Agora conterá:

```text
Novo conteúdo.
Linha acrescentada depois.
```

O modo `"a"` preserva o conteúdo existente e escreve no final.

---

# 13. Modo `r`: ler um arquivo

O modo `"r"` significa *read*, ou leitura.

```python
with open("mensagem.txt", "r", encoding="utf-8") as arquivo:
    conteudo = arquivo.read()

print(conteudo)
```

Saída:

```text
Novo conteúdo.
Linha acrescentada depois.
```

O método `read()` lê o conteúdo do arquivo.

---

# 14. Escrevendo várias linhas

O caractere `\n` representa uma quebra de linha.

```python
nomes = ["Ana", "Bruno", "Carla"]

with open("alunos.txt", "w", encoding="utf-8") as arquivo:
    for nome in nomes:
        arquivo.write(nome + "\n")
```

Conteúdo de `alunos.txt`:

```text
Ana
Bruno
Carla
```

Sem `\n`, os nomes seriam gravados juntos:

```text
AnaBrunoCarla
```

---

# 15. Percorrendo as linhas de um arquivo

Um arquivo aberto pode ser percorrido com `for`.

Considere o arquivo `alunos.txt`:

```text
Ana
Bruno
Carla
```

Código:

```python
with open("alunos.txt", "r", encoding="utf-8") as arquivo:
    for linha in arquivo:
        print(linha)
```

A variável `linha` ainda contém o `\n` existente no arquivo. Como `print()` também quebra a linha, podem aparecer espaços vazios entre os nomes.

Para remover espaços e quebras de linha das extremidades, usamos `strip()`:

```python
with open("alunos.txt", "r", encoding="utf-8") as arquivo:
    for linha in arquivo:
        nome = linha.strip()
        print(nome)
```

Saída:

```text
Ana
Bruno
Carla
```

---

# 16. Tratando `FileNotFoundError`

Se tentarmos abrir para leitura um arquivo que não existe, ocorrerá um erro.

```python
with open("inexistente.txt", "r", encoding="utf-8") as arquivo:
    conteudo = arquivo.read()
```

Mensagem do Python 3.12 em um sistema Windows:

```text
FileNotFoundError: [Errno 2] No such file or directory: 'inexistente.txt'
```

Podemos tratar esse problema com `try` e `except`:

```python
try:
    with open("inexistente.txt", "r", encoding="utf-8") as arquivo:
        conteudo = arquivo.read()
        print(conteudo)
except FileNotFoundError:
    print("O arquivo solicitado não foi encontrado.")
```

Saída:

```text
O arquivo solicitado não foi encontrado.
```

## O que aconteceu?

- `try` indica o código que pode produzir o erro;
- `except FileNotFoundError` captura especificamente a ausência do arquivo;
- o programa exibe uma mensagem compreensível em vez de ser interrompido.

---

# 17. Antes e depois: refatoração completa

## Antes

```python
n1 = "Ana"
nt1 = 8
nt2 = 6
m1 = (nt1 + nt2) / 2
print(n1, m1)

f = open("resultados.txt", "w", encoding="utf-8")
f.write(n1 + " - " + str(m1) + "\n")
f.close()

n2 = "Bruno"
nt3 = 5
nt4 = 7
m2 = (nt3 + nt4) / 2
print(n2, m2)

f = open("resultados.txt", "a", encoding="utf-8")
f.write(n2 + " - " + str(m2) + "\n")
f.close()
```

Saída:

```text
Ana 7.0
Bruno 6.0
```

Problemas:

- nomes pouco claros;
- cálculo repetido;
- gravação repetida;
- abertura e fechamento manual do arquivo;
- responsabilidades misturadas.

## Depois

```python
def calcular_media(nota_1, nota_2):
    return (nota_1 + nota_2) / 2


alunos = [
    ["Ana", 8, 6],
    ["Bruno", 5, 7],
]

with open("resultados.txt", "w", encoding="utf-8") as arquivo:
    for aluno in alunos:
        nome = aluno[0]
        media = calcular_media(aluno[1], aluno[2])

        print(nome, media)
        arquivo.write(f"{nome} - {media}\n")
```

Saída:

```text
Ana 7.0
Bruno 6.0
```

Conteúdo de `resultados.txt`:

```text
Ana - 7.0
Bruno - 6.0
```

A nova versão possui:

- uma função curta;
- nomes significativos;
- menos repetição;
- `with` para gerenciar o arquivo;
- `for` para processar os alunos.

---

# 18. Erros comuns

## 18.1 Esquecer os dois-pontos

```python
def calcular_dobro(numero)
    return numero * 2
```

Mensagem do Python 3.12:

```text
SyntaxError: expected ':'
```

Correção:

```python
def calcular_dobro(numero):
    return numero * 2
```

---

## 18.2 Não recuar o corpo da função

```python
def calcular_dobro(numero):
return numero * 2
```

Mensagem do Python 3.12:

```text
IndentationError: expected an indented block after function definition
```

Correção:

```python
def calcular_dobro(numero):
    return numero * 2
```

---

## 18.3 Chamar uma função antes de sua definição

```python
resultado = calcular_dobro(5)

def calcular_dobro(numero):
    return numero * 2
```

Mensagem do Python 3.12:

```text
NameError: name 'calcular_dobro' is not defined
```

Correção:

```python
def calcular_dobro(numero):
    return numero * 2


resultado = calcular_dobro(5)
```

---

## 18.4 Esquecer o argumento

```python
def calcular_dobro(numero):
    return numero * 2


resultado = calcular_dobro()
```

Mensagem do Python 3.12:

```text
TypeError: calcular_dobro() missing 1 required positional argument: 'numero'
```

---

## 18.5 Usar um nome de variável diferente

```python
nome_aluno = "Ana"
print(nome)
```

Mensagem do Python 3.12:

```text
NameError: name 'nome' is not defined
```

---

## 18.6 Tentar somar texto e número

```python
idade = 16
mensagem = "Idade: " + idade
```

Mensagem do Python 3.12:

```text
TypeError: can only concatenate str (not "int") to str
```

Correção:

```python
idade = 16
mensagem = "Idade: " + str(idade)

print(mensagem)
```

Ou:

```python
idade = 16
mensagem = f"Idade: {idade}"

print(mensagem)
```

Saída:

```text
Idade: 16
```

---

## 18.7 Usar um modo de arquivo inválido

```python
with open("dados.txt", "xpto", encoding="utf-8") as arquivo:
    arquivo.write("Teste")
```

Mensagem do Python 3.12:

```text
ValueError: invalid mode: 'xpto'
```

Nesta aula, utilizaremos:

- `"w"` para escrever e substituir;
- `"a"` para acrescentar;
- `"r"` para ler.

---

## 18.8 Ler um arquivo inexistente

```python
with open("aluno.txt", "r", encoding="utf-8") as arquivo:
    print(arquivo.read())
```

Mensagem possível:

```text
FileNotFoundError: [Errno 2] No such file or directory: 'aluno.txt'
```

Verifique:

- se o nome foi digitado corretamente;
- se a extensão é realmente `.txt`;
- se o arquivo está na pasta esperada;
- se o caminho corresponde ao explorador de arquivos.

---

## 18.9 Usar `w` quando queria acrescentar

```python
with open("registro.txt", "w", encoding="utf-8") as arquivo:
    arquivo.write("Novo registro\n")
```

Esse código não produz uma mensagem de erro, mas apaga o conteúdo anterior. Para preservar os registros existentes, use `"a"`.

---

## 18.10 Esquecer `\n`

```python
nomes = ["Ana", "Bruno", "Carla"]

with open("alunos.txt", "w", encoding="utf-8") as arquivo:
    for nome in nomes:
        arquivo.write(nome)
```

Conteúdo produzido:

```text
AnaBrunoCarla
```

Correção:

```python
with open("alunos.txt", "w", encoding="utf-8") as arquivo:
    for nome in nomes:
        arquivo.write(nome + "\n")
```

---

# 19. Resumo da aula

## Código limpo

- use quatro espaços para recuo;
- coloque espaços ao redor de operadores;
- utilize `snake_case`;
- escreva constantes em letras maiúsculas;
- evite linhas difíceis de ler;
- prefira nomes significativos;
- escreva comentários que expliquem decisões;
- crie funções curtas;
- elimine repetições.

## IDE

- o explorador mostra os arquivos e as pastas;
- a busca localiza trechos no projeto;
- o `basedpyright` sublinha possíveis problemas;
- mensagens da IDE devem ser lidas e investigadas.

## Dependências

- `.venv` guarda um ambiente virtual;
- `requirements.txt` registra dependências;
- `pip install` instala pacotes;
- o projeto da disciplina já vem preparado.

## Arquivos

| Recurso | Finalidade |
|---|---|
| `open()` | Abrir um arquivo |
| `"w"` | Escrever, substituindo o conteúdo |
| `"a"` | Acrescentar ao final |
| `"r"` | Ler |
| `write()` | Gravar texto |
| `read()` | Ler todo o conteúdo |
| `with` | Fechar o arquivo automaticamente |
| `for linha in arquivo` | Percorrer as linhas |
| `strip()` | Remover espaços e quebras nas extremidades |
| `FileNotFoundError` | Erro causado pela ausência do arquivo |

---

# 20. Quiz

## Questão 1

Qual nome segue melhor a PEP 8?

A. `NomeAluno`  
B. `nomeAluno`  
C. `nome_aluno`  
D. `nomealuno`

---

## Questão 2

Qual nome é mais significativo para armazenar o valor total de uma compra?

A. `x`  
B. `v`  
C. `valor_total`  
D. `abc`

---

## Questão 3

O que o `return` faz?

A. Mostra obrigatoriamente um texto na tela.  
B. Devolve um valor produzido pela função.  
C. Repete a função para sempre.  
D. Cria um arquivo.

---

## Questão 4

Qual modo deve ser usado para acrescentar conteúdo sem apagar o que já existe?

A. `"r"`  
B. `"w"`  
C. `"a"`  
D. `"txt"`

---

## Questão 5

O que pode acontecer ao abrir um arquivo existente com o modo `"w"`?

A. Seu conteúdo anterior pode ser apagado.  
B. O arquivo será apenas lido.  
C. O Python sempre produzirá `FileNotFoundError`.  
D. Nada poderá ser escrito.

---

## Questão 6

Para que serve `strip()` ao percorrer as linhas de um arquivo?

A. Para apagar o arquivo.  
B. Para instalar uma biblioteca.  
C. Para remover espaços e quebras de linha das extremidades.  
D. Para transformar o arquivo em uma lista automaticamente.

---

## Questão 7

Qual comentário é mais útil?

A.

```python
# Mostra o nome
print(nome)
```

B.

```python
# A senha começa em 100 para manter compatibilidade com o sistema antigo.
proxima_senha = 100
```

C.

```python
# Cria uma variável
idade = 16
```

D.

```python
# Soma dois números
total = numero_1 + numero_2
```

---

## Questão 8

Para que serve o `requirements.txt`?

A. Registrar dependências do projeto.  
B. Guardar somente nomes de alunos.  
C. Substituir todos os arquivos Python.  
D. Corrigir automaticamente qualquer erro.

---

## Questão 9

O que o `basedpyright` pode fazer?

A. Instalar programas no computador do aluno.  
B. Sublinhar possíveis erros enquanto o código é escrito.  
C. Garantir que qualquer programa esteja correto.  
D. Apagar arquivos repetidos.

---

## Questão 10

Qual alternativa evita repetição de forma mais adequada?

A. Copiar o mesmo cálculo várias vezes.  
B. Criar variáveis chamadas `x1`, `x2` e `x3`.  
C. Criar uma função e chamá-la quando necessário.  
D. Escrever um comentário em cada cópia.

---

## Gabarito

1. C  
2. C  
3. B  
4. C  
5. A  
6. C  
7. B  
8. A  
9. B  
10. C  

---

# 21. Desafio único — Lista de tarefas

Crie um programa simples para registrar e consultar tarefas em um arquivo chamado `tarefas.txt`.

O programa deve:

1. criar uma função chamada `salvar_tarefa(tarefa)`;
2. usar o modo `"a"` para acrescentar a tarefa ao arquivo;
3. criar uma função chamada `listar_tarefas()`;
4. abrir o arquivo no modo `"r"`;
5. percorrer suas linhas com `for`;
6. utilizar `strip()` antes de mostrar cada tarefa;
7. tratar `FileNotFoundError`;
8. usar nomes significativos e recuo de quatro espaços.

Exemplo de uso esperado:

```python
salvar_tarefa("Estudar funções")
salvar_tarefa("Revisar arquivos")
listar_tarefas()
```

Saída esperada:

```text
1. Estudar funções
2. Revisar arquivos
```

Se o arquivo ainda não existir, a saída deverá ser:

```text
Nenhuma tarefa foi cadastrada.
```

## Código inicial

```python
def salvar_tarefa(tarefa):
    # Complete esta função.
    pass


def listar_tarefas():
    # Complete esta função.
    pass


salvar_tarefa("Estudar funções")
salvar_tarefa("Revisar arquivos")
listar_tarefas()
```

## Critérios de sucesso

- o programa executa sem erro;
- as tarefas antigas não são apagadas ao adicionar uma nova;
- cada tarefa ocupa uma linha do arquivo;
- a leitura funciona mesmo após uma nova execução;
- a ausência do arquivo é tratada;
- o código segue as regras de organização estudadas.