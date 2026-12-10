# Demo 65 - Prácticas Angular y Firebase

Aplicación web de prácticas en Angular desarrollada para la materia Programación y Plataformas Web (UPS), que reúne ejercicios de rutas, servicios, consumo de APIs REST y persistencia en Cloud Firestore.

## Tecnologías

- Angular 17 (`^17.3.0`)
- AngularFire (`^17.0.1`) y Firebase Firestore / Hosting
- TypeScript `~5.4.2`
- RxJS `~7.8.0`

## Estructura

- `src/app/components/`: componentes compartidos (`header` y temporizador `sesion`).
- `src/app/pages/`: vistas `suma`, `resta`, `acercade`, `post` (JSONPlaceholder), `mensajes` (Firestore) y `api` (`supermercado`).
- `src/app/services/`: servicios para calculadora, contactos, mensajes en Firestore, posts y API.
- `src/app/domain/message.ts`: modelo de mensaje.
- `firebase.json` y `.firebaserc`: configuración de despliegue en Firebase Hosting.

## Cómo ejecutarlo

```bash
npm install
npm start
```

La aplicación se sirve en `http://localhost:4200/`. Para compilar: `npm run build`.

## Estado / notas

Práctica académica sin mantenimiento. Incluye configuración de Firebase (`demo65ppwe`) en `src/app/app.config.ts` y un servicio `ApiService` con URL placeholder (`URL_DE_TU_API`).
