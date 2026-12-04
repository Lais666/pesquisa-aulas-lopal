# Spec — Aula 07: Vários valores, uma variável (listas e matrizes)

**Conhecimentos:** 3.6 vetores (listas) · 3.7 matrizes
**Ambiente:** DEV CODE · projeto Colab (só células de código; título como comentário) · **Capacidades:** 10, 12 · Socioemocional: pensamento analítico
**Deck:** `slides/aula-07/index.html` (19 slides) + `py.js` (mini-Python com listas: literal, índice e índice negativo, atribuição `l[i] = x` e `m[l][c] = x`, `append`, `len`, `sum`, `max`, `min`, `in`, `for` em lista, `+` e `*` de listas, erros reais do Python 3.12) · **Pesquisa:** `aula-07/pesquisa-codex.md`

## Roteiro do deck
| # | id | Ideia | Interação |
|---|---|---|---|
| 1 | capa | Vários valores, uma variável | ilustração SVG (trem de vagões) |
| 2 | gancho | 30 alunos, 30 variáveis? | + 1 / + 10 alunos; código sem lista × com lista; média nos dois jeitos |
| 3 | impacto1 | Lista = trem de vagões | passo |
| 4 | roteiro | Agenda | — |
| 5 | idx | Índices (0 e negativos) | digita o índice → vagão acende ou IndexError real |
| 6 | quiz1 | cores[1] | quiz |
| 7 | mexer | append, trocar, len | programa cresce e roda de verdade; vagões atualizam |
| 8 | perc | for na lista: soma, maior, média | rodar devagar com caixas n/soma/maior |
| 9 | impacto2 | Linhas e colunas? | — |
| 10 | matriz | Cinema: sala[fila][cadeira] | clicar cadeira gera `sala[l][c] = "X"` e mostra as filas |
| 11 | forfor | for dentro de for | grade 3×3 acende célula por célula |
| 12 | quiz2 | m[1][0] | quiz |
| 13 | erros7 | 4 erros comuns | IndexError, índice str, `.add`, lista vazia |
| 14 | terminal | Lista de compras (célula DEV CODE) | pergunta antes de rodar (append, lista vazia…) |
| 15 | quiz3 | append + len + [-1] | quiz |
| 16 | pratica | Desafio único: jogo da velha | 6 passos; simulador com tabuleiro clicável rodando a resposta |
| 17 | relampago | 5 perguntas | pontuação |
| 18 | recap | 3 ideias | — |
| 19 | fim | Próxima: código limpo e arquivos | — |

## Regras aplicadas
Sem tempos · sem instalação · só termos das aulas 01–07 · desafio único (jogo da velha sem diagonais; chefão = conferir linhas/colunas) · gancho interativo · conferido sem sobreposição.

## Testes (Chrome headless)
19 slides sem erro de JS; índices 2/-1/5 → uva/kiwi/IndexError; mexer → len 3 e IndexError com [9]; percorrer → 39 10 7.8; cinema reserva/libera; for aninhado imprime 1–9 em 3 linhas; célula com 3 itens → "Total: 3 itens"; jogo da velha: X vence na linha 0; casa ocupada perde a vez; nada fora do palco.
