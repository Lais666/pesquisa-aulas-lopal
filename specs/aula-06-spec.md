# Spec — Aula 06: De novo e de novo (for, while, break, continue)

**Conhecimentos:** 3.5 estruturas de repetição (for, range, while, contador, acumulador, break/continue) · 1.2.3 repetição
**Ambiente:** DEV CODE · projeto Colab (só células de código; título como comentário) · **Capacidades:** 2, 8
**Deck:** `slides/aula-06/index.html` (19 slides) + `py.js` (mini-Python com laços) · **Pesquisa:** `aula-06/pesquisa-codex.md`

## Roteiro do deck
| # | id | Ideia | Interação |
|---|---|---|---|
| 1 | capa | De novo e de novo | ilustração SVG |
| 2 | gancho | Escrever 100 vezes no quadro | à mão × `for range(100)` com placar |
| 3 | impacto1 | Repetir sem copiar | passo |
| 4 | roteiro | Agenda | — |
| 5 | rng | range(início, fim, passo) | inputs + chips |
| 6 | quiz1 | range(1, 5) | quiz |
| 7 | mesa | Teste de mesa: soma 1..5 | tabela passo a passo (acumulador) |
| 8 | impacto2 | E sem saber quantas voltas? | — |
| 9 | senha | while da senha | terminal interativo |
| 10 | infinito | Laço infinito | liga/desliga `x += 1` |
| 11 | forwhile | for × while | comparação |
| 12 | quiz2 | x -= 3 | quiz |
| 13 | pula | break e continue | chips 1–10 |
| 14 | terminal | Tabuada (célula DEV CODE) | pergunta antes de rodar |
| 15 | quiz3 | break no 4 | quiz |
| 16 | pratica | Desafio único: adivinhe o número (2 jogadores) | 6 passos; simulador |
| 17 | relampago | 5 perguntas | pontuação |
| 18 | recap | 3 ideias | — |
| 19 | fim | Próxima: listas | — |

## Regras aplicadas
Sem tempos · sem instalação · só termos das aulas 01–06 · desafio único e simples · gancho interativo · conferido sem sobreposição.

## Testes (Chrome headless)
19 slides sem erro de JS; range 1..5 e com passo; mesa → 15; senha em 3 tentativas; guarda de laço infinito; break → 1–5, continue → ímpares; tabuada do 7; jogo acerta em 3 e "Fim de jogo" após 5; nada fora do palco.
