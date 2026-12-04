# Spec — Aula 03: Caixas com etiqueta (variáveis, tipos e entrada/saída)

**Conhecimentos:** 3.1 Variáveis · 3.2 Constantes · 3.3.1 Atribuição · tipos de dados (int, float, str, bool)
**Ambiente:** DEV CODE · projeto Colab · **Capacidades:** 5, 12 · Socioemocional: autogestão
**Deck:** `slides/aula-03/index.html` (24 slides) · **Pesquisa:** `aula-03/pesquisa-codex.md`

## Roteiro do deck
| # | id | Ideia | Interação / motion |
|---|---|---|---|
| 1 | capa | Caixas com etiqueta | scramble + imagem |
| 2 | gancho | O Python sabe somar? `print(idade + idade)` | turma escolhe o palpite (40 / 2020 / erro), roda a célula com a própria idade, revela `"20" + "20" = "2020"` |
| 3 | impacto1 | "20" e 20 são diferentes | passo |
| 4 | roteiro | Agenda | passos + imagem caixas |
| 5 | variavel | Variável = nome + valor (caixa com etiqueta) | código |
| 6 | memoria | Dentro da memória | ▶ linha a linha cria/substitui caixas coloridas por tipo |
| 7 | nomes | Quiz 1: esse nome vale? | 8 cartões vale/não vale + regras |
| 8 | constantes | Variável × constante (MAIÚSCULAS) | cards |
| 9 | impacto2 | Cada valor tem um tipo | máquina de escrever |
| 10 | tipos | int, float, str, bool | 4 cards coloridos |
| 11 | lab | Laboratório type() | clica num valor → `<class '...'>` |
| 12 | separa | Quiz 2: cada valor na sua caixa | clica valor → caixa certa, confete |
| 13 | impacto3 | Programa bom conversa | imagem conversa |
| 14 | io | print() e input() | exemplos com saída |
| 15 | sempretexto | Por que deu 2020? input() devolve str | passos |
| 16 | conversao | Máquina de conversão int()/float()/str() | valor editável; mostra resultado ou ValueError |
| 17 | erros | ValueError, TypeError, NameError | cards com mensagens reais |
| 18 | fstring | f-string ao vivo | campos nome/idade atualizam o código e a saída |
| 19 | terminal | Conserte a soma (célula DEV CODE) | pergunta antes de rodar; mini-intérprete com input/int/float/str/type/f-string/+ e erros reais |
| 20 | quiz3 | Altura como decimal = float(input()) | quiz |
| 21 | pratica | Desafio único: a ficha do personagem | 6 passos (constante JOGO, input com conversão, bool, f-string + type(), chefão nível+1); ficha modelo sorteável; resposta do professor |
| 22 | relampago | 5 perguntas | pontuação |
| 23 | recap | 3 ideias | — |
| 24 | fim | Próxima: operadores | — |

## Regras do professor aplicadas
Sem tempos nas atividades · nada de instalação · só termos das aulas 01–03 · um único desafio · gancho interativo de verdade · conferido sem sobreposição no navegador.

## Imagens (Codex, gpt-5.6-sol)
capa (estante de caixas), caixas (formatos = tipos), conversao (máquina, reserva), conversa (aluno × computador).

## Testes (Edge headless + puppeteer)
24 slides sem erro de JS; gancho com 17 → "1717"; memória cria 4 caixas e substitui idade; separação completa; int("abc") → ValueError; célula responde a pergunta e roda `int(input())` → "O dobro de 20 é 40" e `<class 'int'>`; nenhum elemento fora do palco 1600×900.
