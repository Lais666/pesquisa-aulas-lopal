# Spec — Aula 04: Contas e comparações (operadores)

**Conhecimentos:** 3.3.2 Operadores aritméticos · 3.3.3 Operadores lógicos/relacionais · atribuição composta
**Ambiente:** DEV CODE · projeto Colab · **Capacidades:** 6, 7 · Socioemocional: pensamento analítico
**Deck:** `slides/aula-04/index.html` (22 slides) · **Pesquisa:** `aula-04/pesquisa-codex.md`

## Roteiro do deck
| # | id | Ideia | Interação / motion |
|---|---|---|---|
| 1 | capa | Contas e comparações | scramble + imagem |
| 2 | gancho | `print(8 / 2 * (2 + 2))` | turma escolhe 1 / 16 / 16.0, roda a célula e vê 16.0; expressão editável |
| 3 | impacto1 | O Python não chuta. Segue regras. | passo |
| 4 | roteiro | Agenda | passos + imagem balança |
| 5 | calc | 7 operadores aritméticos | A e B editáveis, botão por operador mostra o resultado, o tipo e ZeroDivisionError |
| 6 | pizza | `//`, `%` e `/` | pizza SVG com fatias e amigos ajustáveis, mostra quanto cada um come e a sobra |
| 7 | ordem | Precedência | escada de 4 níveis; 3 expressões resolvidas passo a passo |
| 8 | quiz1 | `10 - 2 * 3` | quiz |
| 9 | impacto2 | Programas também comparam | imagem balança |
| 10 | balanca | `== != > < >= <=` | A/B editáveis + exemplos prontos; balança inclina; TypeError entre str e int |
| 11 | igual | `=` guarda, `==` pergunta | cards |
| 12 | vf | Quiz 2: True ou False? | 8 cartões com explicação ao acertar |
| 13 | impacto3 | Duas condições? | imagem portas lógicas |
| 14 | lampada | and / or / not | chaves A/B, lâmpada acende, tabela-verdade com a linha atual destacada |
| 15 | cinema | Caso real | idade (slider), ingresso, estudante; expressão resolvida passo a passo; catraca |
| 16 | placar | `+= -= *=` | linha a linha, placar animado e a forma longa |
| 17 | terminal | Célula DEV CODE: quanto cada um paga | pergunta antes de rodar (operadores, tipos, and/or); mini-intérprete com precedência, comparações e lógica |
| 18 | quiz3 | `nota >= 6 and nota < 9` | quiz |
| 19 | pratica | Desafio único: o rolê da pizza | 6 passos (constantes, input com conversão, `* // % += /`, `<=`, chefão com `and`); saída modelo calculada; resposta do professor |
| 20 | relampago | 5 perguntas | pontuação |
| 21 | recap | 3 ideias | — |
| 22 | fim | Próxima: decisões (if) | — |

## Regras do professor aplicadas
Sem tempos nas atividades · nada de instalação · só termos das aulas 01–04 (o if só aparece como teaser) · um único desafio · gancho interativo de verdade · conferido no navegador, sem sobreposição.

## Imagens (Codex, gpt-5.6-sol)
capa (calculadora-máquina), balanca (comparação), portas (circuito E/OU com lâmpada).

## Testes (Chrome headless + puppeteer)
- 22 slides sem erro de JS.
- Intérprete:
  - `8/2*(2+2)` → 16.0;
  - `-7//2` → -4;
  - `-7%3` → 2;
  - `-2**2` → -4;
  - `1<2<3` → True;
  - `"a"<1` → TypeError;
  - `10/0` → ZeroDivisionError.
- Calculadora: 17 e 5 em todos os operadores, e % 0.
- Pizza: 10 fatias e 4 amigos → 2 para cada, sobram 2.
- Balança: "5" e 5.
- V/F: 8/8.
- Lâmpada com or.
- Catraca sem ingresso → barrado.
- Placar → 24.
- Célula com 60 e 4 → "Cada um paga 15.0" e True.
- Nenhum elemento fora do palco.
