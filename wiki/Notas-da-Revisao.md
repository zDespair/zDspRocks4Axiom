# Notas da Revisão

O que uma revisão do mod inteiro encontrou e o que foi feito. Tudo foi testado fora do jogo: cerca de 1.270 predefinições de construções, 410 de áreas, árvores, terrenos, caminhos, rochas, tecidos e loft, a maioria também com valores aleatórios nas opções.

## 3.84.0

- **As construções assentam no chão.** Os 938 presets foram colocados em terreno plano para testar a entrada. Antes, umas 240 construções tinham o piso um bloco ou mais acima do terreno, e só dava para entrar pulando. Agora o piso ou o quintal fica no nível do chão, ou há degraus até a porta.
- **Sem placa de grama** embaixo das villas, moinhos, mausoléus, usinas, aeroporto e outros.
- **As escadas continuam descendo** em terreno inclinado, até encostar no chão.
- Opção nova **Settle Into The Ground** em Placement, ligada por padrão. Veja [Opções de Cada Ferramenta](Opcoes-das-Ferramentas).
- As imagens pequenas dos menus ainda mostram alguns presets com a grama antiga.

## 3.83.0

- **Uma ordem só para todas as janelas.** Botões, Type, Preset, favoritos, tamanho, cores e blocos, estilo, posicionamento, seed, e **Technical** bem no fim. Veja [Opções de Cada Ferramenta](Opcoes-das-Ferramentas). Nenhuma opção sumiu: 138 janelas foram comparadas com as antigas, também com valores aleatórios.
- **As cores vêm logo depois do tamanho** em toda construção e área: paleta, ruína, blocos avulsos e depois as listas completas.
- **As opções que ficavam soltas ganharam títulos,** principalmente no Construtor de Áreas.
- **Coisas fora do lugar** mudaram: base elevada, janelas em arco e escada externa estavam no meio dos blocos, e o tamanho das manchas do navio estava em Water.
- **Load Missing Chunks se desligava sozinho** assim que a seção dele era aberta. Agora fica ligado.
- **O botão Reset dos favoritos** também mexia em opções que não eram dele.

## 3.82.0

- **Mais 75 redesenhadas, de volta ao menu:** 12 casas, 59 peças para vilas, jardins, portos e fundo do mar, e 4 efeitos (fumaça de chaminé, anéis de fumaça, neblina e explosão com onda de choque).
- **Cor nova a cada seed** nas tendas, guarda-sóis, casinhas de praia, lanternas, bolo, barcos, dirigíveis, submarino, corais, vila, padaria e floricultura.
- **Continuam fora: 14.** Seis lembram bicho ou gente (tubarão de ferro, nave-colmeia, leviatã de osso, estrela-do-mar, espantalho, totem) e oito têm uma melhor em outra parte do menu: duas casas de Amsterdã, o navio de contêineres antigo, a bomba de vento, o portal vermelho e três pontes.

## 3.81.0

- **30 casas redesenhadas, de volta ao menu.** 19 dos World Styles (balinesa, newari, poço em degraus, yurts, riad, palácio renascentista, trulli, broch, tijolo de barro, Sahel, Brasil colonial, inca, asteca, maloca, tumbas na rocha, duas casas japonesas) e 11 dos Fantasy Styles (orc, goblin, Atlântida, solarpunk, abelhas, ossos, relojoeiro, alienígena, posto de gasolina, duas casas de escadas).
- **As vilas também usam as novas.** As casas ficaram maiores, então os quarteirões de 14 vilas cresceram junto.
- **Sem estante atrás de porta** nas casas pequenas desses estilos.

## 3.80.0

- **119 predefinições a menos no menu.** As 952 foram vistas uma por uma. Saíram caixas lisas, blocos disformes e retalhos soltos; ficaram 833. Vilas e construções salvas que usam alguma delas continuam funcionando.
- **Letreiros ficavam de costas para você.** Com Front Looks At Me ligado, o texto só podia ser lido espelhado.
- **Casas de conto:** a cumeeira de alguns telhados flutuava um bloco acima das telhas e, em outros, meio bloco.
- **Lens Cloud, Magic Burst e Supercell:** os anéis não se afastam mais do corpo.

## 3.78.0

### Erros corrigidos

- **Blocos que sumiam em versões mais antigas.** Lajes, escadas e muros de concreto e lã só existem a partir do Minecraft 26.3. Em todas as versões anteriores eles deixavam buracos, quase sempre em construções com Decay. Agora entra o bloco mais parecido que a versão tem. O mesmo vale para tijolos de neve, de gelo compactado e de calcita polida.
- **Nomes de blocos que não existem**, como tronco carmesim ou vidro vermelho-claro, e venezianas que saíam como tábuas inteiras (Railway Station, casas de cogumelo e outras).
- **Coisas soltas:** lanternas sem onde pendurar, portas pela metade, escadas de mão sem parede, metade de planta alta, pó de concreto na copa das árvores de doce, que cairia. As âncoras dos navios eram bigornas e também cairiam.
- **Vidraças, grades, cercas e muros** que não se juntavam ao que está ao lado.
- **Rooms Inside deixava casas vazias** quando o piso tinha terracota esmaltada ou tapete, ou quando havia porta ou janela aberta.
- **Cômodos sem caminho.** As portas agora também atravessam vidro e paredes com moldura, e as escadas de mão atravessam pisos com vão no meio. Naves altas contam como caminho, mas não recebem móveis.
- **Ferramenta que esperava para sempre** quando falhava ao girar uma construção ou planejar um caminho. Agora ela avisa.
- **Valores digitados fora da faixa do controle** (57 opções); um deles podia parar o gerador.

### Melhorias

- **Velocidade:** os maiores castelos levam cerca de metade do tempo; cidadelas voadoras, ilhas flutuantes e cidades, cerca de um terço a menos.
- **Mudar uma opção** interrompe a construção antiga em cerca de um segundo. Com cômodos num castelo grande, ela seguia por até meio minuto.
- **Casas:** toda casa com cômodos suficientes tem cozinha e quarto. Villas modernas não recebem mais salão de banquete nem sala do trono.

### Ainda em aberto

- Os maiores castelos precisam de cerca de 30 segundos.
- Alguns cantos no alto das torres, torres que voam sozinhas e beirais externos não têm caminho a pé.
- Tapetes pequenos continuam em camas, cadeiras e mesas.
