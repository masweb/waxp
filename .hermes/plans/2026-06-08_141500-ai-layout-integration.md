# AI Layout Generator — WAXP Integration Plan

> **For Hermes:** Use subagent-driven-development skill to implement this plan task-by-task.

**Goal:** Integrar el LangGraph layout agent en el editor WAXP: botón en MainBar → panel de settings → llamada al servidor langgraph → página publicada automáticamente.

**Architecture:** 
- Backend: servidor Express existente en `langgraph/src/server.ts` (puerto 3001) expone `POST /api/layout` (SSE) y `POST /api/layout/approve`
- Frontend: botón en MainBar que abre un panel de settings (`AILayoutSettings.vue`) con textarea para el artículo + lista de imágenes. Al enviar, hace fetch SSE al langgraph server y publica al terminar.

**Tech Stack:** Vue 3 + TypeScript + Vite+ + SSE (EventSource/fetch streaming) + langgraph server

---

## Task 1: Arreglar grid-area en los bloques del builder

**Objective:** Cada bloque generado por el builder debe tener posicionamiento grid-area para que se renderice correctamente en el editor WAXP.

**Files:**
- Modify: `langgraph/src/nodes/builder.ts`

**Step 1: Leer el builder actual**
```bash
read_file langgraph/src/nodes/builder.ts
```

**Step 2: Añadir grid-area a cada bloque**

Las secciones tienen `desktop.cols/rows`, `tablet.cols/rows`, `mobile.cols/rows`. Los bloques necesitan:
- `gridArea: { d: { col, row, w, h }, m: { col, row, w, h }, t: { col, row, w, h } }`

El calculator ya produce dimensiones en `d`, `t`, `m` por bloque. El builder debe leerlas del calculator output y generar el gridArea.

Modificar `fallbackParse()`:
```typescript
// En cada bloque, añadir gridArea basado en las dimensiones del calculator
blocks.push({
  id: blockId++,
  type: 'image',
  style: JSON.parse(JSON.stringify(BLOCK_STYLE)),
  // Si el calculator proporcionó dimensiones, usarlas
  ...(blk.d || blk.t || blk.m ? {
    gridArea: {
      d: { col: blk.d?.x || 1, row: blk.d?.y || 1, w: blk.d?.w || 24, h: blk.d?.h || 10 },
      t: { col: blk.t?.x || 1, row: blk.t?.y || 1, w: blk.t?.w || 20, h: blk.t?.h || 8 },
      m: { col: blk.m?.x || 1, row: blk.m?.y || 1, w: blk.m?.w || 8, h: blk.m?.h || 6 },
    }
  } : {}),
  config: { src: `/media/${filename}`, alt: filename.replace(/\.webp$/, '').replace(/-/g, ' ') },
})
```

**Step 3: Ejecutar y verificar**
```bash
cd langgraph && npx tsx src/layout.ts ./lince/lince.txt
```
Verificar que `output/layout-cli.json` contiene `gridArea` en cada bloque.

**Step 4: Publicar y verificar en editor**
```bash
python3 publish.py output/layout-cli.json
```
Abrir `http://localhost:5173` → Starter → verificar que los bloques se renderizan con posiciones correctas.

---

## Task 2: Crear el panel AILayoutSettings.vue

**Objective:** Panel de settings que se abre desde el MainBar, con textarea para pegar artículo, selector de imágenes, y botón "Generar layout".

**Files:**
- Create: `vuebo/src/components/editor/settings/AILayoutSettings.vue`
- Create: `vuebo/tests/components/AILayoutSettings.test.ts`

**Requisitos funcionales:**
- Textarea grande para pegar el artículo (mín 10 líneas)
- Lista de imágenes disponibles (hardcodeada inicialmente con las 9 de lince)
- Selector de site/página destino (dropdown con sites del usuario)
- Botón "Generar layout con IA" que:
  1. Hace POST a `http://localhost:3001/api/layout` con SSE
  2. Muestra progreso (init → planner → calculator → builder → published)
  3. Al terminar, recarga rutas y navega a la nueva página
- Estado: idle → generating → publishing → done/error

**Estructura del componente:**
```vue
<script setup lang="ts">
const st = siteStore()
const pg = pageStore()
const { t } = useI18n()

const article = ref('')
const generating = ref(false)
const status = ref('')
const progress = ref<string[]>([])
const resultPageId = ref<number | null>(null)

const generate = async () => {
  generating.value = true
  progress.value = []
  status.value = 'Conectando con el servidor de IA...'
  
  // POST to langgraph server with SSE
  const response = await fetch('http://localhost:3001/api/layout', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      article: article.value,
      images: IMAGE_LIST,
      siteId: st.site?.id || 34,
      locale: 'es',
      pageTitle: '',
    }),
  })
  
  // Read SSE stream
  const reader = response.body!.getReader()
  const decoder = new TextDecoder()
  let buffer = ''
  
  while (true) {
    const { done, value } = await reader.read()
    if (done) break
    buffer += decoder.decode(value, { stream: true })
    // Parse SSE events...
  }
}
</script>
```

**Template:**
- Glass panel (COffcanvas dentro de SettingsPane ya maneja el offcanvas)
- Textarea con placeholder del artículo del lince
- Botón con spinner durante generación
- Lista de progreso (checkpoints)

**i18n keys** (añadir a `es.json` y `en.json`):
```json
"aiLayout": {
  "title": "Generar Layout con IA",
  "article": "Artículo (markdown o texto plano)",
  "articlePlaceholder": "Pega aquí el contenido del artículo...",
  "generate": "Generar layout",
  "generating": "Generando...",
  "images": "Imágenes disponibles",
  "progress": "Progreso",
  "published": "¡Página publicada!",
  "viewPage": "Ver página",
  "error": "Error al generar el layout"
}
```

---

## Task 3: Registrar AILayoutSettings en SettingsPane.vue

**Objective:** Añadir `AILayoutSettings` al mapa de componentes del panel de settings.

**Files:**
- Modify: `vuebo/src/components/editor/SettingsPane.vue`

**Changes:**
```typescript
const components: Record<string, ReturnType<typeof defineAsyncComponent>> = {
  // ... existing
  AILayoutSettings: defineAsyncComponent(() => import('@/components/editor/settings/AILayoutSettings.vue')),
}
```

---

## Task 4: Añadir botón AI Layout en MainBar.vue

**Objective:** Botón en la toolbar principal que abre el panel AILayoutSettings.

**Files:**
- Modify: `vuebo/src/components/MainBar.vue`

**Changes:**
1. Importar icono (ej. `IconSparkles` o `IconRobot` de Tabler Icons)
2. Añadir botón en la sección de site options (junto a los botones de Site/Routing/Page settings):

```vue
<button @click="stt.setSetting('AILayoutSettings')" class="btn btn-sm btn-link" aria-label="AI Layout">
  <IconSparkles :size="24" />
</button>
```

**Posición sugerida:** Después del botón "Page settings", antes del separador de dark mode. Con un tooltip "Generar layout con IA".

---

## Task 5: Conectar el flujo end-to-end

**Objective:** El botón → panel → langgraph server → página publicada → navegación automática.

**Files:**
- Modify: `vuebo/src/components/editor/settings/AILayoutSettings.vue`

**Flujo completo:**
1. Usuario pega artículo en textarea
2. Click "Generar layout con IA"
3. Fetch SSE a `POST http://localhost:3001/api/layout`
4. Procesar eventos SSE:
   - `node_update` → actualizar progress bar (init ✓, planner ✓, calculator ✓, builder ✓)
   - `interrupted` → el layout está listo, aprobar automáticamente
5. Fetch `POST http://localhost:3001/api/layout/approve` con `{ threadId, approved: true }`
6. Recibir `pageId` y `pageUrl` del resultado
7. Llamar `st.reloadRoutes()` para refrescar rutas
8. Navegar a la nueva página

**Manejo de errores:**
- Si el langgraph server no está corriendo → "Servidor de IA no disponible. Ejecuta `cd langgraph && pnpm dev`"
- Si falla la generación → mostrar error del SSE
- Timeout después de 120s

---

## Verification

```bash
# 1. Iniciar backend
cd echo && go run ./cmd/admin &

# 2. Iniciar langgraph server
cd langgraph && npx tsx src/server.ts &

# 3. Iniciar frontend
cd vuebo && npx vp dev &

# 4. Probar end-to-end:
# - Abrir http://localhost:5173
# - Login
# - Abrir site "Starter"
# - Click botón AI Layout en MainBar
# - Pegar artículo 
# - Click "Generar layout"
# - Verificar progreso
# - Verificar que se crea la página y navega a ella
```

## Riesgos

- **SSE en fetch**: Algunos browsers limitan SSE. Alternativa: polling o EventSource nativo.
- **CORS**: El langgraph server ya tiene `cors()` configurado en `server.ts`.
- **Credenciales**: El langgraph server usa las credenciales del `.env`. Para producción, el frontend debería pasar el JWT.
- **Timeout**: La generación puede tardar 30-60s. Usar timeout de 120s.
