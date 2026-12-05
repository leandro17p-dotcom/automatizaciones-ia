# Automatizaciones con IA en un negocio real

**Manuel Leandro Pereira Rodrigues** · Fundador de Dulce Canela · Consultor en IA y automatización (NelumIA) · Málaga

Este repositorio reúne flujos de n8n reales que funcionan a diario en Dulce Canela, una marca con locales en España y Panamá. No son demos: son exportaciones de mi servidor n8n en producción, limpias de claves y datos privados.

**Portafolio visual:** [claude.ai/artifact/HPbDWPZBLqaQDhKERpiPPT](https://claude.ai/artifact/HPbDWPZBLqaQDhKERpiPPT) · **LinkedIn:** [linkedin.com/in/leandro-pereira-ia](https://www.linkedin.com/in/leandro-pereira-ia)

## En cifras

| | |
|---|---|
| Flujos en n8n | 160+ (137 activos) |
| Ejecuciones en el periodo del panel | 1.813 |
| Ejecuciones con fallo | 0,3 % |
| Duración media | 4,66 s |

![Panel de ejecuciones de n8n](img/stats.png)

## Flujos incluidos

| Flujo | Qué hace | Nodos | Tecnologías |
|---|---|---|---|
| [Reseñas de Google con IA](flujos/resenas-google-ia) | Lee las reseñas nuevas de todos los locales, la IA redacta la respuesta y se publica tras aprobación en Telegram. Informe semanal con IA. | 67 | n8n, Gemini, Claude, Google Business Profile, Telegram |
| [DulceBot, agente de Meta Ads](flujos/dulcebot-meta-ads) | Agente conversacional en Telegram (texto o audio) con llamadas a herramientas: campañas, ventas, reseñas y propuestas de presupuesto con aprobación. | 50 | n8n, Gemini (function calling), API de Meta, WooCommerce, Google Sheets |
| [Canela Rewards, API](flujos/canela-rewards-api) | Backend del programa de fidelización: ruleta QR, cupones y tarjeta de sellos en Google Wallet. | 17 | n8n, Supabase, Google Wallet (Apps Script) |
| [Email marketing con IA](flujos/email-planificador-ia) | Cada mañana consulta el calendario, un agente diseña y otro redacta el correo, y se guarda la propuesta para aprobarla en Telegram. | 12 | n8n, Claude, Supabase, Telegram |

## Cómo trabajo

1. **Entiendo el problema** del negocio antes de tocar herramientas.
2. **Construyo y pruebo** primero en mi propia empresa, con apoyo de Claude Code.
3. **Pongo a una persona en el bucle:** nada sensible se publica ni se envía sin aprobación.
4. **Mido y mantengo:** alertas de errores, informes periódicos y ajustes cuando cambian las APIs.

## Cómo importar un flujo

1. En n8n: menú **Import from File** y elige el `workflow.json` de la carpeta.
2. Crea tus credenciales (Google, Telegram, Supabase, Anthropic, Gemini…) y asígnalas a los nodos.
3. Sustituye los marcadores `{{...}}` (por ejemplo `{{TELEGRAM_CHAT_ID}}` o `https://TU-PROYECTO.supabase.co`) por tus valores.

## Seguridad y privacidad

Las exportaciones no contienen credenciales, tokens, claves de API, identificadores de cuentas ni datos de clientes. Se han sustituido por marcadores y se han revisado antes de publicarlas.

## Contacto

Leandro17p@gmail.com · [LinkedIn](https://www.linkedin.com/in/leandro-pereira-ia)
