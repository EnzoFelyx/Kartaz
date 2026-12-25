# Kartaz

Jogo de mapa multiplayer para celular: ande arrastando o mapa, encontre cartas de futebol e troque com outros jogadores em tempo real.

**Português** · [English](README.en.md) · [Como jogar](Como_jogar.md)

![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Colyseus](https://img.shields.io/badge/Colyseus-F0503C)
![H3](https://img.shields.io/badge/H3-1F7A8C)

<a href="https://youtu.be/I-fDqdkY11U"><img src="https://img.youtube.com/vi/I-fDqdkY11U/hqdefault.jpg" alt="Vídeo do Kartaz: dois celulares jogando ao mesmo tempo no mapa" width="560"></a>

[Ver o vídeo](https://youtu.be/I-fDqdkY11U): dois celulares jogando ao mesmo tempo, no mapa e nas trocas.

> ⚠️ **Situação: projeto didático, sem fins lucrativos.** O app funciona, mas não será publicado em lojas. As cartas usam nomes e imagens baseadas em fotos de **pessoas reais** (jogadores de futebol), por isso ele não é vendido, não tem anúncios nem compras reais. Leia o [Aviso legal](#aviso-legal).

## O que faz

- **Mapa vivo:** o mundo é dividido em hexágonos, e cada área tem a sua sala em tempo real, com outros jogadores e itens.
- **Cartas únicas:** cada carta é uma cópia numerada (`669 / 1000`), com no máximo um dono. São 1.000 jogadores no catálogo.
- **Time com química:** cinco titulares, com bônus por seleção e por clube. O botão "Auto" acha a melhor escalação.
- **Trocas:** várias cartas por várias cartas, com aviso quando a outra pessoa aceita.
- **Coleção sem internet:** o catálogo abre na hora, com busca e filtros.
- **Três idiomas:** português, inglês e espanhol.

As regras completas estão em [Como jogar](Como_jogar.md).

## Decisões técnicas

Um mapa com itens é simples para um jogador só. Fica difícil com vários na mesma área: todos precisam ver as mesmas cartas, só um pode pegar cada uma, e quem muda de área não pode ficar sem sala. O servidor decide tudo isso, e o app só envia intenções. O servidor é o backend da Rocketseat; o que está neste repositório é o app.

### Trocar de sala sem ficar no vazio

Ao cruzar a borda de um hexágono, o app entra na sala nova e só depois confirma a saída da antiga.

**O que pesou:** por um instante, as duas salas ficam vivas. Por isso, cada mensagem confere se ainda vem da sala atual, para uma resposta atrasada não apagar o estado novo.

### A melhor escalação não é a dos cinco maiores

O bônus de química faz um jogador mais fraco valer mais. O "Auto" testa todas as combinações de cinco, num grupo reduzido a no máximo 45 cartas.

**O que pesou:** testar a coleção inteira seria lento no aparelho. O corte mantém os 25 melhores e os destaques de cada seleção e clube, com cerca de 1,2 milhão de combinações no pior caso.

### Catálogo no aparelho, progresso na rede

Os 1.000 jogadores vão compactados no app e entram num banco SQLite na primeira abertura. Só o progresso das cartas depende da rede.

**O que pesou:** o app precisa conferir a versão do catálogo de tempos em tempos. Em troca, a coleção abre sem esperar o servidor.

O código de cada decisão, a coleta com um só dono, o sorteio das cartas e a curva de nível estão em [docs/arquitetura.md](docs/arquitetura.md).

## Como rodar

O app não roda sozinho. Ele precisa do [backend da Rocketseat](https://github.com/rocketseat-education/go-rocket-league-backend), de uma chave do Google Maps e de uma base de jogadores, que **não está neste repositório**. Com isso pronto:

```bash
cd mobile/Kartazapp
npm install
cp .env.example .env.local   # preencha as variáveis
npx expo run:ios --device    # ou: npx expo run:android
```

O passo a passo e as variáveis estão em [docs/como-rodar.md](docs/como-rodar.md).

## Stack e estrutura

| Tecnologia | Papel no projeto |
|---|---|
| React Native, Expo e TypeScript | Base do app |
| Expo Router | Rotas por arquivos |
| Colyseus (SDK) | Sala em tempo real |
| H3 | Grade de hexágonos do mapa |
| react-native-maps | Mapa do Google, com estilo escuro |
| TanStack Query | Dados da API, cache e paginação |
| expo-sqlite | Catálogo sem internet |
| Reanimated, Skia e SVG | Animações, brilhos e arte das cartas |
| i18next | Português, inglês e espanhol |

No servidor, o backend da Rocketseat usa Fastify, Colyseus, Prisma e PostgreSQL.

O backend (`backend/`) é o projeto da Rocketseat e está no `.gitignore` deste repositório.

As telas seguem **MVVM**: a rota só reexporta a tela, a View só mostra, e o view model guarda estado e regras.

## Limites conhecidos

- **Sem testes automáticos.** As funções puras do app já estão separadas para isso.
- **Velocidade sem limite:** o servidor cobra energia pela distância, mas não impede atravessar salas rápido demais. Isso precisa ser resolvido antes de abrir o jogo para mais pessoas.
- **Números de exemplo:** parte do perfil e da aba Conquistas ainda não é real.
- **Android:** falta um build atualizado para baixar.
- **Precisa de base própria:** este repositório não traz jogadores nem fotos.

## Próximos passos

- **Batalhas entre jogadores:** desafiar alguém da mesma área e comparar os times. O backend já tem a base; falta a tela.
- **Missões diárias:** uma fonte de energia e moedas para quem não tem bateria por perto.
- **Ranking de times:** o backend já tem a rota, e o app ainda não a mostra.

## Aviso legal

- **Sem fins lucrativos, apenas didático.** Kartaz é um projeto de estudo e portfólio. Como usa nomes e imagens derivadas de fotos de **pessoas reais**, não é vendido, não tem anúncios nem compras reais, não gera receita e não será publicado em lojas de aplicativos. As "moedas" do jogo são fictícias.
- **Imagens.** As fotos dos jogadores são estilizadas com o modelo AnimeGANv2, cuja licença também é de uso não comercial. Nenhuma foto, original ou estilizada, está neste repositório.
- **Sem afiliação.** Este projeto **não é afiliado, patrocinado nem endossado** pela Electronic Arts (EA), EA SPORTS FC, FIFA, FIFPRO, nenhuma liga, nenhum clube, nenhuma seleção nem nenhum jogador.
- **Marcas e nomes.** Nomes de jogadores, clubes, seleções e competições pertencem aos respectivos titulares e aparecem aqui só para identificar os elementos do jogo, sem sugerir parceria.
- **Dados não são distribuídos.** Este repositório **não contém** a base de jogadores (nomes, avaliações, atributos). Quem rodar o projeto é responsável por usar apenas dados e imagens que tenha direito de usar.
- **Remoção de conteúdo.** Se você é titular de algum direito e quer que algo seja removido ou ajustado, abra uma [issue](https://github.com/EnzoFelyx/Kartaz/issues) que eu atendo prontamente.

## Créditos

**[Rocketseat](https://www.rocketseat.com.br)**, pelo curso e pelo projeto **Go Rocket League**, base deste trabalho:

- O backend [go-rocket-league-backend](https://github.com/rocketseat-education/go-rocket-league-backend), usado por este app.
- Do projeto mobile das aulas, foram portados e adaptados: a base local SQLite (`src/lib/db`) e a importação inicial (`src/lib/sync/seedFromBundle.ts`), a sincronização com o servidor (`src/lib/sync/players-sync.ts`), o card do modo grade, a arte da carta com o brilho de carregamento, a animação de entrada da tela de detalhes e o mapeamento de países para bandeiras em emoji (`src/utils/flags.ts`).
- Imagens de fundo das cartas: `assets/images/bg-card.png` e `assets/images/bg-card-details.png`.

**Protótipo de interface:** criado no [Figma Make](https://www.figma.com/make/) (pasta `UI_REACT_para_referencia`) e usado como referência visual.

**Mapa:** [Google Maps Platform](https://developers.google.com/maps), via `react-native-maps`, sujeito aos [Termos de Serviço do Google Maps](https://cloud.google.com/maps-platform/terms).

**Grade geográfica:** [H3](https://h3geo.org/), da Uber (Apache-2.0).

**Bandeiras:** emojis do padrão Unicode, exibidos com a fonte do sistema.

As bibliotecas usadas (Expo, React Native, TanStack Query, Reanimated, Gesture Handler, Skia, react-native-svg, react-native-maps, i18next, pako, Colyseus, Fastify) são MIT; Prisma e h3-js são Apache-2.0. Cada uma continua sob a sua própria licença. Os arquivos do modelo inicial do `create-expo-app` seguem sob a licença MIT da Expo, em [`mobile/Kartazapp/LICENSE-expo-template`](mobile/Kartazapp/LICENSE-expo-template).

## Licença

**© 2026 Enzo Felix.** Código licenciado sob a [licença MIT](LICENSE): você pode usar, copiar e modificar, **desde que mantenha o aviso de copyright e o texto da licença**. A licença vale apenas para o trabalho original do autor. O conteúdo de terceiros listado em [Créditos](#créditos) e os nomes, marcas, dados e imagens de jogadores, clubes e competições não são cobertos por ela.

## Autor

**Enzo Felix**, engenheiro de software com foco em IA

[Portfólio](https://enzofelyx-dev.vercel.app) · [GitHub](https://github.com/EnzoFelyx) · [LinkedIn](https://www.linkedin.com/in/enzofelyx/) · [enzofelyx@gmail.com](mailto:enzofelyx@gmail.com)
