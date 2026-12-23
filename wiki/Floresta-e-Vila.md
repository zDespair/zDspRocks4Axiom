# Floresta e Vila (Forest & Village)

Clique nos cantos de uma área e ela é preenchida com uma floresta ou uma vila inteira, acompanhando o chão.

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

As plantas só ficam em terra. Em pedra pura saem as árvores, mas não a grama.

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
