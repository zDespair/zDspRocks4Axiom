# Construtor de Áreas (Area Builder)

Clique nos cantos de uma área e ela é preenchida com uma floresta, vila, porto, dungeon ou parque de diversões inteiro. Ele também faz ruas com casas, detalhes do chão e ilhas, mobilia cômodos e troca os blocos de construções prontas. Você escolhe qual em **Type**.

1. Clique com o botão direito em dois cantos opostos para um retângulo, ou em três ou mais para qualquer contorno.
2. Espere o preview. **Reroll** dá outra versão com as mesmas opções.
3. **Enter** coloca tudo, e um Ctrl+Z desfaz tudo. **Delete** remove o último canto.

Não há limite fixo de tamanho: decide a memória dada ao jogo. Áreas grandes ou densas levam alguns segundos. O chão só é lido nos chunks que o jogo carregou.

## Floresta (Forest)

![Os 57 tipos de floresta](images/features/forests.png)

- **Forest**: 57 misturas de árvores, arbustos, plantas e chão. **Green Woods**: Temperate, Oak Wood, Old Mossy Wood, Birch & Aspen, Mountain Mixed Wood, Apple Orchard, Stylized Wood; **Conifers**: Pine, Fir Wood, Tall Pine Stand, Larch Wood, Redwood, Red Cloud Pines; **Warm & Dry**: Savanna, Baobab Plain, Dragon Blood Highland, Joshua Tree Desert, Eucalyptus Wood, Olive Grove, Italian Cypress Wood, Palm Coast; **Water & Jungle**: Jungle, Rain Forest, Bamboo Grove, Swamp, Cypress Swamp, Mangrove Shore, Willow Banks; **Autumn & Gold**: Autumn, Red Maple Wood, Golden Aspen & Ginkgo, Golden Cloud Trees, Golden Glade; **Blossom**: Cherry, Cherry & Cloud Pine, Magnolia Wood, Wisteria Wood, Jacaranda Wood, Flowering Azalea Wood, Orchard Colours; **Snow**: Snowy, Snowy Firs, Frozen Wood, Cartoon Snow; **Dark & Dead**: Dark Forest, Blackwood, Ghost Wood, Burnt & Dead, Dead Swamp; **Cartoon & Fantasy**: Cartoon, Cartoon Conifers, Cartoon Autumn, Cartoon Candy, Stylized Fantasy; **Nether & Mushrooms**: Crimson, Warped, Giant Mushrooms.
- **Own Trees**: até quatro árvores da ferramenta de árvores, também as estilizadas e gigantes, no lugar das da floresta. Arbustos, plantas e chão continuam os mesmos.
- **Mushrooms** começa em 0: nenhuma floresta tem cogumelo até você aumentar. Só a Giant Mushrooms é feita deles.
- **Density**: de árvores bem separadas até copas encostadas.
- **Space Between Trees**: de 0 a 80 blocos a mais entre as árvores, até ficar árvore solta na planície. O Biome Land tem o mesmo controle.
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

![Os estilos de vila](images/features/villages.png)

![Mais 30 lugares do mundo todo](images/features/villages-world.png)

As ruas cortam a área em quarteirões. Os prédios grandes ficam perto do centro, e as casas se alinham às ruas, com a frente para elas. Cada casa tem fundação e um caminho saindo da porta. Em vilas, cidades, metrópoles, portos e cenas prontas, toda construção assenta no chão como em **Structures**: piso no nível do terreno, degraus onde precisa e entrada em todo térreo.

- **Style**: cada estilo constrói de um jeito só: casas, prédios grandes, ruas, árvores e postes combinam entre si. O menu é separado por estilo de construção (tabela abaixo), e Naples, Amsterdam, Paris e as outras cidades ficam logo abaixo de European Town. Também ajusta os tamanhos usuais.
- **Which Houses**: desmarque as casas que você não quer nessa vila. Cada casa tem sua miniatura.
- **Block Size** e **Street Width**: o tamanho dos quarteirões e a largura das ruas. Duas fileiras de casas pedem quarteirões de uns 40.
- **Houses**, **Gap** e **Front Yard**: o quanto fica tudo junto ou espalhado.
- **Max Slope**: um lote mais inclinado que isso fica vazio. Aumente em morros.
- **Palette** e **Ruin Level**: mudam todas as construções de uma vez, por exemplo para uma vila abandonada.
- **Surround With**: muro, sebe, cerca ou muralha no contorno, aberto onde passa uma rua.
- **Market & Farmyards**: barracas em volta da praça; cercados, galinheiros, feno e carroças atrás das casas, e um celeiro nas vilas de campo maiores.
- **Fields** (plantações) só aparecem em vilas. **Parked Cars** (carros) só em cidades que têm carros.

| Estilo de construção | Vilas |
|---|---|
| Medieval & Country | Medieval Timber Village, Country Village, Storybook Village |
| European Towns | European Town, European Town: Closed Blocks, Grand Old Town, Trulli Hamlet, Renaissance Town |
| Cold Lands | Viking Village, Alpine Chalet Village, Log Cabin Camp, Steppe Camp |
| Warm Lands | Mediterranean Town, Desert Pueblo, Tropical Village, Tower Town Of Yemen, Mud Town Of The Sahel, Moorish Town, Brazilian Colonial Town, Old West Town, New Orleans Quarter, Inca Village, Aztec Town, Amazon Village |
| Asia | Japanese Village, Old Asian Shop Town, Red Pagoda Town, Shogun Village, Hanok Village, Thai Village, Balinese Village, Himalayan Village, Rajasthani Town, Japanese Suburb |
| Fantasy | Mushroom Village, Fairy Village, Spooky Village, Pirate Town, Hobbit Shire, Goblin Slum, Orc Camp, Dwarven Halls Town, Candy Land, Atlantean Town, Solarpunk Village, Honeycomb Village, Vampire Town, Clockwork Town, Alien Colony, After The End |
| Steampunk | Steampunk Workshops, Great Steampunk Town |
| Stacked & Neon | Favela, Cyberpunk District, Patchwork Quarter |
| Modern & City | Modern Suburb, Art Deco City, Bauhaus Settlement |

Favela, cyberpunk, patchwork e great steampunk têm construções muito grandes: clique uma área de 200 x 200 ou mais.

Se couberem poucas casas, clique uma área maior ou diminua o **Block Size**. Uma vila fica boa a partir de uns 100 x 100 blocos, e uma cidade a partir de uns 150 x 150.

As vilas agora usam as casas mais novas: casarões de enxaimel, salões viking, chalés, cabanas e palafitas.

![Villages](images/features/villages-new.png)

### Traçado das ruas, postes e bandeiras

![Anéis em volta da praça, ruelas, uma rua principal e canais](images/features/street-plans.png)

- **Street Plan**: Blocks (Grid) em grade, Rings Round The Square em anéis, Winding Lanes com ruelas, One Main Street com uma rua só ou Along The Hillside pela encosta. **As The Place** escolhe o que combina: cidades medievais e europeias antigas crescem em anéis, as de montanha e de praia seguem a encosta, as vikings e piratas ficam em uma rua, e cidades grandes usam grade.
- **Main Street Runs To**: o lado para onde vai a primeira e mais longa rua, em oito direções. Nos anéis é o primeiro portão. Em grade, em City Blocks e no Theme Park as ruas são retas, então só escolhe entre norte-sul e leste-oeste. O World Studio também tem, para uma vila escolhida no mapa.
- **River**: um riacho (Stream), rio (River) ou rio largo (Wide River) pela vila, pelos quarteirões ou pelo parque de diversão. As ruas passam em pontes, as duas margens ganham casas e a praça fica no seco. **River Runs To** define a linha, **River Banks** escolhe margem verde com praia ou cais de pedra.
- **Poles**: postes com fios elétricos (alguns fios vão até as casas), postes com bandeiras, **Little Flags Over The Streets** (bandeirinhas) ou **Lanterns Over The Streets** (lanternas): cordões que vão de poste a poste por cima da rua. Dá para escolher as duas cores das bandeiras. **As The Place** usa fios nos lugares modernos, bandeirinhas nas cidades antigas e lanternas nas asiáticas.

![Cordões de lanternas e de bandeirinhas](images/features/street-strings.png)

- **City** (só em European Town): Naples, Amsterdam, Bruges, Victorian England, Paris ou London. Ajusta as casas, as ruas e, em Amsterdam e Bruges, os canais.

### Árvores que já existem e casas mobiliadas

![Uma vila construída dentro de um bosque](images/features/village-trees.png)

- **Old Trees**: o que acontece com as árvores e plantas do lugar. **Cut What Is In The Way** tira árvores inteiras, nunca pela metade, e deixa as outras. **Keep Most, Build Round Them** procura terrenos quase sem árvores, então saem menos casas. **Clear The Whole Area** limpa tudo e **Leave Them As They Are** não mexe em nada. Nas duas primeiras, as ruas vão para o lado com menos árvores, e a Street With Houses faz curva em volta delas.
- Troncos sem folhas contam como construção e ficam.
- **Furnished Houses**: todo cômodo fechado ganha móveis que combinam, sala e cozinha embaixo, quartos em cima. Andares sem escada são ligados por uma escada de mão.
- As duas opções também existem em **Street With Houses** e **City Blocks**.

### Cidade europeia em quarteirões fechados (European Town: Closed Blocks)

![Cidade europeia de quarteirões fechados em volta de uma praça](images/features/closed-town.png)

É um estilo próprio na lista **Style**, logo abaixo da **European Town** normal. As casas ficam coladas em volta de cada quarteirão, com uma casa de esquina em toda esquina e jardins no meio. A praça ocupa um quarteirão inteiro, com fonte e árvores, para que todos os outros fiquem fechados; ela precisa de uma área com quatro quarteirões ou mais. As opções são as de **City Blocks**. Com **Closed** em 1, as casas acompanham até chão inclinado, e as árvores no caminho são cortadas.

## Cidade de prédios altos (High-Rise City)

![Cidades altas](images/features/cities.png)

![As torres, o rio e as pontes novas](images/features/new-cities.png)

Clique uma área de uns 250 x 250 blocos. A cidade fica em um nível só, cada quarteirão é preenchido com torres cortadas para o lote, e viadutos, trens e passarelas passam por cima das ruas e por dentro das torres, em túneis.

- **City**: Modern, Art Deco, Steampunk, Cyberpunk, Old Brick, Green Future, Concrete, Stacked Old City e Oriental, cada uma com suas torres, pilares, trens, passarelas e postes. As **Tall & Chaotic** têm até 240 blocos de altura, com torres em cima de torres e viadutos uns sobre os outros.
- **Tower Height**, **Chaos**, **Block Size**, **Street Width**: a forma da cidade. **Chaos** 0 = organizada e mais alta no centro.
- **Rooms Inside**: paredes, escadas e móveis. Usa muito mais blocos.
- **River With Great Bridges**: uma rua vira um rio com navios, e cada rua que o cruza ganha uma ponte grande no nível da rua. Precisa de uma cidade com uns 210 blocos de largura.
- **Public Buildings** (0 a 8): estádio, ópera, escola, mercado, estufa, banco e bombeiros, conforme o espaço.
- **Building Sites** (0 a 6): prédios ainda em obra, com guindaste.
- **Road Viaducts**, **Train Lines**, **Height**, **Bends**: o que passa no alto. Cada linha tem um trem e, onde couber, uma estação com torre de elevador.
- **Through The Towers**: desligado = os viadutos ficam sobre as ruas.
- **Bridges Between Towers**, **Traffic**, **In The Air** (dirigíveis na steampunk, carros voadores na cyberpunk).

### Ruas, pontes e fios

* **Bridges Over The River**: pontes que abrem (folhas levantadas ou elevador) e deixam os navios grandes passar, ou pontes grandes fixas.
* **Poles With Wires** e **Traffic Lights & Signs**: postes com fios ligados às casas, semáforos nos cruzamentos, placas de pare, velocidade e estacionamento, placas verdes sobre os viadutos.
* As passarelas entre prédios vão de um andar de verdade a outro, cada cidade com o seu desenho, com escoras na parede ou um pilar quando o vão pede.
* Os viadutos não passam mais dentro de museus, mercados, jardins e outros prédios públicos.

![Ponte que sobe, postes e placas](images/features/city-streets.png)

## Ponte de margem a margem (Bridge Bank To Bank)

![Pontes entre dois lugares clicados](images/features/bank-bridges.png)

Clique no chão onde a ponte começa e onde ela termina. Ela vai em qualquer direção, começa e termina na altura do terreno, sobe quando uma margem é mais alta e os pilares descem até o fundo. Mais cliques continuam com outra ponte.

- **Bridge**: 16 tipos. *Automatic* escolhe um que combine com o comprimento e a profundidade; **Reroll** escolhe outro. As pequenas começam em 7 blocos; as grandes precisam de 41 a 81.
- **Road Width** (0 = o normal) e **Rise In The Middle**, para navios passarem por baixo.
- Uma ponta pode ficar até 45 blocos mais alta a cada 100 blocos de comprimento. Acima de 280 blocos ela é feita em partes.

## Ferrovia (Railway)

![Ferrovias sobre vales e através de morros](images/features/railways.png)

Clique em dois lugares ou mais. A linha faz curva por eles e acha as alturas sozinha: aterros e cortes, pontes sobre água e vales, túneis com entrada de pedra nos morros.

- **Railway**: Old Stone (pedra), Red Brick (tijolo), Modern, Steampunk ou Timber (madeira), cada uma com suas pontes, estações e trem.
- **Tracks** (1 ou 2 trilhos), **Stations** (nenhuma, nas pontas, em cada ponto) e **Train**, que acompanha as curvas.
- **Size**: blocos por metro. **Steepest Slope**: um valor pequeno faz mais pontes e túneis.

## Rios e lagos (Rivers & Lakes)

![Rios e lagos em quatro tipos de terreno, vistos de cima](images/features/rivers.png)

Clique a área e a água acha o próprio caminho: o mod calcula por onde a chuva desce a partir de cada coluna. Onde mais água se junta nasce um rio, as baixadas enchem até o ponto mais baixo da borda, e todo rio termina em água que já existe ou no contorno.

- **Water**: Rivers And Lakes, One Big River, Mountain Streams, Lakes Only ou Pond Land. Ajusta os números abaixo.
- **Rivers** e **Side Streams**: quantos rios, e quantos afluentes entram neles. **Width** e **Depth** valem para o fim do maior rio.
- **Main River Flows Through**: o maior rio entra pelo lado oposto da área, em vez de nascer dentro dela.
- **Main River Runs To**: o lado da área por onde o maior rio sai (North = norte, North West = noroeste...); ele entra pelo lado oposto, em qualquer seed. Os outros rios continuam seguindo o terreno. By Seed = onde o chão é mais baixo.
- **Winding**: as curvas crescem sozinhas, como em um rio de verdade: praia do lado de dentro, barranco e água funda do lado de fora. Voltas cujas pontas se encontram são cortadas e podem ficar para trás como água parada. As encostas seguram o rio no vale.
- Rios largos ganham ilhas. Os degraus da água são corredeiras irregulares com pedras.
- **Fill Hollows**: baixadas naturais viram lago. **More Lakes** cava lagos novos em lugares planos por onde passa muita água.
- **Bank Width**, **Shore**, **Plants**, **Trees On The Banks** e **Stones**: como o chão desce até a água, e o que fica e cresce ali.
- **Bridges**: as pontes acham o próprio lugar, onde o rio maior corre reto.
- **Old Trees**: as árvores dentro da água e nos barrancos cortados saem inteiras. Com **Leave Them As They Are** podem sobrar troncos pendurados.
- A água nunca sobe, e em lugar íngreme ela cai em cachoeira. Construções de tábua, tijolo e parecidos ficam intactas: o rio passa em volta.

![Um rio no meio da floresta](images/features/river-forest.png)

Árvores que já existem no caminho de um rio saem inteiras, por mais altas que sejam. Um galho que só passa por cima da água fica. Os rios do Rivers & Paths fazem o mesmo.

## Quarteirões (City Blocks, European Rows)

![Quarteirões fechados de casas europeias](images/features/city-blocks.png)

As ruas dividem a área em quarteirões, e cada um é cercado de casas europeias coladas, com prédios de esquina e jardins no meio.

- **Houses**: um estilo por quarteirão, um por casa, ou um dos seis estilos para tudo.
- **Min / Max Floors**, **House Depth**, **Corner Buildings**, **Shops**, **Closed** (menos que 1 deixa vãos).
- Cada casa fica na altura do próprio chão, então as fileiras sobem morros para os dois lados. **Max Slope** diz quando um lote é íngreme demais.

## Porto (Harbor)

![Quatro portos](images/features/harbors.png)

Clique os cantos por cima de uma margem, com um pouco de terra e um pouco de água dentro. O cais segue a margem, e a água é aprofundada para os navios. Em terra seca, a ferramenta cava uma bacia e enche de água.

- **Harbor**: Old Harbor (antigo), Fishing Docks (pesca), Cargo Port (cargueiros) ou Steampunk Port.
- **Land Side**: de que lado fica a terra. Automatic escolhe o lado com menos água.
- **Ships**: quantos lugares têm navio. **Containers** define a altura das pilhas no Cargo Port.
- **Breakwater**: um quebra-mar de pedra com um farol na ponta. Precisa de uma área com mais de 60 blocos de largura.
- **Reef**: corais e algas no fundo livre da baía, longe dos píeres e navios (só no mar).

Precisa de pelo menos 36 blocos nas duas direções. Uns 100 x 100 ficam bons, e 130 para o Cargo Port.

### Portos grandes

![Três portos grandes](images/features/great-harbors.png)

**Great Sailing Harbor** (veleiros), **Great Modern Port** (moderno) e **Great Steampunk Harbor** são para os navios grandes da ferramenta Building. Use 250 x 220 blocos ou mais; o mínimo é 120 x 120.

- Molhes de pedra com navios de 40 a 150 blocos, dois quebra-mares com farol, guindastes altos, armazéns e contêineres ou ferrovia.
- **Shipyard**: uma doca seca no cais com um navio pela metade, entre andaimes e sob um guindaste grande. A terra precisa de uns 65 blocos atrás do cais.
- **Rooms In The Ships**: conveses com beliches, porões e casa de máquinas.

## Aeroporto (Airport)

![Um aeroporto e uma fazenda eólica](images/features/airport-windfarm.png)

O terreno da área é nivelado e se junta aos morros em volta. A partir de 75 x 120 blocos vem uma pista, um terminal pequeno, torre, hangar e aviões pequenos. A partir de uns 220 x 290 são duas pistas, aviões grandes com pontes de vidro e estacionamento.

| Opção | O que faz |
|---|---|
| Runway Direction | O lado mais longo, ou um fixo |
| Buildings | De que lado das pistas ficam terminal, torre e hangares |
| Runways | De uma a três, ou o que couber |
| Colour | Cor dos prédios e portas |
| Parked Planes | Aviões nos portões, nos hangares e um pronto para decolar |
| Higher Or Lower | Sobe ou desce o campo inteiro |

## Tamanho da área (Area Size)

Todo tipo marcado por cantos tem o grupo **Area Size** logo embaixo do preset. Nos tipos que mexem numa construção pronta, ele também tem **Height Above** e **Depth Below**. **One Click Marks It All** cria uma área com a largura e o comprimento escolhidos em volta do seu próximo clique, até 2048 blocos. Depois disso os dois sliders mudam a área na hora. **Load Missing Chunks** (seção Technical) carrega, ou gera, sozinho o terreno além da sua distância de renderização, sem precisar voar até lá. Funciona no seu próprio mundo.

**Em servidor** só o próprio servidor carrega terreno. Quando falta parte da área, a janela diz quantos chunks faltam, e o botão **Teleport There And Load Them** leva você até eles, parada por parada, guarda o que leu e traz você de volta para onde estava. **Stop And Bring Me Back** encerra na hora. É preciso estar no criativo ou espectador, e o servidor precisa permitir o teleporte do Axiom ou o `/tp`.

## Dungeon

![Os 10 tipos de dungeon, sem o teto](images/features/dungeons.png)

Salas e corredores embaixo da área. Dá para chegar a todas as salas, e uma escada em caracol sobe até um pequeno telhado de pedra na superfície.

![Uma dungeon no chão e uma no ar](images/features/dungeon-places.png)

- **Tamanho**: até 400 de largura, 400 de comprimento e 250 de altura, com túneis de até 30 do meio até a parede. Salões grandes ganham reentrâncias e saliências nas paredes e estalactites mais longas e grossas. Os maiores levam de 5 a 20 segundos. No subsolo a caverna precisa da altura dela em rocha embaixo de você; onde o mundo não tem profundidade, ela vai para cima.
- **Place**: **Under The Ground** (embaixo da terra), **On The Ground** (uma construção com ameias, janelas com grades e portão) ou **In The Air** (a mesma sobre rocha flutuante, com uma torre de escada até o chão). **Height** define a altura do voo.
- **See Inside**: a prévia fica sem teto, e a dungeon subterrânea aparece acima do chão. Ela é sempre colocada inteira e na altura real.
- **Depth**: terra entre o ponto mais baixo da área e o primeiro teto. **Levels**: até 5 andares, um sobre o outro.
- **Rooms**, **Room Size** e **Extra Ways**: o quanto fica cheia e ramificada.
- **Cave Rooms**: quantas salas são cavernas irregulares.
- **Furnish**: tesouro, biblioteca, celas, trono, cripta, piscina, forja, altar e depósito. Desligue para salas vazias.

Precisa de pelo menos 25 blocos nas duas direções.

## Caverna (Cave)

![Os 39 tipos de caverna, cortados ao meio](images/features/caves.png)

Abre o buraco e cria uma casca de pedra ao redor. **Um clique** é uma caverna. **Mais cliques** fazem uma câmara em cada ponto, com túneis de uma para a outra; as setas movem os pontos, também para cima e para baixo.

- **Cave**: 39 presets, da caverna de pedra simples a cristais, lava, gelo, ruínas, o ouro de um dragão ou um jardim embaixo de uma abertura no teto. Cada um define tudo que vem abaixo, e tudo pode ser mudado.
- **Place**: **Under The Ground** escava a rocha embaixo de você, com **Rock Above** blocos sobre o teto. **On The Clicked Block** coloca ali um morro com a caverna dentro, para mundos planos ou no ar. Onde o mundo não tem profundidade, ela vai para cima sozinha.
- **See Inside**: o preview aparece sem a metade de cima, e uma caverna subterrânea é mostrada acima do chão. Ela sempre é colocada inteira e na altura certa.
- **Shape**: 9 formatos, largura e comprimento até 200 e altura até 120. **Side Tunnels**, **Tunnel Width** e **Roughness** mudam mais.
- **Shell**: grossura da rocha ao redor do buraco, de 0 a 16. Ela segura água, areia e outras cavernas. 0 só escava.
- **Ways In**: um túnel até o lado de fora, vindo do lado que você escolher, e um buraco no teto.
- **Water**: um lago de água, lava, gelo ou neve fofa, com quedas pelas paredes.
- **Inside**: estalactites, cristais, plantas e vida, blocos que brilham e coisas deixadas lá: mina velha, ruínas, ossos gigantes, tesouro, santuário ou acampamento.
- **Blocks**: seus próprios blocos para paredes, chão, teto, estalactites, cristais e luzes, até quatro de cada.
- **Gates**: até 12 portões em volta da caverna, sempre simétricos: 2 ficam de frente um para o outro, 3 fazem um triângulo, 4 ficam nos cantos. Escolha largura (até 81), altura (até 100), estilo (arco aberto, grade, grade levantada, portas grandes), pedras e giro. A passagem atrás termina depois de alguns blocos ou sobe até a superfície.
- **Pull Forward** (Gates): cada portão avança até 150 blocos para dentro da caverna, como um corredor de pedra com abóbada; **Way Behind** alonga para trás. Ele para antes de encostar no portão vizinho.
- **Paths To The Middle** (Gates): um caminho calçado de cada portão até uma praça redonda no centro, também por cima da água.
- **Dragon's Gold** (em Things Left There e nos presets Dragon's Lair): ouro amontoado nos cantos ou pelo chão todo, com gemas, tesouros grandes e marcas de garra. Dá para adicionar um ninho com ovos e um dragão dormindo.

![Covil de dragão, portas grandes, grade levantada e uma caverna com quatro portões](images/features/cave-gates.png)

## Fundo do mar (Sea Floor)

![Os 20 tipos de fundo do mar, sem a água](images/features/sea-floor.png)

Clique em dois cantos sobre o mar (ou mais, para qualquer contorno). Tudo fica debaixo d'água e já vem waterlogged. Em terra seca ele cava uma bacia e enche. A prévia esconde a água.

- **Sea Floor**: 20 presets. Cada um ajusta tudo abaixo, e tudo pode ser mudado.
- **Depth**: água acima do fundo; **0** deixa o fundo como está. **Trench** abre uma fenda atravessando a área.
- **Corals**, **Size Of The Corals** (tamanho), **Colours** (cores), **Kelp** (acima de 0.4 também algas da altura de árvores), **Seagrass**, **Glowing Things** (luzes).
- **Sight**: navio naufragado, cemitério de navios, ruínas, cidade submersa, ossada gigante, fontes quentes, conchas gigantes, arcos de rocha ou pilares de gelo, com **How Many**, **Ruin Level**, **Ships**, **Tilt** (inclinação) e **Masts Above The Water** (mastros fora d'água).
- **Blocks**: seus próprios blocos de chão, rochas e construções.

Em mundo superplano só há três blocos para cavar. O mar então sobe acima do terreno sozinho e ganha a própria margem: **Raise The Sea** (-1 = automático) e **Shore Of A Raised Sea** (areia, rocha ou tanque de vidro).

![Mar elevado](images/features/sea-raised.png)

## Cena pronta (Ready Scene)

![As 20 cenas](images/features/scenes.png)

Um lugar inteiro em dois cliques: um centro, caminhos, tudo que combina ao longo deles, plantações, árvores e uma borda. Só construções e decoração. A partir de 40 x 40 blocos; de 80 a 150 aparece mais coisa.

- **Scene**: feiras, acampamentos, fazendas e lugares fora da cidade.
- **How Full** (quão cheio), **Small Things** (miudezas), **Trees**, **Fields** (só fazendas; em ladeira viram terraços).
- **Ways From The Middle** (quantos caminhos), **Width Of The Ways**, **Entrance** (lado da entrada), **Gate**, **Lamps**, **Edge** (cerca, cerca viva, paliçada, muro baixo).
- **Old Trees**: o que fazer com as árvores que já estão ali.
- **Colours And Blocks**: madeira, duas cores de tecido, blocos dos caminhos e do chão.

**Wind Farm Fields** cobre o terreno com plantações, celeiros e turbinas grandes, todas viradas para o mesmo vento. Em **Wind Turbines** você escolhe a disposição em **Layout** (Scattered, Loose Rows, Curved Lines, On The High Ground, Straight Rows), o lado para onde olham, a distância, a altura e o quanto as alturas variam. As outras cenas com moinhos, cataventos ou campos solares também têm a opção do lado. **Energy Park** liga por ruas uma subestação, campos solares, baterias, um reator e mais.

**Qualquer forma, não só retângulo.** Ponha **Fill** em **Brush** e pinte o lugar no chão: pode fazer curvas, ter buracos e várias partes, e os caminhos seguem cada curva. Ou fique em **Corners** e ponha **Edge** em **Round** ou **Natural**. Vale para Ready Scene, Village / Town, City Blocks, High-Rise City, Theme Park, Garden / Square e Tree Village.

![Um parque eólico e uma feira pintados com o pincel](images/features/scene-brush.jpg)

## Ilhas flutuantes (Floating Islands)

![Os 42 presets de ilhas flutuantes](images/features/floating-islands.jpg)

Clique em dois cantos (ou mais) no chão embaixo delas: a partir de 40 x 40 blocos, 120 ou mais para vila e 170 ou mais para castelo.

- **Preset**: 42. Define tudo abaixo: forma, rocha, água, nuvens, árvores, blocos e o que fica em cima.
- **Big Island** (15 formas): meia-lua de penhascos com lago, montanha, terraços, lago de cratera, arco gigante, quebrada em pedaços, crista, anel, pilares de pedra, caracol, cânion com rio, bloco quadrado de terra, vulcão, ou **As Clicked**: o contorno que você clicou.
- **Little Islands** (6 jeitos): em volta, **Stairway Up** (escadaria no ar), **Floors Above** (andares que despejam água um no outro), em fila, em círculo, ou **All Alike**, com uma construção em cada.
- **Rock Below** (11 formatos): camadas, colunas, cone, irregular, lajes, montanhas penduradas, raízes, cristais, basalto, recortada do chão, dentes de pedra.
- **On The Big Island**: só árvores, uma vila, uma cena pronta, uma construção grande ou uma árvore gigante. A ilha desce e fica mais fina sozinha quando a construção precisa da altura.
- **Water & Clouds**: **Lakes** (lagos), riachos com pequenas quedas, **Waterfalls** (cachoeiras) em fios com **Spray** (respingo) de vidro; as ilhas altas enchem os lagos das mais baixas. As nuvens são de vidro branco, e acima de 0.65 viram um mar de nuvens.
- **Details**: pontes, **Held Up By** (presa por correntes gigantes, raízes, balões ou feixe de luz), **Airships** (dirigíveis), agulhas de rocha, cristais, folhas penduradas, luzes, pedras soltas e **Turn** (giro).
- A rocha nunca encosta no chão: as ilhas sobem sozinhas. Nada é construído acima de 319.

![Formas, jeitos das ilhas pequenas, formatos da rocha e o que as segura](images/features/floating-island-forms.jpg)

## Cidade subterrânea (Underground City)

![As 10 cidades, cortadas](images/features/underground-city.png)

Clique no chão em cima dela: a partir de 45 x 45 blocos, e 100 ou mais para ter terraços. A cidade fica na altura real; a prévia mostra sem o teto, acima do chão.

- **City**: 10 presets, dos salões anões ao gelo.
- **Cavern**: profundidade, altura, **Terraces** (terraços), **River** (rio de água ou lava), estalactites.
- **City**: **Homes In The Walls** (casas na parede), **Houses And Stalls** (casas e barracas), **Pillars**, **Hanging Lodges** (casas penduradas com ponte), **High Square** (praça alta), **Hole To The Sky** (buraco para o céu), **Stairs To The Surface** (escada até a superfície).
- **Blocks**: rocha, paredes, telhados e piso à sua escolha.

## Estações (Seasons)

![Uma vila e um bosque no inverno, na primavera e no outono](images/features/seasons.png)

Muda a época do ano de um lugar que já existe, feito por você ou não. Clique em dois cantos em volta; a caixa vai de **Depth Below** até **Height Above**.

- **Season**: inverno, primavera, verão, outono ou seca. **Strength**: o quanto muda.
- Inverno: **Snow Depth** (altura da neve), **Frozen Water** (água congelada), **Snow On Roofs** (neve em manchas nos telhados; a borda mantém a cor).
- Outono: cor das **Leaves**, **Leaves On The Ground** (folhas no chão). Seca: **Water Sinks** (a água baixa). **Bare Trees** (árvores peladas) no inverno, outono e seca.
- Só muda o que está sob o céu aberto ou sob folhas. Desfazer traz tudo de volta.

## Caixa vira construção (Dress A Box)

![Volumes simples e o que viraram](images/features/dress-a-box.png)

Você decide a forma e a ferramenta faz a parte demorada. Monte um volume simples com qualquer bloco (paredes e topos, cheio ou oco, com alas, torres e telhado inclinado), clique em dois cantos em volta e escolha um estilo: ele ganha janelas, porta, cantos, faixas, telhados e andares.

- **Style**: 61 estilos. A forma continua sendo a sua.
- **Height Of A Floor**, **Distance Of Windows**, **Windows**: como ele é dividido.
- **Door**: com ou sem porta, e de que lado.
- **Rooms Inside**: oco, com andares, lâmpadas e escada.
- **Roof** e **Steepness**: o telhado do estilo ou um de 11 outros. Telhados inclinados que você já fez mantêm a forma.
- **Blocks**: paredes, acabamento, telhado e vidro à sua escolha.

![Os 61 estilos](images/features/dress-styles.png)

## Trocar o telhado (New Roof)

![Telhados novos e uma construção esticada](images/features/new-roof-stretch.png)

Tira os telhados de uma construção pronta e põe outros. Cada torre e cada ala é encontrada sozinha. Se sair telhado de mais ou de menos, mexa em **Cut Lower Or Higher**. **With The Old Roof Blocks** mantém a cor.

![Os telhados](images/features/roofs.png)

## Esticar uma construção (Stretch A Build)

Deixa a construção mais comprida, larga ou alta sem deformar: repete trechos inteiros com janelas e andares inteiros. **Repeat Another Part** tenta outro trecho quando pegou o errado.

## Mobiliar a construção inteira (Furnish A Build)

![Duas construções antes e depois, cortadas](images/features/furnish-all.png)

Clique dois cantos em volta de uma construção pronta e todos os cômodos fechados são mobiliados de uma vez. Ele acha os andares, decide o que é cada cômodo e mobilia; a linha de status diz o que saiu.

- **What It Is**: descobre pelos blocos, ou você escolhe: casa, castelo, navio, submarino, steampunk, casa moderna, escritórios.
- **Furniture**, **Wood**, **How Much**: o estilo de todos os cômodos.
- **Walls In Long Halls** divide um andar que é um salão só, com portas. **Length Of A Room** define o tamanho.
- **Ladders Between Floors**: só onde ainda não há escada.
- **Put Furniture In**: desligado, faz só pintura, paredes e escadas.
- Cômodos que já têm móveis não ganham mais.

### Pintar as paredes (Paint The Walls)

![Cinco papéis de parede; por fora continua pedra](images/features/paint-walls.png)

No **Furnish A Build** e no **Furnish Room**. Troca o bloco das paredes só por dentro: bloco com face para o ar livre, ou que dê para ver por trás de vidro, porta, escada ou cerca do lado de fora, nunca é mexido.

- **Wallpaper**: liso, madeira embaixo, listras, rodapé e faixa, ou quadros entre postes. **Colour Of The Walls**: 12 cores, ou **Own Wall Block** e **Own Second Block** para escolher o bloco.
- **Colours**: uma cor por andar, por cômodo ou para tudo.
- Pinta divisórias e paredes de 2 blocos. Parede externa de 1 bloco também é a fachada, então fica como está; **Line Thin Outer Walls** coloca uma camada de papel de parede na frente dela, por dentro.
- Postes, luzes e estantes na parede ficam.

## Quartos atrás das janelas (Rooms Behind Windows)

Faz um interior "falso": só uma faixa de cômodos logo atrás das janelas e portas, para a construção parecer habitada vista de fora. Clique dois cantos em volta dela, como no Furnish A Build. **How Deep** e **Rooms Wide** dão o tamanho dos cômodos, **Shut Curtains** fecha algumas janelas. O miolo da construção fica como está, ou é esvaziado.

![Cômodos atrás das janelas](images/features/rooms-behind.png)

## Assentar no terreno (Settle Into The Land)

![Construções antes e depois](images/features/settle.png)

Para construção que flutua, afunda no morro ou parece só largada ali. Clique dois cantos perto dela; o terreno em volta é lido sozinho.

- **Foundation**: base de pedra, blocos da própria parede, só terra, estacas de madeira ou nada.
- **Reach**: até onde o chão muda. Terra que entrou nos cômodos é retirada.
- **Earth Against The Walls**: quanto da base o barranco cobre.
- **Path From The Doors**: seis tipos de caminho, com meio degrau na subida e lanternas. Sem porta, procura um portão.
- **Bushes & Flowers**, **Stones**: arbusto nunca fica na frente de janela ou porta.

## Planificar terreno (Flatten Land)

![Um nível, terraços e planícies calmas](images/features/flatten.png)

Deixa o terreno pronto para construir. Clique em dois cantos para um retângulo ou em mais para qualquer contorno. **What To Do** tem três modos:

- **One Level**: um lugar plano. **Height** escolhe a altura: a que move menos terra, ou a do canto mais baixo, mais alto ou primeiro. **Higher Or Lower** soma blocos.
- **Terraces**: degraus morro acima, com **Step Height** blocos cada.
- **Calm The Plains**: para terreno grande. Só tira o sobe-e-desce das planícies; morros, montanhas e encostas ficam com todos os blocos. **What Counts As Plain** define quanto o chão pode variar para contar como planície, **Smoothing** a largura das ondulações que somem e **How Calm** quanto delas.

**Edges** encontra o terreno em volta com rampa suave, muro de pedra ou corte reto. **Surface** troca o bloco de cima. Com **Clear Trees & Plants** desligado, as árvores ficam e acompanham o chão. As construções dentro nunca são mexidas.

## Suavizar emendas (Blend Edges)

![Blend Edges, Paths Between Doors e Wall Around](images/features/blend-paths-wall.png)

Tira a emenda entre dois terrenos, ou entre um terreno do mod e o mundo. Clique em volta da emenda, com terra dos dois lados dentro. **Smoothing** estica o degrau, **Mix The Grounds** faz os blocos de um lado entrarem no outro em línguas e **Uneven** deixa a encosta nova natural. As árvores acompanham o chão.

## Caminhos entre portas (Paths Between Doors)

Clique em volta de casas prontas: todas as portas no nível do chão são ligadas por uma rede de caminhos. Eles se ramificam, desviam de árvores e paredes, sobem com meio degrau e atravessam água sobre um deck. **Join Old Paths** aproveita os caminhos que já existem. São seis tipos ou um bloco seu, largura de 1 a 7, com lanternas se quiser.

## Muralha em volta (Wall Around)

Clique nos cantos e a muralha se fecha sozinha. **Kind** tem todos os muros, cercas vivas e cercas do Rivers & Paths. Ela segue o relevo, para nas casas que estão no caminho e abre um portão onde passa uma estrada (**Gates**: também um por lado, um só ou nenhum).

## Margens (Dress The Shore)

![As 6 margens](images/features/shores.png)

Muda uma margem que já existe: areia, pedras, juncos e lama, campo, deck de madeira ou cais de pedra. Clique em volta dela, com água e terra dentro. **Width** é até onde chega dos dois lados.

## Porão (Cellar Below)

![Os 9 porões, vistos por cima](images/features/cellars.png)

Escava um porão embaixo de uma casa pronta. Clique em dois cantos bem junto da casa. A escada desce encostada numa parede de dentro; casas pequenas ganham escada de mão sob um alçapão. **Hidden Way Out** cria uma passagem baixa até um alçapão lá fora; a linha de status diz onde ela sai.

## Fundo distante (Backdrop)

![Os 7 fundos](images/features/backdrops.png)

Cenário distante para prints: só o lado que se vê, uma casca de blocos. Clique em dois cantos em volta do lugar que será olhado. **Side** e **Opening Angle** escolhem o pedaço do horizonte, **Rows** põe fileiras mais claras atrás. A linha de status diz a render distance necessária. Blocos que já existem ficam.

## Esvaziar uma construção (Empty A Build)

![Construções sem nada dentro](images/features/no-interior.png)

Tira tudo de dentro de uma construção pronta e põe um bloco logo atrás de cada janela e porta, para parecer fechada por fora. Escolha um bloco escuro, branco como cortina, um que brilha para janela acesa ou qualquer outro.

Construções novas têm o mesmo em **No Interior** no gerador de construções; vilas, ruas e cidades em **No Interiors**.

## Detalhar uma parede (Detail A Wall)

![Uma parede lisa em seis estilos](images/features/detail-wall.png)

Clique o canto de baixo de uma parede lisa e depois o canto de cima oposto. Só ela muda; portas e janelas que já existem ficam.

- **Style**: qualquer um dos 61. **Keep The Blocks Of The Wall** usa só os detalhes do estilo.
- **Columns**, **Bands Between Floors**, **Sills & Lintels**, **Balconies**: como no estilo, com ou sem.
- **Corners**, **Base**, **Cornice**: cantos, rodapé e topo que saem um bloco.
- Em parede grossa o vidro fica um bloco para dentro.

## Em obras (Under Construction)

![Construções prontas e em obras](images/features/works.png)

Volta uma construção pronta para quando estava sendo feita. O desfazer traz a pronta de volta.

- **How Far It Is**: até onde as paredes foram. **Frame Of The Rest** mostra a estrutura do que falta.
- **Stages Round It**: andaimes de madeira, aço, bambu ou scaffolding, com escadas. Em prédio alto também ficam pendurados nos andares novos.
- **Crane**: guindaste de torre em cinco cores ou de madeira com roda, até três.
- **Piles Of Material**, **Fence**, **Trodden Ground**: o canteiro.

## Jardins e praças (Garden / Square)

![Os 13 jardins e praças](images/features/gardens.png)

Clique em dois cantos, ou em qualquer contorno, a partir de 13 blocos. O desenho se ajusta à forma.

- **Garden**: 13 desenhos, do jardim francês ao labirinto de cerca viva, com duas praças de cidade. A seed muda canteiros, caminhos e árvores.
- **Width Of The Ways** (largura dos caminhos), **Trees** (árvores), **Lamps** (lâmpadas).
- **Ground**: nivelado ou acompanhando o relevo.

## Iluminar um lugar pronto (Light Up A Place)

![Os 12 tipos de lâmpada](images/features/light-up.png)

Ilumina um lugar que já existe, seu ou não. Clique em dois cantos em volta: a ferramenta calcula a luz de cada chão e só põe lâmpada onde está escuro.

- **Lamps**: 12 tipos. **Match The Place** olha os blocos e escolhe a lâmpada e a madeira dos postes.
- **Where**: dentro, fora ou os dois.
- **Darkest Floor**: nenhum chão fica mais escuro que isso. 1 evita monstros, 10 deixa tudo claro.
- **Hidden Share**: quantas lâmpadas já nascem escondidas, debaixo de musgo, neve ou tapete da cor do piso, e dentro das folhas das árvores.
- **Places For Lamps**: tetos, paredes, postes na beira das ruas, telhados, cavernas naturais.

## Arrumar uma construção (Tidy Up A Build)

Conserta uma construção pronta. Clique em dois cantos em volta e marque o que ela pode fazer.

- **Join Fences, Walls & Panes**: grades, vidros, cercas e muros se ligam aos blocos ao lado. Ligações que já existem ficam.
- **Floating Bits**: grupos pequenos de blocos soltos no ar somem. 0 desliga.
- **Things Without A Hold**: plantas, tochas, lanternas, tapetes e trilhos sem apoio.
- **Grass & Dirt**: grama debaixo de bloco vira terra, terra exposta ao lado de grama vira grama.
- **Leaves Never Decay**: as folhas não caem mais.

## Lobby de servidor (Server Lobby)

![Os 26 temas](images/features/lobby-themes.jpg)

Um lobby de servidor com um clique: praça com mosaico, uma peça grande no meio, um portal com nome para cada modo de jogo, casas e objetos do tema em volta e um baú gigante de cosméticos. A linha de status diz onde ficam o spawn e cada portal.

- **Theme**: 26. Novos: Olimpo, Atlântida, estação espacial, terra dos doces, mansão assombrada, fiorde viking, velho oeste, floresta de cogumelos, quarto de brinquedos, caverna de cristal e jardim no céu. Define blocos, árvores, casas, portais, planta, rocha e a peça do meio; cada um pode ser trocado separadamente.
- **Stands On**: ilha flutuante, chão, vale com penhascos, salão com cúpula e janelas altas, **Glass Dome Under Water** (cúpula de vidro no fundo do mar), **Crystal Cave** (caverna de cristal) ou **Space Station** (estação espacial).
- **Plan** (planta): praça redonda, **Boulevard** (rua com portais dos dois lados e uma construção grande no fim), meio círculo, **Round A Lake** (em volta de um lago, com pontes até o meio), **Four Courts** (quatro pátios). No salão, na caverna, na cúpula e no espaço, só as redondas.
- **Size**: de 28 a 200, do meio até a borda. **Rock Below** e a profundidade, como nas ilhas flutuantes.
- **Portals**: de 1 a 16, com os nomes em **Names** separados por vírgula. 16 molduras, quatro recheios, uma cor só ou uma para cada. **Each On An Island Of Its Own** põe cada um numa ilhota com ponte.
- **What Is Played Beside Them**: duas coisas gigantes ao lado de cada portal, escolhidas pelo nome: cama no BEDWARS, bola no FOOTBALL, dados no MINIGAMES, espada na pedra no SURVIVAL. Conhece uns 40 modos; qualquer outro nome recebe troféu, bússola, estrela e afins.
- **Round The Square**: quantidade de casas, objetos do tema, árvores e morros.
- **For The Server**: baús de cosméticos, lugares para NPCs e crates, painéis vazios, parkour, luz em tudo e parede invisível.

NPCs, hologramas e a ida para outros servidores vêm dos seus plugins. Os portais não têm blocos de portal de verdade, que mandariam os jogadores para o Nether.

### Lugares, plantas, montanhas e grandes terrenos

![Lugares, plantas e relevos](images/features/lobby-plans.jpg)

**Relief** põe montanha no fundo, em volta ou espalhada, com cascatas nos paredões, ou faz os jardins subirem em terraços.

![Grandes terrenos atrás do lobby](images/features/lobby-lands.png)

**A Great Land Behind It** faz um dos 106 lugares reais e fantásticos da ferramenta de terreno crescer atrás do lobby. **Fits The Theme** escolhe sozinho: Monte Fuji no Cherry Temple, vulcão no Infernal Court. O tamanho vai de 90 a 220 blocos.

### Meio, portais e letras

Com **Giant Thing** no meio você escolhe qualquer uma das 83 [coisas gigantes](Galeria-de-Construcoes).

![Peças do meio e molduras de portal](images/features/lobby-parts.jpg)

![Nomes sobre os portais](images/features/lobby-letters.jpg)

**Font** tem as 47 fontes de [Letters & Words](Utilitarios#letters--words); **Of The Theme** escolhe uma que combina: gótica na Medieval Town, saloon no Wild West, terror na Haunted Manor. Os nomes ficam apoiados numa viga sobre o portal, e nomes que se esconderiam ficam em duas alturas.

- **Letters Look**: retas, feitas com escadas, lajes e alçapões, ou viradas para o meio em blocos inteiros.
- **Letter Blocks**: qualquer uma das 44 famílias de blocos. **Beam Under The Letters** e **Board Behind The Letters** podem ser ligadas ou desligadas.

## Mapas de minigame (Game Maps)

![Os 17 jogos](images/features/game-maps.jpg)

Mapas para os jogos de servidor, com um clique onde fica o meio. **Game** escolhe o jogo e **Theme** define blocos, árvores, casas e portões: são os 26 temas dos lobbys, então mapa e lobby combinam.

| Jogo | O que vem |
| --- | --- |
| **BedWars** | de 2 a 8 ilhas com cama, gerador de ferro e ouro, duas lojas, baú do time e do Ender, bandeiras; ilhas de diamante entre elas e quatro pontos de esmeralda no meio |
| **SkyWars** | de 4 a 24 ilhas com baús e gaiolas de vidro, ilhotas no caminho, meio com 8 baús, mesa de encantamento e bigorna |
| **The Bridge** | duas ilhas com poço de gol, gaiolas e uma ponte de um bloco nas cores dos dois times |
| **Duel Arena** | arena redonda, oval, de oito lados ou quadrada, com 1 a 14 fileiras, arcos, galeria coberta, dois portões e camarotes |
| **Sumo** | ringue elevado sobre o vazio ou sobre água, com arquibancada e dois portões |
| **Spleef**, **TNT Run** | tambor de vidro com 1 a 8 andares, água embaixo, escada por fora e galeria para assistir |
| **Parkour** | de 10 a 400 pulos em volta de uma ilha, em blocos, lajes, postes, ilhotas ou vidro, placa de pressão a cada 12 e troféu no fim |
| **Dropper** | poço com vigas, discos, lâminas e grades, água no fim e um tubo de bolhas que leva de volta para cima |
| **Ice Boat Track** | pista fechada de gelo azul ou compactado, com zebras, pneus, largada, arquibancadas e algo grande no meio |
| **Elytra Rings** | ilha de partida, de 4 a 80 anéis descendo e um alvo para pousar |
| **Survival Games** | cornucópia de ouro, de 4 a 40 lugares em círculo, suprimentos, lagoa, morros e casas |
| **King Of The Hill** | morro em degraus com quatro escadas, área marcada no topo e de 2 a 4 portões |
| **Capture The Flag** | dois fortes com bandeira, rio com três pontes e muretas para se proteger |
| **Build Battle Plots** | de 1 a 40 terrenos numerados com borda, em volta de um palco |
| **Skyblock Start** | de 1 a 40 ilhas: a clássica, com lagoa, com cabana ou com ruína, cada uma com sua ilha de areia |
| **Dance Floor** | manchas, listras, anéis, xadrez, pixels ou ondas, com estrutura de luz, caixas de som e globo espelhado |

![O que mais dá para escolher](images/features/game-map-forms.jpg)

- **Igual para todos:** o que cada time recebe é feito uma vez e colocado girado para cada um.
- **A linha no topo** diz onde ficam spawns, camas, diamantes, gols e bandeiras, para configurar o seu plugin.
- **Size** (tamanho), **Distance Of The Islands** (distância), número de times, jogadores, andares ou pulos, **Difficulty** (dificuldade). 0 num número significa o normal do jogo.
- **Stands**: cada jogo já sabe se fica no ar ou no chão; dá para trocar.
- **In The Middle**: no BedWars, no SkyWars e no Parkour, também qualquer coisa gigante.
- Os baús vêm vazios, as lojas sem aldeão e os gols sem portal: isso é com o seu plugin.

## Vila nas árvores (Tree Village)

![As 9 vilas nas árvores](images/features/tree-village.png)

Árvores gigantes com casas redondas em volta do tronco, decks com corrimão, escadas em caracol desde o chão e pontes suspensas de árvore em árvore. Clique em dois cantos (ou mais): a partir de 34 x 34 blocos, e 100 ou mais para ter muitas árvores.

- **Village**: 9 presets, das sequoias aos cogumelos gigantes.
- **Trees**: quantas árvores, **Tree Height** (altura), **Trunk Width** (largura do tronco), **Crown** (copa larga, pinheiro ou chapéu de cogumelo), **Leaves**, **Hanging Leaves** (folhas penduradas), e o que fazer com as árvores que já existem.
- **Houses**: **Floors In A Tree** (andares por árvore) e **Little Lodges** (casinhas ao lado dos decks abertos).
- **Blocks**: casca, folhas e telhados à sua escolha.

## Vila de penhasco (Cliff Village)

![As 12 vilas de penhasco](images/features/cliff-village.png)

Casas estreitas agarradas na rocha, com passarelas sobre escoras, escadas, torres com escada de mão e pontes. Clique em dois cantos (ou mais): a partir de 40 x 40 blocos; com 90 ou mais fica melhor.

- **Village**: 12 presets: mediterrânea, porto colorido, ilha branca, lanternas vermelhas, madeira, deserto, anões, elfos, contrabandistas, mosteiro, bruxas, selva.
- **Form**: **Cliff Face** (paredão), **Gorge** (desfiladeiro com pontes), **Crag** (rochedo com casas em toda a volta), **Rock Pillars** (pilares de rocha), ou **The Ground As It Is**: não levanta nada e pendura as casas no penhasco que já existe.
- **Looks To** (para onde olha), **Levels** (níveis), **Ledges** (rocha reta ou terraços largos), **At The Foot** (terra ou água embaixo), **Waterfalls** (cachoeiras).
- **Houses**, **Floors At Most** (máximo de andares), **Bridges**, **Green** (verde).
- **Blocks**: rocha, topo, paredes e telhados à sua escolha.

## Rua com casas (Street With Houses)

![Uma rua japonesa e uma rua de cidade](images/features/street.png)

Clique ao longo da rua, em dois pontos ou mais. Ela faz curvas suaves por eles, e as casas ficam dos lados, de frente para a rua.

- **Style**: os mesmos estilos das vilas.
- **Houses On**: dos dois lados ou só de um.
- As outras opções são as das vilas: largura da rua, espaço, jardim da frente, prédios grandes, inclinação, paleta e ruína.

As casas só giram de 90 em 90 graus, então numa rua diagonal elas ficam em degraus.

## Detalhes do chão (Ground Details)

![Entulho, flores, plantação, acampamento e fundo do mar](images/features/details.png)

Enfeita o chão com **Rocks** (pedras), **Rubble** (entulho), **Flower Meadow** (flores), **Crop Fields** (plantação), **Graveyard** (cemitério), **Campsite** (acampamento) ou **Sea Floor** (fundo do mar). Use os cantos, ou coloque **Fill** em **Brush** e pinte, como no brush de floresta.

- **Amount** e **Size**: a quantidade e o tamanho.
- **Paint The Floor**: manchas de cascalho, podzol, areia e parecidos.
- **Only On Earth**: não mexe em ruas, pisos, pedra e areia.

O **Sea Floor** precisa de água por cima. Os outros precisam de terra seca.

## Ilha (Island)

![Uma ilha tropical e uma pirata](images/features/island.png)

Um clique no mar faz a ilha inteira: praia, morro, floresta, vila e um porto na costa sul. São 8 tipos.

- **Size**: do centro até a praia, de 40 a 180. A vila e o porto precisam de 55 ou mais.
- **Hill Height** e **Coast**: a altura do morro e o quanto a costa tem baías.
- **Village**, **Harbor** e **Forest**: desligue o que não quiser.
- **Hide Inner Blocks**: vale só para o preview. O interior da ilha é sempre colocado.
- **Reef Around**: corais, algas e rochas na água rasa (só no mar).

## Mobiliar um cômodo (Furnish Room)

![Sala de jantar, sala, quarto, cozinha, bar, ferreiro, estufa, sala de jogos e mezanino](images/features/rooms.png)

Clique no chão de um cômodo fechado que já existe, ou ligue **Build The Room Too** para criar o cômodo inteiro, com piso, paredes, janelas, teto e porta. São 49 tipos: os comuns de uma casa e Throne Room, Great Hall, Chapel, War Room, Treasury, Prison, Alchemy Lab, Enchanting Room, Observatory, Tea Room, Fire Pit Room, Dojo, Bath House, Shrine, Workshop, Boiler Room, Control Room, Clock Room, Hacker Den, Server Room, Clinic, Noodle Bar, Arcade, Night Club, Captain's Cabin, Hammam, Crypt, Music Room, Office, Kids Room, Gym, Laundry. Todo cômodo funciona em todo estilo; o menu mostra primeiro os que combinam.

![Cômodos dos estilos](images/features/room-styles.png)

| Style | Visual |
|---|---|
| Mansion | Cadeiras de encosto alto, painéis de madeira, lareira, lustre de vidro |
| Modern | Quartzo, sofá curvo nas salas grandes, luminárias de end rod |
| Medieval | Cercas, pedra, velas e lanternas |
| Simple | Só blocos comuns |
| Castle | Pedra, mesas longas, estandartes, armaduras, colunas |
| Japanese | Tatami, painéis de papel, alcova com pergaminho, mesas baixas |
| Steampunk | Canos de cobre, engrenagens, caldeiras, lâmpadas |
| Cyberpunk | Paredes escuras, faixas de luz, telas, neon; sem madeira |
| Wizard | Livros, ametista, poções, círculo no piso |
| Gothic | Pedra-negra, tecido vermelho, velas, caveiras |
| Arabian Palace | Azulejos em estrela, almofadas, muitas lanternas |
| Pirate Ship | Tábuas, caixotes, beliches, mapas |

Todos menos o Simple usam estados de bloco do debug stick, como portas de encosto e escadas de canto como pés de mesa. Eles ficam assim até um bloco vizinho mudar.

- **Second Wood** é a madeira dos encostos, braços, portas e painéis. **Colour** também escolhe o material dos assentos.
- **Build The Room Too**: um cômodo novo em volta do bloco clicado, com **Width**, **Depth**, **Height**, **Far Wall**, **Windows** e **Ceiling**.
- **New Floor And Beams**: num cômodo que já existe, troca o piso pelo do estilo e põe vigas no teto.
- **Walls And Floor**: três conjuntos de blocos por estilo, ou pela seed.
- **Rug Made Of**: *Blocks In The Floor* põe no chão um tapete com desenho, feito de concreto, terracota, pedra, cobre e madeira, sem lã, então nenhuma cadeira abre um buraco nele. Sobre outro cômodo, um painel de madeira esconde o tapete por baixo; se esse cômodo for muito baixo, não há tapete. *Carpet On The Floor* usa os carpetes do jogo, com lã debaixo de tudo o que fica em cima deles. A maioria usa terracota esmaltada: quatro rotações do mesmo bloco formam um medalhão, metade delas forma uma fileira de arcos, e o degradê vai da borda para o meio: ao lado de cada bloco esmaltado fica o bloco liso que tem a cor daquele lado dele, então uma cor passa para a outra. Nos tapetes largos, esses degradês desenham losangos compridos com cantos, redes de losangos, estrelas, ovais, ondas, ampulhetas e painéis, dentro de uma borda de arcos. A bainha é uma escada embutida no chão, com a parte baixa virada para o tapete; debaixo de móveis é um bloco inteiro.
- **Wall Panels**: painéis no pé das paredes e moldura no teto.
- **Loft Floor**: um mezanino em parte do cômodo, com escada e guarda-corpo. **Upstairs** escolhe para que ele serve. O cômodo precisa ter 7 blocos de altura ou mais.

- Os móveis ficam nas paredes, baixos embaixo das janelas. As portas ficam livres, e dá para andar até todo canto.
- Portas e passagens de um bloco de largura contam como o fim do cômodo. O cômodo pode ter qualquer tamanho, mas precisa de teto.
- Nada que já está no cômodo é trocado, só o piso embaixo do tapete ou com New Floor And Beams.

### Um móvel só

![As 44 peças](images/features/furniture.png)

Em **Place**, escolha uma peça em vez de Whole Room e clique com o botão direito no chão onde ela vai. Isso também funciona fora de um cômodo fechado.

- **Back To**: as costas ficam para a parede mais perto ou para o lado que você escolher. A peça encosta em uma parede a até 3 blocos.
- Para um lustre, clique no chão embaixo dele. Ele precisa de teto.
- Arraste as setas para mover a peça antes de colocar.
- Double Bed e Canopy Bed são feitas de blocos, então não dá para dormir nelas.

**Christmas Tree** coloca uma árvore decorada com presentes no cômodo, onde houver espaço.

## Trocar a paleta (Palette Changer)

![Uma casa nos blocos dela e em três paletas](images/features/repaint.png)

Clique em dois cantos em volta de uma construção pronta para dar a ela uma das 13 paletas. Madeira, pedra, concreto, terracota e lã mudam. Formas, vidro, luzes, metal e plantas ficam.

- **Change Single Blocks**: todos os materiais da construção com ícone. Clique no ícone e escolha outro bloco; escadas, lajes, muros e troncos mudam junto. A mesma lista existe nas vilas, cidades, portos e ruas, e na ferramenta de construções em **Palette & Ruins**, antes de colocar.
- **Height Above** e **Depth Below**: quanto a caixa passa acima e abaixo dos cantos.
- **Keep Ground** e **Keep Trees**: o chão natural e as árvores ficam como estão. Se uma parte da construção for confundida com eles, desligue a opção.
