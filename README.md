# ANSV SP-Test – GitHub Pages / SharePoint Embed

Prueba técnica sanitizada derivada del visualizador v4.2.

## Seguridad
- Todos los registros son ficticios.
- No contiene la DATA original.
- No contiene nombres de archivos fuente reales.
- No debe usarse para análisis institucional.

## Publicar con GitHub Pages
1. Crear un repositorio nuevo, por ejemplo `ansv-sp-test`.
2. Subir `index.html` a la raíz del repositorio.
3. Ir a **Settings → Pages**.
4. En **Build and deployment**, seleccionar **Deploy from a branch**.
5. Elegir `main` y `/ (root)` y guardar.
6. Esperar a que GitHub muestre la URL HTTPS.
7. Probar la URL directamente en el navegador.
8. Pegar esa URL en el elemento web **Insertar (Embed)** de SharePoint.

## Qué validar en SharePoint
- Carga del visualizador.
- Filtros y buscador.
- KPIs y gráficos.
- Tablas y paginación.
- Exportar CSV.
- Impresión/PDF.
- Responsive y scroll.
- Altura del iframe.

## Nota
Esta prueba valida arquitectura y compatibilidad, no contenido real.
