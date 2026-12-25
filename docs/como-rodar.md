# Como rodar o Kartaz

Complemento do [README](../README.md). [English](running.md)

## Pré-requisitos

- [Node.js](https://nodejs.org/en/) 20 ou superior
- [Docker](https://www.docker.com/) (para o PostgreSQL)
- [Xcode](https://developer.apple.com/xcode/) (iOS, apenas em macOS) ou [Android Studio](https://developer.android.com/studio)
- Uma chave do [Google Maps Platform](https://developers.google.com/maps)

## 1. Backend

O backend é o [go-rocket-league-backend](https://github.com/rocketseat-education/go-rocket-league-backend), da Rocketseat, e não faz parte deste repositório. Ele precisa de um PostgreSQL e de um `.env` com pelo menos `DATABASE_URL`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `JWT_SECRET` e `ADMIN_API_TOKEN`.

```bash
node --env-file=.env src/server.js
```

O Colyseus é dono da porta 3000 e repassa as requisições HTTP ao Fastify.

## 2. Base de jogadores

**Este repositório não inclui nenhuma base de jogadores nem fotos.** O app espera o arquivo `mobile/Kartazapp/assets/data/players-initial.json.gz`, que está no `.gitignore`. Para gerá-lo:

1. Importe os jogadores no backend pela rota admin `POST /admin/players/import-csv`, usando um CSV que você tenha direito de usar.
2. Gere a versão exportada: `POST /admin/players/generate-version`.
3. Copie para o app, a partir de `mobile/Kartazapp`: `npm run seed:copy`.

Mais detalhes em [`mobile/Kartazapp/assets/data/README.md`](../mobile/Kartazapp/assets/data/README.md).

## 3. App

```bash
cd mobile/Kartazapp
npm install
cp .env.example .env.local   # preencha as variáveis
npx expo run:ios --device    # ou: npx expo run:android
```

| Variável | Para que serve |
|---|---|
| `GOOGLE_MAPS_API_KEY` | Chave do Google Maps |
| `EXPO_PUBLIC_API_BASE_URL` | Endereço do backend. Em desenvolvimento, `localhost` é trocado sozinho pelo IP do computador, para funcionar no celular |
| `EXPO_PUBLIC_ADMIN_API_KEY` | Igual ao `ADMIN_API_TOKEN` do backend. **Só para desenvolvimento**: variáveis `EXPO_PUBLIC_*` vão embutidas no app |
| `EXPO_PUBLIC_PLAYER_IMAGE_BASE_URL` | Opcional. Servidor de fotos (`<base>/p<id>.webp`). Sem valor, as cartas mostram o fundo padrão. **Use apenas imagens que você tenha direito de usar** |
| `EXPO_PUBLIC_H3_RES_USER_CELL` / `EXPO_PUBLIC_H3_RES_ROOM_CELL` | Resoluções H3 (padrão 9 e 8), iguais às do backend |

O projeto usa build nativo (`expo run:*`), não Expo Go. As pastas `ios/` e `android/` são geradas: para aplicar mudanças do `app.config.ts`, apague a pasta e rode o build de novo. O app foi testado em iPhone com **conta gratuita da Apple**, por isso usa apenas notificações locais (sem push remoto).
