---
name: sincronizar-kit
description: Pasa al kit común las pautas, decisiones o conectores nuevos que sirven para todos los proyectos, y prepara una nueva versión del plugin. Usar cuando el usuario diga "esto para todos los proyectos", "actualiza el kit", "sube versión del kit" o "comparte esto con X".
---

1. Reúne lo nuevo con alcance "kit" (decisiones, pautas, conectores) desde el registro del proyecto.
2. Quita cualquier dato de cliente: nombres, correos, importes, enlaces privados. Sustitúyelos por variables {{...}}.
3. Propón los cambios a los archivos del kit (`decisiones-base.md`, `pautas-plantilla.md`, `conectores.md`) y súbelo al repositorio o carpeta común del kit.
4. Sube `version` en `.claude-plugin/plugin.json` (0.1.0 → 0.2.0 para añadidos; → 0.1.1 para correcciones).
5. Indica cómo distribuirlo: si el kit está en un repositorio Git como marketplace, los demás se actualizan desde allí; si no, genera el .zip y que lo vuelvan a subir en Personalizar > Plugins.
