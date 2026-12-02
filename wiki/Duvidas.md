# Dúvidas

**O preview demora para aparecer.**
Presets grandes (Tepui, Mountain Ridge, Uluru) têm centenas de milhares de blocos, e a erosão adiciona mais trabalho. A linha de status mostra quando está gerando, e o preview vai aparecendo em alguns frames depois que termina. Diminua o Scale enquanto testa e aumente só na versão final.

**"Formation too large" / "Rocks too large to generate".**
Existe um limite de tamanho para o jogo não ficar sem memória. Diminua o Scale, os tamanhos ou o Rock Count.

**O que o Adapt To Terrain faz?**
Ele lê o chão de verdade em volta do preview. Com Metaballs ligado, as rochas se fundem com esse chão com uma base suave em vez de só ficarem apoiadas. Com erosão ligada, os detritos, o sedimento e a linha d'água seguem o terreno real em vez de um chão plano. Ele relê o terreno toda vez que você move o preview, e só roda com metaballs ou erosão ligados, então não pesa nada fora disso. As formações esperando no Deferred Placement ainda não estão no mundo, então não contam como terreno.

![Adapt To Terrain](images/features/adapt-to-terrain.png)

**Como faço rochas ou ilhas flutuando?**
Desligue Follow Terrain e Extend To Ground e use Height Offset ou Page Up. O preset Floating Island Base foi feito para isso.

**A grama aparece nas laterais.**
Diminua o **Max Slope** no Top Cover. O padrão é 50°; uns 30° deixam só nas partes planas.

**As rachaduras cortam a grama.**
Deixe o **Protect Top Cover From Cracks** ligado (ele já vem ligado).

**O ícone é um lápis e não tem gizmo.**
Veja [Instalação](Instalacao). A ferramenta continua funcionando pelo teclado.

**Precisa instalar no servidor?**
Não. É client-side. Ele coloca os blocos pelo Axiom, então valem as mesmas regras de qualquer edição do Axiom naquele servidor.

**Forge / NeoForge?**
Só Fabric.

**Os números dos presets mudaram.**
O menu é em ordem alfabética, então presets novos empurram os números depois deles. A [Galeria de Presets](Galeria-de-Presets) sempre bate com a versão mais nova.
