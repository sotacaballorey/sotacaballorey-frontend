# Sotacaballorey · Frontend

La web de **Sotacaballorey**, para jugar al culo (o presidente) con baraja española, contra la máquina o contra otras personas. Hecha con SvelteKit y TypeScript.

> 🚧 **En desarrollo.** Este README describe cómo será el proyecto terminado. El avance está en el [`todo.md` del backend](https://github.com/sotacaballorey/sotacaballorey-backend/blob/main/todo.md).

## Los tres repos

| Repo                                                                               | Qué hace                                            |
| ---------------------------------------------------------------------------------- | --------------------------------------------------- |
| [sotacaballorey-backend](https://github.com/sotacaballorey/sotacaballorey-backend) | Reglas del juego, API, WebSocket y base de datos    |
| [sotacaballorey-ia](https://github.com/sotacaballorey/sotacaballorey-ia)           | Servicio interno que decide las jugadas de los bots |
| **sotacaballorey-frontend** (este)                                                 | La web, en SvelteKit                                |

## Empezar

Necesitas [Node.js](https://nodejs.org) en su versión LTS y el backend en marcha en `localhost:3000`.

```bash
git clone https://github.com/sotacaballorey/sotacaballorey-frontend
cd sotacaballorey-frontend
npm install
npm run dev
```

Abre <http://localhost:5173>. En desarrollo, Vite envía al backend todo lo que empieza por `/api`, así que no hay que configurar CORS.

## Estructura

```
├── src/
│   ├── lib/
│   │   ├── api/            # llamadas al backend y WebSocket
│   │   ├── components/     # Card, Hand, Table, Opponent...
│   │   ├── game/           # lógica de selección, sin interfaz
│   │   └── types/          # copiados del backend: no los edites a mano
│   └── routes/             # páginas
└── static/
    └── cards/              # imágenes de la baraja
```

El detalle de cada archivo está en [`docs/architecture.md`](docs/architecture.md).

## Comandos

| Comando         | Qué hace                                                            |
| --------------- | ------------------------------------------------------------------- |
| `npm run dev`   | Arranca la web en desarrollo                                        |
| `npm run check` | Comprueba los tipos                                                 |
| `npm run lint`  | Revisa el estilo y los errores habituales                           |
| `npm test`      | Ejecuta los tests                                                   |
| `npm run build` | Genera la versión de producción                                     |
| `npm run types` | Copia los tipos desde el tag del backend indicado en `package.json` |

## Actualizar los tipos

Los tipos de la API se generan en Rust. Cuando el backend publique una versión nueva:

1. Cambia el tag del backend en `package.json`.
2. Ejecuta `npm run types`.
3. Ejecuta `npm run check` y corrige lo que haya dejado de encajar.

## Principios

- **Aquí no se deciden las reglas.** El servidor envía las jugadas válidas y la web solo ayuda a elegirlas.
- **Primero el móvil.** Todo debe funcionar a 360 px de ancho.
- **Accesible.** Se puede jugar solo con teclado, con lector de pantalla y sin animaciones.

## Créditos

Baraja: pendiente de elegir. Indica aquí autor, enlace y licencia.

## Licencia

El código se publica con licencia [MIT](LICENSE). Las imágenes de la baraja pueden tener otra: consulta los créditos.
