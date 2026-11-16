# Arquitectura y decisiones técnicas

## Stack y organización

Next.js 16 con App Router, React 19 y TypeScript. ESLint cubre análisis estático; Playwright se utiliza para contratos y pruebas de navegador. También hay scripts de auditoría con Lighthouse.

```text
src/
├── app/              # Páginas y endpoints HTTP
├── components/       # Componentes y secciones de interfaz
├── application/      # Casos de uso de medios y contacto
├── domain/           # Contenido, programas, modelos y validaciones
├── infrastructure/   # Fuentes de medios e integración con proveedores
└── lib/              # Configuración y utilidades compartidas
```

La separación por capas permite cambiar la presentación sin trasladar credenciales o decisiones de proveedor al navegador.

## Desarrollo local

**Requisito:** Node.js 20.9 o posterior, compatible con Next.js 16, y npm.

```bash
npm ci
cp .env.example .env.local
npm run dev
```

Abrir [localhost:3000](http://localhost:3000).

Next.js usa `.env.local` en desarrollo; `.env.example` es una plantilla, no un archivo cargado en runtime. Revisar la configuración de contacto y proveedores antes de evaluar integraciones reales. No publicar credenciales ni exponerlas con el prefijo `NEXT_PUBLIC_`: esos valores son accesibles al navegador.

## Verificación

Con las dependencias y el entorno local preparados:

```bash
npm run test:contracts
npm run lint
npm run build
```

Para comprobar interacciones en navegador:

```bash
npx playwright install
npm run test:e2e
```

Estos son comandos disponibles para verificar una copia local, no una afirmación de que hayan pasado en el último despliegue. Las pruebas con fixtures no sustituyen una comprobación con el proveedor real configurado.

| Comando | Uso |
| --- | --- |
| `npm run dev` | Desarrollo local. |
| `npm run build` / `npm run start` | Compilar y servir la versión de producción local. |
| `npm run test:contracts` | Verificar contratos mediante la configuración dedicada de Playwright. |
| `npm run test:e2e` | Ejecutar el runner de pruebas de navegador del repositorio. |
| `npm run perf:audit:local` | Ejecutar la auditoría local de rendimiento. |

## Contratos técnicos de programas

### Registro y rutas

`src/domain/programs.ts` exporta `PROGRAMS`, `ProgramSlug` y `programPath`. Los consumidores deben derivar las rutas desde esos exports, sin aceptar IDs de proveedores desde el navegador.

```ts
import { PROGRAMS, programPath, type ProgramSlug } from "@/domain/programs";

const slug: ProgramSlug = PROGRAMS[0].slug;
const href = programPath(slug);
```

`assertProgramRegistry` recibe `programs`, `staticRouteSegments` y `publicRootPaths`. Valida slugs kebab-case, unicidad y ausencia de colisiones con segmentos reservados, rutas estáticas o archivos públicos. Los dos últimos inputs deben obtenerse de los directorios inmediatos de `src/app` y de las rutas raíz de `public`.

### Fuentes de medios

`src/infrastructure/program-media-sources.ts` es server-only y exporta `PROGRAM_MEDIA_SOURCES`: cada `ProgramSlug` tiene su fuente autorizada de YouTube. Los identificadores de playlist no deben llegar desde parámetros públicos.

`fetchProgramYouTubeFeed` recibe una fuente `ProgramYouTubeSource` y devuelve episodios normalizados de esa playlist. Los consumidores deben resolverla en el servidor y propagar errores sin sustituir contenido de otro programa. La protección por cuota de estas fuentes está aislada de la alimentación legacy de Acrox TV.

### API pública

`GET /api/acroxtv-feed/[slug]` acepta únicamente slugs registrados. Un slug desconocido devuelve `404` sin cuerpo. Todas las respuestas usan `Cache-Control: private, no-store, max-age=0`.

Una respuesta `200` contiene `programSlug`, `episodes`, `instagram` y `live`. Cada superficie puede ser:

- `available` o `stale`, con `items` y `asOf` derivado de la caché.
- `error`, sin contenido sustituto.
- `unavailable`, como ocurre actualmente con Instagram y live por programa.

---

[Inicio](https://github.com/MaxiPerlo15/acrox-tv/wiki) · [Siguiente: Estado y próximos pasos](https://github.com/MaxiPerlo15/acrox-tv/wiki/Estado-y-proximos-pasos)
