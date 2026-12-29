# Schematics

Abre schematics de qualquer versão do Minecraft. Um bloco que não existe no seu jogo vira o mais parecido, com o mesmo formato e direção, então nada para por causa de um bloco desconhecido.

![A mesma casa como está no arquivo e convertida para 1.16.5](images/features/schematics.jpg)

## Abrir um arquivo

1. Escolha a ferramenta **Schematics** e aperte **Open File**, ou escolha o arquivo em **Folder** e **File**.
2. Clique com o direito onde ele deve ficar. O posicionamento do próprio Axiom assume: setas, girar, espelhar, **Enter**.

**Copy To Clipboard** coloca na área de transferência do Axiom. Ctrl+V cola quantas vezes quiser.

| Arquivo | De onde vem |
|---|---|
| `.schem` | WorldEdit, FAWE, Axiom (Sponge 1, 2 e 3) |
| `.litematic` | Litematica |
| `.nbt` | Blocos de estrutura, Create |
| `.bp` | Blueprints do Axiom |
| `.schematic` | Minecraft 1.12 e anteriores |

## Quais blocos entram no lugar

**Replaced Blocks** lista cada bloco que faltava, o que entrou no lugar e a quantidade.

- Clique num ícone para usar outro bloco. **Leave Out** remove, **Undo** volta à sugestão.
- Essas escolhas ficam salvas para os próximos arquivos.
- **Other Blocks** troca blocos que existem, só neste arquivo.
- Blocos de outros mods são escolhidos pelas palavras do nome (`walnut_stairs` vira escada de dark oak). Confira esses.
- Algumas coisas pequenas, como velas na 1.16.5, não têm nada parecido e ficam de fora. A linha de status diz quantas.

## Fazer um arquivo para um Minecraft mais antigo

1. Abra o arquivo e escolha em **Convert To** a versão de destino (da 1.16.5 até a sua).
2. Confira **Replaced Blocks**.
3. Aperte **Save As Schematic**. O arquivo aberto não muda.

Placas, cabeças e estandartes são gravados do jeito que aquela versão lê. O conteúdo de baús fica de fora quando passa pela 1.20.5, porque os itens são salvos de outro jeito desde então. Animais, quadros e molduras não são levados.

## Import do próprio Axiom

Com **Replace Missing Blocks There Too**, o *Import Schematic* do Axiom faz o mesmo sozinho: abre o arquivo e escreve no chat o que foi trocado. Já vem ligado.
