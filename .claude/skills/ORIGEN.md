# Skills de terceros

Copias revisadas y fijadas a un commit. No se actualizan solas: para subir de versión, vuelve a revisar el contenido y cambia el commit aquí.

| Skill | Uso | Origen | Commit | Licencia |
| --- | --- | --- | --- | --- |
| `create-game-assets` | Ahora: estilo de arte común | [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | `2edd54a` | Apache 2.0 |
| `card-game` | Ahora: reglas y motor del juego de cartas | la misma | `2edd54a` | Apache 2.0 |
| `animated-svg`, `svg-audit`, `motion-scene` | Más adelante: emblemas animados | [Sagargupta16/svg-forge](https://github.com/Sagargupta16/svg-forge) | `ca916d5` | MIT |
| `generate-image` | Más adelante: imágenes con OpenAI o Gemini | [adamd9/skill-image-gen](https://github.com/adamd9/skill-image-gen) | `1002e03` | MIT |

## Cambios respecto al original

- `create-game-assets`: sin `agents/openai.yaml`, que solo sirve para otra herramienta.
- svg-forge: sin el subagente `svg-designer`. Las tres skills deben seguir juntas, porque se leen entre sí.
- `generate-image`: solo se activa si se pide con `/generate-image`, para que no sustituya a Figma. La clave se guarda en los secretos del entorno; el original la pedía en el chat y la escribía en el perfil de la terminal.
