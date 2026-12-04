# AULA 02 — Linguagens de Programação e Ambiente de Desenvolvimento com Python

**Curso:** Técnico SENAI  
**Unidade curricular:** Lógica de Programação com Python  
**Carga horária sugerida:** 4 horas  
**Público-alvo:** estudantes iniciantes em programação

---

## 1. Objetivos de aprendizagem

Ao final da aula, o estudante deverá ser capaz de:

- Explicar o que é uma linguagem de programação.
- Diferenciar sintaxe, semântica e abstração.
- Comparar linguagens de baixo e alto nível.
- Reconhecer tipagem estática e dinâmica.
- Identificar os paradigmas imperativo, procedural, orientado a objetos e funcional.
- Diferenciar compilação, interpretação e execução por máquina virtual.
- Explicar, de forma simplificada, como o CPython executa um programa.
- Reconhecer marcos da evolução das linguagens de programação.
- Diferenciar editor de código e IDE.
- Instalar o Python 3 e o Visual Studio Code no Windows.
- Criar e executar o primeiro programa em Python.
- Localizar o Explorador, o terminal, o depurador e o painel de extensões do VS Code.
- Diagnosticar erros comuns de instalação.

---

# 2. O que é uma linguagem de programação?

Uma linguagem de programação é um sistema formal utilizado para descrever instruções que podem ser executadas por um computador.

Assim como o português possui palavras e regras para formar frases, uma linguagem de programação possui:

- Um vocabulário.
- Símbolos.
- Regras de escrita.
- Regras que determinam o significado das instruções.

Um programa é uma sequência organizada dessas instruções.

```python
nome = "Ana"
print("Olá,", nome)
```

Nesse exemplo:

- `nome` é uma variável.
- `"Ana"` é um valor textual.
- `=` realiza uma atribuição.
- `print()` solicita que uma informação seja apresentada na tela.

A definição não deve ser confundida com “conversar livremente com o computador”. O computador não interpreta intenções. Ele executa instruções de acordo com regras precisas.

A página da Wikipédia sobre linguagens de programação apresenta uma linguagem como um sistema de notação para escrever programas, enquanto livros introdutórios, como *Think Python*, tratam a programação também como uma forma de organizar o pensamento e decompor problemas. O livro é destinado inclusive a pessoas que nunca programaram antes. Fontes: [Programming language — Wikipedia](https://en.wikipedia.org/wiki/Programming_language) e [Think Python, 3ª edição](https://allendowney.github.io/ThinkPython/).

---

# 3. Princípios das linguagens

## 3.1 Sintaxe

A **sintaxe** é o conjunto de regras que determina como uma instrução deve ser escrita.

Analogia: a sintaxe corresponde à gramática de uma língua.

Em português:

> “Eu gosto de programação.”

A frase respeita uma ordem compreensível. Se as palavras forem colocadas aleatoriamente, a frase poderá ficar inválida.

Em Python, esta instrução possui sintaxe válida:

```python
print("Olá, mundo!")
```

Estas instruções estão sintaticamente incorretas:

```python
print("Olá, mundo!"
```

```python
if idade >= 18
    print("Maior de idade")
```

No primeiro caso falta um parêntese. No segundo falta `:` ao final da condição.

Um erro desse tipo normalmente produz uma mensagem como:

```text
SyntaxError: invalid syntax
```

A documentação do Python diferencia erros de sintaxe, encontrados durante a análise do código, de exceções, que aparecem durante sua execução. Fonte: [Errors and Exceptions — Python](https://docs.python.org/3/tutorial/errors.html).

### Indentação em Python

Python utiliza a indentação — espaços no início da linha — para marcar blocos:

```python
temperatura = 30

if temperatura > 25:
    print("Está quente")
```

A instrução `print()` pertence ao `if` porque está recuada. Uma indentação inconsistente pode produzir `IndentationError`.

---

## 3.2 Semântica

A **semântica** é o significado de uma instrução válida.

O código pode estar sintaticamente correto e, ainda assim, fazer algo diferente do pretendido:

```python
largura = 5
altura = 3
area = largura + altura
```

Não há erro de sintaxe, mas a fórmula está semanticamente errada se o objetivo for calcular a área de um retângulo. O correto seria:

```python
area = largura * altura
```

Analogia:

- Sintaxe: a frase foi escrita corretamente?
- Semântica: a frase significa o que a pessoa queria dizer?

Considere:

> “O lápis comeu a bicicleta.”

A frase possui uma estrutura gramatical possível, mas seu significado é estranho no mundo real.

---

## 3.3 Abstração

**Abstrair** significa esconder detalhes desnecessários e destacar apenas aquilo que importa para resolver o problema.

Quando usamos:

```python
print("Olá")
```

não precisamos controlar diretamente:

- Os pixels que formarão cada letra.
- A memória utilizada pelo texto.
- A comunicação com a placa de vídeo.
- As instruções binárias executadas pelo processador.

A função `print()` reúne todos esses detalhes em uma operação simples.

### Analogia para adolescentes

Ao pedir uma corrida em um aplicativo, o usuário informa origem e destino. Ele não precisa controlar a injeção eletrônica do carro, calcular o giro do motor ou implementar o sistema de GPS. A interface esconde esses detalhes.

Na programação, funções, bibliotecas, classes e APIs criam camadas de abstração.

O livro da Universidade de Princeton *Introduction to Programming in Python* destaca a abstração de dados como um elemento central da introdução à programação. Fonte: [Introduction to Programming in Python — Princeton](https://introcs.cs.princeton.edu/python/home/).

---

# 4. Linguagens de baixo e alto nível

## 4.1 Linguagem de máquina

A linguagem de máquina é composta por instruções representadas em valores binários que uma arquitetura de processador consegue executar diretamente.

Exemplo apenas ilustrativo:

```text
10110000 01100001
```

A sequência não possui um significado universal. Processadores com conjuntos de instruções diferentes interpretam códigos diferentes.

Características:

- É diretamente relacionada ao hardware.
- É difícil de escrever e revisar manualmente.
- Possui pouca abstração.
- É específica para uma arquitetura.

---

## 4.2 Assembly

Assembly utiliza nomes simbólicos para representar instruções de máquina:

```asm
MOV AX, 5
ADD AX, 3
```

Um **montador**, ou *assembler*, converte essas instruções em código de máquina.

Assembly é mais legível que sequências binárias, mas ainda depende fortemente da arquitetura. A relação entre assembly e linguagem de máquina costuma ser muito próxima. Fonte: [Computer programming — Wikipedia](https://en.wikipedia.org/wiki/Computer_programming).

---

## 4.3 Linguagens de alto nível

Linguagens de alto nível oferecem estruturas mais próximas da forma humana de representar problemas:

```python
resultado = 5 + 3
print(resultado)
```

Características frequentes:

- Maior legibilidade.
- Mais abstrações.
- Menor dependência direta do processador.
- Bibliotecas prontas.
- Maior produtividade.
- Possibilidade de executar o mesmo código em diferentes sistemas, dependendo da implementação.

Exemplos:

- Python.
- Java.
- JavaScript.
- C#.
- Kotlin.
- Ruby.

### “Alto nível” não significa “melhor”

O nível indica principalmente a distância em relação ao hardware.

Uma linguagem de nível mais baixo pode ser apropriada para:

- Sistemas embarcados.
- Drivers.
- Sistemas operacionais.
- Aplicações com restrições severas de memória ou tempo.

Uma linguagem de alto nível pode ser apropriada para:

- Automação.
- Sistemas web.
- Ciência de dados.
- Inteligência artificial.
- Prototipação.
- Ensino de programação.

C é geralmente classificada como uma linguagem de nível intermediário ou relativamente baixo quando comparada a Python, pois oferece abstrações estruturadas, mas também acesso direto à memória por meio de ponteiros.

---

# 5. Tipagem

## 5.1 Tipagem estática

Em linguagens de tipagem estática, os tipos são verificados principalmente antes da execução.

Exemplo em Java:

```java
int idade = 16;
idade = "dezesseis"; // erro de tipo
```

A variável declarada como `int` não pode receber uma sequência de caracteres.

Exemplos frequentemente associados à tipagem estática:

- C.
- C++.
- Java.
- C#.
- Rust.

---

## 5.2 Tipagem dinâmica

Em linguagens de tipagem dinâmica, os tipos estão associados aos valores e são verificados durante a execução.

```python
valor = 10
valor = "dez"
```

Esse código é permitido em Python.

Exemplos:

- Python.
- JavaScript.
- Ruby.

Isso não significa que Python “não possui tipos”. Python possui tipos e aplica suas regras:

```python
resultado = 10 + "5"
```

Resultado:

```text
TypeError: unsupported operand type(s) for +: 'int' and 'str'
```

Python é normalmente descrito como uma linguagem de **tipagem dinâmica e forte**. A documentação oficial destaca sua sintaxe, tipagem dinâmica e natureza interpretada. Fonte: [The Python Tutorial](https://docs.python.org/3/tutorial/index.html).

---

## 5.3 Forte e fraca não são sinônimos de estática e dinâmica

São classificações diferentes:

- **Estática ou dinâmica:** quando os tipos são verificados e como as variáveis se relacionam com eles.
- **Forte ou fraca:** quanto a linguagem permite conversões implícitas entre valores de tipos diferentes.

Não existe uma única escala universalmente aceita para “força” da tipagem. Por isso, é melhor explicar o comportamento concreto da linguagem do que tentar montar uma classificação absoluta.

---

# 6. Paradigmas de programação

Um paradigma é uma maneira de organizar a solução de um problema.

## 6.1 Imperativo

Descreve uma sequência de comandos que alteram o estado do programa:

```python
saldo = 100
saldo = saldo + 50
saldo = saldo - 20
print(saldo)
```

---

## 6.2 Procedural

Organiza instruções em procedimentos ou funções:

```python
def calcular_area(largura, altura):
    return largura * altura
```

C é um exemplo clássico de linguagem procedural.

---

## 6.3 Orientado a objetos

Organiza o programa em objetos que possuem dados e comportamentos:

```python
class Aluno:
    def __init__(self, nome):
        self.nome = nome

    def apresentar(self):
        print("Olá, meu nome é", self.nome)
```

Java é fortemente associado à orientação a objetos. Python também oferece suporte ao paradigma.

---

## 6.4 Funcional

Prioriza funções, composição de operações e, em muitos estilos, a redução de alterações de estado:

```python
numeros = [1, 2, 3, 4]
dobrados = list(map(lambda n: n * 2, numeros))
```

Python é uma linguagem **multiparadigma**: permite combinar programação imperativa, procedural, orientada a objetos e elementos funcionais.

---

# 7. Compilação e interpretação

## 7.1 Linguagem compilada

Em uma explicação introdutória, um compilador traduz o programa antes de sua execução.

Fluxo simplificado:

```text
Código-fonte → compilador → código executável → processador
```

Exemplo típico em C:

```c
#include <stdio.h>

int main(void) {
    printf("Olá, mundo!\n");
    return 0;
}
```

Um compilador, como GCC ou Clang, pode transformar esse código em um executável nativo.

### Analogia: tradutor de livro

Imagine que um livro em inglês seja totalmente traduzido para português antes de ser entregue aos leitores.

- A tradução inicial leva algum tempo.
- Depois, o livro traduzido pode ser lido várias vezes.
- O leitor não precisa de um tradutor ao lado durante a leitura.

Essa é uma boa aproximação didática de um programa compilado.

---

## 7.2 Linguagem interpretada

Um interpretador participa diretamente da execução do programa.

Fluxo didático simplificado:

```text
Código-fonte → interpretador → execução
```

### Analogia: intérprete simultâneo

Em uma palestra, o intérprete ouve e traduz enquanto o palestrante fala.

- A tradução acontece durante o evento.
- O intérprete precisa estar presente.
- É fácil ajustar ou testar uma fala sem produzir um livro traduzido inteiro.

Essa é uma aproximação de uma linguagem interpretada.

---

## 7.3 A realidade é híbrida

A separação “compilada versus interpretada” não é absoluta. Muitas linguagens combinam etapas.

### C

Normalmente:

```text
C → compilador → código de máquina nativo
```

### Java

Normalmente:

```text
Java → compilador javac → bytecode .class → JVM
```

A JVM pode interpretar ou aplicar compilação JIT, transformando trechos em código de máquina durante a execução.

### JavaScript

Os motores modernos, como V8, SpiderMonkey e JavaScriptCore, combinam interpretação, bytecode, otimização e compilação JIT.

### Python no CPython

O fluxo simplificado é:

```text
arquivo .py
    ↓
compilação para bytecode
    ↓
máquina virtual do CPython
    ↓
execução
```

A documentação oficial afirma que o código-fonte Python é compilado para **bytecode**, uma representação interna do programa no CPython. Esse bytecode pode ser armazenado em arquivos `.pyc`, normalmente dentro de `__pycache__`. Depois, a máquina virtual do CPython executa as instruções intermediárias. Fontes: [Glossário do Python — bytecode](https://docs.python.org/3/glossary.html) e [`dis` — disassembler for Python bytecode](https://docs.python.org/3/library/dis.html).

Portanto, dizer apenas que “Python não é compilado” é impreciso. Uma formulação melhor é:

> Python é normalmente tratado como uma linguagem interpretada, mas a implementação CPython compila automaticamente o código-fonte para bytecode antes de executá-lo.

O bytecode é um detalhe da implementação CPython e pode mudar entre versões.

---

# 8. Comparação entre quatro linguagens

| Linguagem | Tipagem | Paradigmas comuns | Execução típica | Aplicações frequentes |
|---|---|---|---|---|
| C | Estática | Procedural | Compilada para código nativo | Sistemas operacionais, embarcados, bibliotecas |
| Java | Estática | Orientação a objetos, imperativo | Bytecode executado pela JVM | Sistemas corporativos, servidores, Android legado |
| JavaScript | Dinâmica | Multiparadigma | Motores com interpretação e JIT | Navegadores, servidores, aplicações web |
| Python | Dinâmica e forte | Multiparadigma | Bytecode executado pelo interpretador/VM | Ensino, automação, web, dados e IA |

---

# 9. Linha do tempo

## Linguagem de máquina — décadas de 1940 e 1950

Os primeiros computadores eram programados com instruções muito próximas do hardware. A programação exigia conhecimento detalhado da máquina.

## Assembly — anos 1940 e 1950

Códigos mnemônicos passaram a substituir parte das sequências numéricas. Mesmo assim, os programas continuavam dependentes da arquitetura.

## Fortran — 1957

Fortran significa **Formula Translation**. Foi desenvolvido por uma equipe da IBM liderada por John Backus e tornou-se uma das primeiras linguagens de alto nível amplamente utilizadas, especialmente em ciência e engenharia. Fontes: [History of programming languages — Wikipedia](https://en.wikipedia.org/wiki/History_of_programming_languages) e [Programming language theory — Wikipedia](https://en.wikipedia.org/wiki/Programming_language_theory).

## C — 1972

C foi desenvolvido por Dennis Ritchie nos Bell Labs, no contexto da criação do Unix. Combinou programação estruturada, eficiência e acesso relativamente próximo ao hardware.

O ano de 1972 é usado como marco de sua criação, embora seu desenvolvimento tenha ocorrido durante um período mais amplo, aproximadamente entre 1969 e 1973.

## Python — 1991

Guido van Rossum começou a trabalhar em Python no fim da década de 1980, no CWI, nos Países Baixos. A primeira versão pública apareceu em 1991.

Python foi criado como sucessor da linguagem ABC. O nome foi inspirado no grupo britânico de comédia *Monty Python*, e não diretamente na cobra. Fontes: [History and License — Python](https://docs.python.org/3/license.html) e [General Python FAQ](https://docs.python.org/3/faq/general.html).

### Linha do tempo resumida

```text
Máquina → Assembly → Fortran → C → Python
1940s      1950s       1957     1972   1991
```

A evolução não significa que as tecnologias anteriores desapareceram. Linguagem de máquina, assembly, Fortran e C ainda possuem aplicações atuais.

---

# 10. Curiosidades e números de 2025–2026

Rankings de linguagens medem coisas diferentes. Eles não devem ser interpretados como uma resposta universal para “qual é a melhor linguagem”.

## IEEE Spectrum 2025

No ranking padrão do **IEEE Spectrum de 2025**, Python ocupou a primeira posição. O ranking utiliza sinais e pesos voltados aos interesses de engenheiros e profissionais da área. JavaScript caiu da terceira para a sexta posição nessa edição. Fontes: [Top Programming Languages 2025](https://spectrum.ieee.org/top-programming-languages-2025) e [Metodologia do IEEE Spectrum](https://spectrum.ieee.org/top-programming-languages-methodology-2025).

## Stack Overflow Developer Survey 2025

A pesquisa de 2025 informou que a adoção de Python aumentou **7 pontos percentuais** em relação a 2024, associando esse crescimento à inteligência artificial, ciência de dados e desenvolvimento de back-end. Fonte: [Stack Overflow Developer Survey 2025](https://survey.stackoverflow.co/2025/).

## Stack Overflow Developer Survey 2026

Entre todos os respondentes da edição 2026:

- JavaScript: **62,0%**
- SQL: **58,4%**
- HTML/CSS: **58,2%**
- Python: **58,0%**
- Bash/Shell: **51,3%**
- TypeScript: **43,8%**
- Java: **27,6%**
- C#: **27,1%**
- C++: **24,3%**
- C: **21,8%**

Foram apresentados **14.099 respondentes** nesse recorte. Os resultados indicam tecnologias utilizadas no ano anterior, não velocidade, qualidade ou quantidade absoluta de empregos. Fonte: [Stack Overflow Survey 2026 — Languages](https://survey.stackoverflow.co/2026/technology/data/languages).

## TIOBE Index 2026

No índice TIOBE de novembro de 2026, Python aparecia na primeira posição, com **20,86%**; Java estava em terceiro, com **8,89%**, e JavaScript em sexto, com **2,42%**. Fonte: [TIOBE Index](https://www.tiobe.com/tiobe-index/).

O TIOBE mede sinais de popularidade associados principalmente a resultados e consultas em mecanismos de busca. Ele não representa diretamente número de programadores, qualidade da linguagem ou quantidade de linhas de código.

### Conclusão didática

Os três levantamentos concordam que Python possui enorme relevância, mas utilizam metodologias distintas:

- Stack Overflow: respostas de desenvolvedores.
- IEEE Spectrum: combinação ponderada de diferentes sinais.
- TIOBE: presença e buscas relacionadas às linguagens.

---

# 11. Editor de código e IDE

## Editor de código

Um editor é um programa voltado principalmente à criação e edição de arquivos de texto e código.

Recursos comuns:

- Destaque de sintaxe.
- Busca e substituição.
- Autocompletar.
- Formatação.
- Extensões.

Exemplos:

- Visual Studio Code.
- Sublime Text.
- Notepad++.
- Vim.

## IDE

IDE significa **Integrated Development Environment**, ou **Ambiente Integrado de Desenvolvimento**.

Uma IDE reúne, em uma mesma interface:

- Editor de código.
- Execução.
- Depurador.
- Gerenciamento de projetos.
- Terminal.
- Ferramentas de teste.
- Integração com controle de versão.
- Ferramentas específicas para uma linguagem.

Exemplos:

- Visual Studio.
- PyCharm.
- IntelliJ IDEA.
- Eclipse.

## E o VS Code?

A Microsoft define o VS Code como um **editor de código**. Entretanto, suas extensões, o terminal integrado, o depurador e as integrações permitem que ele funcione, na prática, como um ambiente de desenvolvimento bastante completo. Fonte: [Get to know Visual Studio Code](https://code.visualstudio.com/docs/getstarted/what-is-vscode).

Uma analogia útil:

- Editor simples: uma mesa com papel e caneta.
- IDE: uma oficina com mesa, ferramentas, instrumentos de medição e área de testes.
- VS Code: uma mesa modular à qual podemos acrescentar ferramentas por meio de extensões.

---

# 12. Instalação do Python 3 no Windows

> As telas e métodos de instalação podem mudar entre versões. O procedimento abaixo usa o instalador oficial tradicional, apropriado para laboratórios didáticos. A documentação atual também apresenta o Python Install Manager e a Microsoft Store. Consulte sempre [Python Releases for Windows](https://www.python.org/downloads/windows/) e [Using Python on Windows](https://docs.python.org/3/using/windows.html).

## Passo 1 — Baixar

1. Acesse [https://www.python.org/downloads/](https://www.python.org/downloads/).
2. Localize a versão estável do Python 3 para Windows.
3. Prefira o instalador de 64 bits em computadores Windows modernos.
4. Não baixe executáveis de sites desconhecidos.

## Passo 2 — Executar o instalador

1. Abra o arquivo baixado.
2. Na primeira tela, marque:

```text
Add python.exe to PATH
```

Em instaladores mais antigos, o texto pode aparecer como:

```text
Add Python 3.x to PATH
```

3. Clique em **Install Now**.
4. Aguarde a conclusão.
5. Se a opção aparecer, selecione **Disable path length limit**, especialmente em uma máquina pessoal ou de laboratório autorizado.

## Passo 3 — Abrir um terminal novo

O terminal que estava aberto antes da instalação pode não receber a atualização do `PATH`.

Abra:

- PowerShell;
- Prompt de Comando;
- ou um novo terminal no VS Code.

## Passo 4 — Verificar

Execute:

```powershell
python --version
```

Se necessário, tente:

```powershell
py --version
```

A saída deve indicar uma versão do Python 3:

```text
Python 3.x.x
```

Também é possível testar:

```powershell
python
```

O prompt interativo deverá mostrar:

```text
>>>
```

Digite:

```python
print("Python instalado com sucesso!")
```

Para sair:

```python
exit()
```

---

# 13. Instalação do Visual Studio Code

## Passo 1 — Baixar

1. Acesse [https://code.visualstudio.com/](https://code.visualstudio.com/).
2. Baixe a versão para Windows.
3. Execute o instalador.

## Passo 2 — Opções recomendadas

Durante a instalação, é útil selecionar:

- Adicionar ao `PATH`.
- Adicionar “Open with Code” ao menu de contexto.
- Registrar o VS Code como editor para tipos de arquivo compatíveis.
- Criar ícone na área de trabalho, se desejado.

## Passo 3 — Instalar a extensão Python

O VS Code não inclui o interpretador Python. A extensão também não substitui a instalação do Python. Fonte: [Get to know Visual Studio Code](https://code.visualstudio.com/docs/getstarted/what-is-vscode).

1. Abra o VS Code.
2. Clique no ícone **Extensions** na barra lateral.
3. Atalho:

```text
Ctrl + Shift + X
```

4. Pesquise por:

```text
Python
```

5. Instale a extensão **Python**, publicada pela Microsoft.
6. Se solicitado, instale também o suporte recomendado, como o **Pylance**.

A documentação oficial descreve a instalação e seleção do interpretador em [Python in Visual Studio Code](https://code.visualstudio.com/docs/languages/python).

---

# 14. Criando o primeiro programa

## Passo 1 — Criar uma pasta

Crie uma pasta chamada:

```text
aula02-python
```

## Passo 2 — Abrir a pasta no VS Code

Use:

```text
File → Open Folder
```

Abrir a pasta, e não apenas um arquivo isolado, facilita o uso do Explorador e do terminal.

## Passo 3 — Criar o arquivo

No Explorador, crie:

```text
primeiro_programa.py
```

A extensão `.py` identifica um arquivo de código Python.

## Passo 4 — Escrever

```python
print("Olá, mundo!")
print("Meu primeiro programa em Python.")
```

Salve com:

```text
Ctrl + S
```

## Passo 5 — Selecionar o interpretador

1. Pressione `Ctrl + Shift + P`.
2. Digite:

```text
Python: Select Interpreter
```

3. Selecione a instalação correta do Python 3.

## Passo 6 — Executar

### Pelo botão de execução

Clique no botão triangular **Run Python File** no canto superior direito.

### Pelo menu de contexto

Clique com o botão direito no editor e escolha:

```text
Run Python → Run Python File in Terminal
```

### Pelo terminal

Abra o terminal com:

```text
Ctrl + `
```

Execute:

```powershell
python primeiro_programa.py
```

Ou, se a instalação utiliza o iniciador do Windows:

```powershell
py primeiro_programa.py
```

A documentação oficial confirma que o botão de execução abre o terminal, ativa o interpretador selecionado e executa o arquivo. Fonte: [Getting Started with Python in VS Code](https://code.visualstudio.com/docs/python/python-tutorial).

---

# 15. Interfaces e recursos do VS Code

## 15.1 Explorador

Mostra pastas e arquivos do projeto.

Utilidades:

- Criar arquivos.
- Criar pastas.
- Renomear.
- Navegar pelo projeto.
- Abrir o terminal na pasta selecionada.

---

## 15.2 Editor

Área central onde o código é escrito.

Recursos:

- Destaque de sintaxe.
- Numeração de linhas.
- Abas.
- Busca.
- Autocompletar.
- Exibição de erros e avisos.

---

## 15.3 Barra de atividades

Normalmente aparece na lateral esquerda e reúne:

- Explorador.
- Pesquisa.
- Controle de código-fonte.
- Execução e depuração.
- Extensões.

---

## 15.4 Terminal integrado

Executa comandos sem sair do VS Code.

Abra com:

```text
Ctrl + `
```

Exemplos:

```powershell
python --version
python primeiro_programa.py
dir
```

O terminal inicia normalmente no contexto da pasta aberta no Explorador. Fonte: [Terminal Basics — VS Code](https://code.visualstudio.com/docs/terminal/basics).

---

## 15.5 Depurador

O depurador permite acompanhar o programa passo a passo.

Recursos principais:

- **Breakpoint:** pausa a execução em uma linha.
- **Step Over:** executa a linha atual.
- **Step Into:** entra em uma função.
- **Step Out:** sai da função atual.
- **Continue:** continua até a próxima pausa.
- **Variables:** mostra os valores das variáveis.
- **Watch:** acompanha expressões escolhidas.
- **Call Stack:** mostra a sequência de chamadas.

Exemplo:

```python
preco = 20
quantidade = 3
total = preco * quantidade
print(total)
```

Coloque um breakpoint em `total = preco * quantidade` e inicie a depuração com `F5`.

O depurador não serve apenas para “consertar erros”. Ele também ajuda a entender como o programa funciona. Fonte: [Quick Start Guide for Python in VS Code](https://code.visualstudio.com/docs/python/python-quick-start).

---

## 15.6 Extensões

Extensões acrescentam recursos ao VS Code.

Para esta aula:

- Python — Microsoft.
- Pylance — suporte de linguagem e análise.
- IntelliCode — sugestões assistidas, quando disponível ou adotado pela instituição.

Instale somente extensões de fontes confiáveis. Muitas extensões recebem acesso aos arquivos e ao ambiente de desenvolvimento.

---

## 15.7 IntelliSense e IntelliCode

Os nomes são parecidos, mas não significam exatamente a mesma coisa.

### IntelliSense

Conjunto de recursos como:

- Autocompletar.
- Informações de parâmetros.
- Documentação em linha.
- Sugestões de métodos.
- Análise baseada no contexto do código.

Exemplo:

```python
mensagem = "senai"
mensagem.
```

Depois do ponto, o editor pode sugerir:

```text
upper
lower
replace
strip
```

A documentação do editor explica que o IntelliSense usa informações do código para apresentar complementos, parâmetros e documentação. Fonte: [Core editor features](https://code.visualstudio.com/docs/editing/getting-started/overview).

### IntelliCode

IntelliCode é o nome usado pela Microsoft para recursos de sugestões assistidas por inteligência artificial e priorização de completamentos. Sua forma de distribuição e integração pode mudar conforme as versões do VS Code e a evolução dos recursos de IA da Microsoft.

Para uma aula introdutória, o ponto essencial é:

> Sugestões automáticas podem acelerar a escrita, mas o estudante deve ler, compreender e testar o código antes de aceitá-las.

---

# 16. Erros comuns e soluções

## Erro 1 — `'python' não é reconhecido`

Mensagem típica:

```text
'python' não é reconhecido como um comando interno ou externo
```

### Causas prováveis

- Python não foi instalado.
- O Python não foi adicionado ao `PATH`.
- O terminal estava aberto antes da instalação.
- A instalação oferece apenas o comando `py`.
- O Windows está redirecionando `python` para a Microsoft Store.

### Soluções

1. Feche e abra o terminal.
2. Teste:

```powershell
py --version
```

3. Verifique o Python instalado:

```powershell
py -0p
```

4. Reexecute o instalador do Python e escolha **Modify**.
5. Ative a opção de adicionar Python às variáveis de ambiente.
6. Use **Python: Select Interpreter** no VS Code.
7. Se necessário, reinstale pelo instalador oficial.

---

## Erro 2 — O comando abre a Microsoft Store

O Windows pode possuir **aliases de execução de aplicativo** para `python.exe` e `python3.exe`.

### Solução

1. Abra as Configurações do Windows.
2. Pesquise por:

```text
Aliases de execução de aplicativo
```

3. Localize os aliases relacionados a `python.exe` e `python3.exe`.
4. Desative os aliases da Microsoft Store caso esteja usando a instalação oficial do python.org.
5. Abra um novo terminal.
6. Teste:

```powershell
python --version
```

Alternativamente, instale Python pela Store ou utilize:

```powershell
py
```

Não misture várias instalações sem compreender qual delas está selecionada.

---

## Erro 3 — VS Code informa que não encontrou o interpretador

### Soluções

1. Confirme no PowerShell:

```powershell
python --version
```

ou:

```powershell
py --version
```

2. No VS Code, pressione `Ctrl + Shift + P`.
3. Execute:

```text
Python: Select Interpreter
```

4. Escolha a versão instalada.
5. Reinicie o VS Code se a instalação ocorreu enquanto ele estava aberto.

---

## Erro 4 — O botão Run não aparece

### Verificações

- O arquivo termina em `.py`?
- A extensão Python da Microsoft está instalada?
- O arquivo foi salvo?
- O VS Code reconhece o tipo do arquivo como Python?
- Um interpretador foi selecionado?

---

## Erro 5 — O programa executa uma versão diferente

Verifique:

```powershell
where.exe python
```

```powershell
py -0p
```

Esses comandos ajudam a localizar instalações existentes.

No VS Code, observe o interpretador selecionado na barra de status.

---

## Erro 6 — O programa fecha imediatamente

Isso ocorre frequentemente quando o estudante abre o arquivo `.py` com duplo clique.

Execute o arquivo pelo terminal:

```powershell
python primeiro_programa.py
```

Assim, a saída permanecerá visível.

---

## Erro 7 — `SyntaxError` ou `IndentationError`

Verifique:

- Parênteses.
- Aspas.
- Dois-pontos após `if`, `for`, `while` e `def`.
- Indentação.
- Nome do arquivo.
- Se o código foi copiado com caracteres estranhos.

---

# 17. Atividades práticas

## Atividade 1 — Tradutores de código

**Objetivo:** comparar níveis de abstração e formas de execução.

Em grupos, organize os itens:

- C.
- Java.
- JavaScript.
- Python.
- Assembly.
- Linguagem de máquina.

Para cada item, identifique:

1. Se é de baixo ou alto nível.
2. Tipo de tipagem predominante.
3. Paradigmas frequentes.
4. Forma típica de execução.
5. Uma aplicação prática.

### Produto esperado

Uma tabela comparativa e uma explicação oral de dois minutos.

---

## Atividade 2 — Instalação e diagnóstico

**Objetivo:** preparar o ambiente e praticar diagnóstico.

1. Instale ou verifique o Python 3.
2. Execute:

```powershell
python --version
```

3. Se não funcionar, tente:

```powershell
py --version
```

4. Execute:

```powershell
where.exe python
```

5. Instale o VS Code e a extensão Python.
6. Selecione o interpretador.
7. Registre:

- Versão instalada.
- Comando que funcionou.
- Caminho encontrado.
- Problema observado, se houver.
- Solução aplicada.

### Critério de sucesso

O estudante deve explicar por que o interpretador Python e a extensão do VS Code são componentes diferentes.

---

## Atividade 3 — Primeiro programa e depuração

Crie `ficha_aluno.py`:

```python
nome = input("Digite seu nome: ")
idade = int(input("Digite sua idade: "))
curso = "Lógica de Programação com Python"

print("\n--- Ficha do aluno ---")
print("Nome:", nome)
print("Idade:", idade)
print("Curso:", curso)
print("Idade no próximo ano:", idade + 1)
```

Em seguida:

1. Execute pelo botão **Run Python File**.
2. Execute pelo terminal.
3. Coloque um breakpoint na linha:

```python
print("Idade no próximo ano:", idade + 1)
```

4. Inicie a depuração.
5. Observe os valores de `nome`, `idade` e `curso`.
6. Altere propositalmente `int` para `intr` e registre o erro.
7. Corrija o programa.

### Desafio

Acrescente:

```python
cidade = input("Digite sua cidade: ")
```

e mostre uma frase completa usando uma *f-string*:

```python
print(f"{nome} tem {idade} anos e mora em {cidade}.")
```

---

# 18. Quiz — 15 questões de múltipla escolha

## 1. O que é sintaxe?

A. A velocidade de execução do programa.  
B. O conjunto de regras de escrita de uma linguagem.  
C. O significado produzido pelo programa.  
D. O processo de instalar uma IDE.

## 2. Um código pode ter sintaxe correta e lógica incorreta?

A. Não.  
B. Somente em C.  
C. Sim.  
D. Somente quando não há variáveis.

## 3. O que é abstração?

A. Remover todo o código de um programa.  
B. Expor todos os detalhes do hardware.  
C. Representar um problema destacando o essencial e ocultando detalhes.  
D. Transformar texto em imagem.

## 4. Qual alternativa contém uma linguagem de baixo nível?

A. Assembly.  
B. Python.  
C. JavaScript.  
D. SQL.

## 5. Python utiliza principalmente qual tipo de tipagem?

A. Estática e sem tipos.  
B. Dinâmica.  
C. Exclusivamente binária.  
D. Somente textual.

## 6. Qual afirmação sobre Python é correta?

A. Python não possui tipos.  
B. Python aceita qualquer operação entre quaisquer tipos.  
C. Os tipos são associados aos valores e verificados durante a execução.  
D. Toda variável precisa ser declarada com `int`, `float` ou `str`.

## 7. Qual linguagem é tradicionalmente compilada para código de máquina nativo?

A. HTML.  
B. CSS.  
C. C.  
D. Markdown.

## 8. O que o compilador Java normalmente produz?

A. Somente imagens.  
B. Bytecode para a JVM.  
C. Arquivos Python.  
D. Código HTML.

## 9. O que acontece normalmente no CPython?

A. O código é sempre enviado para a internet.  
B. O código-fonte é compilado para bytecode e executado pela máquina virtual.  
C. O arquivo `.py` torna-se obrigatoriamente um `.exe`.  
D. O processador executa diretamente os caracteres do arquivo.

## 10. Qual linguagem surgiu em 1957?

A. Python.  
B. Java.  
C. Fortran.  
D. JavaScript.

## 11. Qual sequência cronológica está correta?

A. Python → C → Fortran.  
B. C → Fortran → linguagem de máquina.  
C. Fortran → C → Python.  
D. JavaScript → Fortran → Assembly.

## 12. Qual é a principal diferença entre editor e IDE?

A. Editores nunca trabalham com texto.  
B. Uma IDE integra edição, execução, depuração e outras ferramentas.  
C. Uma IDE não pode executar programas.  
D. Editores são usados apenas para imagens.

## 13. O que faz a opção “Add Python to PATH”?

A. Instala automaticamente o VS Code.  
B. Permite localizar o executável do Python a partir do terminal.  
C. Converte Python em Java.  
D. Cria um programa chamado `PATH.py`.

## 14. Qual comando verifica a versão do Python?

A. `python --version`  
B. `python --delete`  
C. `print version python`  
D. `install python now`

## 15. Para que serve um breakpoint?

A. Apagar definitivamente uma linha.  
B. Pausar a execução em um ponto escolhido para inspecionar o programa.  
C. Desinstalar uma extensão.  
D. Fechar o terminal.

---

# 19. Gabarito comentado

1. **B.** Sintaxe é o conjunto de regras que determina como o código deve ser escrito.

2. **C.** Um programa pode ser aceito pelo interpretador e produzir um resultado incorreto, como somar largura e altura ao tentar calcular uma área.

3. **C.** A abstração reduz a quantidade de detalhes que precisamos considerar ao mesmo tempo.

4. **A.** Assembly representa instruções muito próximas da arquitetura do processador.

5. **B.** Python utiliza tipagem dinâmica. Os valores possuem tipos, mas a variável não precisa ser declarada previamente com um tipo fixo.

6. **C.** Python possui tipos e verifica operações durante a execução. Uma operação incompatível pode causar `TypeError`.

7. **C.** Programas em C são tradicionalmente compilados para código nativo da plataforma.

8. **B.** O compilador `javac` produz bytecode, normalmente armazenado em arquivos `.class`, para execução pela JVM.

9. **B.** O CPython compila o código para bytecode e o executa em sua máquina virtual.

10. **C.** Fortran tornou-se disponível em 1957 e foi uma das primeiras linguagens de alto nível amplamente utilizadas.

11. **C.** Fortran tem como marco 1957, C 1972 e Python 1991.

12. **B.** Uma IDE integra várias ferramentas do ciclo de desenvolvimento. Um editor pode adquirir recursos semelhantes por extensões.

13. **B.** O `PATH` informa ao sistema em quais diretórios procurar programas executáveis.

14. **A.** `python --version` mostra a versão associada ao comando `python`. No Windows, `py --version` também pode ser utilizado.

15. **B.** O breakpoint pausa o programa antes ou durante a execução de uma linha, permitindo observar variáveis e fluxo.

---

# 20. Síntese da aula

- Linguagens de programação permitem representar algoritmos em uma forma executável.
- Sintaxe trata da escrita; semântica, do significado.
- Abstração ajuda a controlar a complexidade.
- Linguagens de baixo nível estão mais próximas do hardware.
- Linguagens de alto nível oferecem estruturas mais expressivas.
- Tipagem dinâmica não significa ausência de tipos.
- Python é multiparadigma.
- “Compilada” e “interpretada” são simplificações de implementações reais.
- O CPython compila o código-fonte para bytecode antes da execução.
- Fortran, C e Python representam marcos importantes em 1957, 1972 e 1991.
- O VS Code é um editor extensível que pode funcionar como um ambiente completo.
- O interpretador Python deve ser instalado separadamente da extensão.
- O terminal e o depurador são ferramentas fundamentais, não recursos exclusivamente avançados.

---

# 21. Referências e URLs consultadas

## Python e CPython

- Python Downloads: <https://www.python.org/downloads/>
- Python Releases for Windows: <https://www.python.org/downloads/windows/>
- Using Python on Windows: <https://docs.python.org/3/using/windows.html>
- The Python Tutorial: <https://docs.python.org/3/tutorial/index.html>
- Python Glossary: <https://docs.python.org/3/glossary.html>
- `dis` — Python bytecode: <https://docs.python.org/3/library/dis.html>
- Errors and Exceptions: <https://docs.python.org/3/tutorial/errors.html>
- History and License: <https://docs.python.org/3/license.html>
- General Python FAQ: <https://docs.python.org/3/faq/general.html>

## Visual Studio Code

- Página principal: <https://code.visualstudio.com/>
- Documentação geral: <https://code.visualstudio.com/docs>
- What is Visual Studio Code?: <https://code.visualstudio.com/docs/getstarted/what-is-vscode>
- Python in Visual Studio Code: <https://code.visualstudio.com/docs/languages/python>
- Getting Started with Python: <https://code.visualstudio.com/docs/python/python-tutorial>
- Running Python Code: <https://code.visualstudio.com/docs/python/run>
- Python Quick Start: <https://code.visualstudio.com/docs/python/python-quick-start>
- Terminal Basics: <https://code.visualstudio.com/docs/terminal/basics>
- Core Editor Features: <https://code.visualstudio.com/docs/editing/getting-started/overview>
- Atalhos do VS Code para Windows: <https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf>

## História e fundamentos

- Programming language — Wikipedia: <https://en.wikipedia.org/wiki/Programming_language>
- History of programming languages — Wikipedia: <https://en.wikipedia.org/wiki/History_of_programming_languages>
- Timeline of programming languages — Wikipedia: <https://en.wikipedia.org/wiki/Timeline_of_programming_languages>
- Computer programming — Wikipedia: <https://en.wikipedia.org/wiki/Computer_programming>
- Python — Wikipedia: <https://en.wikipedia.org/wiki/Python_%28programming_language%29>
- Introduction to Compilers and Language Design: <https://dthain.github.io/books/compiler/>

## Rankings e pesquisas

- TIOBE Index: <https://www.tiobe.com/tiobe-index/>
- IEEE Spectrum — Top Programming Languages 2025: <https://spectrum.ieee.org/top-programming-languages-2025>
- IEEE Spectrum — Metodologia 2025: <https://spectrum.ieee.org/top-programming-languages-methodology-2025>
- Stack Overflow Developer Survey 2025: <https://survey.stackoverflow.co/2025/>
- Stack Overflow Survey 2025 — Technology: <https://survey.stackoverflow.co/2025/technology>
- Stack Overflow Survey 2026 — Technology: <https://survey.stackoverflow.co/2026/technology>
- Stack Overflow Survey 2026 — Languages: <https://survey.stackoverflow.co/2026/technology/data/languages>

## Livros introdutórios

- Allen B. Downey, *Think Python*, 3ª edição: <https://allendowney.github.io/ThinkPython/>
- Página de *Think Python*: <https://www.allendowney.com/wp/books/think-python-2e/>
- Eric Matthes, *Python Crash Course*, 3ª edição: <https://nostarch.com/python-crash-course-3rd-edition>
- Sedgewick, Wayne e Dondero, *Introduction to Programming in Python*: <https://introcs.cs.princeton.edu/python/home/>
- Clayton Cafiero, *An Introduction to Programming and Computer Science with Python*: <https://www.uvm.edu/~cbcafier/textbook/>