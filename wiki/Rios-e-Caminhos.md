# Rios e Caminhos

Clique em pontos no chão (como na ferramenta Line do Axiom) e crie entre eles um rio, riacho, estrada, rua, ferrovia, trilha ou linha de energia. Enter coloca, Delete remove o último ponto.

**Ramificações:** clique com o botão direito num ponto existente para criar um braço a partir dele; os rios podem se juntar e se dividir. O volume de água se soma onde dois rios se encontram (dois rios de largura 10 dão um de uns 14, mais fundo) e se reparte onde eles se dividem.

**Água:** usa a correnteza de verdade do Minecraft (níveis 1 a 7 descendo os degraus, água caindo nas cachoeiras) e nunca fica acima do chão: sem margens levantadas.

| | |
|:-:|:-:|
| ![Rio ramificado](images/paths/river-graph.png)<br>**River:** dois braços se juntando | ![Cachoeira](images/paths/waterfall.png)<br>**Degraus e cachoeira** |
| ![Cruzamento](images/paths/road-junction.png)<br>**Road:** os braços se encontram num cruzamento só | ![Rua](images/paths/street.png)<br>**Street:** calçadas, meio-fio e postes |
| ![Ferrovia](images/paths/rail.png)<br>**Railway:** construída sobre pilares até o chão | ![Atalhos](images/paths/desire-paths.png)<br>**Desire paths** (vista de cima): atalhos pela grama onde a estrada dá a volta |

## Cânion (Canyon)

![Os 14 estilos, aqui com rio](images/paths/canyons.png)

São dois tipos: **Canyon** (seco) e **Canyon With River** (com rio). Clique nos pontos por onde ele passa. A rocha é escavada de verdade, então há paredes que se inclinam para fora, degraus, torres de pedra e pontes naturais.

- **Style**: 14 estilos, do Grand Canyon e do cânion estreito até uma fenda de lava. Define tamanho, blocos e plantas, e tudo pode ser mudado.
- **Width**, **Depth**, **Floor Width**: até 200 de largura e 150 de profundidade.
- **Raise The Land**: levanta o terreno em vez de cavar. Em mundo plano, ou onde falta profundidade, isso acontece sozinho.
- **Open Ends**: as pontas sobem até a superfície, para dar para entrar andando.
- **Side Gullies**, **Rubble**, **Rock Towers**, **Natural Bridges**, **Side Falls**, **Plants & Trees**.
- **Generate Palettes** cria oito conjuntos de cores de rocha para escolher.
- Um cânion grande demais para a memória é feito menor, e a linha de status avisa.

## Linha de energia (Power Line)

![Postes de madeira, de concreto e torres de alta tensão](images/paths/power-line.png)

Escolha **Power Line** no Type. Cada ponto que você clica ganha um poste, e outros são distribuídos por igual entre eles. Os braços viram conforme a linha, e dá para fazer ramificações.

- **Poles**: Wooden Poles (madeira), Concrete Poles (concreto) ou High Voltage Towers (alta tensão).
- **Height** e **Distance**: altura e distância. O poste cresce sozinho onde o fio chegaria perto demais do chão.
- **Max Range**: até onde a linha pode ir a partir do primeiro ponto, 1.024 blocos no começo e no máximo 8.192. O chão só é lido nos chunks que o jogo carregou. Para linhas muito longas, aumente a distância de renderização ou coloque em partes.
- **Cables** e **Cable Sag**: o quanto os fios pendem.
- **Transformers** e **Street Lights**: só nos postes de madeira e concreto.

O tipo Lamp Posts & Power Lines em [Estruturas](Construcoes) continua fazendo uma fila reta.

## Muros e cercas (Wall / Fence)

![Muro de pedra, sebe, cerca, grade, paliçada, muro baixo e muralha](images/paths/walls.png)

Escolha **Wall / Fence** no Type e clique nos cantos. O topo fica nivelado entre dois postes e sobe ou desce em degraus com o chão.

- **Kind**: Stone Wall (pedra), Hedge (sebe), Wooden Fence (cerca), Iron Railing (grade), Palisade (paliçada), Low Wall (muro baixo) ou City Wall (muralha). Também ajusta tamanhos e blocos.
- **Height**, **Thickness** e **Post Distance**: em ladeira forte, uma distância menor acompanha melhor o chão.
- **Gates Per Stretch**: aberturas entre cada dois pontos. Para um portão num lugar exato, clique um ponto perto de cada lado dele.
- **Towers On Points** (City Wall): uma torre redonda em cada ponto. Desmarque para uma muralha simples.

## Montanha-russa (Roller Coaster)

![Um circuito fechado com loop](images/paths/coaster.png)

Escolha **Roller Coaster** no Type e clique o trajeto em ordem. O primeiro ponto é a estação. Depois vêm a subida, a grande queda e morros cada vez mais baixos. O trilho nunca passa por baixo do chão.

- **Height**: altura do topo da subida.
- **Loops**: até 4. Só cabem em trechos longos e retos depois da primeira queda.
- **Closed Circuit**: liga o último ponto ao primeiro, com três pontos ou mais.

Opções em resumo: Type, Route (Straight / Follow Ground / Natural Route), largura, profundidade, curvas, cachoeiras, pedras, vegetação, pintura das margens, faixas, calçadas, postes, estradas gastas, atalhos (quantidade, largura e dois blocos próprios) e todos os blocos. Cada seção tem um botão **Reset**.

## Muros de castelo, paliçadas e colunatas pelos pontos

![Muros que seguem os pontos](images/features/path-walls.png)

No tipo **Wall**, a lista **Kind** também tem os muros da ferramenta de construções: muros de castelo, colunatas, paliçadas, muros de jardim, cercas e fachadas com pilares. Eles viram com a linha em qualquer ângulo e acompanham o terreno em degraus.

- **Towers On Points** põe uma torre redonda ou quadrada em cada ponto, com largura, altura e telhado pontudo opcional. O passadiço atravessa as torres.
- **Gates Per Stretch** abre passagens em arco no muro.
- **Swap Front And Back** vira a frente do muro para o outro lado da linha.
- **As Set In The Building Tool** usa o muro que está configurado em Walls, Arches & Pillars, com todas as listas de blocos.
