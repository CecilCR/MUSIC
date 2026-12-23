# Lumen v16

Reproductor de música para tu biblioteca local, en un solo archivo HTML. No necesita instalación ni servidor, y no sube tus canciones a internet.

## Cómo usarlo

1. Abre `lumen-v16.html` en Microsoft Edge.
2. Carga música: **＋** (archivos sueltos), **carpeta** (biblioteca completa), **🔀** (mezclar una carpeta) o arrastra archivos y carpetas a la ventana.
3. Si aparece **Reabrir biblioteca**, púlsalo y concede el permiso de lectura.

## Funciones

- Lectura de título, artista, álbum y carátula en MP3, FLAC y M4A.
- Agrupación por carpeta. Con varias carpetas, pulsa un encabezado para mezclar solo esa (sin subcarpetas).
- Aleatorio sin repeticiones dentro de cada vuelta.
- Cola de reproducción (botón **＋** de cada canción o clic derecho).
- Búsqueda por título, artista, álbum o carpeta, y filtro de favoritos.
- Ecualizador de 3 bandas con preamp, presets y opción de apagarlo.
- Velocidad (0,75× a 2×), repetición y temporizador (15, 30 o 60 minutos).

## Atajos

| Tecla | Acción |
|---|---|
| Espacio | Reproducir o pausar |
| N / P | Siguiente / anterior |
| L | Me gusta |
| M | Silenciar |
| S / R | Aleatorio / repetir |
| / | Buscar |
| ↑ / ↓ | Volumen |
| ← / → (con la barra de progreso enfocada) | Retroceder o avanzar 5 s |

## Qué se guarda

En tu navegador se guardan los favoritos, el ecualizador, el volumen, el aleatorio, la canción y su posición, la cola y la carpeta elegida. La velocidad, la repetición y el temporizador no se guardan.

## Cambios respecto a la v15

- Etiquetas M4A legibles y soporte de ID3v2.2.
- Se detiene el salto sin fin cuando los archivos están dañados.
- Ya no se pierde el punto de escucha al cerrar sin cargar la biblioteca.
- La cola se conserva al reabrir una carpeta.
- Los atajos funcionan después de usar los controles deslizantes.
- El ecualizador se puede apagar; los presets Cálido y Brillante tienen menos riesgo de saturar.
- El aviso de cada canción ahora dice "Reproducir".
- La etiqueta de álbum ya no sustituye a la carpeta.

## Limitaciones conocidas

- Una canción puede perder el favorito o aparecer repetida si la cargas de formas distintas (carpeta, archivos o arrastre).
- No se leen las etiquetas OGG ni Opus.
- El botón ＋ de cada fila está anidado dentro de otro botón (accesibilidad).
- La cola guardada puede recortarse si primero añades solo algunos archivos.
- Los formatos que se reproducen dependen del navegador.
