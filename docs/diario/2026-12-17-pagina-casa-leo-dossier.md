---
fecha: 2026-12-17
tipo: sesion-trabajo
tags: [casa-leo, dossier, pdf, resineo, cesped, nueva-pagina]
---

# 17 dic 2026 — Página de proyecto "Casa Leo" + dossier en PDF

## Resumen
El usuario trajo un artifact ya diseñado (interactivo, hecho fuera de esta sesión) con la historia completa de la obra "Casa Leo" — la primera instalación de Résineo en Canarias, combinada con césped artificial Comfort Plus 45 Plus Wave. Se integró como página nueva de la web y se generó también como dossier descargable en PDF.

## 1. Página web nueva
- **URL**: `https://www.apavigreen.com/casa-leo.html`
- Contenido: hero a pantalla completa, sección "Toca la casa" (puntos interactivos sobre la foto con info de cada material), comparador antes/después (slider arrastrable), línea de tiempo de 7 fases de la obra, ficha técnica de Résineo + tabla comparativa (Résineo vs baldosa vs hormigón impreso vs microcemento), galería de 14 fotos con lightbox, catálogo de 5 gamas de césped, calculadora de ahorro de agua, y formulario de presupuesto que arma un mensaje de WhatsApp automático.
- 22 fotos propias del proyecto guardadas en `assets/img/proyectos/casa-leo/`.
- Enlazada desde las 2 tarjetas de "Casa de Leo" en `proyectos.html` (antes solo tenían imagen, ahora llevan a la página completa).
- Nav propia de la página (diseño distinto al resto del sitio, a propósito — es más bien una landing dedicada), con enlace "← Volver a proyectos" para no dejar al visitante sin salida.

## 2. Dossier en PDF
- **Archivo**: `assets/dossiers/dossier-casa-leo-apavigreen.pdf` (también descargable desde un botón en la propia página).
- Pensado para mandar directo a clientes potenciales por WhatsApp o email.
- **Problema técnico resuelto**: exportar la página tal cual a PDF (vía Chromium) daba un archivo de **30 MB** — Chrome no respeta la compresión original de las imágenes al imprimir a PDF, las vuelve a incrustar casi sin comprimir. Solución: recomprimir las imágenes dentro del PDF ya generado (con `pikepdf` + `Pillow`, a JPEG calidad 55) → quedó en **2,17 MB**, sin pérdida de calidad visible. Método reutilizable para cualquier dossier/folleto futuro que se genere igual.
- 12 páginas, con el menú y las herramientas interactivas ocultas para la versión impresa (quedó solo contenido + fotos + tabla + datos de contacto).

## Despliegue
Subido por FTP (FileZilla) en un único intento, sin incidencias — los 25 archivos (página, 22 fotos, PDF, `proyectos.html` actualizado) quedaron correctos a la primera verificación.

## Estado
✅ Página `casa-leo.html` — en producción, confirmada
✅ Dossier PDF — en producción, confirmado, descargable desde la web
✅ Enlaces desde `proyectos.html` — en producción, confirmados
✅ Probada en móvil por el usuario: carga rapidísima

## Pendiente / a considerar
- Si el usuario trae más artifacts de proyectos ya diseñados (tipo dossier interactivo), repetir este mismo flujo: página web + versión PDF ligera con el método de recompresión de imágenes.
- Los pendientes de días anteriores (huecos de galería en 3 páginas de servicios, confirmar nombre "Hotel Tagoror" en redes, plantillas de WhatsApp sin guardar) siguen abiertos, sin tocar hoy.
