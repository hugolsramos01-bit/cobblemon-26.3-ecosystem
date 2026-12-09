# Histórico de validação (arquivado em 9 de dezembro de 2026)

Esta cópia preserva o índice anterior e os registros históricos. Para recomendações atuais, veja o [README principal](../README.pt-BR.md).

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
| [Mega Showdown](https://github.com/hugolsramos01-bit/mega-showdown-26.3-fabric-port) | Mega Evolução e outras mecânicas de batalha | [Pré-release 1.3.1](https://github.com/hugolsramos01-bit/mega-showdown-26.3-fabric-port/releases/tag/mega-1.3.1-26.3-dev.2); Mega validada em GameTest, confira os limites |
| [Addon Aventura](https://github.com/hugolsramos01-bit/cobblemon-aventura-26.3-public) | Santuários, ginásios e encontros | [Pré-release 0.7.0](https://github.com/hugolsramos01-bit/cobblemon-aventura-26.3-public/releases/tag/aventura-0.7.0-26.3-dev.1) |

Os repositórios apresentam código e pré-releases para teste. **Isso ainda não
significa que o modpack tenha sido validado em todas as situações.** Consulte
requisitos, licença e resultados de teste em cada
projeto. Os componentes têm licenças diferentes; código disponível não significa
que todos usem uma licença open source equivalente.

**Quer jogar o conjunto completo?** Comece pela [pré-release do modpack Aventura](https://github.com/hugolsramos01-bit/aventura-modpack-26.3/releases/tag/aventura-0.7.0-26.3-public.8)
e pelo [guia de instalação em português](https://github.com/hugolsramos01-bit/aventura-modpack-26.3/blob/main/README.pt-BR.md).
Para instalar apenas um mod, use a release correspondente na tabela e confira
as dependências no repositório dele. O addon Aventura e o modpack completo são
downloads separados.

O Cobblemon é a base; Raid Dens também precisa do Asymmetric Battles, e RCT Mod
precisa da RCT API. Cliente e servidor precisam de builds compatíveis e, quando
indicado no projeto, exatamente iguais. Os arquivos feitos para 1.21.1 não são
intercambiáveis com os ports 26.3.

O [**addon Aventura**](https://github.com/hugolsramos01-bit/cobblemon-aventura-26.3-public)
tem código público e uma [pré-release experimental do modpack](https://github.com/hugolsramos01-bit/aventura-modpack-26.3/releases/tag/aventura-0.7.0-26.3-public.8).
O `.mrpack` public.2 fixava 19 downloads públicos; um cliente offline externo conectou
e carregou 1.559 treinadores. O `.mrpack` public.2 foi importado no Prism
Launcher 12.0.0 e os 19 arquivos baixados passaram na verificação de hashes.
O cliente importado conectou a um servidor local offline, recebeu os dados dos
treinadores e escolheu um inicial. A public.3 atualiza o RCT e corrige o crash com ID
de treinador inválido, verificado com os mods em cliente e servidor isolados.
O `.mrpack` public.3 também foi importado no Prism e os 19 JARs conferiram
nos hashes. O cliente importado escolheu um inicial, iniciou uma batalha com
treinadora, executou um turno e desistiu. Vitória contra treinador, Mega,
raids e multiplayer autenticado ainda precisam ser testados nessa instalação.
Os pacotes privados de teste são separados e não
incorporam automaticamente cada atualização pública.

A public.4 atualiza o Raid Dens para dev.4. Um GameTest de cliente e servidor
dedicado verificou a entrada no covil com e sem exigência de chave; o conjunto
exato de JARs do cliente public.4 também conectou a um servidor externo offline.
O `.mrpack` public.4 ainda não foi importado em um launcher, e o teste externo
não iniciou uma raid.

O código público do Cobblemon não contém os áudios privados de Pokémon. Quem
tiver áudios que possa usar pode seguir o [guia opcional de sons ambientes](https://github.com/hugolsramos01-bit/cobblemon-26.3-fabric-port/blob/fabric/26.3-cobblemon-1.8.4/docs/custom-pokemon-ambience.md).

Para ajudar, abra uma issue no repositório do mod envolvido, informando versões
exatas, passos para reproduzir e logs ou imagens sem dados pessoais. Use este
repositório para assuntos que envolvam vários projetos ou o futuro modpack.
Consulte o [README em inglês](README.md) para créditos e mais detalhes.

A public.5 atualiza o Cobblemon para dev.2 e corrige um crash de memória da IA de Pokémon do jogador observado ao iniciar uma raid. O JAR exato passou em GameTest de início de batalha e iniciou num servidor offline separado com um conjunto semelhante usando Mega Showdown dev.1 e dois mods exclusivos de cliente. Os 19 downloads da public.5 passaram na verificação de hashes. Importação da public.5 em launcher, raid completa, vitória contra treinador, Mega e multiplayer autenticado continuam sem validação nesse pacote exato.

O Raid Dens dev.5 corrige um crash no registro de provedores do Jade; o modpack public.5 ainda fixa o Raid Dens dev.4 e não inclui Jade.

O modpack public.6 agora fixa Raid Dens dev.5. Os 19 downloads passaram na verificação de hashes; uma raid completa permanece pendente.

Um servidor offline descartável iniciou e encerrou com os 17 JARs de servidor exatos da public.6, conferidos com o manifesto; nenhum cliente conectou nessa verificação.

Em 9 de dezembro de 2026, o Prism Launcher 12.0.0 importou a public.6 em uma instância separada; os 19 JARs instalados conferiram com os hashes do manifesto. A jogabilidade nessa instância ainda precisa ser validada.

A public.7 marca JEI como necessário também no servidor, corrigindo uma desconexão na sincronização de receitas observada na public.6. O Prism importou a public.7 e os 19 JARs de cliente conferiram com o manifesto. O cliente importado conectou a um servidor offline com os 18 JARs exatos de servidor, recebeu 1.559 treinadores, escolheu um inicial e derrotou uma treinadora usando Pokémon de nível 100 criado por comando. Entrou numa arena de raid criada por comando, mas a batalha não iniciou nessa tentativa de automação. Raid completa e Mega Evolução nesse pacote instalado exato, além de multiplayer autenticado, continuam sem validação.

Em um GameTest de desenvolvimento separado que carregou os 19 JARs da public.7, a Mega Evolução passou pela interface de batalha, turno no Showdown, vitória e reversão. Outro teste cliente-servidor abriu uma toca de Zubat e iniciou uma batalha de raid enviando o pacote de desafio. A primeira execução no servidor de teste registrou exceções ao inicializar treinadores; após ajustar o momento de criação da ponte exclusiva do teste, os cenários passaram e 1.559 treinadores foram registrados. Outra execução chamou a rotina de soltura da tecla de enviar Pokémon e abriu o combate. Isso simula essa rotina, não uma pressão física da tecla, e não testa vitória ou recompensas da raid. Multiplayer autenticado continua pendente.

A public.8 atualiza Asymmetric Battles para dev.2 e corrige um crash ao escolher golpe na raid. Um teste offline com cliente e servidor em processos separados chegou à vitória e à recompensa em item; o inventário salvo continha uma bolsa de raid. O arquivo public.8 ainda precisa ser importado em launcher e testado em multiplayer autenticado.
