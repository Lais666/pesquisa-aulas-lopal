# Spec — Aula 01: Pensar como um computador (Lógica e Algoritmos)

**Conhecimentos:** 1.1 Definição · 1.2 Estruturas (sequência, seleção, repetição) · 1.3 Fluxogramas
**Capacidades:** 1 (sequência lógica de passos), 4 (fluxogramas e convenções) · Socioemocional: pensamento analítico
**Deck:** `slides/aula-01/index.html` (22 slides, motor deck.js/deck.css local em `deck/`)

## Roteiro do deck
| # | id | Ideia | Interação / motion |
|---|---|---|---|
| 1 | capa | Pensar como um computador | scramble + Ken Burns na imagem |
| 2 | robo | Gancho: programar o robô a fazer sanduíche | clicar passos em ordem → executar; erro/acerto + confete |
| 3 | impacto1 | Você já executa algoritmos | entrada escalonada |
| 4 | roteiro | Agenda | passos |
| 5 | logica | Definição de lógica + silogismo | — |
| 6 | algoritmo | Definição + 4 propriedades | chips em passos |
| 7 | historia | Al-Khwarizmi → Ada → Turing → Python | linha do tempo em passos |
| 8 | quiz1 | Qual não é algoritmo? | quiz clicável + confete |
| 9 | impacto2 | Só 3 peças (Böhm-Jacopini) | máquina de escrever |
| 10 | estruturas | Sequência / Seleção / Repetição | cards pop |
| 11 | sequencia | Executar código linha a linha | depurador simulado (memória/saída) |
| 12 | selecao | if/else com idade | slider muda caminho em tempo real |
| 13 | repeticao | for range | bola em loop + contador |
| 14 | classifica | Quiz 2: classificar 6 situações | placar + confete 6/6 |
| 15 | impacto3 | Desenhar algoritmo? ISO 5807 | — |
| 16 | simbolos | 6 símbolos | SVG sendo desenhado |
| 17 | fluxo | Simulador de fluxograma (nota ≥ 7) | digita nota, nós acendem em sequência |
| 18 | quiz3 | Símbolo da decisão | quiz |
| 19 | pratica | 3 atividades (robô humano, café, semáforo) | — |
| 20 | relampago | Quiz relâmpago 5 questões | pontuação, barra, tela final |
| 21 | recap | 3 ideias para levar | — |
| 22 | fim | Próxima aula | digitação |

## Imagens (Codex CLI, gpt-5.6-sol)
capa, receita, caminhos, repeticao, fluxograma, historia — paleta off-white #F0F0EC, vermelho #D7141D, teal #0A8A94, âmbar #C26A00, sem texto.

## Notas de operação (rede de IAs)
- agy: cota esgotada em 04/12/2026 (reset ~128h) → pesquisa feita pelo codex.
- codex: modelo padrão do config (`gpt-6.1-sol`) não é aceito; usar `-m gpt-5.6-sol`. O sandbox de escrita do Windows falha → imagens ficam em `~/.codex/generated_images/<sessão>/` e texto deve sair por `-o arquivo.md`.
