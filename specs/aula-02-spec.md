# Spec — Aula 02: Falando a língua da máquina (Linguagens + ambiente Python)

**Conhecimentos:** 2.1 Princípios · 2.2 Características · 2.3 Tipos (compilada/interpretada) · 4.1 Instalação e configuração · 4.3 Recursos e interfaces
**Ambiente:** DEV CODE · projeto Colab · **Capacidades:** 13 (utilizar a IDE) · Socioemocional: autonomia
**Deck:** `slides/aula-02/index.html` (27 slides) · **Pesquisa:** `aula-02/pesquisa-codex.md`

## Roteiro do deck
| # | id | Ideia | Interação / motion |
|---|---|---|---|
| 1 | capa | Falando a língua da máquina | scramble + Ken Burns |
| 2 | gancho | Decifre a mensagem do computador | 7 bytes em binário + tabela de tradução; a turma digita as letras (erro treme), cronômetro; no fim revela “OI TURMA” e `print("OI TURMA")` + confete |
| 3 | impacto1 | Só 0 e 1 | bits embaralhando |
| 4 | linguas | O mesmo "Olá" em 4 linguagens | abas Máquina/Assembly/C/Python com código digitado |
| 4 | roteiro | Agenda | passos |
| 5 | linguagem | Definição (idioma: vocabulário, sintaxe, semântica) | — |
| 6 | principios | Sintaxe × semântica com exemplos de erro | cards |
| 7 | niveis | Escada máquina → Assembly → C → Python | degraus em passos |
| 8 | historia | 1940s → Assembly 1949 → Fortran 1957 → C 1972 → Python 1991 | linha do tempo |
| 9 | quiz1 | Tipo de erro (semântica) | quiz + confete |
| 10 | impacto2 | Quem traduz? | máquina de escrever |
| 11 | compara | Tradutora de livro × intérprete ao vivo | cards com imagens |
| 12 | simula | Erro na linha 3: compilar × interpretar | dois terminais simulados |
| 13 | cpython | .py → bytecode → PVM | cadeia animada |
| 14 | classifica | Quiz 2: Python, C, JS, Go, PHP, Rust | placar + confete |
| 15 | numeros | Por que Python (TIOBE nov/2026 20,86%, IEEE 2025) | cards |
| 16 | impacto3 | Montar a oficina | imagem cobra + caixa de ferramentas |
| 17 | ide | Bloco de notas × DEV CODE | tabela ✓/✗ |
| 18 | regras | Sem IA, sem colar, pergunta no ▶, arquivo colado apagado | cards com ícones |
| 19 | instalador | Criar o projeto (DEV CODE já instalado) + Tela Inicial clicável | só “Colab” cria o projeto (confete); os outros avisam |
| 20 | vscode | Anatomia do projeto Colab | áreas do notebook clicáveis |
| 21 | terminal | Rode a célula do jeito DEV CODE | célula editável; ▷ abre pergunta gerada do código; acertou → roda (input na célula); errou → espera 5 s e nova pergunta; editar exige responder de novo; colar bloqueado |
| 22 | erros | Colar bloqueado, errou a pergunta, pediu de novo | cards |
| 23 | quiz3 | O que acontece no ▷ | quiz |
| 24 | pratica | Desafio único “a mensagem da fileira”: cada fileira recebe uma palavra em binário (PYTHON, CODIGO, LOGICA, SENAI) com tabela de 14 letras; decifrar, mostrar com `print()` numa célula Colab + nome, responder a pergunta do DEV CODE, esconder um erro de sintaxe para o colega | abas por fileira, bytes animados, célula modelo com “??????”, botão “mostrar resposta (professor)” |
| 25 | relampago | 5 perguntas | pontuação |
| 26 | recap | 3 ideias | — |
| 27 | fim | Próxima: variáveis e tipos | — |

## Imagens (Codex, gpt-5.6-sol)
capa, maquinas, compilador, interpretador, oficina, python-ferramentas.

## Pendências de verificação
- Números do slide 15 vêm da pesquisa do Codex (TIOBE nov/2026); conferir no site antes da aula.

## Testes feitos
- Navegador real (Edge + puppeteer): 27 slides sem erro de JS; fluxo da célula testado (pergunta → acerto → input "Ana" → saída; erro → aviso de espera).
- Desafio do slide 2 testado: letra errada treme e limpa; 7 letras certas revelam a mensagem e o print.

## Regras do professor
- Sem tempo nas atividades, sem instalação (DEV CODE já está nos computadores), só termos vistos na aula, um único desafio na prática.
