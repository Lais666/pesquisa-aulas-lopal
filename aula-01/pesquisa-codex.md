# AULA 01 — Lógica de Programação com Python

**Curso:** Técnico SENAI  
**Tema:** Lógica, algoritmos, estruturas de controle e fluxogramas  
**Público-alvo:** estudantes iniciantes em programação  
**Duração sugerida:** 4 horas-aula  
**Linguagem de referência:** Python 3

---

## 1. Objetivos de aprendizagem

Ao final desta aula, o estudante deverá ser capaz de:

- explicar o que são lógica de programação, algoritmo e programa;
- identificar entrada, processamento e saída em um problema;
- reconhecer as estruturas de sequência, seleção e repetição;
- relacionar essas estruturas com comandos básicos de Python;
- interpretar e construir fluxogramas simples;
- reconhecer os principais símbolos adotados pela ISO 5807;
- conectar corretamente os símbolos de um fluxograma;
- testar mentalmente um algoritmo;
- identificar erros comuns em algoritmos iniciais;
- compreender que programar é organizar uma solução antes de escrever código.

---

## 2. Pergunta de abertura

> Se você precisasse ensinar um robô a preparar um sanduíche, quais instruções daria?

Provavelmente não bastaria dizer:

> “Faça um sanduíche.”

O robô precisaria de instruções mais precisas:

1. pegar duas fatias de pão;
2. colocar uma fatia sobre o prato;
3. adicionar o recheio;
4. colocar a segunda fatia;
5. servir.

Se o recheio estiver indisponível, será necessário tomar uma decisão. Se forem preparados dez sanduíches, haverá repetição.

Esse exemplo já contém as três estruturas fundamentais da programação:

- **sequência:** executar passos em determinada ordem;
- **seleção:** escolher um caminho de acordo com uma condição;
- **repetição:** executar passos várias vezes.

---

# 3. O que é lógica?

Em sentido amplo, **lógica** é o estudo dos princípios usados para distinguir raciocínios válidos de raciocínios inválidos.

Na programação, lógica significa organizar instruções e decisões de maneira coerente, para que uma solução produza o resultado esperado.

Uma proposição lógica pode ser avaliada como verdadeira ou falsa:

- “A temperatura é maior que 30 °C.”
- “O aluno possui frequência mínima.”
- “A senha digitada é igual à senha cadastrada.”
- “O estoque está vazio.”

Essas proposições podem controlar decisões de um programa.

```python
temperatura = 32

if temperatura > 30:
    print("Está muito quente!")
```

## 3.1 Lógica de programação

**Lógica de programação** é a aplicação do raciocínio lógico à elaboração de soluções que possam ser descritas como uma sequência de instruções executáveis.

Ela ajuda o programador a responder:

1. Qual é o problema?
2. Quais dados serão recebidos?
3. O que deve ser feito com esses dados?
4. Existem decisões?
5. Algum passo será repetido?
6. Qual resultado deverá ser apresentado?

Os livros de Forbellone e Eberspächer e de Manzano e Oliveira são referências brasileiras tradicionais nessa abordagem. Ambos organizam o estudo introdutório em torno da construção de algoritmos, representação das soluções, dados, decisões e repetições. Uma análise acadêmica desses materiais observa justamente essa progressão didática: fluxogramas, dados, expressões, decisões e estruturas de repetição ([SBEM — XI ENEM](https://www.sbembrasil.org.br/files/XIENEM/pdf/533_1419_ID.pdf)).

## 3.2 Analogia para adolescentes: planejar uma rota

Imagine que você deseja ir da escola até sua casa.

- A **lógica** é o raciocínio usado para escolher uma rota.
- O **algoritmo** é a lista de instruções da rota.
- O **programa** é essa rota escrita em uma linguagem que uma máquina entende.
- A **execução** é percorrer efetivamente o caminho.
- Um **erro de lógica** seria escolher uma rua que não leva ao destino.
- Um **erro de sintaxe** seria escrever o nome da rua de uma forma que o aplicativo não consegue interpretar.

---

# 4. O que é um algoritmo?

Um **algoritmo** é uma descrição ordenada e não ambígua de um procedimento para resolver um problema ou realizar uma tarefa.

Em computação, normalmente esperamos que um algoritmo:

- tenha um objetivo;
- receba zero ou mais entradas;
- produza uma ou mais saídas;
- possua instruções suficientemente claras;
- seja executável passo a passo;
- termine depois de uma quantidade finita de etapas, quando se trata de um procedimento finito;
- produza resultados consistentes para as condições previstas.

A definição não está limitada a computadores. Receitas, manuais de montagem, rotas e procedimentos de segurança também podem ser tratados como algoritmos.

A [Wikipedia — Algorithm](https://en.wikipedia.org/wiki/Algorithm) apresenta diferentes caracterizações formais do termo e ressalta que o estudo matemático de algoritmos está relacionado, mas não é idêntico, ao estudo das funções computáveis. A [Khan Academy](https://www.khanacademy.org/computing/intro-to-algorithms) introduz algoritmos por meio de problemas como adivinhação de números, busca de rotas, busca binária e ordenação.

## 4.1 Algoritmo não é o mesmo que programa

| Conceito | Significado | Exemplo |
|---|---|---|
| Problema | Situação a ser resolvida | Calcular a média de um aluno |
| Algoritmo | Estratégia passo a passo | Ler notas, somar, dividir e mostrar |
| Fluxograma | Representação gráfica do algoritmo | Símbolos conectados por setas |
| Pseudocódigo | Representação textual independente de linguagem | `SE média >= 7 ENTÃO...` |
| Programa | Algoritmo escrito em uma linguagem | Código Python |
| Processo em execução | Programa sendo executado | Python calculando a média |

## 4.2 Exemplo cotidiano: atravessar uma rua

Um algoritmo simplificado poderia ser:

1. chegar à faixa de pedestres;
2. observar o semáforo;
3. se o sinal para pedestres estiver verde, atravessar;
4. caso contrário, aguardar;
5. repetir a observação até que o sinal fique verde;
6. atravessar com atenção.

Nesse algoritmo aparecem:

- sequência;
- decisão;
- repetição;
- uma condição de parada.

## 4.3 Entrada, processamento e saída

Uma maneira clássica de analisar um algoritmo é dividi-lo em três partes.

### Entrada

Dados necessários para resolver o problema.

Exemplos:

- nome;
- duas notas;
- idade;
- preço de um produto;
- quantidade comprada.

### Processamento

Operações realizadas com os dados.

Exemplos:

- calcular a média;
- comparar a idade com 18;
- aplicar um desconto;
- somar valores;
- contar repetições.

### Saída

Resultado produzido ou comunicado.

Exemplos:

- média final;
- “Aprovado” ou “Reprovado”;
- preço com desconto;
- mensagem de erro;
- relatório.

### Exemplo em Python

```python
# Entrada
nota1 = float(input("Primeira nota: "))
nota2 = float(input("Segunda nota: "))

# Processamento
media = (nota1 + nota2) / 2

# Saída
print("Média:", media)
```

---

# 5. História dos algoritmos e da programação

## 5.1 Al-Khwarizmi e a origem da palavra “algoritmo”

Muhammad ibn Musa al-Khwarizmi foi um matemático e estudioso persa que viveu aproximadamente entre os séculos VIII e IX.

Por volta de 825, escreveu obras que contribuíram para a divulgação de métodos de cálculo com o sistema de numeração hindu-arábico. Seu nome foi latinizado em formas como **Algoritmi** ou **Alghoarismi**. Com o passar dos séculos, essas formas deram origem às palavras relacionadas a “algorismo” e “algoritmo”.

Portanto, a palavra “algoritmo” tem aproximadamente **1.200 anos de história** e deriva do nome de uma pessoa, não da palavra “ritmo”.

Fontes: [Wikipedia — Algorithm](https://en.wikipedia.org/wiki/Algorithm) e [Wikipedia — Al-Khwarizmi](https://en.wikipedia.org/wiki/Al-Khwarizmi).

## 5.2 Ada Lovelace e o algoritmo para a Máquina Analítica

Augusta Ada King, Condessa de Lovelace, viveu entre 1815 e 1852. Em 1843, publicou notas sobre a Máquina Analítica concebida por Charles Babbage.

A chamada **Nota G** continha uma tabela de operações para calcular números de Bernoulli. Por isso, o trabalho é frequentemente apresentado como o primeiro algoritmo complexo publicado destinado à execução por uma máquina de propósito geral.

É mais rigoroso dizer que Ada é frequentemente reconhecida como a primeira programadora publicada, pois existem debates históricos sobre a divisão das contribuições entre Ada Lovelace e Charles Babbage.

Fontes: [Wikipedia — Ada Lovelace](https://en.wikipedia.org/wiki/Ada_Lovelace), [Note G](https://en.wikipedia.org/wiki/Note_G) e o estudo [Charles Babbage, Ada Lovelace, and the Bernoulli Numbers](https://arxiv.org/abs/2301.02919).

## 5.3 Alan Turing e a formalização da computação

Em 1936, Alan Turing apresentou um modelo matemático de computação que ficou conhecido como **Máquina de Turing**.

Esse modelo imaginava uma máquina extremamente simples, capaz de:

- ler símbolos;
- escrever símbolos;
- mover-se sobre uma fita;
- mudar de estado conforme regras definidas.

Apesar da simplicidade, o modelo permitiu estudar matematicamente o que pode ou não ser calculado por um procedimento mecânico.

Turing tinha apenas **23 anos** quando formulou essas ideias. Seu artigo “On Computable Numbers” foi publicado em 1936–1937 e ajudou a estabelecer as bases teóricas da Ciência da Computação.

Fontes: [Alan Turing — biografia introdutória](https://www.turing.org.uk/publications/lausannebio.html), [Turing Machines](https://www.turing.org.uk/scrapbook/machine.html) e [Wikipedia — Algorithm](https://en.wikipedia.org/wiki/Algorithm).

## 5.4 Böhm e Jacopini: três estruturas são suficientes

Em 1966, Corrado Böhm e Giuseppe Jacopini publicaram o artigo:

> *Flow Diagrams, Turing Machines and Languages with Only Two Formation Rules.*

O trabalho demonstrou resultados de normalização de diagramas de fluxo e mostrou como programas poderiam ser organizados por composição e iteração, com decisões representadas no modelo. A interpretação pedagógica conhecida como **teorema da programação estruturada** afirma que qualquer função computável pode ser expressa usando combinações estruturadas de:

1. sequência;
2. seleção;
3. repetição.

Essa formulação deve ser entendida com cuidado: o artigo original é mais técnico do que a frase didática normalmente apresentada nos livros. Ele trata da normalização de diagramas e da equivalência entre modelos, e não simplesmente de uma “regra de três comandos”.

Fontes: [artigo de Böhm e Jacopini](https://www.cs.unibo.it/~martini/PP/bohm-jac.pdf), [registro bibliográfico DBLP](https://dblp.org/rec/journals/cacm/BohmJ66.html) e [Structured program theorem](https://en.wikipedia.org/wiki/Structured_program_theorem).

## 5.5 Guido van Rossum e Python

Python foi criado pelo programador neerlandês Guido van Rossum.

Segundo o próprio Guido, o projeto começou em **dezembro de 1989**, durante a semana do Natal, como um projeto de passatempo. Ele desejava criar uma linguagem descendente da linguagem ABC que também agradasse a programadores acostumados a Unix e C.

O nome “Python” não veio da cobra. Guido escolheu o nome por ser fã do grupo humorístico britânico **Monty Python**.

Python teve sua primeira versão pública em 1991. A linguagem se tornou especialmente popular no ensino por sua sintaxe relativamente legível.

Fonte primária: [Guido van Rossum — Foreword for “Programming Python”](https://www.python.org/doc/essays/foreword/).

---

# 6. As três estruturas fundamentais

## 6.1 Estrutura de sequência

Na sequência, as instruções são executadas uma após a outra, na ordem em que aparecem.

### Analogia: tutorial de um jogo

Para entrar em uma partida, normalmente você precisa:

1. abrir o jogo;
2. selecionar o perfil;
3. escolher o modo;
4. entrar na partida.

Trocar a ordem pode impedir a execução.

### Pseudocódigo

```text
INÍCIO
    LEIA largura
    LEIA altura
    area ← largura × altura
    ESCREVA area
FIM
```

### Python

```python
largura = float(input("Largura: "))
altura = float(input("Altura: "))
area = largura * altura
print("Área:", area)
```

### Fluxo conceitual

```text
Início → Ler largura e altura → Calcular área → Mostrar área → Fim
```

---

## 6.2 Estrutura de seleção

A seleção permite escolher um caminho de acordo com uma condição.

### Analogia: controle de acesso

- Se a senha estiver correta, liberar entrada.
- Caso contrário, negar entrada.

### Seleção simples

Executa uma ação apenas quando a condição é verdadeira.

```python
idade = int(input("Idade: "))

if idade >= 18:
    print("Maior de idade")
```

### Seleção composta

Escolhe entre dois caminhos.

```python
idade = int(input("Idade: "))

if idade >= 18:
    print("Maior de idade")
else:
    print("Menor de idade")
```

### Seleção encadeada

Escolhe entre três ou mais alternativas.

```python
media = float(input("Média: "))

if media >= 7:
    print("Aprovado")
elif media >= 5:
    print("Recuperação")
else:
    print("Reprovado")
```

### Cuidado importante

O computador não “pensa” como uma pessoa. Ele somente avalia a condição especificada.

```python
media >= 7
```

O resultado dessa comparação será:

```text
Verdadeiro
```

ou:

```text
Falso
```

---

## 6.3 Estrutura de repetição

A repetição executa um bloco de instruções várias vezes.

### Analogia: playlist

Uma música pode ser reproduzida:

- exatamente cinco vezes;
- enquanto o usuário não pressionar “parar”;
- para cada faixa de uma lista.

Essas situações correspondem a formas diferentes de repetição.

### Repetição contada com `for`

Usada quando conhecemos ou conseguimos determinar a quantidade de repetições.

```python
for numero in range(1, 6):
    print(numero)
```

Saída:

```text
1
2
3
4
5
```

### Repetição condicional com `while`

Usada quando a continuação depende de uma condição.

```python
senha = ""

while senha != "python123":
    senha = input("Digite a senha: ")

print("Acesso permitido")
```

### Condição de parada

Todo laço precisa de uma forma de terminar, exceto quando um laço infinito é intencional.

```python
contador = 1

while contador <= 5:
    print(contador)
    contador += 1
```

Se `contador += 1` for removido, a condição continuará verdadeira e o programa poderá entrar em um laço infinito.

A [Khan Academy](https://www.khanacademy.org/computing/intro-to-python-fundamentals/x5279a44ae0ab15d6%3Acomputational-thinking-with-variables/x5279a44ae0ab15d6%3Athe-programming-platform/a/course-intro) organiza sua introdução a Python em torno de variáveis, entrada, lógica booleana, condicionais, laços, funções, listas e dicionários. O [Code.org](https://code.org/en-US/curriculum) também trabalha sequências, laços e condicionais desde seus cursos fundamentais.

---

# 7. Estruturas combinadas

Programas reais combinam as três estruturas.

```python
for aluno in range(1, 4):
    print("Aluno", aluno)

    nota1 = float(input("Nota 1: "))
    nota2 = float(input("Nota 2: "))
    media = (nota1 + nota2) / 2

    if media >= 7:
        print("Aprovado")
    else:
        print("Reprovado")
```

Nesse exemplo:

- o `for` representa **repetição**;
- a leitura e o cálculo representam **sequência**;
- o `if/else` representa **seleção**.

---

# 8. O que é um fluxograma?

Um **fluxograma** é uma representação gráfica de um processo ou algoritmo. Ele utiliza símbolos padronizados e linhas orientadas para mostrar:

- as etapas;
- a ordem de execução;
- as entradas e saídas;
- as decisões;
- as repetições;
- as conexões entre diferentes partes do processo.

O artigo de Böhm e Jacopini descreve diagramas de fluxo como diagramas formados por caixas conectadas por linhas orientadas. Algumas caixas representam operações; outras representam predicados que determinam qual operação será executada em seguida.

## 8.1 Por que utilizar fluxogramas?

Fluxogramas ajudam a:

- visualizar o caminho percorrido;
- discutir uma solução antes de programá-la;
- localizar decisões;
- perceber repetições;
- explicar um processo para outras pessoas;
- encontrar etapas ausentes;
- documentar um sistema.

Entretanto, um fluxograma não substitui completamente o código. Em programas grandes, um diagrama excessivamente detalhado pode se tornar difícil de manter.

---

# 9. ISO 5807 e símbolos de fluxograma

A norma **ISO 5807:1985** tem o título:

> *Information processing — Documentation symbols and conventions for data, program and system flowcharts, program network charts and system resources charts.*

Em português, aproximadamente:

> Processamento de informação — Símbolos e convenções de documentação para fluxogramas de dados, programas e sistemas, diagramas de redes de programas e diagramas de recursos de sistemas.

A página oficial da norma confirma sua identificação e escopo: [ISO 5807:1985](https://www.iso.org/standard/11955.html).

> **Nota de precisão:** a ISO 5807 contém mais símbolos e convenções do que os normalmente ensinados em uma primeira aula. A tabela seguinte apresenta o subconjunto mais útil para algoritmos introdutórios.

## 9.1 Principais símbolos

| Símbolo | Forma | Uso principal | Exemplo de conteúdo |
|---|---|---|---|
| Terminal | Retângulo com extremidades arredondadas/forma oval | Início ou fim | `INÍCIO`, `FIM` |
| Processo | Retângulo | Operação, cálculo ou atribuição | `media ← soma / 2` |
| Decisão | Losango | Teste que escolhe um caminho | `media >= 7?` |
| Dados/Entrada e saída | Paralelogramo | Receber ou apresentar dados | `Leia nota`, `Mostre média` |
| Processo predefinido | Retângulo com linhas verticais duplas | Chamada de subprograma ou processo definido em outro local | `Calcular média` |
| Preparação | Hexágono | Inicialização ou preparação | `contador ← 0` |
| Conector na mesma página | Pequeno círculo | Continuar o fluxo em outro ponto da mesma página | `A` |
| Conector fora da página | Forma semelhante a um pentágono | Continuar o fluxo em outra página | `Página 2` |
| Documento | Retângulo com base ondulada | Documento ou relatório | `Emitir relatório` |
| Exibição | Forma específica de display | Informação apresentada em uma tela | `Exibir resultado` |
| Linha de fluxo | Linha, normalmente com seta | Direção de execução | `→` |

## 9.2 Regras de conexão

### 1. Use setas para mostrar a direção

```text
[Processo A] → [Processo B]
```

Uma linha sem indicação clara de direção pode tornar o fluxo ambíguo.

### 2. Prefira o fluxo de cima para baixo e da esquerda para a direita

Essa convenção acompanha o modo de leitura mais comum e facilita a interpretação.

### 3. Identifique as saídas das decisões

```text
                   ┌── Sim ──→ [Aprovado]
[ Média >= 7? ] ───┤
                   └── Não ──→ [Reprovado]
```

É recomendável escrever nas saídas:

- `Sim` e `Não`;
- `V` e `F`;
- ou os valores correspondentes à condição.

### 4. Toda decisão precisa ter caminhos definidos

Um losango não deve possuir apenas uma saída quando representa uma escolha binária. Se um dos casos “não faz nada”, o caminho ainda deve ser mostrado até o próximo ponto do fluxo.

### 5. Convergência não é uma nova decisão

Os caminhos de um `if/else` podem voltar a se encontrar após suas respectivas ações.

```text
              ┌─ Sim → [Mostrar "Aprovado"] ─┐
[Nota >= 7?] ─┤                              ├→ [Continuar]
              └─ Não → [Mostrar "Reprovado"] ┘
```

### 6. Use conectores para evitar linhas muito longas ou cruzadas

Dois conectores com o mesmo identificador indicam continuidade:

```text
[Processo] → (A)

(A) → [Próximo processo]
```

### 7. Linhas que apenas se cruzam não devem sugerir conexão

Se dois fluxos se cruzarem visualmente, o desenho precisa deixar claro se existe ou não junção. Em material introdutório, é melhor reorganizar o diagrama ou usar conectores.

### 8. Um laço deve voltar a uma condição ou ponto de controle

```text
                 Sim
        ┌───────────────────┐
        ↓                   │
[contador <= 5?] → [Mostrar contador]
        │                   │
       Não          [contador ← contador + 1]
        ↓
      [Fim]
```

### 9. Evite setas “soltas”

Toda linha de fluxo deve começar e terminar em um símbolo ou conector reconhecível.

### 10. Use textos curtos dentro dos símbolos

Em vez de:

```text
Some os dois valores fornecidos anteriormente pelo usuário
```

prefira:

```text
soma ← valor1 + valor2
```

---

# 10. Fluxogramas completos

## 10.1 Exemplo sequencial: calcular o dobro

```text
       ╭────────╮
       │ INÍCIO │
       ╰───┬────╯
           ↓
      ╱──────────╲
     ╱  Leia N    ╲
     ╲             ╱
      ╲────┬──────╱
           ↓
     ┌─────────────┐
     │ dobro ← N×2 │
     └──────┬──────┘
            ↓
      ╱────────────╲
     ╱ Mostre dobro ╲
     ╲               ╱
      ╲─────┬───────╱
            ↓
        ╭─────╮
        │ FIM │
        ╰─────╯
```

Python:

```python
numero = float(input("Número: "))
dobro = numero * 2
print("Dobro:", dobro)
```

## 10.2 Exemplo com seleção: verificar maioridade

```text
          ╭────────╮
          │ INÍCIO │
          ╰───┬────╯
              ↓
         ╱───────────╲
        ╱ Leia idade  ╲
        ╲              ╱
         ╲────┬───────╱
              ↓
         ◇ idade >= 18? ◇
          ╱            ╲
       Sim              Não
        ↓                ↓
╱────────────────╲  ╱──────────────╲
╲ Mostre "Maior" ╱  ╲ Mostre "Menor"╱
 ╲──────┬───────╱    ╲──────┬─────╱
        └──────────┬─────────┘
                   ↓
               ╭─────╮
               │ FIM │
               ╰─────╯
```

Python:

```python
idade = int(input("Idade: "))

if idade >= 18:
    print("Maior de idade")
else:
    print("Menor de idade")
```

## 10.3 Exemplo com repetição: contar de 1 a 5

```text
           ╭────────╮
           │ INÍCIO │
           ╰───┬────╯
               ↓
       ┌───────────────┐
       │ contador ← 1  │
       └───────┬───────┘
               ↓
       ◇ contador <= 5? ◇
          ╱          ╲
       Sim            Não
        ↓              ↓
╱────────────────╲   ╭─────╮
╲ Mostre contador╱   │ FIM │
 ╲──────┬────────╱   ╰─────╯
        ↓
┌──────────────────────┐
│ contador ← contador+1│
└──────────┬───────────┘
           └──────────→ volta à decisão
```

Python:

```python
contador = 1

while contador <= 5:
    print(contador)
    contador += 1
```

---

# 11. Analogias para adolescentes

## 11.1 Algoritmo como tutorial de jogo

Um tutorial ensina ações em determinada ordem. Se faltar uma etapa, o jogador pode não aprender a missão. Um algoritmo também precisa fornecer instruções suficientes.

## 11.2 Variável como mochila etiquetada

Uma variável é como um compartimento identificado:

```python
pontos = 100
```

- `pontos` é a etiqueta;
- `100` é o conteúdo;
- o conteúdo pode mudar durante o jogo.

## 11.3 Seleção como diálogo de RPG

```text
Se você possui a chave:
    abra a porta
senão:
    procure outra passagem
```

O jogo segue caminhos diferentes conforme o estado do jogador.

## 11.4 Repetição como treino esportivo

```text
Repita 10 vezes:
    faça um agachamento
```

O bloco de ação é pequeno, mas sua repetição produz uma atividade maior.

## 11.5 Depuração como investigar uma missão que falhou

Quando uma missão não funciona:

1. descubra em qual etapa ocorreu a falha;
2. reproduza o problema;
3. verifique as condições;
4. corrija uma coisa por vez;
5. teste novamente.

Isso é semelhante ao processo de **debugging**.

---

# 12. Curiosidades com números

1. A palavra “algoritmo” está ligada a Al-Khwarizmi, estudioso do século IX: aproximadamente **1.200 anos** de história.

2. Ada Lovelace publicou suas notas sobre a Máquina Analítica em **1843**, quase um século antes dos computadores eletrônicos de uso geral.

3. Alan Turing tinha apenas **23 anos** quando apresentou, em 1936, o modelo que fundamentaria a noção moderna de computação.

4. O artigo de Böhm e Jacopini foi publicado em **1966**, no volume 9, número 5, da *Communications of the ACM*, páginas 366–371.

5. Python começou em **dezembro de 1989** e apareceu publicamente em **1991**.

6. Com apenas **três estruturas** — sequência, seleção e repetição — é possível organizar soluções para uma enorme variedade de problemas computáveis.

7. A busca binária consegue localizar um item entre aproximadamente **1 bilhão de posições em no máximo 30 comparações**, pois \(2^{30}\) é maior que 1 bilhão. Isso pressupõe que os itens estejam ordenados.

8. Um laço que repete uma ação 1.000 vezes evita escrever manualmente **999 cópias adicionais** da mesma instrução.

9. Em uma seleção com dez condições booleanas independentes podem existir até \(2^{10} = 1.024\) combinações de verdadeiro e falso.

10. A atividade de rede de ordenação do CS Unplugged possui uma versão clássica para **seis participantes**, mas o projeto registra demonstrações com aproximadamente 25, 21 e até **50 estudantes** ([CS Unplugged](https://classic.csunplugged.org/activities/sorting-networks/)).

---

# 13. Erros comuns

## 13.1 Instruções vagas

Errado:

```text
Calcule tudo.
```

Melhor:

```text
soma ← nota1 + nota2
media ← soma / 2
```

## 13.2 Confundir algoritmo com linguagem

Um algoritmo não precisa estar em Python. A mesma solução pode ser representada em:

- linguagem natural;
- fluxograma;
- pseudocódigo;
- Python;
- Java;
- C;
- outra linguagem.

## 13.3 Não considerar entradas inválidas

```python
idade = int(input("Idade: "))
```

O que acontece se o usuário digitar `quinze`?

Um algoritmo robusto precisa considerar dados inesperados.

## 13.4 Trocar atribuição por comparação

```python
idade = 18   # guarda 18 na variável
idade == 18  # pergunta se idade é igual a 18
```

## 13.5 Errar os limites

```python
for numero in range(1, 5):
    print(numero)
```

Esse código imprime `1`, `2`, `3` e `4`, mas não imprime `5`. O limite final de `range` não é incluído.

## 13.6 Criar um laço infinito sem intenção

```python
contador = 1

while contador <= 5:
    print(contador)
```

Como o contador não muda, a condição nunca se torna falsa.

## 13.7 Testar apenas o “caso feliz”

Ao verificar maioridade, devem ser testados pelo menos:

- um valor menor que 18;
- exatamente 18;
- um valor maior que 18;
- valores inválidos, se forem relevantes.

## 13.8 Esquecer uma saída da decisão

Um fluxograma com a pergunta `nota >= 7?` precisa indicar o que ocorre tanto no caso verdadeiro quanto no falso.

## 13.9 Usar o símbolo errado

Exemplos:

- cálculo dentro de paralelogramo;
- leitura dentro de retângulo de processo;
- decisão dentro de terminal.

O algoritmo talvez ainda seja compreendido, mas perde padronização.

## 13.10 Cruzar muitas linhas

Cruzamentos excessivos tornam o fluxograma semelhante a um “prato de espaguete”. É melhor reorganizar o desenho ou usar conectores.

## 13.11 Confundir desenho bonito com algoritmo correto

Um fluxograma visualmente atraente pode conter:

- condição impossível;
- caminho sem saída;
- repetição infinita;
- cálculo incorreto;
- entrada não utilizada.

A correção lógica é mais importante que a aparência.

## 13.12 Acreditar que o computador “entenderá a intenção”

O computador executa as instruções que foram programadas, não as que o programador desejava escrever.

---

# 14. Estratégia para construir algoritmos

## Passo 1 — Compreender o problema

Pergunte:

- Qual é o objetivo?
- O que já conhecemos?
- O que precisamos descobrir?
- Existem regras ou restrições?

## Passo 2 — Identificar entradas e saídas

Exemplo:

```text
Problema: calcular a média de duas notas.

Entradas: nota1 e nota2
Saída: média
```

## Passo 3 — Construir exemplos manualmente

```text
nota1 = 8
nota2 = 6
média = 7
```

## Passo 4 — Identificar o processamento

```text
média = (nota1 + nota2) / 2
```

## Passo 5 — Localizar decisões e repetições

- Existe algum “se”?
- Existe algum “enquanto”?
- Existe algum “para cada”?
- Existe alguma ação repetida?

## Passo 6 — Representar a solução

Use:

- linguagem natural;
- pseudocódigo;
- fluxograma.

## Passo 7 — Fazer teste de mesa

Simule a execução usando valores conhecidos.

## Passo 8 — Codificar

Transforme a solução em Python.

## Passo 9 — Testar e corrigir

Teste:

- valores normais;
- valores-limite;
- valores inesperados;
- caminhos verdadeiro e falso;
- encerramento das repetições.

---

# 15. Atividades desplugadas

As atividades desplugadas ensinam conceitos de Computação sem exigir computadores. O [Code.org](https://code.org/en-US/curriculum) mantém um currículo específico de fundamentos desplugados, e o [CS Unplugged](https://classic.csunplugged.org/) reúne atividades cinestésicas e colaborativas.

## Atividade 1 — O robô literal

### Objetivo

Perceber a importância de instruções claras, ordenadas e não ambíguas.

### Materiais

- folhas de papel;
- caneta;
- copo plástico;
- livro ou estojo;
- fita para marcar um ponto de chegada.

### Organização

Grupos de três ou quatro estudantes.

### Procedimento

1. Um estudante será o “robô”.
2. Outro estudante será o “programador”.
3. O grupo deverá conduzir o robô até um objeto.
4. O robô somente obedecerá a comandos permitidos:
   - avance um passo;
   - vire 90 graus à direita;
   - vire 90 graus à esquerda;
   - pegue o objeto;
   - pare.
5. O robô interpretará literalmente qualquer instrução ambígua.
6. O grupo deverá corrigir o algoritmo até concluir a tarefa.

### Variação com seleção

Adicione:

```text
SE houver obstáculo à frente:
    vire à direita
SENÃO:
    avance
```

### Discussão

- Quais comandos ficaram ambíguos?
- Alguma instrução estava fora de ordem?
- Foi necessário repetir ações?
- Como representar o trajeto em fluxograma?

### Conceitos trabalhados

- sequência;
- precisão;
- depuração;
- seleção;
- decomposição.

---

## Atividade 2 — Dança dos laços

Inspirada em propostas como “Getting Loopy”, do Code.org.

### Objetivo

Compreender repetição, bloco de instruções e condição de parada.

### Materiais

Cartões contendo ações:

- bater palmas;
- dar um passo à direita;
- dar um passo à esquerda;
- girar;
- agachar;
- parar.

### Procedimento

1. O professor apresenta a sequência:

```text
Bater palmas
Passo à direita
Bater palmas
Passo à direita
Bater palmas
Passo à direita
Bater palmas
Passo à direita
```

2. Os estudantes devem encontrar um padrão.
3. A sequência é reescrita:

```text
REPITA 4 VEZES:
    bater palmas
    dar um passo à direita
```

4. Depois, o professor introduz uma condição:

```text
ENQUANTO a música estiver tocando:
    bater palmas
    dar um passo à direita
```

5. Um estudante controla a música e, portanto, a condição de parada.

### Desafio

Criar uma dança que use:

- uma sequência inicial;
- uma repetição;
- uma decisão baseada em um cartão vermelho ou verde.

### Conceitos trabalhados

- repetição contada;
- repetição condicional;
- bloco;
- condição de parada;
- redução de instruções repetidas.

Referência: [Code.org — Getting Loopy](https://code.org/curriculum/docs/k-5/framework_course2.pdf).

---

## Atividade 3 — Rede humana de ordenação

Adaptada da atividade **Sorting Networks**, do CS Unplugged.

### Objetivo

Executar coletivamente um algoritmo de ordenação e compreender comparações e caminhos.

### Materiais

- seis cartões com números diferentes;
- fita adesiva ou giz;
- diagrama de rede desenhado no chão.

### Procedimento

1. Seis estudantes recebem números fora de ordem.
2. Cada estudante entra por uma posição da rede.
3. Dois estudantes se encontram em cada ponto de comparação.
4. Eles comparam seus cartões.
5. O menor segue pelo caminho indicado para o menor.
6. O maior segue pelo outro caminho.
7. Ao final, os estudantes verificam se os números estão ordenados.

### Regras algorítmicas

```text
Ao encontrar outra pessoa:
    compare os números
    se o seu número for menor:
        siga pelo caminho do menor
    senão:
        siga pelo caminho do maior
```

### Discussão

- Todos executaram a mesma regra?
- O que aconteceria se alguém invertesse uma comparação?
- Algumas comparações ocorreram ao mesmo tempo?
- O algoritmo funcionaria com números negativos?
- O que seria necessário para aceitar números repetidos?

### Conceitos trabalhados

- algoritmo;
- seleção;
- ordenação;
- execução paralela;
- teste e depuração.

Referência: [CS Unplugged — Sorting Networks](https://classic.csunplugged.org/activities/sorting-networks/).

---

# 16. Exercícios rápidos para a aula

## Exercício 1

Identifique entrada, processamento e saída:

> Uma loja recebe o preço de um produto e aplica 10% de desconto.

**Resposta esperada:**

- entrada: preço;
- processamento: calcular 10% e subtrair;
- saída: preço com desconto.

## Exercício 2

Classifique a estrutura predominante:

```python
nome = input("Nome: ")
print("Olá,", nome)
```

**Resposta:** sequência.

## Exercício 3

Classifique a estrutura predominante:

```python
if temperatura > 30:
    print("Quente")
else:
    print("Agradável ou frio")
```

**Resposta:** seleção.

## Exercício 4

Classifique a estrutura predominante:

```python
for tentativa in range(3):
    print("Tentativa", tentativa + 1)
```

**Resposta:** repetição.

## Exercício 5

Encontre o erro:

```python
contador = 1

while contador <= 10:
    print(contador)
```

**Resposta:** o contador não é atualizado; o laço não termina.

---

# 17. Quiz — 15 questões de múltipla escolha

## Questão 1

Qual alternativa define melhor um algoritmo?

A. Um computador conectado à internet.  
B. Uma sequência organizada e não ambígua de instruções para resolver um problema.  
C. Qualquer desenho feito em um editor gráfico.  
D. Um erro encontrado durante a execução.

**Gabarito:** B.

**Explicação:** um algoritmo descreve um procedimento. Ele pode existir antes de ser transformado em código e não depende de um computador específico.

---

## Questão 2

A palavra “algoritmo” está historicamente relacionada a:

A. Alan Turing.  
B. Guido van Rossum.  
C. Muhammad ibn Musa al-Khwarizmi.  
D. Corrado Böhm.

**Gabarito:** C.

**Explicação:** formas latinizadas do nome de Al-Khwarizmi deram origem aos termos relacionados a “algorismo” e “algoritmo”.

---

## Questão 3

Qual estrutura executa instruções em uma ordem determinada?

A. Sequência.  
B. Seleção.  
C. Repetição.  
D. Recursão obrigatória.

**Gabarito:** A.

**Explicação:** na sequência, uma instrução é executada após a anterior, seguindo o fluxo estabelecido.

---

## Questão 4

Qual situação representa uma seleção?

A. Somar duas notas.  
B. Mostrar os números de 1 a 10.  
C. Se a senha estiver correta, permitir acesso; caso contrário, negar.  
D. Ler nome e idade.

**Gabarito:** C.

**Explicação:** existem dois caminhos possíveis controlados por uma condição.

---

## Questão 5

Qual comando Python está associado principalmente à seleção?

A. `print`  
B. `if`  
C. `input`  
D. `import`

**Gabarito:** B.

**Explicação:** `if` avalia uma condição e controla qual bloco será executado.

---

## Questão 6

Qual comando é mais adequado para repetir uma ação exatamente cinco vezes?

A. Somente `if`.  
B. `for` com um intervalo apropriado.  
C. Somente `input`.  
D. Uma variável sem laço.

**Gabarito:** B.

**Explicação:** o `for` é apropriado quando a quantidade de repetições é conhecida ou calculável.

Exemplo:

```python
for _ in range(5):
    print("Olá")
```

---

## Questão 7

Qual é a saída?

```python
for numero in range(1, 4):
    print(numero)
```

A. `1 2 3`  
B. `1 2 3 4`  
C. `0 1 2 3`  
D. O programa não executa.

**Gabarito:** A.

**Explicação:** o limite final de `range` não é incluído. Portanto, são gerados 1, 2 e 3.

---

## Questão 8

Qual problema existe no código?

```python
x = 1

while x <= 5:
    print(x)
```

A. `x` deveria ser um texto.  
B. O laço não altera `x` e tende a continuar indefinidamente.  
C. `while` não existe em Python.  
D. `print` só pode aparecer fora do laço.

**Gabarito:** B.

**Explicação:** como `x` permanece igual a 1, a condição `x <= 5` nunca se torna falsa.

---

## Questão 9

No fluxograma, qual símbolo representa normalmente uma decisão?

A. Retângulo.  
B. Paralelogramo.  
C. Losango.  
D. Círculo de conector.

**Gabarito:** C.

**Explicação:** o losango contém uma condição e possui saídas correspondentes aos resultados possíveis.

---

## Questão 10

Qual símbolo representa normalmente entrada ou saída de dados?

A. Paralelogramo.  
B. Losango.  
C. Retângulo de processo.  
D. Terminal.

**Gabarito:** A.

**Explicação:** leitura de dados e apresentação de resultados são representadas pelo símbolo de dados/entrada e saída.

---

## Questão 11

Em uma decisão binária, como as saídas devem ser identificadas?

A. Com nomes aleatórios.  
B. Somente com números primos.  
C. Com indicações como “Sim/Não” ou “Verdadeiro/Falso”.  
D. Não devem ser identificadas.

**Gabarito:** C.

**Explicação:** os rótulos esclarecem qual caminho corresponde a cada resultado da condição.

---

## Questão 12

O que o teorema da programação estruturada é frequentemente usado para ensinar?

A. Todo algoritmo precisa de exatamente três linhas.  
B. Programas podem ser organizados com sequência, seleção e repetição.  
C. Fluxogramas não podem conter decisões.  
D. Python foi criado em 1966.

**Gabarito:** B.

**Explicação:** a formulação didática associada a Böhm e Jacopini destaca que essas estruturas são suficientes para organizar programas estruturados, embora o artigo original tenha uma formulação matemática mais técnica.

---

## Questão 13

Qual afirmação sobre Python está correta?

A. Foi criado por Alan Turing em 1936.  
B. Seu nome foi escolhido exclusivamente por causa da cobra.  
C. Guido van Rossum iniciou o projeto em dezembro de 1989.  
D. Python não possui estruturas de repetição.

**Gabarito:** C.

**Explicação:** Guido relata que iniciou Python como projeto pessoal durante o Natal de 1989. O nome foi inspirado em Monty Python.

---

## Questão 14

Qual alternativa diferencia corretamente algoritmo e programa?

A. Não existe diferença.  
B. Algoritmo é a estratégia; programa é sua implementação em uma linguagem.  
C. Programa é sempre desenhado; algoritmo é sempre executável pelo Python.  
D. Algoritmo é um equipamento físico.

**Gabarito:** B.

**Explicação:** o algoritmo descreve a solução; o programa expressa essa solução usando uma linguagem de programação.

---

## Questão 15

Para testar corretamente um algoritmo que classifica a média como “Aprovado” quando ela é maior ou igual a 7, qual conjunto é mais adequado?

A. Testar somente a média 10.  
B. Testar somente a média 7.  
C. Testar valores abaixo de 7, exatamente 7 e acima de 7.  
D. Não realizar testes.

**Gabarito:** C.

**Explicação:** esses testes verificam os dois caminhos e, principalmente, o valor-limite no qual o resultado muda.

---

# 18. Gabarito resumido

| Questão | Resposta |
|---:|:---:|
| 1 | B |
| 2 | C |
| 3 | A |
| 4 | C |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | C |
| 10 | A |
| 11 | C |
| 12 | B |
| 13 | C |
| 14 | B |
| 15 | C |

---

# 19. Síntese da aula

- **Lógica de programação** organiza o raciocínio usado para resolver problemas.
- **Algoritmo** é um procedimento ordenado, claro e executável.
- **Programa** é a implementação de um algoritmo em uma linguagem.
- Problemas podem ser analisados por **entrada, processamento e saída**.
- A **sequência** executa passos em ordem.
- A **seleção** escolhe caminhos.
- A **repetição** executa um bloco várias vezes.
- Em Python, essas estruturas aparecem em comandos como `if`, `elif`, `else`, `for` e `while`.
- **Fluxogramas** representam graficamente o fluxo de um algoritmo.
- A **ISO 5807** padroniza símbolos e convenções para diferentes tipos de fluxogramas.
- Decisões precisam ter saídas claramente identificadas.
- Laços precisam de uma condição de continuidade e, normalmente, de uma condição de parada.
- Testar um algoritmo significa verificar caminhos, limites e entradas inesperadas.

---

# 20. Referências bibliográficas

- BÖHM, Corrado; JACOPINI, Giuseppe. *Flow Diagrams, Turing Machines and Languages with Only Two Formation Rules*. Communications of the ACM, v. 9, n. 5, p. 366–371, 1966. DOI: 10.1145/355592.365646.

- FORBELLONE, André Luiz Villar; EBERSPÄCHER, Henri Frederico. *Lógica de programação: a construção de algoritmos e estruturas de dados*. 3. ed. São Paulo: Pearson Prentice Hall, 2005.

- ISO. *ISO 5807:1985 — Information processing — Documentation symbols and conventions for data, program and system flowcharts, program network charts and system resources charts*. Genebra: International Organization for Standardization, 1985.

- MANZANO, José Augusto N. G.; OLIVEIRA, Jayr Figueiredo de. *Algoritmos: lógica para desenvolvimento de programação de computadores*. São Paulo: Érica. Consultar a edição adotada pela unidade escolar.

- TURING, Alan M. *On Computable Numbers, with an Application to the Entscheidungsproblem*. Proceedings of the London Mathematical Society, 1936–1937.

> Os livros comerciais de Forbellone e Manzano foram usados como referências bibliográficas e de organização didática. Não se reproduziram capítulos integrais nem se presumiu acesso autorizado a cópias não oficiais.

---

# 21. URLs consultadas

## Algoritmos e história

1. [Wikipedia — Algorithm](https://en.wikipedia.org/wiki/Algorithm)  
2. [Wikipedia — Al-Khwarizmi](https://en.wikipedia.org/wiki/Al-Khwarizmi)  
3. [Wikipedia — Ada Lovelace](https://en.wikipedia.org/wiki/Ada_Lovelace)  
4. [Wikipedia — Note G](https://en.wikipedia.org/wiki/Note_G)  
5. [Wikipedia — Structured program theorem](https://en.wikipedia.org/wiki/Structured_program_theorem)  
6. [Charles Babbage, Ada Lovelace, and the Bernoulli Numbers — arXiv](https://arxiv.org/abs/2301.02919)  
7. [Alan Turing — biografia introdutória](https://www.turing.org.uk/publications/lausannebio.html)  
8. [Alan Turing Scrapbook — Turing Machines](https://www.turing.org.uk/scrapbook/machine.html)  
9. [Alan Turing — Cambridge Scientific Mind](https://www.turing.org.uk/publications/cambridge1.html)  

## Python

10. [Python.org — Foreword for “Programming Python”](https://www.python.org/doc/essays/foreword/)  
11. [Khan Academy — Intro to Computer Science: Python](https://www.khanacademy.org/computing/intro-to-python-fundamentals/x5279a44ae0ab15d6%3Acomputational-thinking-with-variables/x5279a44ae0ab15d6%3Athe-programming-platform/a/course-intro)  
12. [Khan Academy — Computing](https://www.khanacademy.org/computing)  

## Algoritmos e atividades educacionais

13. [Khan Academy — Intro to Algorithms](https://www.khanacademy.org/computing/intro-to-algorithms)  
14. [Khan Academy — Programming and Boolean Logic](https://www.khanacademy.org/computing/computer-science/logic/boolean-logic/v/boolean-logic)  
15. [CS Unplugged — Sorting Networks](https://classic.csunplugged.org/activities/sorting-networks/)  
16. [CS Unplugged — livro de atividades](https://classic.csunplugged.org/documents/books/english/CSUnplugged_OS_2015_v3.1.pdf)  
17. [Code.org — Curriculum](https://code.org/en-US/curriculum)  
18. [Code.org — Getting Loopy](https://code.org/curriculum/docs/k-5/framework_course2.pdf)  
19. [Code.org — CS Fundamentals Curriculum Guide](https://code.org/curriculum/docs/csf/CSF_Curriculum_Guide_2018_smaller.pdf)  
20. [Code.org — Teaching Computer Science Fundamentals](https://support.code.org/hc/en-us/articles/26001058366093-Teaching-Computer-Science-Fundamentals-Courses-A-F)  

## Programação estruturada e fluxogramas

21. [Böhm e Jacopini — artigo de 1966](https://www.cs.unibo.it/~martini/PP/bohm-jac.pdf)  
22. [DBLP — registro bibliográfico do artigo](https://dblp.org/rec/journals/cacm/BohmJ66.html)  
23. [ISO 5807:1985 — página oficial](https://www.iso.org/standard/11955.html)  
24. [ANSI/ISO Flowchart — Common Symbols](https://higherlogicdownload.s3.amazonaws.com/AIAA/a3387074-b950-5172-7dfd-6ee742b21459_file.pdf)  

## Livros brasileiros e organização didática

25. [XI ENEM — análise de materiais de ensino de algoritmos](https://www.sbembrasil.org.br/files/XIENEM/pdf/533_1419_ID.pdf)  
26. [USP — curso com referências a Forbellone e Manzano](https://uspdigital.usp.br/apolo/apoObterAtividade?cod_oferecimentoatv=121627)  
27. [IFPB — plano de disciplina de Algoritmo e Lógica de Programação](https://estudante.ifpb.edu.br/media/cursos/38/disciplina/ALGORITMO_E_L%C3%93GICA_DE_PROGRAMA%C3%87%C3%83O_PATRIC_OK.pdf)  

---

## Encerramento

> Programar não começa quando digitamos código. Programar começa quando conseguimos transformar um problema em passos claros, decisões verificáveis e repetições controladas.