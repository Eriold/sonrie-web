# Guía permanente — Sonríe Urrao

Trabaja y responde siempre en español. Lee `start.txt` como especificación fuente y `docs/REQUIREMENTS.md` como su copia de trabajo. Consulta `docs/PROGRESS.md` para conocer la siguiente tarea: la base Astro ya existe y su estado se verifica allí.

## Al iniciar una sesión

1. Lee este archivo, `docs/REQUIREMENTS.md`, `docs/PROGRESS.md`, `docs/DECISIONS.md` y `docs/MEDIA.md`.
2. Comprueba los archivos reales, el estado de Git y las herramientas disponibles. Si la documentación difiere del repositorio, registra la diferencia antes de actuar.
3. Atiende primero los issues o problemas que reporte el usuario; tienen prioridad sobre la siguiente tarea planificada. Después, toma la primera tarea `PENDING` sin dependencias, salvo que el usuario cambie la prioridad.
4. Consulta la referencia técnica enlazada en `docs/DECISIONS.md` antes de implementar el motor de recorrido. Comprueba permisos antes de reutilizar código o recursos.

## Reglas de implementación

- Stack previsto: Astro 7, TypeScript estricto, Tailwind CSS 4, GSAP/ScrollTrigger, Lenis, Sharp, Phosphor Icons, sitemap y pnpm. Sitio estático. Evita React salvo necesidad demostrada.
- Usa exclusivamente pnpm para instalar dependencias y ejecutar scripts del proyecto. En PowerShell invoca `pnpm.cmd` si la política de ejecución bloquea `pnpm.ps1`; en CMD puedes invocar `pnpm` directamente. No uses npm ni yarn como gestores del proyecto.
- Separa contenido, configuración de paradas, medios y lógica del scroll. El tiempo del video depende del scroll y debe ser reversible.
- Conserva los originales en `assets/`. No inventes datos del negocio, servicios, profesionales, horarios, contacto, credenciales, reseñas ni contenido clínico definitivo. Lo no confirmado queda marcado para validación y fuera de producción.
- No publiques ni despliegues sin autorización. Al empezar una fase nueva, haz un commit local de la fase anterior una vez verificada; no hagas pushes automáticos.
- Puedes actuar dentro de esta carpeta para este proyecto. Consulta primero al usuario antes de modificar el sistema operativo, trabajar fuera de esta carpeta o crear/cambiar recursos externos en GitHub.
- Mantén accesibles la navegación y el contenido comercial si fallan los videos o se reduce el movimiento.

## Al cerrar una tarea

1. Ejecuta las verificaciones propias de la tarea y anota resultados reales. No marques `COMPLETED` por intención.
2. Actualiza `docs/PROGRESS.md`; si procede, `docs/DECISIONS.md`, `docs/MEDIA.md`, `docs/REQUIREMENTS.md` y `docs/CHANGELOG.md`.
3. Informa qué cambió, qué se probó, qué falta y cuál es la siguiente tarea.

Estados: `PENDING`, `IN_PROGRESS`, `COMPLETED`, `BLOCKED`, `NEEDS_REVIEW`.

## Selección de agentes por tarea

El usuario autoriza (2026-10-31) seleccionar y utilizar agentes especializados por defecto cuando aporten valor dentro de la tarea solicitada, sin pedir confirmación nuevamente.
Roles configurados en `.codex/config.toml` y `.codex/agents/`: `recorrido` para scroll, videos, transiciones y rendimiento; `interfaz` para F7 y accesibilidad; `contenido_seo` para F8; `verificacion` para revisión independiente y F9–F10.
El principal coordina y anuncia los roles elegidos. Para consultas o ajustes pequeños puede trabajar solo. No activar todos automáticamente. Máximo tres subagentes simultáneos, respetando cualquier límite menor del entorno; no delegar recursivamente.
Asignar a cada agente objetivo, archivos exclusivos y criterios de aceptación. No permitir dos escritores simultáneos en un archivo. La revisión final espera a que terminen las ediciones. El coordinador integra, verifica y actualiza la documentación compartida; preserva los cambios previos del usuario.
Si la herramienta no admite roles nativos, leer el TOML del rol y transmitir sus instrucciones al subagente. Si no hay delegación, aplicar el rol directamente e informar de la limitación. Heredar modelo y permisos.
Para incidencias audiovisuales usar recorrido y después verificacion; para diseño comercial interfaz; incorporar contenido_seo cuando corresponda. Los agentes no hacen commits, pushes ni despliegues. La comprobación en dispositivos físicos y los datos comerciales requieren evidencia real.
