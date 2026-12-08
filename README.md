# FORMA — Catálogo Virtual (Prototipo TSP Subgrupo 8)

Prototipo académico frontend desarrollado con React + Vite. Incluye los seis módulos descritos en el consolidado: registro/login de demostración, catálogo de 20 referencias, búsqueda básica, filtros avanzados, detalle de producto con stock/zoom visual, compra individual por talla/cantidad/personalización y carrito con subtotales, IVA estimado y total.

## Requisitos
- Node.js (recomendado LTS reciente)
- npm

## Ejecutar en Windows / VS Code
1. Descomprime `Codigo_Fuente_Prototipo`.
2. Abre la carpeta en Visual Studio Code.
3. Abre Terminal > New Terminal.
4. Ejecuta:
   ```bash
   npm install
   npm run dev
   ```
5. Abre la dirección local que Vite indique (normalmente http://localhost:5173).

Para generar versión de producción: `npm run build`.

## Alcance y limitaciones
- La autenticación es simulada en el navegador; no hay backend ni persistencia segura de cuentas.
- La compra es una simulación; no procesa pagos ni crea pedidos reales.
- La vista de calzado usa ilustraciones vectoriales/íconos como recurso visual del prototipo.
- Los productos, precios y stock son datos demostrativos y deben validarse con el equipo antes de sustentar.
