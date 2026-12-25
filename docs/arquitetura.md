# Arquitetura do Kartaz

O detalhe por trás do [README](../README.md): cada decisão com o código correspondente.

**Português** · [English](architecture.md)

Os trechos de `backend/` são do servidor, que é o projeto da Rocketseat e não faz parte deste repositório.

## Decisões Técnicas

### Uma sala por hexágono

O mundo é uma grade H3 em três resoluções, cada uma com um papel:

| Resolução | Papel |
|---|---|
| **8** | Sala Colyseus (a "área" do jogo) |
| **9** | Célula do jogador e visibilidade das cartas |
| **12** | Colisão: pegar um item é estar na mesma célula res 12 que ele |

O app conecta **só na sala da célula atual**. Nada de outras salas chega ao celular, então o tráfego não cresce com o tamanho do mundo. As salas vizinhas (anel k1) ficam em stand-by no servidor, prontas para a troca.

### Handoff entre salas sem "buraco"

Cruzar a borda de um hexágono é trocar de sala. Se o app saísse da antiga antes de entrar na nova, haveria um intervalo em que o jogador não existe em lugar nenhum. A ordem foi invertida: o servidor manda `changeRoom`, o app entra na nova sala e **só então** confirma `switchedRoom` na antiga.

```ts
// mobile/Kartazapp/src/hooks/use-cell-room/use-cell-room.ts
const changeRoom = useCallback(async (room: Room, message: ChangeRoomMessage) => {
  if (switchingRef.current) return;
  switchingRef.current = true;
  try {
    const next = await joinRef.current({ fuel: message.fuel, xp: message.xp, level: message.level });
    // Só libera a sala antiga depois de estar na nova (o servidor então remove o jogador dela).
    if (next) room.send('switchedRoom', { handoffId: message.handoffId });
  } finally {
    switchingRef.current = false;
  }
}, []);
```

Durante a troca, as duas salas ficam vivas por um instante. Por isso cada assinatura confere se ainda é a sala atual, para que um patch atrasado da sala antiga não sobrescreva o estado da nova:

```ts
room.onStateChange((state) => {
  if (roomRef.current !== room) return;
  applyState(state, room.sessionId, profileRef.current?.userId ?? '');
});
```

### Sorteio determinístico: todos veem as mesmas cartas

As cartas de cada área são sorteadas em janelas de 15 minutos. Em vez de guardar o resultado, o sorteio é **função da célula e da janela**: uma semente com os dois gera sempre o mesmo número, em qualquer instância do servidor.

```js
// backend/src/services/cellRoomCardService.js
function roomCardCountInWindow(roomCell, nowMs = Date.now()) {
  if (!roomCell) return 0;
  const roll = createSeededRng(`cardwindow:${String(roomCell)}:${currentCardWindow(nowMs)}`)();
  const tier = getCardSpawnConfig().roomCardCountChances.find(({ chance }) => roll < chance);
  return tier ? tier.count : 0;
}
```

As chances são acumuladas (≥1 carta 30%, ≥2 15%, ≥3 5%, 5 cartas 1%), então 70% das janelas ficam vazias, o que faz uma carta encontrada ter valor.

### Coleta atômica: só um dono por carta

Dois jogadores podem passar pela mesma carta no mesmo frame. A coleta não lê e depois escreve: ela é um único `updateMany` condicionado ao estado esperado. Se outra transação chegou antes, `count` volta 0 e o segundo jogador recebe `collectCardRejected`.

```js
// backend/src/colyseus/cards/cardRoomRuntime.js
const updated = await tx.instance.updateMany({
  where: {
    id: String(cardInstanceId),
    reservedByRoomId: String(room.roomId),
    ownerId: null,
    foundWhen: null,
  },
  data: {
    ownerId: String(user.id),
    reservedByRoomId: null,
    foundWhen: new Date(),
    foundWhereLat: Number(user.lat ?? 0),
    foundWhereLng: Number(user.lng ?? 0),
  },
});
```

A **reserva** da carta pela sala segue o mesmo padrão. Antes, várias salas sorteando ao mesmo tempo pegavam as mesmas cópias do pool, e a coleta falhava depois. Ao iniciar, o servidor também devolve ao pool as reservas de salas que não existem mais, senão essas cartas ficariam presas para sempre.

### Nível derivado, nunca armazenado

O nível não é uma coluna: é sempre calculado a partir do XP total, com uma curva de potência configurável por variável de ambiente.

```js
// backend/src/rules/levelRules.js
function xpToNextLevel(level) {
  const l = Math.max(1, Math.floor(Number(level) || 1));
  return Math.round((LEVEL_XP_BASE * l ** LEVEL_XP_EXPONENT) / 10) * 10;
}
```

Com os padrões (100 e 1,5): 1→2 = 100 XP, 5→6 = 1.120, 10→11 = 3.160. Mudar a curva rebalanceia todos os jogadores de uma vez, sem migração. O mesmo vale para os outros números do jogo: energia, radar, chances e preços têm padrão no código e podem ser trocados no `.env`.

### A melhor escalação por busca exaustiva podada

O overall do time é `soma × (1 + bônus%)`, e o bônus é cumulativo: cada seleção e cada clube com 2 ou mais titulares soma o seu. Isso faz o "pegar os 5 maiores" errar, porque um jogador mais fraco pode valer mais pela química. O botão "Auto" testa todas as combinações de 5, mas num conjunto podado: os 25 melhores no geral mais os melhores de cada seleção e de cada clube, com teto de 45 cartas.

```ts
// mobile/Kartazapp/src/lib/team/team-scoring.ts
/** Melhores no geral que entram na busca. */
const TOP_OVERALL = 25;
/** Por seleção e por clube, os melhores que entram (para achar combinações com bônus). */
const TOP_PER_GROUP = LINEUP_SIZE;
/** Teto da busca: C(45, 5) ≈ 1,2 milhão de combinações, rápido o bastante no aparelho. */
const MAX_POOL = 45;
```

A mesma função `computeTeamScore` existe no backend, que é quem salva o valor oficial. No app ela serve para o preview ao trocar titulares.

### Catálogo offline, progresso online

O catálogo de 1.000 jogadores vem num `.json.gz` embutido no app e é importado para SQLite na primeira abertura. A coleção abre na hora, com busca e filtros, sem rede. O app sincroniza a versão do catálogo a cada 6 horas e o progresso das cartas (quantas cópias já foram encontradas) a cada minuto.

### Um trade-off assumido

As regras que o app precisa conhecer (energia máxima, custo do radar, tabelas de bônus) estão **duplicadas** em `lib/game/rules.ts`, espelhando o backend. Funciona porque o servidor é sempre quem decide, então o pior caso de divergência é um preview errado, nunca uma regra burlada. Mesmo assim, é uma fonte de bug silenciosa. A correção certa é uma rota `/config` que o app lê ao iniciar.

## Arquitetura em Detalhe

### MVVM em todas as telas

As rotas em `src/app/` têm uma linha só e reexportam a tela:

```tsx
// src/app/(tabs)/map.tsx — o arquivo inteiro
export { default } from '@/screens/map';
```

Cada tela em `src/screens/<tela>/` é um trio:

- **`use-view-model.ts`:** estado, queries, mutations, regras, navegação e handlers. Sem JSX.
- **`view.tsx`:** só UI. Recebe tudo por props; não chama API, `router` nem `toast`.
- **`index.tsx`:** `const vm = useXViewModel(); return <XView {...vm} />`.

Componentes com lógica própria (modal de pack, modal de abastecer, filtros da coleção, card de proposta de troca, botões de login social) seguem o mesmo trio numa pasta. Componentes só visuais ficam num arquivo. O view model do mapa, que é o maior do app, foi dividido em hooks menores.

### Sala em tempo real como hook

`hooks/use-cell-room/` concentra tudo que é Colyseus:

| Arquivo | Responsabilidade |
|---|---|
| `use-cell-room.ts` | Conexão, handoff entre salas, reconexão com backoff (1 s → 15 s) e saída em segundo plano |
| `use-room-state.ts` | Estado visível da sala, com assinaturas para evitar re-render |
| `room-messages.ts` | Mensagens do servidor (pack, coleta, troca aceita, movimento recusado) |

As funções puras ficam em `lib/colyseus/cell-state.ts`. Pedidos com resposta (radar, compra de energia) passam por `room-request.ts`, um por vez, presos à sala em que foram enviados e com timeout de 10 s.

### Explore Mode

O Explore Mode liga com zoom ≥ 18. Só então o app conecta na sala, e arrastar o mapa vira andar: a posição do jogador é o centro da tela, e a distância andada gasta energia e dá XP no servidor. Com o zoom afastado, o mapa é livre, sem dados e sem gastar energia. Sem energia, o servidor responde `moveRejected` e o mapa volta para a última posição aceita.

### Nada de cor ou número solto

- **Cores** só de `src/theme/`. `base-colors.json` é lido pelo tema e pelo `app.config.ts` (splash e ícone Android), então o fundo é o mesmo da abertura até as telas.
- **`game-colors.ts`:** cores por raridade, classe de série, status de troca e dificuldade da área.
- **`lib/game/rules.ts`:** regras espelhadas do backend.
- **`lib/query/config.ts`** e **`lib/storage/keys.ts`:** `staleTime`, tamanho de página, debounce de busca e chaves do SecureStore.

<details>
<summary><b>Raridade e classe de série: dois eixos independentes</b></summary>

A **raridade** vem do jogador (overall): lendária ≥ 90, épica ≥ 87, rara ≥ 84, senão comum. A **classe de série** vem da cópia: a nº 1 e a última são **extreme** (dourada), as primeiras até max(3, 1% da tiragem) são **elite** (roxa), e o resto é **standard** (azul).

Por isso uma carta comum `1 / 1000` também é especial. A classe é calculada no servidor e define a borda, o selo e o brilho do `CardReveal`, o componente da carta virada com giro 3D.

</details>

<details>
<summary><b>Trocas atômicas</b></summary>

Uma proposta é N cartas minhas por M cartas de outro jogador, sem moeda, e passa pelos status `PENDING`, `ACCEPTED`, `DECLINED` e `CANCELLED`. Titulares não podem ser oferecidos.

O aceite troca todos os donos numa única transação. Quem propôs é avisado pela sala (`tradeAccepted` via `sendToUser`) e, se o app estava fechado, ele confere as trocas aceitas ao voltar, com um marcador de "visto" no SecureStore para não notificar duas vezes.

</details>

<details>
<summary><b>Packs liberados por movimento</b></summary>

O pack de boas-vindas (5 cartas, cria o time) e o diário (2 cartas a cada 24 h) não chegam ao entrar na sala, e sim **depois de andar 10 metros**. Assim o pack nunca aparece por cima da animação de entrada do mapa, e quem só abre o app sem jogar não recebe nada. O modal revela carta por carta.

</details>

<details>
<summary><b>Notificações sem push remoto</b></summary>

O plugin `expo-notifications` no `app.json` liga o entitlement `aps-environment`, que quebra o build numa conta gratuita da Apple. O `app.config.ts` tem um plugin próprio, `withoutRemotePush`, que remove essa permissão ao gerar o projeto iOS. O app usa apenas notificações locais.

</details>

<details>
<summary><b>Toast próprio</b></summary>

O sistema de toast tem variantes e gestos: arrastar para os lados ou para cima dispensa, puxar para baixo fixa. O estado fica numa store mínima em `lib/toast/`, chamada pelos view models e nunca pelas views.

</details>

## Pastas

```
Kartaz/
├── mobile/Kartazapp/          # App Expo
│   └── src/
│       ├── app/               # Rotas do Expo Router: (tabs), card/[id], trades/new...
│       ├── screens/           # Telas em MVVM (view model + view + index)
│       ├── components/        # Por domínio (cards, map, hud, team, trades...) e ui/
│       ├── hooks/             # queries/ (React Query), use-cell-room/ (Colyseus)
│       ├── lib/               # api, auth, colyseus, db (SQLite), game, h3, sync, team...
│       ├── theme/             # Cores, espaçamento, motion e estilos do mapa
│       └── i18n/              # pt, en, es
├── UI_REACT_para_referencia/  # Protótipo de interface usado como referência visual
├── Como_jogar.md / How_To_Play.md
└── LICENSE
```
