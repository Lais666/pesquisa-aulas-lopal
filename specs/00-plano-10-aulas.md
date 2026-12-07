# Plano do curso — Lógica de Programação e Algoritmos (Python) · 75h · 10 aulas

**Objetivo da UC:** proporcionar capacidades básicas e socioemocionais para desenvolver algoritmos, por meio de lógica de programação e versionamento, para resolução de problemas.
**Linguagem:** Python 3 · **IDE:** [DEV CODE](https://github.com/igorcacerez/devcode), sempre no projeto **Colab (notebook Python)** · **Sem Git/GitHub** (decisão do professor, 07/12/2026: versionamento fica fora do curso)

> **Ambiente padrão (decisão do professor, 04/12/2026):** todas as práticas acontecem no DEV CODE, em notebooks Colab (`aula.ipynb`). O DEV CODE não tem IA, bloqueia copiar/colar e faz uma pergunta sobre o código antes de cada execução; os slides devem treinar esse fluxo (simular a pergunta, usar só células de código — o DEV CODE não tem célula Markdown; títulos viram comentários com #).
**Carga:** 75h ÷ 10 aulas ≈ 7h30 por encontro (teoria curta + muita prática + quiz por bloco).

## Mapa capacidades × aulas

| Aula | Tema | Conhecimentos (plano) | Capacidades técnicas | Socioemocional foco |
|---|---|---|---|---|
| 01 | Pensar como computador: lógica e algoritmos | 1.1, 1.2 (1.2.1–1.2.3), 1.3 | 1, 4 | Pensamento analítico |
| 02 | Linguagens de programação e o ambiente Python | 2.1, 2.2, 2.3 (compilada/interpretada), 4.1, 4.3 | 13 | Autonomia |
| 03 | Variáveis, constantes, tipos e entrada/saída | 3.1, 3.2, 3.3.1, tipos de dados | 5, 12 | Autogestão |
| 04 | Operadores aritméticos e lógicos | 3.3.2, 3.3.3 | 6, 7 | Pensamento analítico |
| 05 | Decisões: if simples, composto e encadeado | 3.4 (3.4.1–3.4.3), 1.2.2 | 2, 8 | Inteligência emocional |
| 06 | Repetição: for (contador) e while (condicional) | 3.5 (3.5.1, 3.5.2), 1.2.3 | 3, 9 | Autogestão |
| 07 | Vetores (listas) e matrizes | 3.6, 3.7 | 10, 12 | Pensamento analítico |
| 08 | Código limpo, funções, IDE e dependências | 3.8, 4.2, 4.3, 5.1, 5.2 | 11, 13 | Autonomia |
| 09 | Tratamento de erros: try/except | erros de sintaxe × exceções, leitura do traceback, try/except/else/finally, validação de entrada, raise | 11, 12 | Autogestão |
| 10 | Projeto final: Cantina da escola | revisão integrada (1.x–3.x, funções, try/except), planejamento, depuração e testes | 1–13 | Todas |

Com a retirada de Git/GitHub, a capacidade 14 (versionamento) e os conhecimentos 6.x/7.x ficam sem aula — decisão do professor.

## Estrutura padrão de cada aula
1. **Gancho** (slide dinâmico/desafio interativo) — 15 min
2. **Blocos de conteúdo** (2–4), cada um terminando em **QUIZ** clicável no slide
3. **Mão na massa** (exercícios em Python / fluxograma)
4. **Desafio da aula** + quiz final
5. Encerramento: recap em 3 frases

## Detalhe por aula
- **01** — O que é lógica; algoritmo do dia a dia (receita, GPS); sequência, seleção, repetição; fluxograma (símbolos ANSI/ISO 5807: terminal, processo, decisão, entrada/saída, conector, seta). Prática: fluxograma do café / do semáforo; jogo "robô obediente". Ferramenta: draw.io / Whimsical.
- **02** — Linguagem de máquina → alto nível; princípios (sintaxe, semântica); compilada × interpretada (C × Python); instalar o DEV CODE (Python 3 marcado em “Ferramentas das aulas”); criar projeto Colab; primeira célula respondendo a pergunta do DEV CODE.
- **03** — `input()`, `print()`, f-strings; int, float, str, bool; `type()`, conversão; constantes por convenção MAIÚSCULA; nomes de variáveis.
- **04** — `+ - * / // % **`, precedência; `== != > < >= <=`; `and or not`, tabela-verdade; atribuição `= += -=`.
- **05** — `if`, `if/else`, `if/elif/else`, aninhado; indentação; exercícios: aprovado/reprovado, IMC, calculadora.
- **06** — `for` + `range()`, `while`, contador/acumulador, `break`/`continue`; jogo de adivinhação.
- **07** — listas, índices, `append`, percorrer com for; matrizes como lista de listas; jogo da velha.
- **08** — PEP 8, nomes significativos, funções curtas, comentários úteis; `.venv` e `requirements.txt` do projeto DEV CODE, `pip install` (liberado no terminal); recursos da IDE (Explorador, busca, erros do basedpyright). Sem manipulação de arquivos (decisão do professor).
- **09** — erro de sintaxe × exceção; ler o traceback (de baixo para cima: tipo, descrição, linha); ValueError, ZeroDivisionError, IndexError, NameError, TypeError; `try`/`except Tipo`/`as e`/`else`/`finally`; `while True` + `try` + `break` para validar entrada; `raise ValueError(...)` em função; boas práticas (except específico, try pequeno, mensagem que ajuda). Desafio: calculadora blindada.
- **10** — projeto final "Cantina da escola": programa de menu (while True) com listas paralelas NOMES/PRECOS, pedido com append/pop, funções mostrar_cardapio e calcular_total, try/except nas entradas e 10% de desconto acima de R$ 30; planejar (entrada/processamento/saída, fluxograma), construir em 5 etapas testando cada uma, depurar, testar casos extremos, checklist, rubrica e apresentação.

## Fontes do conteúdo antigo
Aulas existentes do professor: Canva (pasta FAHBBYwI31Y) — servem de referência; os slides são refeitos em HTML animado.
