# Spec — Aula 10: Projeto final — Cantina da escola

**Conhecimentos:** revisão integrada de tudo (algoritmo/fluxograma, variáveis e constantes, operadores, if/elif/else, while/for, listas, funções, try/except, PEP 8) aplicada num único programa · planejamento · construção em etapas · depuração · testes de casos extremos
**Ambiente:** DEV CODE · projeto Colab (só células de código; título como comentário) · nada é instalado · sem Git/GitHub, sem arquivos, sem dicionários · **Capacidades:** 1–13 · Socioemocional: todas
**Deck:** `slides/aula-10/index.html` (21 slides) + `py.js` (o mesmo da aula 09) · **Pesquisa:** `aula-10/pesquisa-codex.md`

## O projeto
Programa de menu (`while True`): 1 cardápio, 2 adicionar item, 3 pedido e total, 4 remover o último, 0 fechar a conta. Listas paralelas `NOMES`/`PRECOS`, lista `pedido` (append/pop), funções `mostrar_cardapio()` e `calcular_total(pedido)`, `try/except ValueError` no menu e no item, 10% de desconto acima de `DESCONTO_MINIMO = 30`. Construído em 5 etapas, todas geradas do mesmo código e testadas.

## Roteiro do deck
| # | id | Ideia | Interação |
|---|---|---|---|
| 1 | capa | Projeto final: Cantina da escola | ilustração SVG (cardápio e copo) |
| 2 | gancho | Faça seu pedido! | o programa pronto rodando ao vivo |
| 3 | impacto1 | Você já aprendeu tudo o que precisa | passo |
| 4 | roteiro | Agenda | — |
| 5 | ferramentas | Caixa de ferramentas | 8 cartões abrem o trecho da cantina que usa cada conteúdo |
| 6 | planejar | Entrada, processamento ou saída? | classificar 6 itens |
| 7 | fluxo | Fluxograma do menu | montado em passos; laço do while destacado |
| 8 | quiz1 | O que repete o menu | quiz |
| 9 | etapas | Construa em 5 etapas | abas 1–5: linhas novas de cada etapa + testar o programa até aquela etapa |
| 10 | quiz2 | calcular_total([1, 2]) | quiz |
| 11 | depurar | Detetive de erros | 3 bugs reais (IndexError, TypeError, input sem int) com o erro rodando e 3 correções |
| 12 | testes | Usuário bagunceiro | 6 casos extremos rodados no programa final (6/6) |
| 13 | quiz3 | Total exatamente 30 tem desconto? | quiz |
| 14 | requisitos | Checklist do projeto | 8 itens marcáveis |
| 15 | rubrica | Como será avaliado | tabela com 4 critérios × 3 níveis |
| 16 | terminal | Comece pela etapa 1 (célula DEV CODE) | pergunta antes de rodar |
| 17 | pratica | Desafio único: o projeto | 6 passos (chefão: desconto); simulador; resposta do professor em 2 colunas |
| 18 | apresentar | Mostre para a turma | 4 passos |
| 19 | relampago | 5 perguntas | pontuação |
| 20 | recap | O que você leva do curso | — |
| 21 | fim | Parabéns, você programa | — |

## Regras aplicadas
Sem tempos · sem instalação · nenhum termo novo (só revisão) · um único desafio (o projeto) · gancho interativo · conferido sem sobreposição.

## Testes (Chrome headless)
21 slides sem erro de JS; gancho roda o programa (letra no menu tratada, Coxinha → R$ 7.0); ferramentas 8/8; planejar 6/6; as 5 etapas rodam; bugs mostram IndexError, TypeError e "Opção inválida."; testes 6/6 (30.0 sem desconto, 31.5 com desconto, 0.0 vazio); requisitos 8/8; célula roda a etapa 1; projeto: Pão de queijo → R$ 4.5; nada fora do palco.
