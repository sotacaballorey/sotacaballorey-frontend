# Arquitectura del frontend

Cómo se organiza el código cuando el proyecto esté completo. Los nombres siguen el [glosario del backend](https://github.com/sotacaballorey/sotacaballorey-backend/blob/main/docs/architecture.md#glosario). Los textos que ve el jugador van en español.

## Carpetas

```
├── .github/workflows/    # ci, release y audit
├── package.json          # incluye el tag del backend
├── package-lock.json
├── Dockerfile
├── scripts/
│   └── types.mjs         # npm run types
├── src/
│   ├── app.css           # variables CSS
│   ├── lib/
│   │   ├── api/
│   │   │   ├── client.ts
│   │   │   └── socket.ts
│   │   ├── game/
│   │   │   ├── selection.ts
│   │   │   ├── selection.test.ts
│   │   │   └── events.ts
│   │   ├── components/
│   │   │   ├── Card.svelte
│   │   │   ├── Hand.svelte
│   │   │   ├── Table.svelte
│   │   │   └── Opponent.svelte
│   │   └── types/        # copiados del backend
│   └── routes/
│       ├── +layout.svelte
│       ├── +page.svelte      # inicio
│       ├── game/[id]/
│       ├── room/[code]/
│       ├── register/
│       ├── login/
│       ├── profile/
│       ├── leaderboard/      # desde F6
│       ├── rules/
│       └── privacy/
└── static/
    └── cards/            # 40 SVG y el reverso
```

## Qué contiene cada archivo

| Archivo                         | Contiene                                        |
| ------------------------------- | ----------------------------------------------- |
| `api/client.ts`                 | `createGame()`, `playMove()`, `exchangeCards()` |
| `api/socket.ts`                 | Conexión, mensajes y reconexión                 |
| `game/selection.ts`             | Con estas cartas, ¿puedo echar? ¿Con qué valor? |
| `game/events.ts`                | Cola que muestra los eventos uno a uno          |
| `routes/game/[id]/+page.ts`     | `ssr = false` y carga de la partida             |
| `routes/game/[id]/+page.svelte` | Une rivales, mesa, mano y botones               |

## El viaje de una jugada (F3)

1. Tocas dos cuatros y `selection.ts` activa el botón "Echar".
2. `client.ts` envía la jugada al backend.
3. Vuelven los eventos y tu nueva `PlayerView`.
4. `events.ts` los muestra uno a uno y, al acabar, la página pinta la vista final.

## Límites

- Los componentes solo reciben datos y avisan de lo que pulsas: no llaman a la API.
- La lógica de `game/` no usa Svelte, así se prueba sin navegador.
- Las reglas no se repiten aquí: las jugadas válidas vienen del servidor.
