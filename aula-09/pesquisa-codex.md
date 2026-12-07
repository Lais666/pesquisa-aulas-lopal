# Aula 09 — Git local: versionando meu código

## Objetivos da aula

Ao final desta aula, você deverá ser capaz de:

- explicar o que é versionamento de código e por que ele é útil;
- diferenciar o diretório de trabalho, a área de preparação e o repositório;
- compreender o papel de um commit;
- consultar o estado atual e o histórico de um projeto;
- relacionar os principais comandos do Git aos botões do painel GitHub da IDE DEV CODE;
- escrever boas mensagens de commit;
- configurar um arquivo `.gitignore`;
- criar uma sequência de commits que registre a evolução de um programa Python.

> Nesta aula, todo o trabalho será **local**, dentro do computador. Sincronização, envio e recebimento de projetos serão assuntos da Aula 10.

---

## 1. O problema do arquivo `trabalho_final_v2_agora_vai.py`

Imagine que você esteja desenvolvendo um trabalho e queira guardar versões anteriores. Sem uma ferramenta de versionamento, talvez a pasta termine assim:

```text
trabalho.py
trabalho_final.py
trabalho_final_v2.py
trabalho_final_v2_corrigido.py
trabalho_final_v2_agora_vai.py
trabalho_final_v2_agora_vai_definitivo.py
```

Esse método parece funcionar no início, mas logo surgem dúvidas:

- Qual arquivo contém a versão mais recente?
- O que mudou entre duas versões?
- Qual versão ainda funcionava?
- Por que determinada alteração foi feita?
- É possível recuperar um código apagado?
- Quem realizou cada alteração?

O Git resolve esse problema registrando a evolução do projeto de forma organizada.

Em vez de criar várias cópias com nomes diferentes, mantemos os arquivos normalmente e criamos **pontos registrados no histórico**. Cada ponto representa o estado do projeto naquele momento.

---

## 2. O que é versionamento?

**Versionamento** é o processo de registrar e organizar as alterações realizadas em arquivos ao longo do tempo.

Um sistema de controle de versão permite:

- acompanhar a evolução de um projeto;
- identificar o que foi alterado;
- registrar por que uma alteração foi feita;
- consultar versões anteriores;
- recuperar código que funcionava antes;
- experimentar mudanças com mais segurança;
- manter um histórico organizado.

### Analogia: checkpoints de um jogo

Pense em um jogo com checkpoints:

1. você avança até um ponto importante;
2. salva o progresso;
3. continua jogando;
4. se algo der errado, pode consultar ou recuperar um estado anterior.

No Git, cada **commit** funciona como um checkpoint do projeto.

Entretanto, o Git não salva automaticamente a cada tecla pressionada. O programador decide:

- quais alterações farão parte do checkpoint;
- quando o checkpoint será criado;
- qual mensagem explicará o que foi feito.

---

## 3. Breve história do controle de versão

O Git não foi o primeiro sistema de controle de versão.

### CVS

O **CVS**, sigla de *Concurrent Versions System*, começou a ser desenvolvido na década de 1980. Ele permitia que diferentes versões de arquivos fossem armazenadas e acompanhadas.

Foi importante para sua época, mas apresentava limitações, principalmente no tratamento de algumas operações e na organização de mudanças maiores.

### SVN

O **SVN**, também chamado de **Subversion**, surgiu posteriormente como uma alternativa ao CVS. Seu objetivo era corrigir diversas limitações do sistema anterior.

O SVN tornou-se muito utilizado em empresas e equipes de desenvolvimento. Seu modelo tradicional depende de um repositório central.

### Git

O **Git** foi criado por **Linus Torvalds em 2005**, inicialmente para auxiliar no desenvolvimento do kernel Linux.

Entre seus objetivos estavam:

- velocidade;
- segurança dos dados;
- eficiência em projetos grandes;
- histórico completo;
- trabalho distribuído.

Atualmente, o Git é uma das ferramentas de controle de versão mais utilizadas no desenvolvimento de software.

Nesta aula, porém, estudaremos apenas o **versionamento local**.

---

## 4. Git e os estados do projeto

Para compreender o Git, é útil imaginar três espaços:

```text
Diretório de trabalho → Área de preparação → Repositório local
    alterações             selecionadas          commits
```

### 4.1 Repositório

Um **repositório** é um projeto acompanhado pelo Git.

Quando o Git é iniciado em uma pasta, ele cria internamente uma estrutura chamada `.git`. Nela ficam armazenados:

- o histórico de commits;
- as informações de configuração;
- os registros necessários para acompanhar os arquivos;
- os dados das versões anteriores.

> A pasta `.git` é essencial para o repositório. Não é necessário alterá-la manualmente.

### 4.2 Working directory

O **working directory**, ou **diretório de trabalho**, é a pasta em que você edita os arquivos normalmente.

É onde você:

- cria arquivos;
- escreve o código;
- corrige erros;
- adiciona funcionalidades;
- remove ou renomeia itens.

Uma alteração feita no diretório de trabalho ainda não se torna automaticamente um commit.

### 4.3 Staging area

A **staging area**, ou **área de preparação**, é o espaço em que selecionamos as alterações que deverão entrar no próximo commit.

Ela funciona como uma bandeja:

1. você modifica vários arquivos;
2. escolhe quais mudanças colocar na bandeja;
3. cria um commit somente com o conteúdo preparado.

No painel do DEV CODE, essa seleção aparece na aba **Alterações**.

### 4.4 Commit

Um **commit** é um registro de uma etapa do projeto.

Ele contém:

- as alterações selecionadas;
- a data e a hora;
- a identificação do autor;
- uma mensagem que descreve a mudança;
- uma referência ao commit anterior.

Exemplos de etapas que podem virar commits:

```text
Cria cálculo da média
Adiciona validação das notas
Exibe situação final do aluno
```

Um commit deve representar uma mudança coerente. Não é recomendável juntar várias tarefas sem relação em um único registro.

### 4.5 Histórico

O **histórico** é a sequência de commits do projeto.

Exemplo:

```text
Commit 1 — Cria entrada do nome do aluno
Commit 2 — Adiciona cálculo da média
Commit 3 — Exibe resultado de aprovação
```

Esse histórico permite compreender como o programa evoluiu.

---

## 5. Analogia da fotografia

Imagine que o projeto seja uma mesa de trabalho.

- O **diretório de trabalho** é a mesa, onde os objetos estão sendo movimentados.
- A **área de preparação** é o espaço em que você organiza o que aparecerá na fotografia.
- O **commit** é a fotografia tirada.
- O **histórico** é o álbum que reúne todas as fotografias.
- A **mensagem do commit** é a legenda que explica cada foto.

Se você não colocar uma alteração na área de preparação, ela não aparecerá no próximo commit.

---

## 6. Configuração da identidade

Antes de registrar commits, o Git precisa saber quem é o autor.

Os comandos usados para configurar essa identidade são:

```bash
git config --global user.name "Nome do Aluno"
git config --global user.email "aluno@exemplo.com"
```

### `user.name`

Define o nome que aparecerá como autor dos commits:

```bash
git config --global user.name "Ana Souza"
```

### `user.email`

Define o endereço de e-mail associado ao autor:

```bash
git config --global user.email "ana.souza@exemplo.com"
```

A opção `--global` indica que a configuração será usada como padrão nos repositórios daquele usuário e computador.

Para consultar os valores configurados:

```bash
git config --global user.name
git config --global user.email
```

> Na IDE DEV CODE, essa identidade pode já estar configurada. Mesmo assim, é importante compreender sua finalidade: todo commit precisa identificar seu autor.

---

## 7. Principais comandos como conceitos

O terminal da IDE DEV CODE utilizado pela turma bloqueia a execução do Git. Por isso, os comandos apresentados nesta seção serão estudados como **conceitos**.

Na atividade prática, as ações equivalentes serão realizadas pelo painel GitHub da IDE.

### 7.1 `git init`

```bash
git init
```

Inicia um repositório Git na pasta atual.

Conceitualmente, esse comando diz:

> “A partir de agora, quero que o Git acompanhe este projeto.”

Após a inicialização, o projeto passa a ter um repositório local.

### 7.2 `git status`

```bash
git status
```

Mostra a situação atual do projeto.

Ele ajuda a responder:

- Quais arquivos foram modificados?
- Quais arquivos ainda não são acompanhados?
- Quais alterações estão preparadas?
- Há algo pronto para ser registrado?

É como perguntar ao Git:

> “O que mudou desde o último commit?”

### 7.3 `git add`

Para preparar um arquivo específico:

```bash
git add programa.py
```

Para preparar todas as alterações adequadas da pasta atual:

```bash
git add .
```

O comando não cria um commit. Ele apenas coloca as alterações selecionadas na **staging area**.

### 7.4 `git commit -m`

```bash
git commit -m "Adiciona cálculo da média"
```

Cria um commit com as alterações preparadas.

A opção `-m` permite informar a mensagem diretamente.

O commit é o checkpoint. A mensagem explica o que esse checkpoint representa.

### 7.5 `git log`

```bash
git log
```

Exibe o histórico de commits.

Entre as informações apresentadas estão:

- identificador do commit;
- autor;
- data;
- mensagem.

Uma forma resumida seria:

```bash
git log --oneline
```

Exemplo conceitual de resultado:

```text
8c2f1a4 Exibe situação final do aluno
75d904b Adiciona cálculo da média
3a18c20 Cria programa inicial
```

Cada conjunto de caracteres à esquerda é uma forma abreviada de identificar um commit.

---

## 8. Fluxo básico do Git local

O fluxo pode ser resumido assim:

```text
1. Iniciar o repositório
2. Criar ou modificar arquivos
3. Verificar as alterações
4. Selecionar o que fará parte do próximo commit
5. Escrever uma mensagem
6. Criar o commit
7. Consultar o histórico
8. Repetir o processo
```

No terminal, a sequência conceitual seria:

```bash
git init
git status
git add programa.py
git commit -m "Cria programa inicial"
git log
```

Depois de uma nova alteração:

```bash
git status
git add programa.py
git commit -m "Adiciona cálculo da média"
git log
```

---

## 9. Git no painel da IDE DEV CODE

Como o terminal do DEV CODE bloqueia os comandos Git, a prática será realizada pelo **painel GitHub** da IDE.

Apesar do nome do painel, nesta aula ele será usado somente para operações **locais**.

### Mapeamento entre comandos e interface

| Conceito ou comando | Ação equivalente no DEV CODE |
|---|---|
| `git config user.name` e `git config user.email` | Identidade configurada pela IDE ou solicitada no primeiro commit |
| `git init` | Inicializar ou ativar o controle de versão para a pasta |
| `git status` | Abrir a aba **Alterações** e observar os arquivos modificados |
| `git add arquivo.py` | Selecionar ou preparar o arquivo na aba **Alterações** |
| `git add .` | Preparar todas as alterações exibidas |
| `git commit -m "mensagem"` | Abrir a aba **Commit**, escrever a mensagem e confirmar |
| `git log` | Abrir a aba **Histórico** |

Os nomes exatos dos botões podem variar um pouco conforme a versão da IDE, mas o fluxo conceitual permanece o mesmo.

### 9.1 Aba Alterações

A aba **Alterações** corresponde principalmente às ideias de:

```bash
git status
git add
```

Nela, o aluno pode:

- identificar arquivos novos;
- identificar arquivos modificados;
- visualizar diferenças;
- selecionar quais mudanças entrarão no próximo commit;
- preparar todas as alterações quando apropriado.

Antes de confirmar um commit, verifique se apenas as mudanças desejadas estão selecionadas.

### 9.2 Aba Commit

A aba **Commit** corresponde à ação:

```bash
git commit -m "Mensagem do commit"
```

Nela, o aluno:

1. confere as alterações selecionadas;
2. escreve uma mensagem clara;
3. confirma o commit.

Exemplo de mensagem:

```text
Adiciona cálculo da média
```

### 9.3 Aba Histórico

A aba **Histórico** corresponde ao comando:

```bash
git log
```

Ela permite consultar:

- a ordem dos commits;
- as mensagens;
- os autores;
- as datas;
- as alterações registradas em cada etapa.

### Fluxo prático no DEV CODE

```text
Editar o código
       ↓
Abrir Alterações
       ↓
Conferir e selecionar os arquivos
       ↓
Abrir Commit
       ↓
Escrever uma boa mensagem
       ↓
Confirmar o commit
       ↓
Abrir Histórico
       ↓
Verificar se o registro foi criado
```

---

## 10. Como escrever boas mensagens de commit

Uma boa mensagem deve explicar de forma curta e específica o que mudou.

### Boas mensagens

```text
Cria programa de cálculo da média
Adiciona entrada das duas notas
Exibe mensagem de aprovação
Corrige cálculo do desconto
Valida opção informada pelo usuário
```

Essas mensagens ajudam a compreender o histórico sem precisar abrir todos os arquivos.

### Mensagens ruins

```text
mudanças
alteração
teste
coisas
agora vai
final
commit
asdf
```

Essas mensagens não explicam o que foi feito.

### Recomendações

- Use uma frase curta.
- Descreva uma ação.
- Seja específico.
- Registre uma mudança coerente por commit.
- Evite mensagens genéricas.
- Não use o nome do arquivo como única explicação.
- Revise as alterações antes de confirmar.

Uma estrutura útil é:

```text
Verbo + objetivo da alteração
```

Exemplos:

```text
Adiciona validação da idade
Corrige cálculo da média
Remove mensagem duplicada
Cria menu principal
```

### Um commit por etapa lógica

Considere estas mudanças:

- criar o cálculo da média;
- alterar todas as mensagens do programa;
- adicionar uma nova opção no menu;
- corrigir o nome de uma variável.

Se todas forem registradas juntas, o histórico ficará difícil de interpretar. Quando possível, faça commits separados por finalidade.

---

## 11. O arquivo `.gitignore`

Nem todo arquivo presente na pasta do projeto deve ser acompanhado pelo Git.

O arquivo `.gitignore` contém padrões que indicam quais arquivos ou pastas devem ser ignorados.

Exemplo:

```gitignore
.venv/
__pycache__/
*.pyc
```

### `.venv/`

Em projetos Python, `.venv` costuma ser a pasta de um ambiente virtual.

Ela pode conter muitos arquivos instalados automaticamente. Esses arquivos:

- não fazem parte do código escrito pelo aluno;
- ocupam espaço;
- podem variar entre computadores;
- podem ser recriados quando necessário.

Por isso, normalmente a pasta é ignorada:

```gitignore
.venv/
```

### `__pycache__/`

O Python pode criar automaticamente pastas chamadas `__pycache__` para armazenar arquivos auxiliares.

Esses itens também não precisam fazer parte do histórico:

```gitignore
__pycache__/
```

### Arquivos `.pyc`

Arquivos terminados em `.pyc` são gerados pelo Python e podem ser ignorados:

```gitignore
*.pyc
```

### Exemplo completo para a aula

```gitignore
.venv/
__pycache__/
*.pyc
```

> O `.gitignore` não serve para esconder código importante. Ele deve ignorar arquivos gerados, temporários ou desnecessários ao histórico.

### Atenção

Se um arquivo já foi incluído em um commit, apenas adicioná-lo ao `.gitignore` não apaga o registro anterior. O ideal é configurar o `.gitignore` no início do projeto.

---

## 12. Exemplo de evolução de um programa

### Primeiro estado

```python
print("Calculadora de média")
```

Mensagem do primeiro commit:

```text
Cria programa inicial
```

### Segundo estado

```python
print("Calculadora de média")

nota_1 = float(input("Digite a primeira nota: "))
nota_2 = float(input("Digite a segunda nota: "))

media = (nota_1 + nota_2) / 2
print(f"Média: {media:.1f}")
```

Mensagem do segundo commit:

```text
Adiciona cálculo da média
```

### Terceiro estado

```python
print("Calculadora de média")

nota_1 = float(input("Digite a primeira nota: "))
nota_2 = float(input("Digite a segunda nota: "))

media = (nota_1 + nota_2) / 2
print(f"Média: {media:.1f}")

if media >= 6:
    print("Situação: aprovado")
else:
    print("Situação: recuperação")
```

Mensagem do terceiro commit:

```text
Exibe situação do aluno
```

O histórico resultante apresentaria três etapas claras:

```text
Exibe situação do aluno
Adiciona cálculo da média
Cria programa inicial
```

Normalmente, o commit mais recente aparece primeiro.

---

## 13. Erros comuns

### Confundir salvar com criar um commit

Salvar grava o conteúdo atual do arquivo no computador.

Criar um commit registra uma etapa no histórico do repositório.

```text
Salvar arquivo ≠ criar commit
```

Você deve salvar o arquivo antes de preparar e registrar suas alterações.

### Criar um commit sem preparar as alterações

Uma alteração no diretório de trabalho não entra automaticamente no commit. Primeiro, ela precisa ser selecionada na aba **Alterações**.

Fluxo correto:

```text
Modificar → salvar → selecionar → criar commit
```

### Não conferir o conteúdo selecionado

Selecionar todos os arquivos sem revisão pode incluir itens desnecessários, como:

- arquivos temporários;
- pastas geradas automaticamente;
- alterações incompletas;
- configurações que não pertencem ao projeto.

Sempre confira a aba **Alterações** antes do commit.

### Usar mensagens genéricas

```text
mudança
teste
versão nova
agora funciona
```

Depois de alguns dias, essas mensagens deixam de explicar o histórico.

Prefira:

```text
Corrige condição de aprovação
```

### Fazer apenas um commit no final

Se todo o projeto for registrado em um único commit, o histórico não mostrará sua evolução.

Crie commits em etapas lógicas e funcionais.

### Criar commits a cada tecla digitada

O extremo oposto também é inadequado. Um commit deve representar uma unidade compreensível de trabalho, não cada pequena digitação.

### Registrar código quebrado sem necessidade

Antes de criar um commit, execute o programa e verifique se aquela etapa funciona conforme o esperado.

### Esquecer o `.gitignore`

Sem o `.gitignore`, pastas como `.venv` podem aparecer na lista de alterações e ser selecionadas por engano.

### Apagar ou modificar a pasta `.git`

A pasta `.git` contém os dados do repositório. Se ela for apagada, o projeto poderá perder a relação com seu histórico local.

### Confundir o painel com sincronização externa

Nesta aula, o painel da IDE é usado apenas para:

- visualizar alterações;
- preparar arquivos;
- criar commits;
- consultar o histórico local.

Não é necessário realizar nenhuma operação de sincronização.

---

## 14. Boas práticas

- Inicie o versionamento no começo do projeto.
- Crie o `.gitignore` antes do primeiro commit.
- Salve e teste o programa antes de registrar uma etapa.
- Consulte a aba **Alterações** com frequência.
- Revise o que será incluído.
- Faça commits pequenos, mas significativos.
- Use mensagens claras e específicas.
- Consulte o **Histórico** para confirmar os registros.
- Não inclua `.venv`, `__pycache__` ou arquivos `.pyc`.
- Trate cada commit como um checkpoint compreensível.

---

# Desafio prático — Programa em três commits

## Objetivo

Criar um programa Python que evolua em três etapas e registrar cada etapa em um commit local.

## Regras

- Use apenas um arquivo Python chamado `idade.py`.
- Faça exatamente três commits.
- Use o painel da IDE DEV CODE.
- Não crie cópias como `idade_v2.py` ou `idade_final.py`.
- Execute o programa antes de cada commit.
- Ao final, confira os três registros na aba **Histórico**.

## Commit 1 — Estrutura inicial

Crie o arquivo `idade.py`:

```python
print("Verificador de idade")
```

Na aba **Alterações**, selecione o arquivo. Depois, registre o commit com a mensagem:

```text
Cria programa inicial
```

## Commit 2 — Entrada de dados

Evolua o mesmo arquivo:

```python
print("Verificador de idade")

nome = input("Digite seu nome: ")
idade = int(input("Digite sua idade: "))

print(f"{nome} tem {idade} anos.")
```

Confira a alteração e crie o segundo commit:

```text
Adiciona entrada de nome e idade
```

## Commit 3 — Classificação da idade

Evolua novamente o mesmo arquivo:

```python
print("Verificador de idade")

nome = input("Digite seu nome: ")
idade = int(input("Digite sua idade: "))

print(f"{nome} tem {idade} anos.")

if idade >= 18:
    print("Classificação: maior de idade")
else:
    print("Classificação: menor de idade")
```

Confira e registre o terceiro commit:

```text
Adiciona classificação da idade
```

## Resultado esperado no histórico

A aba **Histórico** deverá apresentar três commits:

```text
Adiciona classificação da idade
Adiciona entrada de nome e idade
Cria programa inicial
```

## Critérios de conclusão

- O programa utiliza apenas o arquivo `idade.py`.
- Cada etapa foi executada e testada.
- Existem exatamente três commits.
- As mensagens descrevem claramente as mudanças.
- A ordem do histórico demonstra a evolução do programa.

---

# Quiz

## 1. O que é versionamento?

A. A criação automática de vários arquivos com nomes diferentes.  
B. O registro organizado das alterações de um projeto ao longo do tempo.  
C. A conversão de código Python para outro formato.  
D. A instalação de bibliotecas no projeto.

## 2. Qual elemento funciona como um checkpoint do projeto?

A. Working directory.  
B. `.venv`.  
C. Commit.  
D. Terminal.

## 3. Qual comando inicia um repositório Git na pasta atual?

A. `git status`  
B. `git init`  
C. `git log`  
D. `git commit`

## 4. Qual é a função da staging area?

A. Executar o programa Python.  
B. Armazenar permanentemente todos os projetos do computador.  
C. Selecionar as alterações que participarão do próximo commit.  
D. Ignorar automaticamente todos os arquivos.

## 5. No DEV CODE, qual aba corresponde principalmente aos conceitos de `git status` e `git add`?

A. Histórico.  
B. Alterações.  
C. Saída.  
D. Extensões.

## 6. Qual é a melhor mensagem de commit?

A. `mudanças`  
B. `agora vai`  
C. `commit 2`  
D. `Adiciona cálculo da média`

## 7. Para que serve o arquivo `.gitignore`?

A. Para listar arquivos e pastas que não devem ser acompanhados pelo Git.  
B. Para armazenar as mensagens de commit.  
C. Para executar comandos automaticamente.  
D. Para substituir o histórico.

## 8. Qual sequência representa melhor o fluxo de trabalho local?

A. Criar commit → modificar → selecionar → salvar.  
B. Modificar → salvar → selecionar → criar commit → consultar histórico.  
C. Consultar histórico → apagar o projeto → criar commit.  
D. Selecionar → apagar → modificar → ignorar.

---

# Gabarito

1. **B** — Versionamento registra e organiza as alterações de um projeto ao longo do tempo.
2. **C** — O commit registra um ponto importante da evolução do projeto.
3. **B** — `git init` inicia o repositório.
4. **C** — A staging area reúne as alterações selecionadas para o próximo commit.
5. **B** — A aba **Alterações** mostra o estado dos arquivos e permite prepará-los.
6. **D** — A mensagem explica de forma específica o que foi adicionado.
7. **A** — O `.gitignore` define arquivos e pastas que devem ser ignorados.
8. **B** — Primeiro o código é modificado e salvo; depois, as alterações são selecionadas, registradas e conferidas no histórico.

---

# Glossário

**Commit**  
Registro de uma etapa do projeto. Funciona como um checkpoint acompanhado por uma mensagem, autor e data.

**Diretório de trabalho**  
Pasta em que os arquivos do projeto são criados e modificados. Também é chamado de *working directory*.

**Git**  
Sistema de controle de versão criado por Linus Torvalds em 2005.

**Histórico**  
Sequência de commits que mostra a evolução do projeto.

**Mensagem de commit**  
Descrição curta que explica o objetivo das alterações registradas.

**Repositório**  
Projeto acompanhado pelo Git, incluindo seus arquivos e seu histórico de versões.

**Staging area**  
Área de preparação na qual são selecionadas as alterações que participarão do próximo commit.

**Versionamento**  
Registro e organização das diferentes etapas de um projeto ao longo do tempo.

**`.git`**  
Pasta interna que contém os dados e o histórico do repositório local.

**`.gitignore`**  
Arquivo que define quais arquivos e pastas o Git deve ignorar.

**`.venv`**  
Nome frequentemente utilizado para a pasta do ambiente virtual de um projeto Python. Normalmente é incluída no `.gitignore`.