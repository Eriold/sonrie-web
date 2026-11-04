# Pantalla verde: investigación y propuesta

Fecha: 2026-10-27. Estado: NEEDS_REVIEW. Pendiente de decisión del usuario.

## Alcance y evidencia

Revisión estática del código local. No se ha reproducido el incidente del amigo ni se conoce su navegador, dispositivo o versión publicada. No se atribuye todavía una causa definitiva. Los cambios pendientes de package.json y pnpm-lock.yaml proceden de la actualización anterior y no son parte de esta propuesta.

- ScrollWorld.astro deja fotos y videos con opacity: 0 por defecto. Solo el motor añade is-active. El fondo del stage y de world es #173b40 y existe un fallback verde. Si el arranque JavaScript falla, el fondo puede quedar expuesto durante un recorrido muy alto.
- El fallback aparece antes que los medios en el DOM; activateLayer asigna z-index: 1 al medio activo. El código revisado no demuestra que el fondo se coloque encima. Una ausencia de medios visibles puede producir una apariencia similar.
- motion.ts crea Lenis e invoca initWorld sin recuperación de excepciones. world.ts prepara imágenes mediante decode() y no reintenta las que fallan: quedan en preparingImages. Son puntos que conviene observar si el arranque o la decodificación fallan.
- updateVisual solo elige explícitamente el póster de respaldo en fase stop. En fase video, sin un video listo y sin capa anterior, conserva fallback. El manejador error llama a esa misma función. Además, los pósters del HTML se generan solo para segmentos con stopPhotoAsset, aunque media.ts dispone de cinco pósters.
- La fuente de video se selecciona por tamaño/puntero y orientación, sin selección por capacidad de códec. Esto merece investigación, pero no demuestra que el video haya causado el incidente. Un fotograma verde del decodificador y un fondo CSS verde requieren diagnósticos distintos.

## Propuesta para aprobar

1. Añadir una fotografía inicial visible desde el HTML, independiente del éxito de JavaScript. Activar el recorrido largo solo tras una inicialización correcta; mantener contenido comercial y enlace de salida accesibles si falla.
2. Preparar un póster para cada video y usarlo también durante la fase video cuando el medio falla o no está listo. Conservar la capa anterior hasta disponer de la siguiente. Añadir recuperación de carga de imágenes sin reintentos infinitos.
3. Añadir un modo de diagnóstico local activable por URL: errores de arranque, fase, capa visible, URL del medio, readyState, networkState y MediaError. Sin envío automático de datos. Ofrecer salida a versión estática.
4. Si se confirma fallo del códec, evaluar una fuente alternativa compatible preservando originales. Si la evidencia indica composición gráfica, probar cambios de apilamiento aislados; evitar cambiar z-index a ciegas.

## Validación propuesta antes de cerrar

- Reproducir con JavaScript deshabilitado, excepción de inicialización, imagen fallida, video fallido y entrada directa a un tramo de video.
- Verificar carga lenta, retroceso, cambio de orientación, movimiento reducido y ahorro de datos.
- Probar Chrome/Firefox y Safari real, además del dispositivo afectado. Registrar navegador, sistema, URL exacta y si desaparecen también los textos y controles. Comparar el color observado con el fondo CSS.
- Ejecutar pnpm check, pnpm test y pnpm build tras implementar, más pruebas de navegador para los fallos anteriores.

Aceptación: siempre hay una imagen o contenido estático legible y una salida al contenido; la causa del incidente original solo se da por confirmada con evidencia del equipo afectado o reproducción equivalente.

## Decisión pendiente

Se recomienda aprobar primero los puntos 1–3 como mejora de tolerancia a fallos y diagnóstico. El punto 4 depende de los resultados. Esta revisión solo agrega documentación; no modifica el comportamiento del sitio ni publica cambios.

## Hallazgo confirmado por captura (2026-10-28)

La captura `issue-google-another-computer.jpg` muestra «El recorrido visual está desactivado. Puedes continuar al contenido.» Esa rama se activa cuando `prefers-reduced-motion` o `navigator.connection.saveData` está activo. En modo estático, el CSS ocultaba todos los `stop-image`, incluido el póster inicial activo, mientras ocultaba los videos. Por eso quedaba visible el gradiente verde. La captura confirma el estado final; no permite confirmar la causa del parpadeo inicial.

Corrección aplicada: el modo estático conserva visible la imagen activa y oculta las demás. El HTML marca el primer póster activo, así puede mostrarse sin esperar el video.
