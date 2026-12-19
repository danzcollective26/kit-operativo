# Kit operativo

Plantilla para replicar una configuración de Claude que ya funciona en otra cuenta, otro proyecto u otra empresa, sin empezar de cero.

## Qué hace

- **arrancar-proyecto**: cuando empiezas un proyecto o una cuenta nueva, Claude rellena las variables (empresa, sector, tono, herramientas), comprueba qué conectores tienes y cuáles faltan, te propone alternativas si alguno no te sirve (por ejemplo, si usas Apple en vez de Google) y te deja listas las instrucciones del proyecto para pegar.
- **registrar-decision**: cada decisión importante queda registrada con el mismo formato en un sitio común (Notion, Drive o un repositorio), para que todos los proyectos la hereden.
- **sincronizar-kit**: cuando una pauta o decisión sirve para todos los proyectos, Claude la pasa al kit común y sube la versión.

## Cómo usarlo

1. En claude.ai: Personalizar > Plugins > Añadir > Subir plugin, y elige el .zip.
2. Abre un chat o proyecto nuevo y di: "arranca un proyecto nuevo con el kit".
3. Conecta los conectores que Claude te indique, cada uno con tu propia cuenta.

## Datos

El plugin solo contiene instrucciones en texto. No incluye contraseñas, claves ni sesiones de conectores: cada persona conecta sus herramientas con su propia cuenta.
