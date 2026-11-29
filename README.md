# AI Class Builder UAO · Frontend en React

Aplicación web (solo frontend) de AI Class Builder UAO, construida con **React 18 y JavaScript (JSX)**, sin librerías adicionales. Vite se usa únicamente como herramienta de desarrollo y compilación.

## Requisitos

- Node.js 18 o superior
- npm 9 o superior

## Cómo ejecutarla

```bash
npm install        # instala React, React DOM y Vite
npm run dev        # servidor local en http://localhost:5173
npm run build      # versión de producción en la carpeta dist
npm run preview    # revisa la versión de producción en http://localhost:4173
```

La carpeta `dist` se puede publicar en cualquier servidor estático (Apache, Nginx, IIS, GitHub Pages, etc.). Como la navegación usa rutas con `#`, no necesita configuración especial del servidor.

## Estructura

```
src/
  main.jsx                 Punto de entrada
  App.jsx                  Tabla de rutas y estado del menú principal
  components/
    Sidebar.jsx / .css     Menú principal (fijo a la altura de la pantalla y plegable)
    NavContext.js          Estado compartido: menú plegado, rol y apertura de la guía
    Guia.jsx / .css        Guía paso a paso de cada página
  lib/
    router.js              Navegación por rutas con # (sin librerías)
    pageLogic.js           Base para el estado de cada página (usePageLogic)
    sx.js                  Convierte estilos en línea a objetos de estilo de React
    guias.js               Pasos de la guía de cada página
  pages/                   Una página por archivo (.jsx) con su hoja de estilos (.css)
  styles/global.css        Estilos base (DM Sans y fondo crema)
  assets/                  Imágenes
```

Cada hoja de estilos de página lleva un prefijo propio (`.pg-nombre-de-pagina`), así los estilos de una página no afectan a las demás.

## Rutas

| Ruta | Página |
|---|---|
| `#/` | Inicio (página de presentación) |
| `#/iniciar-sesion` | Inicio de sesión |
| `#/mis-trayectorias` | Mis trayectorias (docente: solo las que creó) |
| `#/contextualizacion/1` a `#/contextualizacion/5` | Contextualización de la trayectoria, partes 1 a 5 |
| `#/centro-diseno` | Centro de diseño microcurricular |
| `#/asistentes/diseno-curricular` | Asistente 1 · Diseño curricular UAO |
| `#/asistentes/diseno-microcurricular` | Asistente 2 · Diseño microcurricular UAO |
| `#/asistentes/disena` | Asistente 3 · Diseña UAO |
| `#/asistentes/evaluacion` | Asistente 4 · Instrumentos de evaluación UAO |
| `#/asistentes/aurea` | Asistente 5 · AUREA |
| `#/asistentes/guiones` | Asistente 6 · Guiones técnicos audiovisuales |
| `#/historial` | Historial de versiones |
| `#/exportacion` | Consolidación y exportación |
| `#/vista-previa` | Vista previa del diseño microcurricular |
| `#/analitica-trayectoria` | Analítica de la trayectoria formativa |
| `#/analitica` | Analítica general · Uso de la IA |
| `#/chat` | Comentarios y revisión |
| `#/recursos` | Recursos CEEDi y CRAI |
| `#/recursos/plantillas` | Plantillas institucionales |
| `#/perfil` | Mi perfil (docente) |
| `#/ceedi/trayectorias` | Trayectorias de todo el cuerpo docente (colaborador CEEDi) |
| `#/ceedi/perfil` | Mi perfil (colaborador CEEDi) |
| `#/politica-privacidad` | Política de privacidad |

Una ruta desconocida lleva a la página de inicio.

## Conexión con el backend (repositorio `aicb-api`)

El backend es un repositorio aparte. El frontend solo necesita que esté accesible en `http://localhost:3001`.

1. Copia `.env.example` a `.env` y completa `VITE_SUPABASE_URL` y `VITE_SUPABASE_PUBLISHABLE_KEY` (clave publicable, nunca la secreta; debe ser el **mismo proyecto** que usa el backend).
2. **Desarrollo:** Vite reenvía `/api` al backend (`VITE_DEV_API_TARGET`), así que no hace falta configurar CORS. Reinicia `npm run dev` cada vez que cambies `.env`.
3. **Producción:** si el backend está en otro dominio, define `VITE_API_URL`, y el backend debe incluir el dominio del frontend en su `ALLOWED_ORIGIN`. Si ambos se sirven bajo el mismo dominio, déjalo vacío.

Capa de conexión (`src/lib`):

| Archivo | Para qué sirve |
|---|---|
| `supabase.js` | Cliente de Supabase con clave publicable |
| `auth.jsx` | `AuthProvider` y `useAuth()` (sesión, rol, cierre de sesión) |
| `api.js` | Cliente REST con `Authorization: Bearer`; errores como `ApiError` |
| `tracking.js` | `track()` envía los eventos del Tracking Plan en lotes |
| `consent.js` | Registra la autorización de uso de datos (consentimiento) |
| `agentChat.js` | Envía los mensajes de las páginas de asistentes al backend |

Páginas ya conectadas: Inicio de sesión (Supabase Auth), los 6 asistentes (`POST /agents/<id>/run` y eventos de analítica) y la parte 5 de la contextualización (consentimiento). El resto sigue con datos de ejemplo hasta que el backend tenga los endpoints.

## Datos

Los datos que se muestran (trayectorias, conversaciones, analítica, etc.) son de ejemplo y viven en la lógica de cada página (`class Logic` al inicio de cada archivo de `src/pages`). Para conectar el backend, reemplaza esos datos por llamadas a la API, por ejemplo con `fetch` dentro de un `useEffect`.

## Roles

El rol viene de la sesión real (`app_metadata.role` en Supabase), no de la navegación:

- **Docente** (`docente`, valor por defecto, y también `custodio`): ve solo sus trayectorias.
- **Colaborador CEEDi** (`ceedi` y `tecnico`): ve las trayectorias de todo el cuerpo docente, su perfil y la analítica.

Quien administra Supabase asigna el rol. Las páginas siguen leyendo `localStorage['aicb-rol']`, pero ahora lo escribe `src/lib/auth.jsx` a partir de la sesión. El backend vuelve a validar el rol en cada petición. Los nombres y correos de los perfiles (`Perfil.jsx`, `PerfilCeedi.jsx`) son todavía de ejemplo.

## Guía de cada página

- Tienen guía paso a paso: Mis trayectorias (docente y CEEDi), el formulario de contextualización (una guía para las 5 partes), los 6 asistentes y la exportación. Aparece la primera vez que se entra a cada una después de iniciar sesión.
- Se puede volver a ver con el botón **Ayuda** del menú lateral, que solo aparece en esas páginas.
- Los pasos están en `src/lib/guias.js` (título, texto y selector CSS del elemento que se resalta). Las secciones se marcan en las páginas con el atributo `data-guia`.
- Cada inicio de sesión reinicia las guías: las claves `aicb-guia-…` de `localStorage` se borran.

## Pantalla de referencia

Diseñada para computador a 1920 × 1080 px: el menú principal queda fijo y completo a la altura de la pantalla, y el contenido de cada página se desplaza.
