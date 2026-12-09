# Conciliación geotécnica — edición pública

Aplicación web para comparar la superficie de **diseño** de un rajo con la topografía **as-built**: genera secciones transversales, extrae los parámetros de cada banco (altura, ángulo de cara, ancho de berma) y evalúa su cumplimiento frente a tolerancias.

**Abrir la aplicación:** https://nibaldox.github.io/conciliacion-geo/
**Demo directa (un clic, datos sintéticos):** https://nibaldox.github.io/conciliacion-geo/#demo

## Qué incluye esta edición

- Carga de superficies STL de diseño y topografía.
- Generación de secciones y perfiles diseño vs. as-built.
- Dashboard de cumplimiento por sector, nivel y banco (CUMPLE / FUERA DE TOLERANCIA / NO CUMPLE).
- Vista 3D.
- Exportación a Excel, Word, PDF y DXF.

No incluye el módulo de tronadura ni el asistente de IA de la versión completa.

## Sus datos

- La topografía se procesa en su navegador (WebAssembly).
- La malla de diseño y los perfiles se envían a un servidor de la edición pública para calcular el cumplimiento y generar los informes. Las sesiones se eliminan automáticamente a los pocos días.
- La demo usa datos sintéticos y no envía nada a ningún servidor.

Es una versión beta: los resultados no reemplazan el criterio del especialista geotécnico.

## Contenido de este repositorio

La rama `gh-pages` contiene solo la aplicación ya compilada que publica GitHub Pages. El código fuente se mantiene en un repositorio privado.

Contacto: Nibaldo Aviles — [GitHub](https://github.com/nibaldox)
