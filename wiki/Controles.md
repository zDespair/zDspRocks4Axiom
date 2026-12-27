# Controles

## Todas as ferramentas com preview

Rocks, Terrain, Trees, Structures e Utilities.

| Tecla / ação | O que faz |
|---|---|
| Botão direito | Cria o preview onde você clicou. Cada clique faz outro, com seed nova. Com **Hold This One** marcado, o clique só move o que já está na tela. |
| Enter | Coloca o preview. |
| Delete | Cancela o preview. |
| Ctrl+Z | Desfaz, como qualquer edição do Axiom. |
| Arrastar o gizmo (esquerdo) | Setas e cubo do meio movem, o anel gira. |
| Setas | Movem para frente, trás e lados, a partir de onde você olha. |
| Page Up / Page Down | Sobe / desce. |
| Shift + tecla de mover | Move 5 vezes mais. |
| R / Shift + R | Gira para um lado / para o outro. O passo está na tabela abaixo. |
| Ctrl + clique num slider | Digita um valor exato. |

Se você mudou as teclas de mover (nudge) do Axiom, o preview usa as suas em vez das setas.

| Ferramenta | Quanto o R gira |
|---|---|
| Rocks | Rotate Step, 15° no começo. **T** inclina e **Y** rola também. |
| Terrain | Rotation Step, 15° no começo. |
| Trees | Sempre 90°. |
| Structures, Utilities | Rotation Step, 90° no começo. Outros ângulos funcionam, mas ficam menos limpos. |

As teclas só funcionam com o preview na tela e sem nenhum campo de texto ativo.

## Rivers & Paths

| Tecla / ação | O que faz |
|---|---|
| Botão direito no chão | Adiciona um ponto. |
| Botão direito num ponto | Continua a partir dele, para fazer um braço. |
| Enter | Constrói a linha toda. |
| Delete | Remove o último ponto. |

## Area Builder

| Tecla / ação | O que faz |
|---|---|
| Botão direito | Adiciona um canto. Dois cantos fazem um retângulo. |
| Enter | Coloca a área toda. |
| Delete | Remove o último canto. |

No Forest com **Fill** em Brush: segure o botão direito para pintar, Enter coloca e Delete desfaz a última passada.

## Mover os pontos

Rivers & Paths, Area Builder, Cloth, Loft e Biome Land deixam mover os pontos que você clicou.

| Tecla / ação | O que faz |
|---|---|
| Botão esquerdo no marcador | Escolhe aquele ponto. Ele fica laranja. |
| Arrastar as setas | Move o ponto. A prévia acompanha logo depois que você para. |
| **Points** na janela da ferramenta | Move 1 ou 5 blocos por vez, ou remove o ponto. |

- Em Rivers & Paths e Area Builder, o ponto movido para o lado segue o chão.
- Subir e descer funciona em Cloth e Loft, em Furnish Room e Palette Changer, e em estradas, ruas e ferrovias com **Route** em Straight.
- Rochas, terrenos, árvores e construções já têm as setas na prévia inteira.
- O pincel de floresta não tem pontos para mover.

## Cloth e Loft

| Tecla / ação | O que faz |
|---|---|
| Botão direito | Adiciona um ponto onde o tecido fica preso. |
| Enter | Coloca o tecido. |
| Delete | Remove o último ponto. |

## Trees: modo Brush

Coloque **Mode** em Brush para plantar várias árvores a cada clique.

| Tecla / ação | O que faz |
|---|---|
| Botão direito | Planta árvores em volta do clique. |
| Enter | Coloca todas as que estão esperando (com **Deferred** ligado). |
| Delete | Limpa as que estão esperando. |
| < e > na janela | Escolhem uma árvore, para mover ou girar só ela. |

Com **Deferred** desligado, cada clique já coloca.

## Só no Rocks

| Tecla / ação | O que faz |
|---|---|
| Alt + botão direito | No Deferred Placement: seleciona a formação esperando mais perto para editar. |
| Enter | No Deferred Placement: coloca todas as formações esperando. |
| Delete | No Deferred Placement: remove a que você está editando e volta para a anterior. |

- **Face Player Direction** vira cada preview novo para onde você está olhando. Os sliders de Rotate somam por cima.
- **Follow Terrain** reajusta as rochas ao chão sempre que você move o preview. **Adapt To Terrain** faz o mesmo para metaballs e erosão.
- **Place Without Confirmation** pula o preview: o clique direito já coloca.

## Trabalho demorado

O que demora mostra um cartão no canto do mundo: o que está sendo feito, quanto já foi e **Cancel**. Previews grandes crescem do chão para cima em vários quadros, então o jogo continua andando. Antes de colocar mais de 350 mil blocos, uma página com a imagem da ferramenta avisa: esse último passo segura o jogo por um momento, porque o Axiom recebe todos os blocos de uma vez (e um Ctrl+Z desfaz tudo). **Delete** ainda cancela antes disso.

![O cartão e a página](images/features/progress.png)
