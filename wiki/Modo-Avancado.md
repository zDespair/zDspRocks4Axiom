# Modo Avançado

Marque **Advanced Mode** no topo da janela. Tudo do [Modo Fácil](Modo-Facil) continua lá; esta página só fala do que é adicionado. Os presets também são um bom ponto de partida aqui: aplique um e veja quais sliders ele usa.

No Modo Avançado escolher um preset não aplica nada até você apertar **Apply**, para não apagar suas configurações sem querer.

## Formation (formação)

Como as rochas são distribuídas.

| Opção | O que faz |
|---|---|
| Layout | *Scatter* (aleatório num raio), *Cluster* (junto da maior rocha), *Line / Ridge* (em linha), *Stack* (empilhado), *Ring* (em círculo), *Burst* (tudo saindo de um centro, como uma drusa de cristal). |
| Burst Spread / Burst Base Offset | Só no Burst. Ângulo máximo a partir da vertical e a distância de cada base até o centro. |
| Spread Radius | Raio do Scatter e do Ring; desvio lateral no Line e no Stack. |
| Spacing Min / Max | Distância entre vizinhas. Negativo = se sobrepõem. |
| Formation Rotation | Gira o layout inteiro (e a direção do Line). |
| Size Falloff | Positivo: as rochas seguintes ficam menores. Negativo: maiores. |
| Lean To Center | Inclina cada rocha para o centro (+) ou para fora (-). |
| Blend Rocks | Funde suavemente rochas que se tocam. Ignorado com Metaballs ligado. |

![Layouts](images/features/layouts.png)

![Opções de formação](images/features/formation-options.png)

## Transform

**Rotate Step**: graus por toque em R / T / Y e o passo dos anéis do gizmo.

## Rotation (por rocha)

Yaw, Tilt e Roll de cada rocha, cada um com uma Variation para dar aleatoriedade. É diferente do Transform, que gira a formação inteira.

## Shape (formato)

| Opção | O que faz |
|---|---|
| Base Shape | Boulder, Ellipsoid, Box, Octahedron, Dodecahedron, Icosahedron, Cylinder, Hexagonal Column, Cone, Pyramid, Wedge, Crystal ou Random Mix. |
| Roundness | Arredonda o formato. |
| Facet Cuts / Facet Depth | Cortes planos na rocha. É daqui que vem o visual lapidado, low-poly. |
| Taper | Positivo = topo mais fino, negativo = base mais fina (negativas dão saliência). |
| Flat Bottom | Corta a parte de baixo reta para assentar no chão. |
| Twist / Twist Variation | Torce a rocha de baixo para cima. |
| Bend / Bend Variation | Curva a rocha para o lado (chifres, paredões arqueados). |

![Formatos base](images/features/shapes.png)

![Opções de formato](images/features/shape-options.png)

![Twist](images/gifs/twist.gif) ![Bend](images/gifs/bend.gif)

## Surface Noise

| Opção | O que faz |
|---|---|
| Noise Type | Simplex fBm (ondulação natural), Ridged, Billow, Voronoi Cells, Voronoi Edges (sulcos de cinzel), Turbulence, Terraced, Chipped (faces planas, tipo pedra lascada). |
| Noise Scale | Tamanho das ondulações em blocos. |
| Noise Strength | O mesmo Surface Noise do Modo Fácil. |
| Octaves / Lacunarity / Gain | Os controles de noise fractal de sempre: camadas de detalhe, o quanto diminuem e o quanto continuam fortes. |
| Domain Warp | Retorce o noise. Bom para visual erodido, derretido. |
| Smooth Tops / Top Smoothing | Menos noise nos topos, para dar para andar (e a grama ficar bonita). |

![Todos os tipos de noise](images/features/noise-all.png)

![Opções de noise](images/features/noise-options.png)

## Layers / Strata (extra)

Layer Variation, Ledge Sharpness, Layer Direction, Layer Warp (faixas onduladas), **Layers Follow Rock Rotation** (desligado = as faixas ficam niveladas na formação toda) e **Layer Spiral** (transforma as faixas numa hélice; é o que a Spiral Mountain usa).

## Holes (buracos)

Cavidades redondas e túneis atravessando a rocha. Hole Size, Hole Spacing, Hole Density. O Alien Mountain é o exemplo extremo.

![Buracos](images/features/holes.png)

## Weathering (desgaste)

| Opção | O que faz |
|---|---|
| Edge Wear Passes / Amount | Tira blocos das quinas e arestas. |
| Smoothing Passes | Limpa pontas e buracos de um bloco só. |
| Pit Depth / Size / Density | Cavidades pequenas, tipo tafoni ou calcário erodido. |

![Desgaste](images/features/weathering.png)

## Cracks (extra)

Jaggedness (o quanto a linha da rachadura é irregular), Network Width e Network Depth.

## Top Cover (extra)

Patch Size e Edge Noise, para quando o Coverage está abaixo de 1.

## Shadow Gradient (extra)

| Opção | O que faz |
|---|---|
| Shadow Length | Até onde vai a sombra projetada (modos de sol). Mais longe = mais lento. |
| Undersides / Away From Sun | Sombreia o que está virado para baixo, ou de costas para o sol. |
| Crevices / Cracks | Sombreia cantos apertados. |
| Bottom-to-Top | Gradiente vertical, mais escuro embaixo. |
| Shadow Noise | Deixa a borda da sombra irregular. |

## Placement (extra)

| Opção | O que faz |
|---|---|
| Embed Depth | Quanto de cada rocha fica enterrado. |
| Align To Clicked Surface | A rocha cresce a partir da face clicada (paredes, tetos). |
| Min Fragment Size | Pedaços soltos menores que isso são removidos. |
| Settle Loose Pieces | Pedaços soltos por rachaduras ou erosão caem até apoiar em algo. Evita blocos flutuando. |
| Move Step | Blocos por toque nas teclas de mover. |
