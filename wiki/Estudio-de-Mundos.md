# Estúdio de Mundos

Um programa separado, fora do Minecraft, para mundos inteiros: de 1.024 x 1.024 até 32.768 x 32.768 blocos. Você desenha biomas, alturas, rios, cidades e construções num mapa, e ele grava um mundo de Minecraft pronto.

Ele usa os mesmos biomas, paisagens, árvores, cidades e construções do mod. O mapa continua rápido em qualquer tamanho, porque só é calculado o que você está vendo; os blocos são feitos na hora de gravar o mundo.

![O World Studio em 3D, com uma vila, uma cidade e um castelo](images/features/world-studio.jpg)

## Como abrir

1. Descompacte o zip e dê dois cliques em **Start zDsp World Studio**. Ele acha o Java que vem com o Modrinth App (17 ou mais novo).
2. Escolha tamanho, costa, clima e a quantidade de Great Lands, aperte **Another One** até gostar e depois **Make This Map**.

## Ferramentas

| Tecla | Ferramenta | O que faz |
|---|---|---|
| 1 | **Biome** | Pinta um bioma. Colinas, árvores e plantas vêm sozinhas. Em *Type* também estão as Great Lands da ferramenta de [Terrenos](Terrenos). |
| 2 | **Fill** | Troca o bioma de uma região inteira. |
| 3 | **Raise** | Levanta enquanto você segura o botão. Shift abaixa. No mar, cria ilhas. |
| 4 | **Smooth** | Tira as ondulações. |
| 5 | **Flatten** | Deixa o terreno na altura do ponto onde você começou. |
| 6 | **River** | Desenhe uma linha. A água corre para a ponta mais baixa e abre o próprio vale. **Let Them Find Their Way** cria rios sozinho. |
| 7 | **Town** | Desenhe um retângulo, ou pinte qualquer forma com o pincel: cidades, cidades de prédios altos, portos, jardins, vilas nas árvores, ilhas flutuantes e mais coisas do [Construtor de Áreas](Construtor-de-Areas). |
| 8 | **Build** | Um clique coloca castelo, casa, torre, navio ou qualquer outro preset de [Construções](Construcoes). |
| 9 | **World** | Alturas, mar, árvores, chuva e tamanhos do mapa inteiro. |

- **Pincel de town:** ponha **Draw With** em **Brush** e pinte a vila. **Brush, Add To The Chosen One** aumenta, **Brush, Cut From The Chosen One** tira um pedaço. Vale para vilas, cenas, quarteirões, cidades de prédios, parques de diversão, jardins e vilas nas árvores.
- **Rio na vila:** escolha a vila e ajuste **River**. As pontes aparecem sozinhas.

![Vilas pintadas com o pincel, com rios](images/features/town-brush.jpg)

- **Mouse:** arrastar com o botão direito move o mapa, a roda dá zoom, Ctrl + roda muda o pincel, e um clique direito pega o bioma que está ali.
- **In 3D** (Tab) mostra o terreno do alto. Todas as ferramentas funcionam ali também. O botão direito olha em volta, W A S D voa.
- **Cidades e construções:** clique para escolher, arraste para mover, Delete remove. As opções ficam abaixo dos presets.
- Ctrl + Z desfaz. O mapa se salva sozinho a cada minuto e meio; a janela inicial oferece ele de novo.

## Build World

- **A New World** vai direto para a pasta saves de um perfil. As pastas do Modrinth, do CurseForge e do launcher são achadas sozinhas.
- **Only What Changed** grava só as regiões de 512 x 512 blocos que você mudou desde a última vez.
- **Into A World Made In Minecraft** coloca o mapa num mundo que já existe.
- As duas últimas substituem tudo nessas regiões, inclusive o que você construiu nelas. As regiões antigas ficam em `zdsp-backup`, dentro do mundo. Feche o mundo no Minecraft antes.
- Versões da 1.18.2 à 1.21.11. O Minecraft 26 atualiza o mundo ao abrir.
- **Work At Once** define quantas regiões são feitas ao mesmo tempo, cerca de 1 GB de memória cada. Dá para continuar desenhando enquanto isso.

## Bom saber

- Vales da chuva, blocos soltos e o lugar exato de cada árvore só aparecem no mundo pronto. O mapa mostra tudo simplificado.
- Uma região larga de uma Great Land é feita de várias, lado a lado. **Great Land Size**, em *World*, diz a largura de cada uma.
- O subsolo é maciço: sem cavernas e sem minérios.
