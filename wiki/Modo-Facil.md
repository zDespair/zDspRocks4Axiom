# Modo Fácil

É o que aparece quando você abre a ferramenta. Se você usa mais os presets e ajusta poucas coisas, não precisa sair dele. Tudo abaixo está na mesma ordem da janela da ferramenta.

No jogo, passe o mouse em qualquer opção para ver uma dica rápida (em inglês, como o resto do mod).

## Topo da janela

- **Place / Cancel / Reroll**: o mesmo que Enter, Delete e uma seed nova. Só aparecem com um preview na tela.
- **Wiki**: abre esta wiki no navegador.
- **Reset All**: volta tudo para o padrão. As listas de blocos de sombra e de cobertura continuam.
- **Advanced Mode**: mostra todas as opções. Veja [Modo Avançado](Modo-Avancado).
- **Preset**: numerado igual à [Galeria de Presets](Galeria-de-Presets). No Modo Fácil ele é aplicado assim que você escolhe.
  É a parte principal do mod. Se for mexer em uma opção só, que seja esta.
- **Scale**: aumenta ou diminui a formação inteira. O botão **1.0** volta ao normal.

## Rochas

- **Rock Count**: quantas rochas por clique. Alguns presets vêm com uma rocha só (Badlands, Yardangs, Slanted Rocks...). Aumente para fazer uma fileira ou um campo.
- **Surface Noise**: o quanto a superfície é áspera, em blocos. 0 é liso.

![Surface Noise](images/gifs/noise-strength.gif)

- **Metaballs**: as rochas derretem umas nas outras com pontes suaves, em vez de só encostar.
  - **Metaball Radius**: rochas mais perto que isso começam a se juntar.
  - **Metaball Threshold**: menor deixa tudo mais gordo e mais fundido. 0.50 mantém uma rocha sozinha do tamanho normal.
  - **Metaball Blobs** / **Blob Size**: bolotas extras grudadas nas rochas.
  - **Adapt To Terrain**: as rochas também se fundem com o chão de verdade embaixo do preview. Mais sobre isso em [Dúvidas](Duvidas).

![Metaballs](images/features/metaballs.png)

![Metaball Radius](images/gifs/metaball-radius.gif)

![Metaball Threshold](images/features/metaball-threshold.png)

## Size (tamanho em blocos)

Height (altura), Width (largura) e Length (comprimento), cada um com Min e Max. Cada rocha sai com um tamanho aleatório entre os dois. São os valores com Scale 1.0.

## Transform (preview)

- **Face Player Direction**: ligado por padrão. O preview vira para onde você está olhando no clique.
- **Rotate Yaw / Pitch / Roll**: gira a formação inteira. É o mesmo que os anéis do gizmo e as teclas R / T / Y.
- **Reset Rotation**: volta para 0 / 0 / 0.

![Rotação](images/features/rotation.png)

## Layers (camadas)

Faixas de rocha sedimentar com pequenas saliências, como um paredão de pedra empilhada.

- **Layer Thickness**: espessura de cada faixa.
- **Ledge Depth**: o quanto cada faixa entra para dentro.
- **Layer Tilt**: 0 é reto, valores maiores inclinam as faixas.

![Opções de camadas](images/features/layers-options.png)

![Layer Tilt](images/gifs/layer-tilt.gif)

## Cracks (rachaduras)

- **Crack Count**: 0 desliga. O resto só aparece quando é maior que 0:
  - **Crack Orientation**: Random, Vertical, Horizontal ou Follow Layers (segue as camadas).
  - **Crack Width** (largura), **Crack Length** (comprimento), **Crack Depth** (profundidade; 0 atravessa a rocha).
- **Crack Network**: uma rede de rachaduras finas, tipo lama seca ou placas. **Network Cell Size** é o tamanho das placas.
- **Protect Top Cover From Cracks**: mantém a grama do topo inteira.

![Opções de rachaduras](images/features/cracks-options.png)

![Crack Count](images/gifs/crack-count.gif)

## Erosion (erosão, mais lento)

Tudo desligado por padrão. Cada uma deixa a geração mais lenta, principalmente nos presets grandes.

- **Adapt To Terrain**: a erosão usa o terreno de verdade como chão, então os detritos e o sedimento caem nele.
- **Thermal (Talus)**: blocos soltos escorregam das partes íngremes e se acumulam embaixo. *Iterations* = quantas vezes roda, *Talus Steepness* = a inclinação máxima que fica de pé (1 = 45°).
- **Hydraulic (Rain)**: a chuva cava sulcos e deixa sedimento no pé da rocha. *Rain Amount*, *Erosion Strength*, *Deposit Sediment*.
- **Wind (Sandblast)**: o vento come um lado da rocha, mais perto do chão. *Wind Direction* (0 = soprando para o sul), *Strength*, *Passes*, *Low Focus*.
- **Coastal (Wave Notch)**: corta um sulco em volta da base, como as ondas fazem. *Water Level* (blocos acima do chão), *Notch Height*, *Notch Depth*.

![Tipos de erosão](images/features/erosion.png)

![Erosão térmica](images/gifs/thermal-erosion.gif)

**Térmica**

![Térmica](images/features/erosion-thermal.png)

**Hidráulica**

![Hidráulica](images/features/erosion-hydraulic.png)

**Vento**

![Vento](images/features/erosion-wind.png)

**Costeira**

![Costeira](images/features/erosion-coastal.png)

## Top Cover (grama)

Coloca um bloco nas partes planas viradas para cima. Grama é o óbvio, mas musgo, neve, podzol ou qualquer outro bloco funciona.

- **Use Top Cover**: liga / desliga.
- Lista de blocos: clique em **+** para adicionar, clique num bloco para trocar e defina a porcentagem de cada um. Eles são misturados aleatoriamente. **Add Active Block** adiciona o bloco do seu Active Block.
- **Protect From Cracks**: o mesmo da seção Cracks.
- **Cover Mode**: *Replace surface* troca os blocos do topo da rocha pela cobertura (grass block). *Add layer on top* coloca um bloco acima (moss carpet, snow layer).
- **Cover Depth**: quantos blocos de profundidade (1 = só a grama).
- **Max Slope**: partes mais inclinadas que isso ficam pedra.
- **Coverage**: abaixo de 1 a grama sai em manchas em vez de cobrir tudo.

![Cobertura](images/features/top-cover.png)

![Opções de cobertura](images/features/cover-options.png)

![Coverage](images/gifs/coverage.gif)

## Shadow Gradient (sombra)

Troca as partes mais escuras da rocha por outros blocos. O teste clássico é lã vermelha → laranja → amarela, mas na prática é algo como tuff → andesite → stone.

- **Use Shadow Blocks**: liga / desliga.
- Lista de blocos: funciona igual aos Blocks do Noise Painter do Axiom. O primeiro da lista vai nas partes mais escuras.
- **Shadow Amount**: quanto da rocha fica sombreado.
- **Gradient Dither**: mistura os blocos na divisa entre dois tons. 0 deixa faixas bem marcadas.
- **Light Direction**:
  - *Top-down*: partes de baixo e saliências ficam escuras.
  - *Sun: world direction*: luz vinda de uma direção da bússola (0 = sul, 90 = leste). **Sun Angle**, **Sun Height**, **Cast Shadows**.
  - *Sun: relative to player*: igual, mas o ângulo é medido a partir de para onde você olhava no clique (0 = sol atrás de você). **Recalculate From View** pega a direção atual sem precisar clicar de novo.
  - *Geometry (ambient occlusion)*: sem sol, só o formato. Buracos, rachaduras e frestas entre rochas ficam escuros. **Occlusion Radius** diz até onde ele olha.

![Modos de sombra](images/features/shadow-modes.png)

![Ângulo do sol](images/gifs/sun-angle.gif)

![Opções de sombra](images/features/shadow-options.png)

![Gradient Dither](images/gifs/dither.gif)

## Placement (posicionamento)

- **Deferred Placement**: cada clique adiciona mais uma formação. Dá para editar qualquer uma antes de colocar todas com Enter. Veja [Primeiros Passos](Primeiros-Passos).
- **Place Without Confirmation**: o clique já coloca, sem preview.
- **Follow Terrain**: cada rocha assenta no chão embaixo dela. Desligue para coisas flutuando.
- **Extend To Ground**: preenche o vão embaixo da formação até o terreno, como a opção do próprio Axiom. **Extend Max Depth** limita até onde desce.
- **Height Offset**: coloca a formação tantos blocos acima do clique (ilhas flutuantes).
- **Preview Opacity**: o quanto o preview fica sólido.
- **Replace**: o que as rochas podem substituir: *Air only*, *Air + replaceable* (plantas, água, neve) ou *Everything*.

![Posicionamento](images/features/placement.png)

## Seed

- **Seed**: mesma seed + mesmas opções = mesma rocha.
- **New**: sorteia uma seed nova.
- **New Seed On Every Click**: cada clique e cada colocação ganham uma seed nova.
