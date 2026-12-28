# Opções de Cada Ferramenta

Para que serve cada seção da janela. Os nomes são os do mod, em inglês. Toda seção tem seu **Reset**, e passar o mouse numa opção mostra uma dica.

Só o Rocks tem [Modo Fácil](Modo-Facil) e [Modo Avançado](Modo-Avancado). As outras mostram apenas as opções que o Type escolhido usa.

## A mesma ordem em todas

Desde a 3.83.0 toda janela desce do mesmo jeito: em cima o que você muda o tempo todo, no fim o que se ajusta uma vez só.

| | O que fica ali |
|---|---|
| 1. Botões | Place, Cancel ou Remove Last Point, Reroll, Hold This One |
| 2. **Type**, depois **Preset** | Com os blocos da construção, **Reset Colors** e **Show 4 Versions** logo embaixo |
| 3. **Favorites & My Presets** | Começa fechado |
| 4. **Points**, **Area Size** | Só nas ferramentas de pontos ou cantos |
| 5. **Shape & Size** | Planta, comprimento, largura, andares, altura |
| 6. Cores e blocos | **Palette & Ruins**, **Change Single Blocks** e depois as listas completas em **Blocks** |
| 7. Estilo | Telhado, paredes, fachada, árvores, água, detalhes: o que o Type tiver |
| 8. **Placement** | Rotação, altura, chão, blocos existentes |
| 9. **Seed & Variation** | A seed e o quanto uma nova muda |
| 10. **Technical** | Opacidade do preview, passo de mover e girar, Block Noise, **Blocks From**, imagens, carregar chunks, blacklist, wiki, **Reset All** |

Dentro de cada seção vale o mesmo: tamanhos e quantidades primeiro, depois as escolhas, depois o que liga e desliga, e o ajuste fino por último.

## Em todas as ferramentas com preview

| Seção | Serve para |
|---|---|
| Blocks | Trocar qualquer bloco. As listas aceitam vários, cada um com uma porcentagem. |
| Placement | **Clicked Block Is** (qual parte da construção fica no bloco clicado), **Front Looks At Me** (a frente vira para você), girar, manter blocos existentes. |
| Seed | **New Seed On Every Click** começa ligado. Uma seed digitada por você desliga essa opção, então ela fica. **Variety**, **Random Shapes** e **Build Variation** também estão aqui. |
| Technical | Opacidade do preview, Move Step, Rotation Step, Block Noise, Blocks From, Reset All. |

**Settle Into The Ground** (Structures e Utilities, começa ligado):

- O piso ou o quintal fica no nível do chão clicado, e dá para entrar sem pular.
- Grama, terra e cascalho que vinham com o preset não são colocados. Caminhos, piscinas e calçadas ficam.
- Quando o piso é mais alto, a construção ganha degraus na frente da porta, com os blocos dela. Escadarias feitas de blocos inteiros viram escadas de verdade.
- Um salão sem nenhuma entrada ganha uma porta: dupla em parede de largura par, simples em parede ímpar pequena, e arco aberto em parede ímpar grande. Quando dá, os cômodos vizinhos são ligados por dentro.
- Em terreno inclinado, esses degraus continuam descendo até encostar no chão. Precisa do **Extend To Ground** ligado e de giro em ângulo reto.
- Desligado: a construção fica em cima do chão, como no preset.

Terrain, Structures e Utilities também têm **Extend To Ground**, que preenche o vão embaixo da construção em chão irregular.

As ferramentas de pontos (Rivers & Paths, Area Builder, Biome Land, Cloth) sorteiam uma seed no **primeiro** ponto e ficam com ela enquanto você marca os outros. **Reroll** sorteia outra a qualquer momento.

**Hold This One**, embaixo do botão Place em Structures, Utilities, Trees e Terrain: os cliques só movem o preview, até você colocar ou cancelar.

Toda ferramenta também tem **Favorites & My Presets**:

- **Favoritos**: aperte **+** ao lado de um preset no menu. Os favoritos aparecem primeiro, e esta seção lista os de todos os Types.
- **Seus presets**: digite um nome e aperte **Save These Options** para guardar todas as opções, com blocos e seed. Clique no nome para carregar. Os arquivos ficam em `config/zdsp4axiom/presets`, então dá para copiar para outro computador. No Rocks, as listas de blocos de sombra e cobertura não são salvas.

**Show Pictures** (em Technical): o menu de presets mostra uma imagem pequena de cada um, e uma maior ao passar o mouse. Desmarque para ter só a lista.

## Terrain

| Seção | Serve para |
|---|---|
| Shape & Size | Escolher relevo, tamanho, altura, erosão, rugosidade e borda. |
| Colours Of The Land, Blocks | Cores novas para rocha, chão e terra juntos, ou bloco por bloco. |
| Squares, Glitch & Walking | Deixar quadrado, quebrado ou fácil de andar, ou apagar chunks quadrados. |
| Relief Details | Mudar o que é próprio daquele relevo (vulcão, dunas, terraços, arena...). |
| Landmarks | Adicionar formações grandes, como lajes inclinadas e arcos. |
| Rocks, Caves & Snow | Quantidade e tamanho das rochas, cavernas, linha da neve. |
| Surface | Camadas, rachaduras, grama e rocha nas encostas. |
| Meadow (Plants) | Grama e flores. |
| Decay | Pedaços se desfazendo, em níveis de 1 a 5. |
| Light | Sombras pintadas com blocos mais escuros. |
| Technical > Blacklist Blocks | Blocos que ele nunca deve usar. |

## Rivers & Paths

| Seção | Serve para |
|---|---|
| Type | Rio, riacho, estrada, rua, ferrovia, trilha, linha de energia, ou muro e cerca. |
| Shape & Size | Largura, profundidade, **Route** (reta, seguindo o chão ou com curva natural), curvas e inclinação. Na linha de energia: altura, distância, fios e curva dos fios. |
| River | Água corrente, cachoeiras, pedras, plantas e margens. |
| Details | Faixas, calçadas, postes, estrada gasta e atalhos na grama. |

Veja [Construtor de Áreas](Construtor-de-Areas) e [Construtor de Tecidos](Construtor-de-Tecidos) para as opções dessas ferramentas.

## Trees: árvores, arbustos e cogumelos

| Seção | Serve para |
|---|---|
| Mode | Embaixo do preset. Uma árvore por vez, ou **Brush** para várias. O Brush pode misturar presets. |
| Shape & Size | Forma, altura, tronco, começo da copa, inclinação e raízes. Arbustos e cogumelos têm as medidas deles. |
| Colours | Cores prontas para a planta inteira. |
| Branches | Quantidade, ângulo, comprimento e níveis. **Tiers** nos pinheiros, **Crown Form** nas cartoon. |
| Crown | Largura, tufos, densidade e folhas penduradas. |
| Details | Acabamento com slabs e escadas, chão em volta da base. |

## Palette & Ruins (Structures e Utilities)

**Palette** troca a madeira, a pedra e os blocos pintados da construção toda por um conjunto pronto, escuro por escuro e claro por claro. Vidro, luzes, metal e plantas ficam. **Original** volta aos blocos do preset.

![Uma casa nas 14 paletas](images/features/palettes.png)

**Ruin Level** vai de 0 (desligado) a 5. Os níveis baixos quebram vidros, abrem buracos e põem musgo. Os altos deixam as paredes de baixo, com entulho em volta. A seed muda onde quebra.

![Níveis de ruína de 0 a 5](images/features/ruins.png)

Os dois continuam ligados quando você escolhe outro preset.

### Paletas com as cores

![Uma casa em 12 paletas, um castelo em 12, e árvores](images/features/generated-palettes.png)

- Toda paleta, estilo de blocos e menu de cor mostra as cores ao lado do nome. Numa construção, os quadradinhos mostram no que os blocos **dela** se transformam.
- **Blocks of this build**, abaixo dos presets: os blocos principais do que está na tela. Pare o mouse num quadradinho para ver o nome.
- **Generate Palettes** cria oito novas para clicar; aperte de novo para outras oito. Está em Structures, Utilities, nas ferramentas de área, em Terrain (rocha, chão e terra juntos, ou uma lista só), Trees, Rocks e nos cânions.
- **Every Copy Another Palette** (Layout & Flying) e **Every House Another** (vilas e ruas) dão cores próprias a cada construção.
- 29 paletas prontas.

## Structures

| Seção | Serve para |
|---|---|
| Shape & Size | Planta (quadrada, L, T, U...), comprimento, largura, alas, andares e a altura deles. |
| Walls & Windows | Janelas, madeira, venezianas, jetty (andar saliente), base, janelas em arco, escada externa. |
| Roof | Forma, inclinação, beiral, pontas e chaminés. |
| Additions | Torre de escada, varanda, janelas salientes e anexos. |
| Facade, Balconies | Janelas, pilastras, faixas e sacadas dos prédios. |
| Inside | Cômodos, vazio atrás das janelas, paredes mais grossas. |
| Depth & Relief | Janelas fundas, walls nas quinas e colunas, rodapés. |
| Seed & Variation | O quanto cada seed nova muda: tamanhos, planta, telhado, varanda, torres. |

**Recessed Panels** (Timber Houses com Jetty) recua as paredes um bloco entre as vigas, e a madeira fica saliente. Começa ligado.

## Utilities

| Type | Seções principais |
|---|---|
| Ship | Shape & Size, Masts & Sails, Water |
| Airship | Balloon, Ship |
| Submarine | Shape & Size, Tower & Deck, Fins & Propeller, Inside & Water |
| Road Vehicle | Vehicle, e Side by Side para estacionar vários em fila |
| Harbor & Village Parts | Piece |
| Bridge | Shape & Size, Structure, Deck & Details, Underside & Details |
| Letters & Words | Text, Blocks Of The Letters, Behind The Letters, How It Stands, Light |
| Billboard / Sign | Content & Neon, Shape & Size, LED Rows |
| Maze | Shape & Size, Layout, Details |
