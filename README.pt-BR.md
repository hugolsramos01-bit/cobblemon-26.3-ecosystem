# Ports comunitários do Cobblemon para 26.3

Este é o ponto de encontro dos ports experimentais para **Minecraft Java 26.3,
Fabric e Java 25**. São adaptações comunitárias não oficiais, feitas sobre o
trabalho dos autores originais. Use uma instalação separada e faça backup dos
mundos antes de testar.

| Projeto | Função | Estado público |
| --- | --- | --- |
| [Cobblemon](https://github.com/hugolsramos01-bit/cobblemon-26.3-fabric-port/tree/fabric/26.3-cobblemon-1.8.4) | Pokémon, batalhas e exploração | Código 1.8.4 experimental |
| [Asymmetric Battles API](https://github.com/hugolsramos01-bit/asymmetric-battles-26.3-port) | Formatos de batalha para addons | [Pré-release 1.5.1](https://github.com/hugolsramos01-bit/asymmetric-battles-26.3-port/releases/tag/asymmetric-1.5.1-26.3-dev.1) |
| [Raid Dens](https://github.com/hugolsramos01-bit/cobblemon-raiddens-26.3-fabric-port) | Raids cooperativas | [Pré-release 0.14.4](https://github.com/hugolsramos01-bit/cobblemon-raiddens-26.3-fabric-port/releases/tag/raiddens-0.14.4-26.3-dev.3) |
| [RCT API](https://github.com/hugolsramos01-bit/rctapi-26.3-fabric-port) | API de treinadores e progressão | Código experimental |
| [RCT Mod](https://github.com/hugolsramos01-bit/rctmod-26.3-fabric-port) | Treinadores e progressão | Código experimental |
| [Mega Showdown](https://github.com/hugolsramos01-bit/mega-showdown-26.3-fabric-port) | Mega Evolução e outras mecânicas de batalha | [Pré-release 1.3.1](https://github.com/hugolsramos01-bit/mega-showdown-26.3-fabric-port/releases/tag/mega-1.3.1-26.3-dev.1); combinação pública 1.8.4 não validada |
| [Addon Aventura](https://github.com/hugolsramos01-bit/cobblemon-aventura-26.3-public) | Santuários, ginásios e encontros | Código 0.7.0 experimental |

Os repositórios apresentam código para análise e compilação. **Isso ainda não
significa que exista um instalador público completo ou que todas as combinações tenham
sido testadas.** Consulte requisitos, licença e resultados de teste em cada
projeto. Os componentes têm licenças diferentes; código disponível não significa
que todos usem uma licença open source equivalente.

O Cobblemon é a base; Raid Dens também precisa do Asymmetric Battles, e RCT Mod
precisa da RCT API. Cliente e servidor precisam de builds compatíveis e, quando
indicado no projeto, exatamente iguais. Os arquivos feitos para 1.21.1 não são
intercambiáveis com os ports 26.3.

O [**addon Aventura**](https://github.com/hugolsramos01-bit/cobblemon-aventura-26.3-public)
tem código público; o modpack com estruturas, encontros e addons ainda está em integração.
Seus pacotes privados de teste não são uma versão pública e não incorporam
automaticamente cada atualização dos repositórios acima. A distribuição pública
precisa fixar e validar o conjunto de versões do cliente e do servidor.

O código público do Cobblemon não contém os áudios privados de Pokémon. Quem
tiver áudios que possa usar pode seguir o [guia opcional de sons ambientes](https://github.com/hugolsramos01-bit/cobblemon-26.3-fabric-port/blob/fabric/26.3-cobblemon-1.8.4/docs/custom-pokemon-ambience.md).

Para ajudar, abra uma issue no repositório do mod envolvido, informando versões
exatas, passos para reproduzir e logs ou imagens sem dados pessoais. Use este
repositório para assuntos que envolvam vários projetos ou o futuro modpack.
Consulte o [README em inglês](README.md) para créditos e mais detalhes.
