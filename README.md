# Sales Automation Dashboard

Dashboard demostrativo de **automatización de ventas** en un solo archivo HTML,
sin backend ni dependencias externas. Pensado como pieza de portafolio y como
base visual para conectar después una fuente de datos real.

> ⚠️ **Datos ficticios:** todos los clientes, pedidos, importes y flujos son
> inventados y se generan en el navegador con una semilla fija. No contiene
> secretos, credenciales ni datos reales, y no envía información a ningún servidor.

## Qué incluye

- **KPIs dinámicos** — ingresos, pedidos, ticket medio y clientes activos,
  recalculados según los filtros aplicados.
- **Gráfico de ingresos por día** en `<canvas>` (barras + línea), con
  resolución adaptada a pantallas retina y redibujo al cambiar de tamaño/tema.
- **Gráfico circular SVG** de pedidos por canal (tienda web, marketplace,
  redes sociales, email) con leyenda y porcentajes.
- **Ingresos por categoría** con barras de progreso.
- **Panel de flujos de automatización** con interruptores de demostración
  (confirmación de pedido, recuperación de carritos, aviso de stock bajo,
  resumen semanal).
- **Tabla de pedidos/clientes** con:
  - Búsqueda por cliente, producto, categoría o nº de pedido.
  - Filtros por estado, canal y rango de fechas (desde/hasta).
  - Ordenación pulsando las cabeceras (pedido, fecha, cliente, estado, importe).
  - Paginación (10 pedidos por página) y estado vacío amable.
- **Exportación CSV local** de la selección filtrada (separador `;`, BOM para
  Excel, importes con coma decimal). El archivo se genera en el navegador.
- **Tema claro/oscuro** con botón, preferencia guardada en `localStorage` y
  respeto a `prefers-color-scheme` en la primera visita.
- **Diseño responsive** azul profesional: rejillas que colapsan en móvil,
  tabla con desplazamiento horizontal y foco visible para teclado.

## Cómo verlo

Abre `index.html` directamente en el navegador, o sírvelo con cualquier
servidor estático:

```bash
# Python
python3 -m http.server 8000
# luego visita http://localhost:8000
```

También funciona tal cual en GitHub Pages: basta publicar esta carpeta.

## Estructura

```
sales-automation-dashboard/
├── index.html   # HTML + CSS + JavaScript en un solo archivo (sin CDN)
└── README.md
```

## Cómo adaptarlo a datos reales

1. Sustituye la generación ficticia (`ORDERS`, función `generateOrders`) por
   una llamada `fetch()` a tu API que devuelva pedidos con los campos
   `id, date, client, product, category, channel, status, amount`.
2. Ajusta `CHANNELS`, `CHANNEL_COLORS` y los estados a tu negocio.
3. Conecta los interruptores de `WORKFLOWS` con tu sistema de automatización.
4. No pongas claves ni tokens en el HTML: las llamadas autenticadas deben
   pasar por tu propio backend.

## Accesibilidad

Etiquetas asociadas a cada filtro, `aria-live` en el contador de resultados y
en los avisos, roles de imagen con descripción en los gráficos, navegación por
teclado con foco visible y respeto a `prefers-reduced-motion`.
