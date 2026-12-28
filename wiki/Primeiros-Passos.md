# Primeiros Passos

Todas as ferramentas funcionam do mesmo jeito. Aprendeu uma, sabe usar as outras.

| Ferramenta | O que faz | Presets |
|---|---|---|
| Rocks | Rochas, penhascos, montanhas, arcos, ilhas flutuantes | [Galeria](Galeria-de-Presets) |
| Terrain | Paisagens inteiras, arenas, terreno com glitch | [Terrenos](Terrenos) |
| Rivers & Paths | Rios, estradas, ruas, trilhos, linhas de energia e muros entre os pontos que você clica | [Rios e Caminhos](Rios-e-Caminhos) |
| Area Builder | Uma floresta, vila, cidade, porto, dungeon ou parque de diversões na área que você clica | [Construtor de Áreas](Construtor-de-Areas) |
| Cloth | Toldos, velas, cortinas, bandeiras, tendas e tapetes entre os pontos que você clica | [Construtor de Tecidos](Construtor-de-Tecidos) |
| Biome Land | Terreno novo com regiões de biomas diferentes, sobre o chão que já existe | [Terra de Biomas](Terra-de-Biomas) |
| Loft | Canos, túneis, colunas, sofás curvos, telhados e cascos pelos pontos que você clica | [Ferramenta de Loft](Ferramenta-de-Loft) |
| Trees | Árvores, arbustos, cogumelos | [Árvores](Arvores) |
| Buildings: Structures | Casas, torres, templos, cidade, steampunk, postes | [Estruturas](Construcoes) |
| Buildings: Utilities | Navios, dirigíveis, naves, carros, pontes, placas, labirintos | [Utilitários](Utilitarios) |

![Terreno, árvores, construções, dirigíveis](images/features/tools.png)

## Qualquer ferramenta em cinco passos

1. Abra o editor do Axiom e escolha a ferramenta na barra.
2. Escolha um **Type** (se a ferramenta tiver) e depois um **Preset**. Os números são os mesmos desta wiki.
3. Clique com o **botão direito** no chão. Aparece um preview transparente.
4. Mova com o gizmo ou as setas e gire com **R** (Shift + R volta). Clique de novo para outra versão. Mexa em qualquer opção e o preview acompanha.
5. **Enter** coloca e **Delete** cancela. **Ctrl+Z** desfaz.

As exceções são Rivers & Paths e Area Builder: cada clique adiciona um ponto ou canto, e Enter constrói tudo.

## Útil em todas as ferramentas

- Toda janela tem a mesma ordem: em cima o que mais se muda, **Technical** bem no fim. Veja [Opções de Cada Ferramenta](Opcoes-das-Ferramentas).
- **Blocks From** (seção Technical) limita os blocos a uma versão do Minecraft.
- **Reset** numa seção volta só aquela seção ao preset.
- **Seed**: cada clique sorteia uma nova, então cada clique dá outro resultado. Gostou de um? Marque **Hold This One** e os cliques só movem ele. A mesma seed com as mesmas opções dá o mesmo resultado.
- **Block Noise / Noise** começa desligado, então cada parte usa um bloco só. Ligue para misturar os blocos da lista.
- A frente das construções aponta para o norte. Gire com a rotação.

## Sua primeira rocha

1. Abra o editor do Axiom e escolha a ferramenta **Rocks** (ícone de montanha).
2. Coloque no **Active Block** do Axiom o bloco que você quer usar: stone, andesite, tuff, o que for. A rocha inteira é feita dele, a não ser que você ligue sombra ou cobertura.
3. Escolha um **Preset** no topo da janela da ferramenta. Boulder Cluster é um bom começo.
4. Clique com o **botão direito** no chão. Depois de um instante aparece o preview transparente. Presets grandes podem levar alguns segundos; a linha de status avisa quando terminou.
5. Não gostou? Clique de novo com o direito para gerar outra, ou aperte **Reroll**.
6. Aperte **Enter** para colocar. **Ctrl+Z** desfaz, como qualquer edição do Axiom.

![Nova seed a cada clique](images/gifs/seed-reroll.gif)

## Mover e girar antes de colocar

Com o preview na tela você pode mover e girar quanto quiser. Nada é colocado até você apertar Enter.

- Arraste as setas e os anéis do **gizmo** com o botão esquerdo, igual às ferramentas Shape e Stamp do Axiom.
- Ou use o teclado: setas e Page Up / Page Down para mover, **R**, **T** e **Y** para girar (segure Shift para girar ao contrário).
- Clicar com o direito em outro lugar faz outro lá. Para mover o que você tem, use o gizmo, as setas ou marque **Hold This One**.

Todas as teclas estão na página [Controles](Controles).

## Fácil ou Avançado?

A ferramenta abre no **Modo Fácil**, com as opções que você mais vai usar: preset, escala, tamanho, quantidade de rochas, camadas, rachaduras, erosão, grama, sombra e posicionamento. Marque **Advanced Mode** embaixo do preset quando quiser montar formas do zero.

- [Modo Fácil](Modo-Facil)
- [Modo Avançado](Modo-Avancado)

O botão **Reset All** (seção Technical, no fim) volta tudo para o padrão se você se perder.

## Maior ou menor

Use o **Scale**. Ele multiplica tudo (tamanho, espaçamento, noise, camadas, rachaduras) sem mexer nos sliders, então dá para voltar com o botão **1.0**. Scale 2 no Alpine Peak dá uma montanha de uns 250-300 blocos de altura, então fique de olho na linha de status.

![Scale](images/gifs/scale.gif)

## Colocar várias formações de uma vez

Ligue o **Deferred Placement** na seção Placement. Cada clique com o direito adiciona uma formação nova e as anteriores ficam esperando como previews mais apagados. Dá para voltar em qualquer uma (Alt + clique direito nela, ou **Edit** na lista), ajustar, e apertar Enter uma vez só para colocar todas. Um Ctrl+Z desfaz o lote inteiro.
