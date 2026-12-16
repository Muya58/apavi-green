---
fecha: 2026-12-16
tipo: sesion-trabajo
tags: [logo, fotos-proyectos, ftp, deploy, redes-sociales]
---

# 16 dic 2026 — Logo nuevo + fotos reales de proyectos + despliegue FTP

## Resumen
Sesión centrada en renovar la imagen de la web con material real (logo nuevo y fotos de obras terminadas) y en desplegarlo todo a producción vía FTP manual (FileZilla). **Todo quedó confirmado correcto en el servidor al final del día.**

## 1. Logo nuevo
- Sustituido en toda la web: `assets/img/logo/logo-apavigreen-transp.webp`.
- Diseño: insignia redonda, fondo transparente, hoja verde, texto "APAVI GREEN / SOLUCIONES PARA EXTERIORES".
- Fondo original (gris uniforme `rgb(247,247,247)`) eliminado con ImageMagick (`-fuzz 6% -transparent ...`).
- Un único archivo referenciado en todas las páginas → un solo cambio lo actualiza en todo el sitio.
- **Confirmado en incógnito y en navegación normal: correcto.**

## 2. Proyectos reales añadidos (fotos propias, no stock)
| Proyecto | Ubicación | Categoría | Dónde se usó |
|---|---|---|---|
| Casa de Leo (anónimo) | Gran Canaria | Resina (Resineo) + césped | `proyectos.html` (2 tarjetas) |
| Obra Carrizal | Carrizal, Gran Canaria | Césped + piscina + estatuas | Hero de `index.html` + `proyectos.html` |
| Pista de tenis | — | Deportivo | `index.html` (hero + carrusel), `instalaciones-deportivas.html`, `proyectos.html` |
| Parque infantil | 7 Palmas | Caucho SBR | `espacios-infantiles.html`, `proyectos.html` |
| Parque infantil | Ingenio, Gran Canaria | Césped + caucho | `espacios-infantiles.html`, `proyectos.html` |
| Jardín vertical | Hotel Tagoror, Maspalomas | Vertical (helechos/burdeos) | `jardines-verticales.html` (×2), `proyectos.html` (×2), hero de servicios |

Se sustituyeron fotos antiguas de baja calidad o mal etiquetadas (ej. la foto "Instalación deportiva"/"Campo de fútbol sala" en realidad era una pista de tenis mal rotulada).

## 3. Archivo para redes sociales (Instagram/Facebook)
Fotos no usadas en la web quedaron archivadas en `assets/img/social/<proyecto>-2026-12/` con un índice en `docs/redes-sociales/`:
- `2026-12-16-fotos-obra-resina-cesped-gc.md` (Casa de Leo, 20 fotos)
- `2026-12-16-fotos-obra-carrizal.md` (6 fotos)
- `2026-12-16-fotos-obra-7palmas-infantil.md` (7 fotos)
- `2026-12-16-fotos-obra-ingenio-infantil.md` (2 fotos)
- `2026-12-16-fotos-hotel-tagoror-vertical.md` (9 fotos — ⚠️ foto-01 está rotada, girar antes de publicar; ⚠️ confirmar si se puede nombrar "Hotel Tagoror" públicamente)

Pendiente de decisión: confirmar con el cliente/hotel si se puede usar el nombre "Hotel Tagoror" en publicaciones públicas antes de usar esas fotos en redes.

## 4. Despliegue FTP — incidencias y solución
El repo de GitHub **no se sincroniza solo** con el hosting (AWS). Cada cambio hay que subirlo a mano por FileZilla.

Problemas detectados esta sesión (quedan documentados para la próxima vez que se suba algo):
1. **Archivos con el mismo nombre se "saltan" (skip) en vez de sobrescribirse** si FileZilla pregunta y no se confirma "overwrite" — pasó con el logo y 3 imágenes más.
2. **Rutas anidadas duplicadas** (`/assets/assets/img/...`, `/assets/img/img/logo/`) por arrastrar carpetas navegando con clics en vez de escribir la ruta absoluta.
3. **Fix que funcionó**: escribir la ruta remota completa directamente en el cuadro "Sitio remoto:" de FileZilla y pulsar Enter (nunca navegar haciendo clic en carpetas), y subir de uno en uno o en lotes pequeños cuando hay dudas.
4. Un lote grande (122 archivos) dejó 6-7 archivos nuevos sin subir **sin ningún aviso de error** en la pestaña "Transferencias fallidas" — causa no 100% identificada, solucionado resubiendo esos archivos sueltos con ruta absoluta.

**Método de verificación usado**: comparar el tamaño en bytes del archivo en el servidor (`curl` con cabecera de navegador, porque el entorno de Claude no tiene acceso directo normal a la web) contra el tamaño del archivo local, y mirar la cabecera `Last-Modified` del servidor Apache para comprobar si de verdad se escribió el archivo nuevo.

## 5. Plan Renove
Texto de precio "23,50 €/m²" con nota aclaratoria: *"Precio de referencia calculado sobre una superficie de 40 m². El presupuesto final se confirma tras la visita de medición."* — confirmado correcto en servidor y en navegador del usuario.

## Estado al cierre del día
✅ Logo nuevo — en producción, confirmado
✅ 6 proyectos nuevos con fotos reales — en producción, confirmado
✅ Fotos de archivo organizadas para redes sociales — con índices listos
✅ Plan Renove (nota de 40 m²) — en producción, confirmado
⏳ Pendiente (no urgente, a decisión del usuario):
- 2 huecos de galería sin foto real en `espacios-infantiles.html`
- 2 huecos en `jardines-verticales.html`
- 3 huecos en `instalaciones-deportivas.html`
- Confirmar uso público del nombre "Hotel Tagoror" en redes
- Rotar foto-01 del lote Hotel Tagoror antes de publicar en redes
- Guardar en el repo las plantillas de respuesta rápida de WhatsApp Business (`/precio`, `/presupuesto`, `/zonas`, `/garantia`, `/pago`) — quedó pendiente de una sesión anterior, nunca se confirmó si guardarlas
- Hallazgos menores de la auditoría SEO del 5 de octubre (títulos/OG duplicados, canonical www, `plan-renove.html` sin OG/schema) — no tocados esta sesión
