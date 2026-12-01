# Briefs: composicao/animacao de 3,75 para 4/5 (ROB-36)

## Base da nota (nao inventada)
Revisao usada: `reports/elevation-battle-2026-10-17/REVIEW.md` (a mais recente com nota): composicao 3,75/5, animacao 4/5 no turno exercitado. A anterior, `reports/authored-scenes-2026-10-17/REVIEW.md`, deu composicao 3,75 e animacao 3,75. O "3,75" de `reports/latest.md` e o GOAL refere-se a essas duas. A revisao `task50-resume-2026-10-20` nao atribuiu nota nova ("nenhuma aprovacao ou nova nota"). Nota 4 so vale com nova revisao no Studio; este documento nao atribui nota.

## Prioridade (maior ganho primeiro)

| # | Mudanca | Evidencia | Nota afetada |
|---|---|---|---|
| 1 | Quebrar o terreno plano e o contorno de ilha repetido nos 3 biomas | elevation-battle REVIEW: "broad simple ground and the repeated island outline remain visible"; authored-scenes REVIEW: "common flat island/hub structure and broad ground surfaces"; composition-motion REVIEW: "broad empty areas and repetitive hub structure". Aparece em 3 revisoes seguidas. Capturas: `meadow.jpg`, `coast.jpg`, `volcano.jpg` | Composicao (unico item abaixo de 4) |
| 2 | Cena de batalha com criaturas maiores e presenca de arena | authored-scenes: "arena still presents small isolated portraits"; elevation-battle: criaturas "visibly small" em 720x239 (retrato do pet 63x63). Capturas: `battle-short.jpg`, `battle-desktop.jpg` | Composicao + animacao |
| 3 | Animacoes de ataque/hit por especie em vez de familias compartilhadas | authored-scenes: "most species share motion families"; composition-motion: "no authored species-specific attack/hit animation". Codigo: `BattleMotion.families` (30 especies em 7 familias: pounce, hop, brace, fly, coil, dragon, breach, dive) | Animacao |

Risco: o item 1 mexe em geometria validada (rampas, 6 percursos). Preservar rampas e pegadas compartilhadas (`SceneLayout`).

## Brief 1: variacao de terreno e silhueta das ilhas
Executor: Engenheiro de Gameplay (codigo) + Joao (captura no Studio).
Arquivos: `src/shared/world/Scenery.luau`, `SceneLayout.luau`, `WorldPalette.luau`, `src/server/World/Terrain.luau`, `Landscape.luau`.
Passos:
1. Em `Terrain.luau`, trocar o contorno circular/igual por contorno por bioma: prado com enseada, costa com pontas de rocha, vulcao com borda irregular. Uma semente fixa por bioma (sem aleatorio entre sessoes).
2. Adicionar 2 a 3 niveis de altura suave no solo largo (colinas baixas, terraco), sem tocar nas rampas existentes nem nas pegadas de `SceneLayout`.
3. Preencher areas vazias com agrupamentos (rochas, arbustos, corais, cristais) na `Scenery`, mantendo orcamento: abaixo de 1500 partes por mundo (hoje 573/508/388).
4. Rodar testes Luau, selene, stylua, build Rojo. Gerar tests de pegada (sem sobreposicao de cenario com rampas).
5. No Studio: repetir `ramp-traversal` nas 6 rampas (subir e descer) e capturar visao geral dos 3 biomas na mesma camera de `elevation-battle`.
Pronto quando: 3 capturas comparaveis antes/depois, 6 rampas ok, contagem de partes < 1500, contorno visivelmente diferente entre os biomas.

## Brief 2: arena de batalha com presenca
Executor: Engenheiro de Gameplay; Joao valida em 3 resolucoes.
Arquivos: `src/client/UI/` (tela de batalha, tarefa 13), `src/shared/ui/` (calculo de layout), `src/shared/visual/PetPortrait.luau`.
Passos:
1. Aumentar a area dos pets em paisagem curta: dar prioridade a altura central e reduzir paineis laterais (hoje 117 px em 720x239 apos task50, 63 px antes). Meta: >= 140 px em 720x239.
2. Adicionar chao/sombra de arena e fundo por bioma atras dos palcos transparentes, para os pets nao parecerem retratos isolados.
3. Manter controles >= 44 px e `Effects.reflowBattle`.
4. Capturar 958x540, 390x844, 320x720 e 720x239 com a mesma luta.
Pronto quando: tamanhos medidos registrados, controles >= 44 px, pets e HP visiveis nas 4 resolucoes.

## Brief 3: ataque e hit proprios por especie
Executor: Engenheiro de Gameplay.
Arquivos: `src/shared/visual/BattleMotion.luau` (+ `specs/BattleMotion.spec.luau`), `PetMotion.luau`.
Passos:
1. Comecar pelas 6 especies mais vistas no inicio (leafpup, puddlet, emberkit, abacatudo, voltibun, zapmoth). Hoje 3 delas dividem "hop"/"pounce".
2. Dar a cada uma parametros proprios (distancia, antecipacao, inclinacao, tempo de recuperacao) sem criar regra de combate. Distancias em fracao da altura do modelo.
3. Adicionar uma reacao de hit distinta por tipo (fogo, agua, planta, raio) como pose de recuo diferente.
4. Atualizar os specs: cada especie tem pose inicial e final nulas (recuperacao exata), sem NaN.
5. No Studio: gravar um turno real por especie (como `motion-runtime.json`) e confirmar recuperacao do modelo.
Pronto quando: 6 especies com movimento distinto medido, specs passando, recuperacao exata.

## O que depende do Studio / Joao
Tudo que mede nota: capturas, percurso das rampas, turno gravado. Aqui no Linux so da para codigo, testes e build. Pedir `[Windows]` via `windows-gate.mjs` quando o codigo estiver pronto. Nova nota so de nova revisao visual.
