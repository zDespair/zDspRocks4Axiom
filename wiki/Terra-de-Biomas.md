# Terra de Biomas (Biome Land)

Clique o contorno de um terreno novo, desenhe regiões com bioma próprio dentro dele e coloque pontos de altura. O terreno nasce sobre o chão que já existe e se encontra com ele no contorno.

![Quatro terrenos feitos em chão irregular](images/features/land.png)

![Como colocar vários biomas em um terreno](images/features/land-steps-pt.png)

1. Clique com o botão direito o contorno do terreno todo: dois pontos para um retângulo, três ou mais para qualquer forma. O terreno em si é sempre uma planície sem árvores nem pedras, só grama e poucas flores.
2. Escolha um bioma em **Add A Biome** e clique com o botão direito onde ele vai, dentro do terreno. Dá para ter até 12 regiões. A lista no topo mostra a quem pertencem os próximos cliques; clique em uma linha para voltar a ela.
3. Para um morro ou vale seu, ligue **Clicks Add Height Points**, clique dentro do terreno e puxe o ponto para cima ou para baixo.
4. **Enter** coloca tudo, como um só passo de desfazer. **Delete** tira o último ponto.

Todo ponto pode ser movido com as setas ou em **Points**. Onde duas regiões se cobrem, vale a mais nova.



**Pontos, linhas e nomes são desenhados na tela**, por cima do jogo: sempre na frente, sempre do mesmo tamanho, mesmo atrás de um morro. O ponto escolhido fica amarelo; se estiver fora da vista, uma seta na borda mostra onde ele está. Clique na cabeça de outro ponto para escolhê-lo. Eles aparecem enquanto a janela da ferramenta está aberta. **Plan Only** mostra só as linhas e os nomes, sem nenhum bloco.

![Pontos e nomes na tela](images/features/screen-marks.png)

## Altura da base

- **Fixed Base Height** (seção Shape & Size): a planície entre os biomas fica no Y que você escolher, por exemplo 100, seja qual for o chão antigo. Cânions, lagos e depressões descem a partir dali, montanhas e platôs sobem. No contorno o terreno desce até o chão antigo.
- **Stay Above The Void**: sem altura fixa, o terreno sobe só o necessário quando um cânion ou lago passaria do fundo do mundo.
- **Hollow Inside**: só uma casca de rocha de 20 blocos, com muito menos blocos.
- **Base Land** (escolha a terra na lista de regiões): o que existe entre os biomas. **Nothing** é o padrão: nenhum bloco muda, nem chão, nem árvores, nem água; ela só diz em que altura os biomas começam (**Fixed Base Height** define esse Y). Para criar terreno novo entre os biomas, escolha planície, morros, montanhas, dunas, mesas, platôs, cânion, terraços e mais, com os seus próprios blocos. **Plain** com **Height Of The Base Land** em 0 é totalmente plano.
- **Old Water Runs In** (seção Rivers & Lakes, desligado por padrão): desligado = lagoas dentro do terreno novo somem, e rios e mares ao lado ficam onde estão. Ligado = a água que já existe enche o terreno novo que ficar mais baixo.

## Biomas

Planície, colinas de floresta, terras altas de pinheiro, colinas de bétula, floresta escura, colinas de selva, colinas de outono, campo de cerejeiras, pântano, savana, montanhas rochosas, picos nevados, floresta nevada, deserto, badlands, vulcão, terra de cogumelos, lago, praia, campo de flores, terra carmesim e terra distorcida.

- Montanhas e vulcões sobem em direção ao meio da região. Uma região maior dá uma montanha mais larga.
- O lago nunca fica mais alto que o ponto mais baixo da margem.

### Great Lands como regiões

![Great Lands dentro de um só contorno](images/features/land-great.png)

As 153 [Great Lands](Terrenos) também podem ser regiões: **Add Plains**, **Add Ready To Build**, **Add Real Places** e **Add Fantasy Lands**, todas com miniaturas.

- A altura se ajusta sozinha: o terreno acompanha o chão na borda, fica tão alto quanto o mundo e o tamanho da região permitem, e os cânions são cavados.
- **Height Of This Region** deixa mais baixo ou mais alto. Terrenos com água nivelam a própria margem.
- Uma região maior mostra mais: 150 blocos ou mais para montanhas e cânions.

## O terreno que já existe

- **Follow Old Land**: 0 (o padrão) = os morros antigos são nivelados, e o terreno vira planície. 1 = o terreno novo fica em cima dos morros antigos.
- **Edge Width**: blocos do contorno até o terreno ter a altura completa.
- **Keep Buildings**: tábuas, tijolos, pedregulho, lajes e outros blocos de construção ficam, e o terreno se aplaina perto deles. O que for feito só de terra, pedra, areia ou terracota conta como terreno.
- **Clear Old Trees And Plants**: desligado = as plantas ficam, e o terreno mais alto as soterra.

## Bordas e forma

- Os biomas não se misturam: cada um fica com o seu chão e as suas árvores dentro do próprio contorno. **Mix The Ground At Borders** liga manchas dos dois chãos na borda.
- **Blend Width**: largura da subida entre dois biomas. **Irregular Borders**: 0 = exatamente como desenhado.
- **Curved Outlines**: desligado = linhas retas de ponto a ponto.
- **Height** vale para o terreno todo, **Height Of This Region** para uma região.
- **Erosion**: a chuva abre vales nas encostas.

## Planejar primeiro

![O plano com os nomes e o terreno feito a partir dele](images/features/land-plan.png)

**Plan Only (Names, No Land)** não gera nada. Cada bioma, planalto, depressão, marco, cidade, rio, ponte e ponto de altura aparece como um contorno colorido com o nome no meio, virado para onde você olha. É rápido até em terrenos muito grandes.

- **Name On The Plan** dá um nome seu para a região.
- **Place The Plan As Blocks** coloca contornos e nomes no mundo; os contornos continuam na ferramenta.
- Desligue **Plan Only** e os mesmos contornos viram o terreno de verdade.

## Planaltos, depressões, planícies e marcos onde você quiser

![Um planalto, uma depressão e uma planície; um arco em um ponto, pilares e agulhas dentro de contornos](images/features/land-areas.png)

Escolha em **Add An Area** e clique o contorno com o botão direito, dentro do terreno: dois pontos fazem um retângulo, três ou mais qualquer forma irregular. Uma área pode passar por cima de vários biomas; cabem até 24.

- **Plateau** (planalto) e **Depression** (depressão): **Height** ou **Depth** em blocos, **Slope Width** (1 = paredão) e **Flatness** (o quanto é plano).
- **Sub-Plateaus Around** e **Sub-Depressions Around**: mesas em volta da principal, cada uma em uma altura, descendo (ou subindo) até o terreno. O número é até quantos blocos elas chegam. **Levels Inside** faz o mesmo dentro do contorno.
- **Worn Edge**: ravinas e degraus na borda, rochas da ferramenta Rocks na encosta e blocos caídos no pé.
- **Plain** (planície): nivela o terreno na altura média dele.
- **Landmarks** (marcos): 15 grandes, mostrados abaixo, e as peças menores da ferramenta Terrain. Um ponto coloca um marco ali; um contorno espalha **How Many** lá dentro.

![Um planalto com subplanaltos e uma depressão com subdepressões](images/features/land-sub.png)

Uma depressão funda ao lado de água do terreno antigo enche com essa água. Para um lago, use o bioma Lake.

### Os marcos grandes

![Os 15 marcos grandes](images/features/landmarks.png)

O chão sobe em direção a eles, a rocha segue o bioma, terra e plantas ficam em cada degrau e cipós caem das bordas.

- **Size** vai até 4, e **Height Or Depth** estica até 5 vezes: para cima, ou para baixo no Great Sinkhole, no Canyon Rift e no Impact Crater. Eles nunca passam do limite do mundo.
- **Sea Stacks** também ficam na água. **Hot Spring** e os buracos cavam o terreno.

## Cidades, rios e pontes no terreno novo

Ficam na mesma lista, **Add An Area**.

- **Town** (cidade): clique o contorno e escolha um estilo ou uma cidade europeia. **Level The Ground Under Towns** aplaina um pouco os morros ali. As outras opções estão no Construtor de Áreas.
- **River** (rio): clique ao longo do caminho, dois pontos ou mais. Ele corre da ponta mais alta para a mais baixa e faz curvas entre os seus pontos. **Bridges By Themselves** coloca pontes onde ele corre reto, mais ou menos uma a cada 130 blocos.
- **Rivers By Themselves** e **Lakes By Themselves** (acima da lista de regiões): rios que acham o próprio caminho pelo terreno pronto, dos morros até as partes baixas e o contorno, com pontes se você quiser. Eles não aparecem no plano.
- **Biggest River Runs To**: o lado do terreno por onde sai o maior desses rios, em qualquer seed.
- **Runs To** (em bioma com cânion, montanhas, morros, dunas, platôs ou um dos Great Lands): a direção para onde correm o cânion, o rio, o vale ou as cristas. O cânion então sempre passa pelo meio da região.
- **Look To** (em uma área de landmarks e na seção Landmarks): para onde o arco abre, a rocha se inclina, a água cai ou a fenda corre. Landmarks iguais de todos os lados não têm essa opção.
- **Bridge** (ponte): clique as duas pontas. Ela fica alinhada à grade. Seis estilos.

![Dois terrenos com rios que acharam o próprio caminho](images/features/land-rivers.png)

## Efeitos da ferramenta Terrain

![Marcos, glitch e chunks faltando, decay, cânion com estratos, platôs com pilares, pedras e neve](images/features/land-effects.png)

As seções abaixo da lista de biomas mudam o terreno todo. Para mudar só um bioma, clique nele na lista e marque **Own Effects For ...**: as mesmas seções passam a valer só para aquela região.

- **Relief** (junto do bioma): outra forma para o mesmo bioma, como uma savana com cânions ou uma floresta em platôs.
- **Own Ground / Soil / Rock Block**: seus blocos no lugar dos blocos do bioma.
- **Shape Details**: rugosidade, cristas mais finas e terraços.
- **Squares, Glitch & Walking**: caixas, pedaços quebrados, chunks faltando e lajes em cada degrau. **Hole Depth** 0 apaga tudo até o fim do mundo.
- **Landmarks**: lajes gigantes, arcos, chifres, torres de rocha e pilares, até 12 de cada.
- **Rocks, Caves & Snow**: as cavernas também cortam o terreno antigo; a prévia mostra só as entradas.
- **Surface**: desgaste, rocha nas encostas, estratos, manchas de solo, borda de rocha e rochas suaves.
- **Meadow (Plants)**: 19 conjuntos de plantas. **Decay**: níveis 1 a 5.

Os efeitos somem perto do contorno e não chegam em lagos, lava e construções. Ilhas flutuantes, cavernas em camadas, a arena e as sombras pintadas ficam só na ferramenta Terrain.

## Terrenos grandes

![Um terreno de 1024 x 1024 blocos](images/features/land-big.png)

Um terreno pode ter até 1024 x 1024 blocos.

- **Leitura**: só dá para ler chunks carregados. A janela mostra quanto já foi; voe sobre o resto. O que foi lido fica guardado quando você move pontos. Se mudar o mundo embaixo dele, aperte **Read The Land Again**.
- **Colocar**: Enter coloca a parte carregada. Voe até o resto e aperte Enter de novo, até a janela dizer que tudo foi colocado. Cada parte é um passo de desfazer. Não mude opções no meio.
- **Prévia**: acima de uns 550 x 550 blocos, as árvores ficam fora dela, mas são colocadas. Dá para mudar isso em Seed.
- **Relief Width** deixa morros e montanhas mais largos. Use junto com **Height**.
- As montanhas mais altas são achatadas de leve perto do topo do mundo.
- Um terreno desse tamanho leva uns 10 segundos para gerar e usa até 1 GB de memória. Dê 6 GB ou mais ao jogo.
