# Conectores del kit

Configuración de referencia (diciembre 2026). "Núcleo" = imprescindible para que el kit funcione; "Módulo" = solo si el proyecto lo necesita.

| Conector | Para qué | Tipo | Alternativa si no se puede |
|---|---|---|---|
| Notion | Pautas, decisiones, documentación, memoria del proyecto | Núcleo | Google Drive (Docs) o carpeta de proyecto en Claude |
| Google Drive | Archivos y documentos compartidos | Núcleo | OneDrive/SharePoint (Microsoft 365), Dropbox, iCloud (subir a mano) |
| Google Calendar | Agenda, reuniones | Núcleo | Outlook Calendar (Microsoft 365); iCloud no tiene conector: exportar .ics |
| Gmail | Correo, borradores | Núcleo | Outlook (Microsoft 365); Apple Mail no tiene conector |
| Linear | Tareas y seguimiento | Núcleo | Notion (base de datos de tareas), Asana, Jira |
| Context7 | Documentación técnica actualizada | Módulo (técnico) | Búsqueda web |
| Canva | Diseños, plantillas de marca | Módulo (diseño) | Figma, Picsart |
| Figma | Diseño de interfaces, diagramas | Módulo (diseño) | Canva |
| Picsart Media Studio | Vídeo y foto para redes | Módulo (contenido) | AI Producer by OpusClip, Canva |
| AI Producer by OpusClip | Edición de vídeo | Módulo (contenido) | Picsart |
| Metricool | Programar y medir redes sociales | Módulo (redes) | Windsor.ai |
| Windsor.ai | Analítica de redes | Módulo (redes) | Metricool |
| Shopify | Tienda online | Módulo (e-commerce) | AnythingMCP (WooCommerce, Etsy…) |
| AnythingMCP | Pasarela a 180+ apps de negocio (Odoo, Telegram, WooCommerce…) | Módulo (empresa) | Conector específico de cada app |
| Supabase | Base de datos y usuarios | Módulo (técnico) | — |
| Vercel | Publicar webs y apps | Módulo (técnico) | — |
| Sentry | Errores de apps en producción | Módulo (técnico) | — |
| Hugging Face | Modelos e IA de terceros | Módulo (técnico) | — |
| Viberate | Datos de la industria musical | Módulo (música) | — |

## Plugins recomendados (se instalan desde Personalizar > Plugins)

| Plugin | Para qué | Tipo |
|---|---|---|
| Notion (skills + MCP) | Flujos de trabajo en Notion | Núcleo |
| Marketing | Campañas, contenido, informes | Módulo (marketing) |
| Design | Críticas de diseño, UX, accesibilidad | Módulo (diseño) |
| Frontend design | Interfaces con estilo propio | Módulo (técnico) |
| Context7 | Documentación técnica | Módulo (técnico) |
| Playwright | Automatizar navegador y pruebas web | Módulo (técnico) |
| Security review | Revisión de seguridad del código | Módulo (técnico) |
| Remotion | Vídeo programático | Módulo (contenido) |
| Unity / Unreal | Desarrollo de videojuegos | Módulo (juegos) |

## Diferencias por plataforma

- **Apple (iPhone/Mac):** todos los conectores web funcionan igual desde la app de Claude. Lo que no existe es conector para apps nativas de Apple (Mail, Calendario, Notas, iCloud Drive). Usa las alternativas de la tabla.
- **Windows/Microsoft 365:** sustituye el bloque Google por el de Microsoft 365.
- **Plan gratuito:** muchos conectores y plugins requieren plan de pago. Avisar antes de seguir.
