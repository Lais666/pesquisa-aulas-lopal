# Spec — Aula 05: O programa decide (if, else, elif)

**Conhecimentos:** 3.4.1 if simples · 3.4.2 if/else · 3.4.3 if/elif/else e aninhado · 1.2.2 seleção
**Ambiente:** DEV CODE · projeto Colab · **Capacidades:** 2, 8 · Socioemocional: inteligência emocional
**Deck:** `slides/aula-05/index.html` (20 slides) + `py.js` (mini-Python com blocos) · **Pesquisa:** `aula-05/pesquisa-codex.md`

## Roteiro do deck
| # | id | Ideia | Interação |
|---|---|---|---|
| 1 | capa | O programa decide | imagem bifurcação |
| 2 | gancho | A porta secreta | turma testa números, histórico verde/vermelho, adivinha a regra (par e > 20), revela o if |
| 3 | impacto1 | Hoje ele escolhe | passo |
| 4 | roteiro | Agenda | imagem labirinto |
| 5 | se | if simples | slider de temperatura; fluxograma acende o caminho; linhas executadas/puladas |
| 6 | recuo | Indentação | liga/desliga recuo das linhas → saída muda ou IndentationError real |
| 7 | quiz1 | Linhas recuadas puladas | quiz |
| 8 | senao | if/else | slider de média; fluxograma de dois caminhos; carimbo |
| 9 | impacto2 | Três caminhos? | imagem labirinto |
| 10 | imc | elif: primeiro True vence | peso/altura → IMC; escada False/True/nem testado em sequência |
| 11 | ordem5 | A ordem importa | nota 10 nas duas versões: C × A |
| 12 | quiz2 | idade 15 | quiz |
| 13 | ninho | if dentro de if | ingresso + idade; caixas aninhadas acendem |
| 14 | erros5 | 4 erros comuns | mensagens reais do Python 3.12 |
| 15 | terminal | Calculadora (célula DEV CODE) | pergunta antes de rodar (if/elif/else/recuo); Tab = 4 espaços; erro mostra a linha |
| 16 | quiz3 | Sintaxe certa | quiz |
| 17 | pratica | Desafio único: boletim inteligente | 6 passos (comentário-título, constante MEDIA_MINIMA, input float/int, média com f-string, if/elif/else da situação, if aninhado das faltas, chefão: conceito A–D); simulador roda a resposta do professor |
| 18 | relampago | 5 perguntas | pontuação |
| 19 | recap | 3 ideias | — |
| 20 | fim | Próxima: repetição | — |

## Regras do professor aplicadas
Sem tempos · sem instalação · só termos das aulas 01–05 (laços só citados como próxima aula) · um único desafio · gancho interativo · conferido sem sobreposição.

## Testes (Chrome headless + puppeteer)
- 20 slides sem erro de JS.
- Porta secreta: 40 abre, 15/22/25 não abrem.
- `if` com 35: "Leve água" e "Bom passeio!".
- Recuo removido: IndentationError na linha 2.
- `else`: média 8 → aprovado.
- IMC 95/1.75 → else.
- Ordem dos `elif`: C × A.
- Aninhado com idade 10 → "Filme não indicado".
- Célula com 8, / e 0 → "Não dá para dividir por zero!".
- Boletim:
  - 8 e 9.5 com 4 faltas → aprovado, conceito B;
  - 10 e 10 com 12 faltas → reprovado por faltas;
  - 5 e 6 → recuperação;
  - 2 e 3 → reprovado.
- Nada fora do palco.
