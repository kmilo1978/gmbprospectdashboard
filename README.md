# GMB Prospector AI Pro — Sistema Completo
### v4.1 · Abril 2026

---

## ¿Qué es?

**GMB Prospector AI Pro** es una aplicación web completa para agencias de marketing local. Prospección, auditoría, gestión y reporte de negocios en Google Maps — todo en un solo archivo HTML, sin servidor, sin instalación, sin dependencias externas.

---

## Deploy con Netlify

```bash
npm install -g netlify-cli
mkdir gmb && cp gmb_sistema_completo.html gmb/index.html
netlify deploy --dir=gmb --prod
```

---

## Navegación lateral — 15 secciones

### 🔍 App Principal (8 módulos)

| Módulo | Función |
|--------|---------|
| 📋 Calificación | Score automático del prospecto · Exporta JSON y texto |
| 🔍 Auditoría GMB | 25 criterios · HTML · PDF · JSON |
| 📊 Informe | KPIs + plan de acción · HTML · PDF |
| 💬 WhatsApp | Mensajes con planes editables por precio y características |
| 🔎 SEO On-Page | 47 criterios · HTML · PDF · JSON |
| 🌐 GEO | Optimización para ChatGPT, Perplexity, Gemini · HTML · PDF · JSON |
| 🤖 IA | 6 proveedores · 6 templates · HTML · PDF · JSON · TXT |
| 🏢 Agencia | Logo, colores, datos — se aplican en todos los informes |

### 📊 Análisis

| Sección | Función |
|---------|---------|
| 📊 Seguimiento Mensual | Dashboard mes a mes · Modal para agregar clientes y registrar períodos |
| 🗺️ Competencia Local | Top 5 competidores manual via Maps · CSV · HTML · PDF |
| 💰 Calculadora ROI | Retorno en pesos · Compartir WA · HTML |

### ⭐ Reputación

| Sección | Función |
|---------|---------|
| ⭐ Gestión de Reputación | Simulación · Respuestas IA · Plan 90 días · Rating |
| 📋 Sistema de Reseñas | Formulario inteligente · 4-5★ → Google · 1-3★ → email privado |

### 📣 Marketing

| Sección | Función |
|---------|---------|
| 📷 Generador de QR | QR para informes y formularios · Cartel imprimible |
| 💬 Mensajes Pro | 8 templates: auditoría, informe, referidos, upsell, reactivación |

---

## Exportación por sección

| Sección | 📋 Copiar | ⬇ HTML | 🖨 PDF | ⬇ JSON | ⬇ Otro |
|---------|-----------|---------|--------|--------|--------|
| Calificación | ✅ | — | — | ✅ | — |
| Auditoría GMB | ✅ | ✅ | ✅ | ✅ | — |
| Informe | ✅ | ✅ | ✅ | — | — |
| SEO On-Page | ✅ | ✅ | ✅ | ✅ | — |
| GEO | ✅ | ✅ | ✅ | ✅ | — |
| IA | ✅ | ✅ | ✅ | ✅ | ✅ .txt |
| Reputación | ✅ | ✅ | ✅ | ✅ | — |
| Seguimiento | ✅ | ✅ | ✅ | — | — |
| Competencia | ✅ | ✅ | ✅ | — | ✅ .csv |
| ROI | ✅ + WA | ✅ | ✅ | — | — |
| QR | ✅ URL | — | ✅ | — | — |
| Mensajes Pro | ✅ | ✅ | ✅ | — | — |

---

## Planes personalizables (WhatsApp)

- Botón ✏️ en cada plan → editor inline: precio setup, mensualidad, características
- Se actualiza en tiempo real en el card y en los mensajes generados
- ➕ **Agregar plan** → crea planes con nombre, precios y servicios propios
- ↺ **Restaurar originales** → vuelve a valores por defecto

---

## Seguimiento mensual

- **Agregar cliente** → modal: nombre, categoría, ciudad, rating, reseñas iniciales
- **Registrar mes** → modal: rating, reseñas, score GMB/SEO, posición Maps, período
- Datos en memoria, actualizan el dashboard en tiempo real
- **Generar informe** → descarga HTML con historial del cliente

---

## Competencia local (sin APIs)

1. Ingresa búsqueda: `veterinaria chapinero bogotá`
2. **Analizar** → modal con link directo a Google Maps
3. Carga datos de top 5: nombre, rating, reseñas
4. **Cargar análisis** → tabla con diferencial vs. tu negocio
5. **Generar estrategia** → envía análisis al módulo IA como prompt

---

## Sistema de Reseñas

**Configuración:**
- Logo (upload o URL), color de acento, paleta rápida de 6 colores
- Umbral: ≤ N★ → email privado · 4-5★ → Google Maps
- ¿Pedir email? / ¿Pedir WhatsApp? → Requerido / Opcional / No mostrar
- Incentivo para reseñas positivas: código de descuento, regalo o mensaje personalizado
- Webhook para n8n / Zapier

**Flujo del cliente:**
- 4-5★ → botón Google Maps + campos de contacto + incentivo (si está configurado)
- 1-3★ → captura privada con categorías de problema, email/WhatsApp y envío a gerencia

---

## IA — proveedores y templates

| Proveedor | Modelo |
|-----------|--------|
| OpenAI | GPT-4o |
| Anthropic | Claude 3.5 Sonnet |
| Google | Gemini 1.5 Pro |
| Groq | Llama 3.1 70B |
| Mistral | Mistral Large |
| Cohere | Command R+ |

**Templates:** Web completa (Bolt.new) · Copy persuasivo · Optimizar GMB · Google Ads · Schema JSON-LD · Prompt libre

---

## Arquitectura

```
gmb_sistema_completo.html (899KB · 22 scripts · 278 funciones)

Sidebar navy #0f172a
├── App Principal → subnav 8 módulos
├── Seguimiento · Competencia · ROI
├── Reputación · Sistema de Reseñas
└── QR · Mensajes Pro

Scripts
├── 1-14  GMB engine original
├── 15-16 Dashboard + Reseñas
├── 17    Shell: goTo, QR, Mensajes Pro, exports
├── 18    Export: buildReportHTML, HTML, PDF, JSON, CSV
└── 19    Master switchTab (function declaration, último)

Master Tab Controller
├── style.display inline — prioridad sobre todo CSS
├── Function declaration en último script — gana sobre todos
└── Lazy-init de módulos dinámicos al navegar
```

---

## Cómo usar

1. Abrir en Chrome/Edge/Firefox
2. **🏢 Agencia** → logo, colores, datos de contacto
3. **📋 Calificación** → datos del prospecto
4. **🔍 Auditoría GMB** → 25 criterios
5. **📊 Informe** → descargar o imprimir
6. **💬 WhatsApp** → copiar o abrir directo

Los datos (nombre, ciudad, categoría) se propagan a Informe, IA, GEO, SEO, Mensajes Pro y Reputación.

---

## Versiones

| Versión | Cambios |
|---------|---------|
| v4.1 | Reputación y Reseñas separadas · email/WhatsApp requeridos · incentivos en positivas |
| v4.0 | Rebuild completo · Master switchTab · Layout full-width · Exportaciones completas |
| v3.0 | Merge sistema · Tema claro · Sidebar navy · Dashboard |
| v2.0 | Módulos IA, GEO, Reputación |
| v1.0 | GMB Prospector PRO original |

---

*GMB Prospector AI Pro · v4.1 · 899KB · Un solo archivo · Sin dependencias*
