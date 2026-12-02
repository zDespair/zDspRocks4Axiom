# Instalação

Você vai precisar de:

- Minecraft com **Fabric Loader** 0.14.21 ou mais novo
- **Axiom** da mesma versão do Minecraft
- O arquivo do zDspRocks4Axiom da sua versão (veja a tabela)

Baixe pelo [Modrinth](https://modrinth.com/mod/zdsprocks4axiom).

Coloque o jar na pasta `mods`, junto com o Axiom, e abra o jogo. A ferramenta aparece na barra do Axiom com um ícone de pedra (o símbolo de pedra do próprio Axiom). Passando o mouse por cima aparece *zDspRocks: Rock Formation*.

## Qual arquivo baixar?

| Minecraft | Axiom | Arquivo |
|---|---|---|
| 1.20.1 | 6.0.0 ou mais novo | `zDspRocks4Axiom-<versão>+mc1.20.1-1.21.11.jar` |
| 1.21 – 1.21.11 | 6.0.0 ou mais novo | `zDspRocks4Axiom-<versão>+mc1.20.1-1.21.11.jar` |
| 26.1 – 26.3 | 6.1.0 ou mais novo | `zDspRocks4Axiom-<versão>+mc26.1-26.3.jar` |

Isso mesmo, um arquivo só serve da 1.20.1 até a 1.21.11. A partir da 26.1 o Minecraft deixou de usar nomes ofuscados, então ela precisa de um build próprio.

As versões 1.20.2 – 1.20.6 não são suportadas: o último Axiom para elas é o 5.4.2, e a ferramenta não foi testada nele.

Não precisa do Fabric API.

## Se o ícone for um lápis

Em algumas versões do Axiom a ferramenta não consegue se registrar do jeito normal e usa a API de addons do Axiom. Funciona igual, mas fica com o ícone padrão (lápis) e sem o gizmo de mover e girar (as teclas continuam funcionando). Se isso acontecer, abra `logs/latest.log`, procure por `zDspRocks` e mande essas linhas numa issue.
