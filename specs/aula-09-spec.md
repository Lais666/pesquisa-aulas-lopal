# Spec — Aula 09: A máquina do tempo do código (Git local)

**Conhecimentos:** 6.1 história do versionamento (CVS → SVN → Git, Linus 2005) · 6.2 `git config`, `init`, `status`, `add`, `commit`, `log` · boas mensagens · `.gitignore`
**Ambiente:** DEV CODE · o terminal bloqueia o git, então os comandos são ensinados como conceito e a prática é feita pelo painel GitHub (abas Alterações, Commit, Histórico) · nada é instalado · sem remote/push/pull (aula 10) · sem manipulação de arquivos · **Capacidade:** 14 · Socioemocional: autogestão
**Deck:** `slides/aula-09/index.html` (19 slides) + `py.js` (roda as versões do desafio) · **Pesquisa:** `aula-09/pesquisa-codex.md`

## Roteiro do deck
| # | id | Ideia | Interação |
|---|---|---|---|
| 1 | capa | A máquina do tempo do código | ilustração SVG (linha de commits) |
| 2 | gancho | Qual é a versão que funciona? | pasta com trabalho_final_v2_agora_vai.py etc.; clicar abre o código; botão "Ver com Git" troca por 1 arquivo + 5 commits com mensagem |
| 3 | impacto1 | E se desse para voltar no tempo? | passo |
| 4 | roteiro | Agenda | — |
| 5 | historia | CVS, SVN, Git | linha do tempo em passos |
| 6 | areas | Pasta de trabalho, preparação, repositório | clicar no arquivo = add; mensagem + Commit cria a foto; "Editar arquivos" gera modificados |
| 7 | quiz1 | Onde está o arquivo depois do add | quiz |
| 8 | impacto2 | Commit é uma foto; a mensagem é a legenda | passo |
| 9 | config | git config user.name / user.email | digitar nome/e-mail atualiza comandos e o autor do commit |
| 10 | gitterm | Os comandos, um de cada vez | terminal simulado com estados reais (erro antes do init, untracked, staged, clean, log) |
| 11 | mensagens | Essa mensagem ajuda? | classificar 6 mensagens ✓/✗ com placar |
| 12 | quiz2 | Ordem add → commit | quiz |
| 13 | painel | Cada comando tem um botão | clicar no comando destaca o lugar no painel do DEV CODE |
| 14 | ignore | O que não vai na foto | marcar .venv/ e \_\_pycache\_\_/; .gitignore montado ao vivo |
| 15 | quiz3 | O que vai no .gitignore | quiz |
| 16 | pratica | Desafio único: 3 commits, 3 versões | passos + histórico clicável; cada versão roda de verdade |
| 17 | relampago | 5 perguntas | pontuação |
| 18 | recap | 3 ideias | — |
| 19 | fim | Próxima: GitHub | — |

## Regras aplicadas
Sem tempos · sem instalação · termos novos apresentados na própria aula (repositório, commit, staging, .gitignore; \_\_pycache\_\_ explicado no slide) · um único desafio · gancho interativo · conferido sem sobreposição.

## Testes (Chrome headless)
19 slides sem erro de JS; gancho mostra 5 commits; commit sem add é recusado; 2 commits nas áreas; config troca o autor; terminal: status antes do init dá erro, depois init → add → commit → edita → add → commit → log com 2 commits; mensagens 6/6; painel nas 5 posições; .gitignore certo com .venv/ e \_\_pycache\_\_/; desafio: versão 3 com Lia/15 → "Menor de idade", versão 1 → "Bem-vindo!"; nada fora do palco.
