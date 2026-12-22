# Instalação

Você vai precisar de:

- Minecraft com **Fabric Loader** 0.14.21 ou mais novo
- **Axiom** da mesma versão do Minecraft
- O arquivo do zDsp4Axiom da sua versão (veja a tabela)

Coloque o jar na pasta `mods`, junto com o Axiom, e abra o jogo. As ferramentas aparecem na barra do Axiom: rochas, terreno, rios e caminhos, árvores, estruturas e utilitários. Passe o mouse por cima de um ícone para ver o nome.

**Usava os mods separados?** Apague antes os jars antigos do zDspRocks4Axiom, zDspTerrain4Axiom, zDspTrees4Axiom e zDspBuildings4Axiom. Este substitui os quatro, e o jogo avisa se algum deles ainda estiver lá.

## Qual arquivo baixar?

| Minecraft | Axiom | Arquivo |
|---|---|---|
| 1.20.1 | 6.0.0 ou mais novo | `zDsp4Axiom-<versão>+mc1.20.1-1.21.11.jar` |
| 1.21 – 1.21.11 | 6.0.0 ou mais novo | `zDsp4Axiom-<versão>+mc1.20.1-1.21.11.jar` |
| 26.1 – 26.4 | 6.1.0 ou mais novo | `zDsp4Axiom-<versão>+mc26.1-26.4.jar` |

Isso mesmo, um arquivo só serve da 1.20.1 até a 1.21.11. A partir da 26.1 o Minecraft deixou de usar nomes ofuscados, então ela precisa de um build próprio.

As versões 1.20.2 – 1.20.6 não são suportadas: o último Axiom para elas é o 5.4.2, e a ferramenta não foi testada nele.

Não precisa do Fabric API.

## Se o ícone for um lápis

Em algumas versões do Axiom a ferramenta não consegue se registrar do jeito normal e usa a API de addons do Axiom. Funciona igual, mas fica com o ícone padrão (lápis) e sem o gizmo de mover e girar (as teclas continuam funcionando). Se isso acontecer, abra `logs/latest.log`, procure por `zDsp` e mande essas linhas numa issue.
