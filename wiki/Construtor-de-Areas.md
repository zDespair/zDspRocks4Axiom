# Construtor de Áreas (Area Builder)

Clique nos cantos de uma área e ela é preenchida com uma floresta, vila, porto, dungeon ou parque de diversões inteiro. Você escolhe qual em **Type**.

1. Clique com o botão direito em dois cantos opostos para um retângulo, ou em três ou mais para qualquer contorno.
2. Espere o preview. **Reroll** dá outra versão com as mesmas opções.
3. **Enter** coloca tudo, e um Ctrl+Z desfaz tudo. **Delete** remove o último canto.

A área pode ter até 384 blocos de comprimento. Áreas grandes ou densas levam alguns segundos. O chão só é lido nos chunks que o jogo carregou.

## Floresta (Forest)

![Os 18 tipos de floresta](images/features/forests.png)

- **Forest**: a mistura de árvores, arbustos, cogumelos, plantas e chão.
- **Density**: de árvores bem separadas até copas encostadas.
- **Small Trees**, **Bushes**, **Mushrooms**, **Plants**, **Fallen Logs** (troncos caídos) e **Rocks**: a quantidade de cada um. Em 0, não aparece.
- **Clearings**: clareiras com grama e flores.
- **Soft Edge**: a mata vai ficando rala perto do contorno.
- **Paint The Floor**: manchas de podzol, musgo, areia ou nylium no chão.

- **Only On Earth**: ruas, pisos, pedra, areia e blocos de neve ficam como estão, e nenhuma árvore nasce neles.

As plantas só ficam em terra. Em pedra pura saem as árvores, mas não a grama. Nada nasce embaixo d'água, a não ser em água rasa no Swamp. As árvores que já existem ficam, e as novas mantêm distância delas.

### Brush de floresta

![Cerejeiras, sequoias e bétulas pintadas lado a lado](images/features/forest-brush.png)

Coloque **Fill** em **Brush** para pintar a floresta em vez de clicar nos cantos.

1. Escolha a floresta em **Forest** e o tamanho em **Brush Radius**.
2. Segure o botão direito e pinte. Uma linha colorida mostra o que está pintado.
3. Solte, e a floresta cresce como preview.
4. Troque **Forest** para pintar outro tipo ao lado do primeiro. As passadas se juntam sem árvore dentro de árvore.
5. **Enter** coloca tudo. **Delete** desfaz a última passada.

- **Erase**: a passada apaga a pintura. As árvores já colocadas ficam.
- **Place When Released**: cada passada é colocada assim que cresce, sem Enter.
- **Change All To This Forest**: tudo que foi pintado e ainda não foi colocado vira o tipo escolhido.

## Vila ou cidade (Village / Town)

![Os 14 estilos de vila](images/features/villages.png)

As ruas cortam a área em quarteirões. Os prédios grandes ficam perto do centro, e as casas se alinham às ruas, com a frente para elas. Cada casa tem fundação e um caminho saindo da porta.

- **Style**: casas, prédios grandes, ruas, árvores e postes. Também ajusta os tamanhos.
- **Block Size** e **Street Width**: o tamanho dos quarteirões e a largura das ruas. Duas fileiras de casas pedem quarteirões de uns 40.
- **Houses**, **Gap** e **Front Yard**: o quanto fica tudo junto ou espalhado.
- **Max Slope**: um lote mais inclinado que isso fica vazio. Aumente em morros.
- **Palette** e **Ruin Level**: mudam todas as construções de uma vez, por exemplo para uma vila abandonada.
- **Surround With**: muro, sebe, cerca ou muralha no contorno, aberto onde passa uma rua.
- **Fields** (plantações) só aparecem em vilas. **Parked Cars** (carros) só em European Town, Modern Suburb e City.

Se couberem poucas casas, clique uma área maior ou diminua o **Block Size**. Uma vila fica boa a partir de uns 100 x 100 blocos, e uma cidade a partir de uns 150 x 150.

## Porto (Harbor)

![Quatro portos](images/features/harbors.png)

Clique os cantos por cima de uma margem, com um pouco de terra e um pouco de água dentro. O cais segue a margem, e a água é aprofundada para os navios. Em terra seca, a ferramenta cava uma bacia e enche de água.

- **Harbor**: Old Harbor (antigo), Fishing Docks (pesca), Cargo Port (cargueiros) ou Steampunk Port.
- **Land Side**: de que lado fica a terra. Automatic escolhe o lado com menos água.
- **Ships**: quantos lugares têm navio. **Containers** define a altura das pilhas no Cargo Port.
- **Breakwater**: um quebra-mar de pedra com um farol na ponta. Precisa de uma área com mais de 60 blocos de largura.

Precisa de pelo menos 36 blocos nas duas direções. Uns 100 x 100 ficam bons, e 130 para o Cargo Port.

## Dungeon

![Os 10 tipos de dungeon, sem o teto](images/features/dungeons.png)

Salas e corredores embaixo da área. Dá para chegar a todas as salas, e uma escada em caracol sobe até um pequeno telhado de pedra na superfície.

- **See Inside**: o preview mostra a dungeon acima do chão e sem teto. Ela continua sendo colocada embaixo da terra, com teto.
- **Depth**: terra entre o ponto mais baixo da área e o primeiro teto. **Levels**: até 5 andares, um sobre o outro.
- **Rooms**, **Room Size** e **Extra Ways**: o quanto fica cheia e ramificada.
- **Cave Rooms**: quantas salas são cavernas irregulares.
- **Furnish**: tesouro, biblioteca, celas, trono, cripta, piscina, forja, altar e depósito. Desligue para salas vazias.

Precisa de pelo menos 25 blocos nas duas direções.

## Parque de diversões (Theme Park)

Cada brinquedo também existe separado: **Theme Park Rides** em [Utilitários](Utilitarios).

![Um parque de 170 x 170 blocos](images/features/park.png)

Caminhos com brinquedos, barracas, árvores e cerca. Os brinquedos grandes ficam perto do centro: roda-gigante, montanha-russa, circo, torre de queda, chapéu mexicano, barco pirata e casa assombrada.

- **Big Rides** e **Small Rides & Stalls**: quantos de cada.
- As opções de rua, espaço, paleta e muro funcionam como na vila.

Uns 150 x 150 blocos comportam a maioria dos brinquedos grandes. Para fazer a sua própria montanha-russa, use o tipo **Roller Coaster** em [Rios e Caminhos](Rios-e-Caminhos).
