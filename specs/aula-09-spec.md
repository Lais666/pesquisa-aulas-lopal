# Spec — Aula 09: Quando o programa quebra (tratamento de erros)

**Conhecimentos:** erro de sintaxe × exceção · leitura do traceback · ValueError, ZeroDivisionError, IndexError, NameError, TypeError · `try`/`except Tipo`/`except Tipo as e`/`else`/`finally` · validação de entrada com `while True` + `try` + `break` · `raise ValueError(...)` · boas práticas
**Ambiente:** DEV CODE · projeto Colab (só células de código; título como comentário) · nada é instalado · sem Git/GitHub e sem arquivos (decisões do professor) · **Capacidades:** 11, 12 · Socioemocional: autogestão
**Deck:** `slides/aula-09/index.html` (21 slides) + `py.js` (mini-Python agora com `try`/`except` (tipo, tupla de tipos, `as`), `else`, `finally`, `raise`; tracebacks no formato do notebook) · **Pesquisa:** `aula-09/pesquisa-codex.md`
**Substitui** a versão de Git local (descartada a pedido do professor em 07/12/2026).

## Roteiro do deck
| # | id | Ideia | Interação |
|---|---|---|---|
| 1 | capa | Quando o programa quebra | ilustração SVG (código rachado com curativo) |
| 2 | gancho | Quebre esta calculadora! | turma digita dividendo/divisor e roda de verdade; acha os 2 jeitos de quebrar (ValueError, ZeroDivisionError) |
| 3 | impacto1 | Todo programa pode quebrar; o bom tem plano B | passo |
| 4 | roteiro | Agenda | — |
| 5 | tipos | Quebra antes ou durante? | classificar 4 códigos em sintaxe × exceção, com o erro real |
| 6 | trace | A mensagem de erro é uma pista | clicar nas 5 partes do traceback |
| 7 | zoo | Os 5 erros mais comuns | botão "provocar" roda e mostra a mensagem real |
| 8 | quiz1 | notas[3] → IndexError | quiz |
| 9 | impacto2 | try: tente; except: plano B (airbag) | passo |
| 10 | fluxo1 | Siga o caminho do programa | entrada 15 ou "quinze"; linhas acendem na ordem em que rodam |
| 11 | fluxo2 | except, else e finally | 3 entradas; mostra o caminho (try → … → finally) |
| 12 | quiz2 | try/except/else/finally com 5/0 | quiz |
| 13 | validar | Insista até dar certo | while True + try + break rodando ao vivo |
| 14 | raise | Provocar um erro de propósito | função sacar com raise; saque ao vivo |
| 15 | boas | Três regras de ouro | ✗/✓ em passos |
| 16 | terminal | Blinde a média (célula DEV CODE) | pergunta antes de rodar (try, except, finally…); traceback no formato do notebook |
| 17 | quiz3 | Qual except pega int("dez") | quiz |
| 18 | pratica | Desafio único: calculadora blindada | 6 passos (chefão: contar tentativas erradas); simulador roda a resposta; resposta do professor |
| 19 | relampago | 5 perguntas | pontuação |
| 20 | recap | 3 ideias | — |
| 21 | fim | Próxima: projeto final | — |

## Regras aplicadas
Sem tempos · sem instalação · termos novos apresentados na própria aula (exceção, traceback, try, except, else, finally, raise) · um único desafio · gancho interativo · conferido sem sobreposição.

## Testes (Chrome headless)
21 slides sem erro de JS; gancho: 10/2 → 5.0, "dez" → ValueError, divisor 0 → ZeroDivisionError (2 troféus); tipos 4/4; traceback 5/5; os 5 erros mostram a mensagem real; fluxo1 com "quinze" pula para o except; fluxo2: 10 e 2 → try → else → finally, 10 e 0 → except ZeroDivisionError → finally, dez → except ValueError → finally; validar: "oi", "3.5", "16" → "Você tem 16 anos."; raise: 250 → "Não deu: saldo insuficiente", 30 → 70.0; célula com 7,5 → mensagem do except; desafio: dez / 10 e 0 / 10 e 4 → 2.5 e 2 tentativas erradas; nada fora do palco.
