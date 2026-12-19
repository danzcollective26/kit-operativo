---
name: arrancar-proyecto
description: Arranca un proyecto, cuenta o cliente nuevo a partir del kit operativo. Usar cuando el usuario diga "arranca un proyecto nuevo", "configura esto para la empresa X", "replica mi configuración", "onboarding de cliente" o instale el kit por primera vez.
---

Objetivo: dejar el proyecto nuevo funcionando igual que el original, cambiando solo los datos variables, sin repetir decisiones ya tomadas.

## Pasos

0. **Perfil.** Pregunta a qué se dedica la persona y elige perfil: general, juego de cartas o moda (`references/perfil-moda.md`). Usa los conectores del perfil además del núcleo.
1. **Variables.** Pregunta en un solo mensaje las variables de `references/variables.md` que no conozcas. Si el usuario no sabe alguna, deja el valor por defecto indicado y sigue.
2. **Conectores.** Lista los conectores que tiene el usuario (herramienta de listar conectores si existe) y compáralos con `references/conectores.md`:
   - Marca cada uno como ✅ conectado, ⚠️ instalado pero sin conectar / caducado, ❌ falta.
   - Para cada ❌ o ⚠️ di para qué sirve en este kit y si es imprescindible o opcional.
   - Si el usuario no puede usarlo (otra plataforma, Apple, sin plan, empresa lo bloquea), ofrece la alternativa de la columna "Alternativa" y explica qué se pierde.
   - Si puedes, muestra la tarjeta para sugerir o reconectar conectores; si no, da el nombre exacto para buscarlo en Ajustes > Conectores.
3. **Pautas.** Rellena `references/pautas-plantilla.md` con las variables y entrega el texto final listo para pegar en las instrucciones del proyecto. No inventes pautas nuevas: solo sustituye variables.
4. **Decisiones heredadas.** Lee `references/decisiones-base.md` y aplícalas como ya decididas. No las vuelvas a plantear salvo que el usuario lo pida.
5. **Resumen final.** Entrega una tabla corta: qué quedó listo, qué falta y quién lo tiene que hacer.

## Reglas

- Nunca pidas contraseñas ni claves en el chat: cada conector se conecta desde su propia ventana de inicio de sesión.
- Los datos de un cliente no se copian a otro proyecto. Solo se copian estructura, pautas y decisiones genéricas.
