---
name: edicion-fit
description: Formato "edición fit" para editar los videos del trabajo. Úsala siempre que el usuario pida "edición fit", editar un video del trabajo o aplicar el formato de las referencias. Define color e iluminación, tipografía, efectos (cuáles y cuándo), ritmo de cortes, audio y exportación.
---

# Edición fit

Formato oficial para los videos del **trabajo**. Se aprendió analizando fotograma a fotograma 4 videos de referencia (21-12-2026). El resultado tiene que verse igual que esas referencias.

- Solo para videos del trabajo. No mezclar con el estilo de los videos personales del usuario.
- **Límite de tiempo:** la edición completa, render incluido, debe tardar 15 min, máximo 20. Prioriza siempre lo que más se nota (subtítulos y títulos, zooms, color) y no te pierdas en detalles invisibles.
- Fotogramas de muestra para comparar: `referencias/muestras/`. Fuentes: `referencias/fuentes/`.

## Qué tipo de video es

Video vertical de marca (tienda de suplementos y gimnasio, cuenta de TikTok). Una persona habla directo a cámara en **tomas largas**: recorriendo un local en obra, sentada, frente a un mostrador con productos o en la calle frente a una sucursal. Todo el peso visual está en el **texto animado**: casi cada frase tiene su texto en pantalla, y las palabras clave van grandes.

Tipos de contenido vistos:
1. Recorrido de obra o avance de locales (caminando, señalando).
2. Charla sentado (mensaje, agradecimiento, anuncios).
3. Presentación de productos o combo con precio.
4. Anuncio en la calle (inauguraciones, sucursales).

## 1. Formato y exportación

| Parámetro | Valor |
|---|---|
| Resolución | 1080x1920 (9:16). Las referencias bajadas de TikTok están a 576x1024. |
| FPS | 30 |
| Duración | 40 s a 2:45. Lo normal es 45 a 90 s. |
| Códec | H.264 High, `-crf 18 -preset veryfast`, AAC 192k 44,1 kHz, `-movflags +faststart` |
| Inicio | Sin intro: el video arranca con la frase gancho y su título desde el fotograma 0. |
| Final | Sin pantalla final propia: termina con el llamado a la acción (CTA) y corta seco. La placa negra de TikTok de las referencias es de la descarga, no de la edición. |

No añadir marca de agua de TikTok ni @usuario: eso lo pone TikTok.

## 2. Color e iluminación

Look **limpio, luminoso y natural**: blancos limpios y neutros, sin filtro de color evidente, contraste medio, saturación natural, con los **rojos de marca vivos**. Promedios medidos en las referencias: luma 127-131 de 255 en interiores con luz de ventana y 86 en la tienda con LED cálido, saturación baja-media.

Preset base (ffmpeg), solo una corrección ligera:
```
eq=brightness=0.02:contrast=1.06:saturation=1.08:gamma=1.02,unsharp=5:5:0.6:5:5:0.0
```
- Interior oscuro o tienda con LED cálido: no lo blanquees. Que siga cálido y con más contraste (`contrast=1.10`, sin subir brillo).
- Si el material viene subexpuesto, sube `gamma` (1.05-1.10) en vez de `brightness`, para no lavar los negros.
- **Blanco y negro** (`hue=s=0`, con un poco más de contraste): solo para momentos especiales:
  - un inicio emotivo o "fuera de personaje" (los primeros 4-5 s, luego vuelve al color de golpe en un corte);
  - un momento chistoso o reacción ("NOS VIERON FEO JAJA"), 1-2 s.

## 3. Tipografía

Todo en **MAYÚSCULAS**, fuentes condensadas y **texto blanco con sombra suave** (sin borde duro). Color de acento: **rojo de marca `#DB2530`** (medido: 219,37,48).

| Rol | Fuente | Tamaño en 1080x1920 (altura de mayúscula) | Estilo |
|---|---|---|---|
| **Kicker** (frase pequeña de arriba: "ASÍ AVANZA", "LO QUE NOS MOSTRARON EN") | Oswald Medium (500) | ~30-34 px (cuerpo ≈ 44 px) | Blanco, espaciado entre letras +12 %, sombra suave |
| **Palabra clave** ("PLANOS", "ZONA INBODY", "EL NUEVO LOCAL") | Bebas Neue | ~70-80 px (cuerpo ≈ 100 px) | Blanco, sombra suave |
| **Héroe** ("LOCURA", "CANSADO", "ENERO", "GRATIS", "EN TODAS") | Anton | ~150-210 px (cuerpo ≈ 190-260 px) | Blanco **o** rojo `#DB2530` con resplandor rojo suave |
| **Etiqueta** ("LO ESTAMOS MEJORANDO", "CONTÁCTALOS", "SÍ FUNCIONA") | Oswald SemiBold | ~28 px | Texto blanco sobre caja roja `#DB2530`, esquinas 4-6 px, relleno 10x6 px |
| **Lista** (viñetas) | Bebas Neue | ~48 px | Viñeta = punto rojo `#DB2530` |
| **Cita** ("ESA VAINA NO FUNCIONA") | Oswald Medium entre comillas | ~28 px | Píldora blanca con texto negro |

Sombra estándar: negro al 45 %, desenfoque 12-16 px, desplazamiento 0 / +3 px. El rojo héroe lleva además un resplandor `#DB2530` al 40 % con desenfoque de 20 px.

Las fuentes son una aproximación muy cercana de Google Fonts (las referencias se hicieron en CapCut). Si la empresa tiene sus propias fuentes, cámbialas aquí.

### Composición del bloque de texto (siempre igual)
```
      KICKER PEQUEÑO           ← Oswald
   PALABRA CLAVE / HÉROE       ← Bebas o Anton
     [ ETIQUETA ROJA ]         ← opcional, aparece después
```
- Centrado horizontalmente.
- **Posición vertical normal:** centro del bloque en el 45-52 % de la altura (a la altura del pecho). Nunca tapa la cara.
- **Título de gancho (hook):** más arriba (20-35 %), **detrás de la persona**: la cabeza tapa parte de las letras. Ver efectos.
- Iconos pequeños delante de la palabra clave (rayo, cronómetro, pin de ubicación, persona+, check, comentario, mancuerna, corazón): blancos o en círculo rojo, a la altura de la palabra.
- La palabra clave se puede partir en dos con una flecha roja: "PLANOS ──→ REALIDAD".

## 4. Animación del texto (medida fotograma a fotograma)

| Momento | Animación | Duración |
|---|---|---|
| **Entrada** de cualquier texto | Desenfoque a nítido, opacidad 0 a 100 % y escala 115 % a 100 % (ease-out) | 6-8 fotogramas (0,2-0,27 s) |
| **Salida** | Nítido a desenfoque y opacidad 100 % a 0 % | 5-6 fotogramas (0,17-0,2 s) |
| Orden dentro de un bloque | Primero el kicker; la palabra clave entra cuando se dice (≈0,3-0,8 s después); la etiqueta roja entra al final | Sincronizado a la voz |
| **Brillo del héroe rojo** | Tras entrar, un destello blanco recorre la palabra **letra por letra** de izquierda a derecha: cada letra se pone blanca ~2 fotogramas y vuelve a rojo | ~0,1 s por letra |
| **Números** (15 DÍAS, 89 %, precios) | Contador que sube (13→14→15) y al final entra la unidad ("DÍAS", "LISTO") | ~0,5 s |
| **Listas** | Cada elemento entra cuando se nombra. El elemento activo se resalta (caja roja detrás o punto rojo relleno) y los anteriores quedan al 50 % | Sincronizado a la voz |

El texto **sigue a la voz**: cada frase aparece cuando empieza a decirse y se va cuando termina. No se quedan textos viejos en pantalla.

## 5. Efectos: cuáles y cuándo

| Efecto | Cuándo se usa | Cómo |
|---|---|---|
| **Texto detrás de la persona** | Solo en el **gancho** (primeros 2-8 s) y como mucho una vez más en un momento clave ("LA REALIDAD SUPERÓ LA EXPECTATIVA") | Recortar a la persona (segmentación) y componer: fondo, luego texto héroe, luego persona |
| **Corte con zoom (jump cut)** | En cada corte donde se quitó una pausa o un error, para que no se note el salto | Alternar el encuadre entre 100 % y 120-140 % (zoom de golpe, centrado en la cara) |
| **Zoom lento (push-in)** | Mientras dice una idea importante o un número | Del 100 % al 110-115 % en 1-2 s, lineal |
| **Inserto de producto o tarjeta** | Al nombrar un producto, un mapa o un calendario de aperturas | Fondo: desenfoque fuerte (sigma ~30) + oscurecer al 55 % en 0,2 s. Encima, el PNG del producto o la tarjeta, con la animación de entrada. Sale igual. |
| **Tarjeta de vidrio** (glassmorphism) | Listas ("ASÍ SE DISTRIBUYE EL NUEVO LOCAL"), créditos a proveedores, precio de un combo | Rectángulo con esquinas de 24 px, desenfoque del fondo detrás, relleno blanco al 12-18 %, borde blanco al 20 % de 1 px. Texto encima. |
| **Precio de combo** | Venta de combos | En una tarjeta de vidrio: fila de fotos de producto; "P.V.P NORMAL" con el precio viejo tachado en rojo; "TODO POR APENAS" con el precio nuevo grande (Anton); etiqueta roja "AHORRAS $X" |
| **B-roll de avance** | Al hablar de otro local o del progreso | Tomas de 1-2 s del espacio, con un porcentaje grande ("89 %") y una barra roja de progreso debajo |
| **Mapa** | Al hablar de ubicaciones | Fondo desenfocado y oscuro, líneas de calles blancas finas, ruta roja animada y pines blancos con nombre; el activo es un pin rojo |
| **Línea de tiempo** | "PRÓXIMAS APERTURAS" | Fondo desenfocado y oscuro, línea vertical con puntos rojos; cada local entra con su fecha y la fecha clave en Bebas |
| **Blanco y negro** | Inicio emotivo o broma | Ver la sección de color |
| **CTA** | Final y a veces a mitad del video | Píldoras: roja "SÍGUENOS @CUENTA" con icono de persona+ y blanca "COMENTA TU APOYO" con icono de comentario. También "ESCRIBE EN LOS COMENTARIOS" + palabra clave entre comillas. |

**No se usan:** transiciones entre clips (fundidos, deslizamientos, giros), stickers, emojis, filtros de color fuertes ni texto karaoke de colores. Los cortes son secos; solo cambia el zoom.

## 6. Cortes y ritmo

- **Tomas largas** con cortes internos para quitar pausas, muletillas y errores: un corte cada 2-5 s, cada uno tapado con un cambio de zoom.
- Pocos cambios de escena: 0-7 por video. Los insertos (productos, mapa, B-roll) duran 1,5-4 s.
- Quitar todos los silencios de más de ~0,3 s entre frases. Ritmo rápido, sin aire muerto.
- El gancho (primera frase y su título) arranca en el fotograma 0.

## 7. Audio

- **La voz manda.** Normalizar a -14 LUFS integrados, pico real -1 dB. Aplicar un poco de compresión y un pasa-altos a 80 Hz.
- **Música de fondo:** muy baja o ninguna, entre -26 y -30 dB por debajo de la voz. Que sea suave y sin letra. En la mayoría de las referencias apenas se nota; en la de charla sentado hay un fondo suave constante. La música de tendencia se pone después en TikTok si se quiere.
- No hay efectos de sonido marcados en los textos. No añadir "whoosh" ni "pop".

## 8. Lo que debe mandar el usuario para editar

1. El video o los clips en bruto (o varias tomas).
2. Las imágenes: PNG de productos (fondo transparente si es posible), logos, fotos.
3. Los datos exactos que aparecen en pantalla: nombres de productos, precios (normal y oferta), fechas, nombres de locales, @cuentas.
4. Opcional: el guion o las palabras clave que quiere destacar.

## 9. Herramientas (probadas)

- **Transcripción:** `faster-whisper` con el modelo `small`, `compute_type="int8"` y 4 hilos: 2:45 de audio en ~86 s.
  - Descargar el modelo con `HF_HUB_DISABLE_XET=1` (el entorno "ryson" permite huggingface.co y us.aws.cdn.hf.co).
  - Pasar el audio como numpy decodificado con ffmpeg (16 kHz mono): la versión de PyAV instalada falla con `metadata_errors`.
  - Usar `initial_prompt` con el glosario de abajo, porque confunde los nombres propios.
- **Recorte de la persona** (texto detrás): `rembg` con la sesión `u2net_human_seg`, solo la máscara: ~0,33 s por fotograma a 1080x1920. Úsalo solo en el gancho.
- **Gráficos:** Pillow (texto, sombras, tarjetas). **Montaje y render:** ffmpeg.
- El texto en pantalla **no es la transcripción literal**: es una versión resumida en palabras clave de lo que dice (dice "voy a salirme un poquito del personaje" y en pantalla va "HOY ME SALGO DEL / PERSONAJE"). Escríbelo a mano a partir de la transcripción.

### Glosario (nombres que aparecen en las referencias)
FITLAB, @FITLABEC, Cumbayá, Río Amazonas, Plaza Solanda, Los Chillos, San Rafael, Sur de Quito, Ocassio (@ocassio_studio), Zona InBody, Carnivor, Jetfuel, Golden Naturals, Nutrex, GAT Sport, Combo Definición. Añadir los nombres nuevos que vayan saliendo.

## 10. Flujo paso a paso (objetivo: 15-20 min con render)

1. **Revisar material** (1 min): ffprobe, orientación y FPS; hoja de contactos a 1 fps.
2. **Transcribir con marcas de tiempo por palabra** (2-3 min): faster-whisper, modelo `small`, idioma `es`.
3. **Montaje en bruto** (2 min): quitar silencios de más de 0,3 s, errores y tomas repetidas (quedarse con la última buena). Asignar los zooms alternos a cada corte.
4. **Plan de texto** (3 min): por cada frase, decidir kicker, palabra clave, héroe o etiqueta, y si va un inserto, lista, mapa o CTA. Gancho con texto detrás de la persona.
5. **Generar los gráficos** (2 min): PNG por elemento con Pillow y secuencias cortas de entrada y salida (8 fotogramas con desenfoque y escala).
6. **Componer y renderizar** (5-8 min): ffmpeg con color, zooms, overlays y audio normalizado; H.264 1080x1920 a 30 fps.
7. **Control** (1 min): hoja de contactos del resultado frente a las referencias (posición, tamaño y color de texto, que ningún texto tape la cara).
