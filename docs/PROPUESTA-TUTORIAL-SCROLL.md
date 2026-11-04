# Propuesta: tutorial de scroll de bienvenida

Estado: NEEDS_REVIEW. Pendiente de decisión del usuario.

## Experiencia
Al inicio del recorrido aparece una tarjeta discreta con una mano animada y el mensaje «Desliza para recorrer Sonríe». En pantallas táctiles la mano imita un gesto vertical; en escritorio acompaña una indicación de scroll/rueda. Un botón «Saltar» enlaza a #despues-del-recorrido. La tarjeta también se descarta al detectar el primer desplazamiento intencional. El movimiento respeta prefers-reduced-motion.

## Frecuencia por navegador
Guardar un contador versionado, por ejemplo sonrie:scroll-tutorial:v1, en localStorage. Mostrar solo si el contador es menor que 3 y aumentarlo cuando el tutorial realmente se presenta. Al tercer inicio ya no aparece. Cerrar con «Saltar» puede contarse como presentación: el tutorial ya fue visto y así no insiste. El primer gesto de scroll también lo descarta. Si localStorage está bloqueado o falla, continuar sin interrumpir el recorrido; se puede mostrar en esa sesión, pero no prometer persistencia. Borrar los datos del sitio reinicia el contador. El contador pertenece al navegador y origen, no identifica a la persona ni se comparte entre dispositivos.

## Accesibilidad y compatibilidad
El tutorial no debe bloquear ni capturar el scroll. El botón será accesible por teclado y tendrá foco visible; el aviso será breve y no se anunciará repetidamente con aria-live. Con movimiento reducido se presenta mano/indicación estática. En PC y móvil se conserva el mismo texto y destino, con gestos visuales adaptados al tipo de entrada.

## Integración actual
ScrollWorld.astro ya tiene el destino #despues-del-recorrido y world.ts recibe el progreso de scroll en render(). La tarjeta podría vivir dentro del stage; se oculta en el primer progreso positivo o al pulsar «Saltar». Hay que decidir si aparece solo para movimiento normal o también en el modo estático por movimiento reducido/ahorro de datos. Propuesta: mostrar indicación estática también en modo estático si el contador lo permite.

## Criterios para implementar
- Mostrar en las primeras tres visitas que presentan efectivamente el tutorial y ocultarlo desde la cuarta.
- «Saltar», scroll táctil/rueda y teclado descartan el tutorial sin impedir la navegación.
- localStorage ausente, bloqueado o inválido no rompe el recorrido.
- PC, móvil y prefers-reduced-motion quedan cubiertos.
- Verificar con pnpm test, pnpm check y pnpm build, además de prueba manual/browser de límites 0, 2, 3, almacenamiento fallido y ambos tipos de entrada.

No modifica comportamiento hasta que el usuario apruebe la propuesta.

## Modo de conexión limitada

La preferencia del usuario es ofrecer una secuencia ligera de escenas, en lugar del scroll-world de video: una foto fija por escena, avatar revelado después y botón «Siguiente» para avanzar. El avatar aparece tras un instante breve o una acción explícita; evitar temporizadores largos para no hacer esperar. Incluir «Anterior» y «Saltar recorrido» para conservar control y permitir volver atrás.

El sitio hoy solo detecta navigator.connection.saveData, no mide de forma fiable toda conexión lenta. En ese caso cambia a un modo estático con textos, pero el CSS actual oculta las fotos y avatares. Por tanto, la propuesta requiere un modo nuevo de presentaciones fotográficas, no basta con el fallback existente. La detección puede usar saveData y effectiveType de Network Information cuando estén disponibles, con opción manual «Ver versión ligera»; los navegadores que no exponen esas señales mantienen el modo normal. No degradar por una detección dudosa sin ofrecer cambiar de modo.

Para este modo se deben cargar solo fotos necesarias y no asignar src a los videos. Debe integrarse con tutorial inicial y su contador de localStorage, mostrarlo como máximo tres veces, y no obligar a repetirlo al cambiar de escena. La secuencia estática debe respetar movimiento reducido y funcionar por teclado/tacto.
