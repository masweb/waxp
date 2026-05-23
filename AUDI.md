# Auditoria de Reclutamiento — WAXP

**Fecha**: 2026-05-22 (revisada)
**Proyecto**: CMS visual con page builder drag & drop (Vue 3 + Go + LangChain)
**Autor**: Guillermo Valentin

---

## Resumen Ejecutivo

**Puntuacion: 7/10**

WAXP es un proyecto ambicioso y tecnologicamente impresionante que demuestra dominio de Vue 3, Go, PostgreSQL y conceptos avanzados de CSS Grid. La arquitectura esta bien pensada, el backend sigue buenas practicas (sqlc, validaciones, paginacion cursor-based, bcrypt), y el README es excepcionalmente detallado.

Las credenciales en el formulario de login son intencionales — es una demo para portfolio, no produccion. Facilitar que un reclutador entre sin fricciones es una decision consciente y valida.

Los problemas que restan puntos son: **cero tests en el frontend**, coverage bajo en el backend, y la falta de screenshots/demo visual. Con ~2 dias de trabajo en tests y presentacion visual, podria ser un **9/10**.

---

## Nota contextual

- **Login hardcodeado**: Intencional. Es una demo para reclutadores — permite entrar sin setup. Se anadira un comentario en el codigo para que quede claro.
- **Artefactos de IA y commits**: Se estuvieron limpiando en sesiones recientes. Verificar estado actual antes de publicar.

---

## Problemas Criticos (bloqueantes)

Ninguno. Las credenciales del login son intencionales (ver nota contextual).

---

## Problemas Mayores (serios)

Cosas que generarian dudas significativas en un reclutador tecnico.

### 1. ~~Cero tests en el frontend (Vue)~~ ✅ RESUELTO

Se añadieron **150 tests unitarios** en 20 suites con Vitest:

- **6 store tests** (authStore, pageStore, editorStore, errorsStore, appNavigationStore, settingsNavigationStore)
- **14 component tests** (Button, Icon, Image, LoginView, ColorPicker, NumberRange, SectionRange, etc.)
- **32 tests de integración** Python (TC001-TC032) contra la API REST

Antes:

- **52 archivos Vue** + **18 archivos TypeScript** en `vuebo/src/`
- **0 archivos de test**
- No hay Vitest, Jest, Cypress ni Playwright configurado
- Ni siquiera `pnpm test` esta definido en `package.json`

Para un proyecto de este tamano, la ausencia total de tests en el frontend es una **bandera roja gigante**. Incluso tests basicos de stores y composables marcarian la diferencia.

**Solucion**: Agregar al menos tests unitarios para stores (authStore, pageStore, historyStore) y composables clave (useGridConversion, useValidation). Vitest ya esta como override en package.json.

### 2. ~~Coverage de tests muy bajo en el backend~~ ✅ RESUELTO

Se añadieron **163 tests unitarios** (validate, JWT middleware, filter, config, health) + **32 tests de integración** Python (TC001-TC032).

Antes: De 44 archivos `.go` en el backend, solo 3 tenían tests:

| Archivo | Tipo |
|---------|------|
| `internal/render/render_test.go` | Tests de renderizado |
| `internal/render/e2e_test.go` | Test end-to-end de flujo de links |
| `internal/i18n/i18n_test.go` | Tests de merge/resolve i18n |

**No hay tests para**:
- Handlers HTTP (auth, sites, pages, media)
- Middleware JWT
- Filtros
- Validaciones
- Config

Los tests que existen son buenos (tabla-driven, subtests, assertions claros), pero la cobertura es insuficiente. Los handlers contienen logica de negocio critica.

**Solucion**: Priorizar tests para `validate.go`, `filter/filter.go`, `handler/auth.go` y `handler/site.go`.

### 3. ~~Upload de SVGs permite XSS~~ ✅ RESUELTO

Se añadió `sanitizeSVG()` en `internal/handler/sanitize_svg.go` que usa `encoding/xml` para:
- Eliminar elementos peligrosos (script, iframe, form, embed, etc.)
- Eliminar atributos on* event handlers (onclick, onload, onerror, etc.)
- Eliminar URLs javascript: y data:text/html en href
- 14 tests unitarios cubriendo todos los vectores de ataque

El handler `media.go` sanitiza SVGs antes de escribir a disco.

Antes:

En `echo/internal/handler/media.go`, linea 28:

```go
"image/svg+xml": true,
```

Los archivos SVG podian contener JavaScript embebido (`<script>` tags, event handlers). Al servirlos directamente con `c.File()`, el navegador ejecutaria el JavaScript. Esto era un **vector de ataque XSS almacenado**.

### 4. ~~Sin screenshots, demo, ni badges en el README~~ ✅ RESUELTO

Se añadieron 4 screenshots (light/dark × 2) y un GIF demo al README (EN + ES).

Antes:

El README es excelente tecnicamente pero carece de:
- Screenshots o GIFs del page builder en accion
- Link a demo en vivo
- Badges (build status, coverage, license, technologies)
- Diagrama de arquitectura visual

Para un proyecto visual como un CMS con page builder, **no mostrar capturas de pantalla es un desperdicio enorme**. El proyecto es impresionante visualmente pero nadie lo sabra sin verlo.

**Solucion**: Agregar al menos 3-5 capturas del page builder en accion (drag, resize, preview, render final). Considerar un GIF de 15 segundos del flujo completo.

### 5. No hay CI/CD ni configuracion de deploy

- Sin `.github/workflows/`
- Sin `Dockerfile` ni `docker-compose.yml`
- Sin scripts de deploy
- No hay forma de verificar que el proyecto compila sin errores en un entorno limpio

Para un proyecto de portfolio, al menos un GitHub Action que ejecute `go test`, `pnpm build` y `pnpm lint` mostraria profesionalidad.

### 6. ~~Archivo `page.go` demasiado grande (God file)~~ ✅ RESUELTO

Split de 1168 líneas en 4 archivos enfocados:

| Archivo | Contenido | Líneas |
|---|---|---|
| `page_helpers.go` | Struct PageHandler, constructores, tipos, response helpers | 158 |
| `page_crud.go` | Create, GetByID, List, Update, Delete, renderAllLocales | ~550 |
| `page_revision.go` | ListRevisions, RestoreRevision | ~225 |
| `page_routes.go` | Routes, buildRoutePath | 48 |

Antes:

`echo/internal/handler/page.go` tenia **1168 lineas** y manejaba:
- Creacion de paginas
- Actualizacion de paginas
- Listado con paginacion
- Obtencion por ID con resolucion de locale
- Revisiones de paginas
- Restauracion de revisiones
- Rutas
- Funciones helper

Los demas handlers estan bien dimensionados (`site.go`: 703, `auth.go`: 150, `media.go`: 298), pero `page.go` concentra demasiada responsabilidad.

**Solucion**: Separar en `page_handler.go`, `page_revision.go`, `page_routes.go` y `page_helpers.go`.

---

## Problemas Menores (mejoras)

Cosas que seria bueno arreglar pero no son bloqueantes.

### 7. `interface{}` excesivo en translate.go

`echo/internal/handler/translate.go` (477 lineas) usa `interface{}` extensivamente para manipular JSON:

```go
var sections []interface{}
section, _ := sec.(map[string]interface{})
blocks, _ := section["blocks"].([]interface{})
```

Esto es propenso a panics en runtime (los type assertions con `_` ignoran errores) y pierde toda la ventaja del sistema de tipos de Go. El proyecto tiene tipos definidos en `render/types.go` que podrian reutilizarse.

**Solucion**: Definir structs para la estructura JSON del layout y usar `json.Unmarshal` con tipos concretos.

### 8. Sin rate limiting en endpoints de autenticacion

Los endpoints `/api/auth/register` y `/api/auth/login` no tienen proteccion contra fuerza bruta. No hay rate limiting ni proteccion contra ataques de diccionario.

**Solucion**: Agregar `echo/middleware.RateLimiter()` o un middleware personalizado con contador por IP.

### 9. `: any` y `as any` en TypeScript

11 ocurrencias de `any` en el frontend:
- `historyStore.ts`: `patchInPlace(dst: any[], src: any[])` y `deepAssign(dst: any, src: any)`
- Varios componentes usan `icon: any` en arrays de configuracion

No es catastrofico, pero un reclutador que revise los tipos lo notara. Los commits recientes muestran esfuerzo por eliminar `as any` (buen signal).

### 10. `console.error` en produccion

4 `console.error/warn` en codigo de frontend (`MainBar.vue`, `authStore.ts`). El commit `076138f` ya elimino `console.log` que filtraba tokens, pero quedan algunos.

### 11. String hardcodeado en espanol en useApi.ts

```typescript
const networkError: { data: ApiError } = {
  data: { error: 'Servidor no disponible', code: 503 }
}
```

El mensaje de error esta en espanol fijo, sin pasar por `vue-i18n`. Deberia usar una clave i18n.

### 12. Version `0.0.0` en package.json

```json
"version": "0.0.0"
```

Para un proyecto de portfolio, al menos `1.0.0` o `0.1.0` demostraria que el proyecto esta en un estado presentable.

### 13. Accesibilidad limitada

- Muy pocos elementos tienen `aria-label`, `aria-describedby`, o roles semanticos
- Los formularios no usan `<label for="...">` correctamente
- El editor drag & drop no tiene alternativas de teclado visibles
- Las imagenes en el editor tienen `:alt` pero el atributo puede estar vacio

Para un proyecto de portfolio de un senior, la accesibilidad deberia ser visible.

### 14. ~~Tipografia en el LICENSE~~ ✅ RESUELTO

Cambiado "Guillermo" → "Guillermo Valentin" en LICENSE.

Antes: `Copyright (c) 2025 Guillermo`

**Solucion**: Nombre completo.

### 15. `node-version` fija a 24.15.0

El archivo `.node-version` en vuebo especifica Node 24.15.0, que es muy reciente. Podria causar problemas de compatibilidad en entornos con versiones LTS.

### 16. Dependencia experimental: Vite Plus

```json
"vite": "npm:@voidzero-dev/vite-plus-core@0.1.22"
```

El proyecto usa Vite Plus (experimental/preview). El propio `package.json` lo documenta, pero un reclutador podria cuestionar por que no se usa Vite estandar en un proyecto de portfolio.

### 17. Solo rama `main` — sin estrategia de branching

Los tres repositorios (root, echo, vuebo) solo tienen rama `main`. No hay `develop`, `staging`, ni PRs. Para un proyecto personal es aceptable, pero demuestra ausencia de workflow de colaboracion.

### 18. ~~Archivos autogenerados rastreados en git (vuebo repo)~~ ✅ RESUELTO

Eliminados del tracking y añadidos a `.gitignore`:
- `auto-imports.d.ts` (849 líneas autogeneradas)
- `components.d.ts` (autogenerado)
- `json.json` (849 líneas de JSON sin propósito claro)

Añadido `.env.example` con `VITE_END_POINT=http://localhost:8080`.

Antes:

En el repositorio `vuebo/`, los siguientes archivos NO deberian estar en git:

|| Archivo | Razon ||
||---------|-------||
|| `auto-imports.d.ts` | Autogenerado por unplugin-auto-import ||
|| `components.d.ts` | Autogenerado por unplugin-vue-components ||
|| `json.json` | 849 lineas de JSON misterioso sin proposito claro ||

El archivo `json.json` era especialmente preocupante: 849 lineas de datos JSON sin nombre descriptivo, sin documentacion de su proposito. Parece un dump de debugging olvidado.

### 19. ~~Sin `.env.example` en el frontend~~ ✅ RESUELTO

Añadido `vuebo/.env.example` con `VITE_END_POINT=http://localhost:8080`.

Antes:

`vuebo/` no tiene `.env.example`. El unico archivo `.env` contiene `VITE_END_POINT=http://localhost:8080`, pero un desarrollador que clone el repo no sabra que variables necesita configurar.

---

## Senales Positivas

Lo que esta bien hecho y suma puntos ante un reclutador.

### Arquitectura y Diseno

- **Monorepo bien organizado**: Separacion clara entre frontend (vuebo/), backend (echo/), y AI agent (langchain/)
- **Arquitectura de 2 servicios**: Admin (CRUD) y Render (lectura) — buena separacion de responsabilidades
- **sqlc**: Generacion de codigo SQL type-safe — demuestra conocimiento de herramientas modernas de Go
- **Paginacion cursor-based**: Implementacion correcta y generica con `PaginatedResponse[T]`
- **Sistema de filtros generico**: `filter.Builder` con mapeo de columnas permitidas y operadores variados
- **Motor de renderizado HTML/CSS**: Generacion estatica de HTML con CSS responsive — impresionante
- **i18n completo**: Multilenguaje tanto en la UI como en el contenido (merge/resolve por locale)
- **Sistema de temas dark/light**: Con deteccion de preferencia del sistema y CSS variables
- **Tipografia fluida**: `calcFluidFont` con `clamp()` — demuestra conocimiento avanzado de CSS

### Backend

- **Validacion de inputs**: `validate.go` con regex para email, dominio, locale code, slug, JSON
- **Contrasenas con bcrypt**: `bcrypt.GenerateFromPassword` con DefaultCost
- **JWT con validacion de metodo de firma**: Verifica HMAC antes de procesar
- **Transacciones SQL**: Uso correcto de `tx.Begin`/`tx.Commit`/`tx.Rollback` con defer
- **Manejo de errores estructurado**: `apierror` package con `JSON()` e `Internal()`
- **CORS configurado**: Solo en development, con origins especificos
- **Body limit**: 10MB en el middleware
- **Conventional commits perfectos** en el repo echo (100%)
- **Tests de calidad**: Los 3 archivos de test son bien estructurados (tabla-driven, subtests)

### Frontend

- **DOMPurify**: Sanitizacion de HTML en bloques de texto
- **Undo/Redo**: historyStore con soporte para deshacer/rehacer cambios
- **Page builder completo**: Draw, move, resize con collision detection y auto-push
- **18 composables**: Separacion de logica reutilizable
- **10 Pinia stores**: Estado bien organizado
- **Auto-imports**: Configuracion moderna con unplugin
- **Tipado fuerte**: TypeScript con tipos bien definidos en `types/`
- **Commit de seguridad**: `076138f` elimino console.log que filtraba tokens — demuestra awareness de seguridad

### Documentacion

- **README excepcional**: ~550 lineas con arquitectura, API, block system, workflow, stack
- **AGENTS.md**: Documentacion para trabajar con LLMs (buen signal de productividad moderna)
- **Postman collection**: `echo-api.postman_collection.json` para testing de API
- **docs/ en vuebo**: 13 archivos de documentacion de convenciones
- **README en espanol e ingles**: `README.md` y `README_ES.md`

### Profesionalismo

- **Licencia MIT**: Presente y correcta
- **`.editorconfig`**: Configuracion consistente de editor
- **`oxlint` y `oxfmt`**: Linter y formatter configurados
- **Autor consistente**: Todos los commits de `Guillermo Valentin <masweb@me.com>`
- **`.gitignore` para herramientas de IA**: `.claude/`, `.cursor/`, `.gemini/`, etc. en echo/

---

## Checklist de Acciones Prioritarias

Ordenadas por impacto en la percepcion de un reclutador.

### Prioridad 1 — Alto impacto (hacer ANTES de mostrar)

- [x] **Agregar screenshots/GIF al README** — 4 screenshots + GIF demo (light/dark, EN + ES)
- [x] **Agregar tests basicos en frontend**: 20 suites, 147 tests (Vitest) — stores + componentes
- [x] **Agregar tests para handlers criticos** en Go: validate (55), JWT middleware (13), filter (40), config (12), health (3) = 163 tests — Commit `b4b9fda`
- [x] **Eliminar `json.json`** del repositorio vuebo — Commit `b92e7dc`
- [x] **Agregar a `.gitignore` y ejecutar `git rm --cached`**: `auto-imports.d.ts`, `components.d.ts`, `json.json` — Commit `b92e7dc`
- [x] **Agregar `.env.example`** en `vuebo/` con `VITE_END_POINT=http://localhost:8080` — Commit `b92e7dc`
- [ ] **Cambiar version** en `package.json` de `0.0.0` a `0.1.0`

### Prioridad 2 — Mejora profesional (hacer esta semana)

- [x] **Eliminar `image/svg+xml`** de tipos MIME permitidos en upload o sanitizar SVGs — Commit `7ceb357`
- [ ] **Agregar rate limiting** en endpoints de auth — 30 minutos
- [ ] **Agregar GitHub Actions** basico: `go test`, `pnpm build` — 1 hora
- [x] **Reemplazar `interface{}`** en `translate.go` con structs tipados
- [ ] **Eliminar `console.error`** restantes del frontend
- [ ] **Reemplazar string hardcodeado** en `useApi.ts` con clave i18n

### Prioridad 3 — Nice to have

- [x] Refactorizar `page.go` en archivos mas pequenos
- [ ] Mejorar accesibilidad: aria-labels, labels en forms, alt texts
- [ ] Agregar badges al README (build, license, technologies)
- [x] Subir version de LICENSE a nombre completo — "Guillermo Valentin" Commit `b3db240`
- [ ] Agregar demo deployada (Vercel/Netlify para frontend, Railway para backend)
- [ ] Agregar Dockerfile y docker-compose.yml
- [ ] Agregar tests E2E con Playwright
- [ ] Agregar diagrama de arquitectura al README

---

*Auditoria realizada por Hermes Agent. Revisada con contexto del autor.*
