# Ports comunitários do Cobblemon para 26.3

Este é o ponto de encontro dos ports experimentais para **Minecraft Java 26.3,
Fabric e Java 25**. São adaptações comunitárias não oficiais, feitas sobre o
trabalho dos autores originais. Use uma instalação separada e faça backup dos
mundos antes de testar.

| Projeto | Função | Estado público |
| --- | --- | --- |
| [Cobblemon](https://github.com/hugolsramos01-bit/cobblemon-26.3-fabric-port/tree/fabric/26.3-cobblemon-1.8.4) | Pokémon, batalhas e exploração | [Pré-release 1.8.4](https://github.com/hugolsramos01-bit/cobblemon-26.3-fabric-port/releases/tag/cobblemon-1.8.4-26.3-dev.2) |
| [Asymmetric Battles API](https://github.com/hugolsramos01-bit/asymmetric-battles-26.3-port) | Formatos de batalha para addons | [Pré-release 1.5.1](https://github.com/hugolsramos01-bit/asymmetric-battles-26.3-port/releases/tag/asymmetric-1.5.1-26.3-dev.2) |
| [Raid Dens](https://github.com/hugolsramos01-bit/cobblemon-raiddens-26.3-fabric-port) | Raids cooperativas | [Pré-release 0.14.4](https://github.com/hugolsramos01-bit/cobblemon-raiddens-26.3-fabric-port/releases/tag/raiddens-0.14.4-26.3-dev.5) |
| [RCT API](https://github.com/hugolsramos01-bit/rctapi-26.3-fabric-port) | API de treinadores e progressão | [Pré-release 0.16.2](https://github.com/hugolsramos01-bit/rctapi-26.3-fabric-port/releases/tag/rctapi-0.16.2-26.3-public.1) |
| [RCT Mod](https://github.com/hugolsramos01-bit/rctmod-26.3-fabric-port) | Treinadores e progressão | [Pré-release 0.19.2](https://github.com/hugolsramos01-bit/rctmod-26.3-fabric-port/releases/tag/rctmod-0.19.2-26.3-public.3) |
| [Mega Showdown](https://github.com/hugolsramos01-bit/mega-showdown-26.3-fabric-port) | Mega Evolução e outras mecânicas de batalha | [Pré-release 1.3.1](https://github.com/hugolsramos01-bit/mega-showdown-26.3-fabric-port/releases/tag/mega-1.3.1-26.3-dev.4-resource-candidate); Mega validada em GameTest, confira os limites |
| [Addon Aventura](https://github.com/hugolsramos01-bit/cobblemon-aventura-26.3-public) | Santuários, ginásios e encontros | [Pré-release 0.7.0](https://github.com/hugolsramos01-bit/cobblemon-aventura-26.3-public/releases/tag/aventura-0.7.0-26.3-dev.1) |

Os repositórios apresentam código e pré-releases para teste. **Isso ainda não
significa que o modpack tenha sido validado em todas as situações.** Consulte
requisitos, licença e resultados de teste em cada
projeto. Os componentes têm licenças diferentes; código disponível não significa
que todos usem uma licença open source equivalente.

**Quer jogar o conjunto completo?** Comece pela [pré-release do modpack Aventura](https://github.com/hugolsramos01-bit/aventura-modpack-26.3/releases/tag/aventura-0.7.0-26.3-public.9)
e pelo [guia de instalação em português](https://github.com/hugolsramos01-bit/aventura-modpack-26.3/blob/main/README.pt-BR.md).
Para instalar apenas um mod, use a release correspondente na tabela e confira
as dependências no repositório dele. O addon Aventura e o modpack completo são
downloads separados.

O Cobblemon é a base; Raid Dens também precisa do Asymmetric Battles, e RCT Mod
precisa da RCT API. Cliente e servidor precisam de builds compatíveis e, quando
indicado no projeto, exatamente iguais. Os arquivos feitos para 1.21.1 não são
intercambiáveis com os ports 26.3.

## O modpack Aventura

A [**public.9**](https://github.com/hugolsramos01-bit/aventura-modpack-26.3/releases/tag/aventura-0.7.0-26.3-public.9) traz correções de sons do Mega e de um cristal no Wishing Weald. A public.8 corrigiu um crash ao escolher golpes na raid presente na public.7. Ela fixa 19 downloads; os JARs não estão dentro do arquivo. JEI é necessário no cliente e no servidor dedicado.

| Cenário | O que foi verificado |
| --- | --- |
| Instalação | O Prism importou a public.8; os 19 JARs instalados conferiram com o manifesto. O cliente importado conectou a servidor dedicado offline e recebeu 1.559 treinadores. |
| Inicial e treinador | O cliente public.8 importado conectou a um servidor dedicado offline e venceu uma treinadora com Pokémon de teste no nível 100. A escolha de inicial foi verificada no cliente public.7 importado. |
| Mega Evolução | Um GameTest de cliente com os JARs instalados da public.8 verificou Mega pela interface, turno de batalha, vitória e reversão. |
| Raid | Cliente e servidor offline em processos separados, usando os JARs exatos da public.8, derrotaram um Zubat e gravaram uma bolsa de raid com um auxiliar de teste no cliente. |
| Raid public.9 | Cliente e servidor exatos da public.9 montada localmente derrotaram Zubat e gravaram uma bolsa, com auxiliar de teste. |
| Falta testar | Pressão física da tecla, recompensa de captura, multiplayer autenticado e raids com dois jogadores. |

O [guia de montagem local](https://github.com/hugolsramos01-bit/aventura-modpack-26.3/blob/main/README.pt-BR.md#montagem-local-para-curseforge-e-servidor) cria um ZIP no formato CurseForge e outro para o servidor. A importação desse ZIP no aplicativo CurseForge ainda não foi testada; confira as licenças dos componentes antes de redistribuir os arquivos gerados.

Os pacotes privados de teste são separados e não recebem automaticamente as atualizações públicas. O código público do Cobblemon não contém os áudios privados de Pokémon. O [guia opcional de sons ambientes](https://github.com/hugolsramos01-bit/cobblemon-26.3-fabric-port/blob/fabric/26.3-cobblemon-1.8.4/docs/custom-pokemon-ambience.md) explica como adicionar áudios que você tenha autorização para usar.

Veja o [guia de instalação e testes do modpack](https://github.com/hugolsramos01-bit/aventura-modpack-26.3/blob/main/README.pt-BR.md) e o [histórico de validação arquivado](docs/validation-history.pt-BR.md) para os testes das versões anteriores e seus limites.

## Como contribuir

Abra uma issue no repositório do mod envolvido, com versões exatas, passos para reproduzir e logs ou imagens sem dados pessoais. Use este repositório para assuntos que envolvam vários projetos.

Cobblemon é criado pela [equipe Cobblemon](https://gitlab.com/cable-mc/cobblemon); Raid Dens e Asymmetric Battles são de [necro50n3 e contribuidores](https://github.com/necro50n3); RCT e sua API são de [HDainester e contribuidores](https://gitlab.com/srcmc/rct). Consulte cada repositório para licenças e atribuições completas.

Estado revisado em 9 de dezembro de 2026. · [English](README.md)
