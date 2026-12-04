# Spec — Aula 08: Código que gente entende (código limpo, funções, IDE e arquivos)

**Conhecimentos:** 3.8 boas práticas · 4.2/4.3 recursos da IDE · 5.1/5.2 dependências (.venv, requirements.txt, pip) · arquivos .txt
**Ambiente:** DEV CODE · projeto Colab (só células de código; título como comentário; nada é instalado pelos alunos — o pip aparece só como demonstração) · **Capacidades:** 11, 13 · Socioemocional: autonomia
**Deck:** `slides/aula-08/index.html` (20 slides) + `py.js` (mini-Python agora com `def`/`return`, escopo local, erros de argumentos, `with open(...) as`, modos r/w/a, `write`, `read`, `for` nas linhas, `strip`, `split`, `None`, escapes `\n`, FileNotFoundError e erros de modo reais; arquivos ficam em memória na página) · **Pesquisa:** `aula-08/pesquisa-codex.md`

## Roteiro do deck
| # | id | Ideia | Interação |
|---|---|---|---|
| 1 | capa | Código que gente entende | ilustração SVG |
| 2 | gancho | Decifre este código | turma vota no que o código feio faz; botão "Limpar" troca pela versão limpa |
| 3 | impacto1 | Código é lido mais do que escrito | passo |
| 4 | roteiro | Agenda | — |
| 5 | nomes | Nomes significativos | clicar nos nomes (x, p, PrecoProduto…) até achar o snake_case claro |
| 6 | pep8 | Conserte o estilo | 5 linhas: clicar conserta e mostra a regra |
| 7 | quiz1 | Qual linha segue a PEP 8 | quiz |
| 8 | coment | Comente o porquê | ✗ inútil × ✓ útil |
| 9 | impacto2 | Copiou e colou 3 vezes? | — |
| 10 | maquina | A função é uma máquina | dobro / metade / ao_quadrado; valor entra, return sai (roda de verdade) |
| 11 | refat | Escreva uma vez, use 3 | refatorar cardápio repetido em `titulo(texto)`; saída idêntica; 6 → 2 lugares |
| 12 | quiz2 | soma(2, 3) * 2 | quiz |
| 13 | ide | A IDE trabalha por você | explorador, busca com destaque, sublinhado do basedpyright com correção |
| 14 | venv | .venv, requirements.txt, pip | analogias + demonstração simulada do pip |
| 15 | terminal | Guardar no arquivo (célula DEV CODE) | pergunta antes de rodar (modos, write, def…); painel de arquivos do projeto |
| 16 | quiz3 | Qual modo acrescenta no fim | quiz |
| 17 | pratica | Desafio único: diário de notas | 6 passos (constante, 2 funções, lista, média, salvar com "a", chefão lê com "r"); simulador mostra o notas.txt |
| 18 | relampago | 5 perguntas | pontuação |
| 19 | recap | 3 ideias | — |
| 20 | fim | Próxima: Git | — |

## Regras aplicadas
Sem tempos · sem instalação (pip só demonstrado) · termos novos apresentados na própria aula (def, return, with, open) · um único desafio · gancho interativo · conferido sem sobreposição.

## Testes (Chrome headless)
20 slides sem erro de JS; gancho troca para versão limpa; nomes 3/3; PEP 8 5/5; ao_quadrado(7) = 49; refatoração com saída idêntica; erro do basedpyright corrigido; busca destaca 2 ocorrências; célula grava dois recados com "a"; diário salva 8.2 e 5.0 acumulando; nada fora do palco.
