# Email marketing con IA: planificador y diseñador diario

**Estado:** operativo · **12 nodos** · forma parte de un sistema de unos 25 flujos de email marketing

![Flujo en n8n](../../img/email_mk.png)

## El problema

Mantener la comunicación con los clientes por correo sin dedicarle horas cada semana, y sin perder el control de lo que se envía.

## Cómo funciona

1. **Cada día a las 7:00** consulta en la base de datos qué toca enviar según el calendario de campañas.
2. **Agente diseñador (Claude):** propone el diseño del correo.
3. **Agente redactor (Claude):** escribe el texto con el tono de la marca.
4. **Monta el correo** en HTML y **guarda la propuesta** en Supabase.
5. **Telegram:** si hay planificación, envía la propuesta y **pide aprobación**. Si no, avisa de que no hay nada que enviar.

Nada se envía a los clientes sin aprobación humana.

## Tecnologías

n8n · Claude (API de Anthropic) · Supabase · bot de Telegram

## Para importarlo

Necesitas credenciales de Anthropic, Supabase y Telegram. Sustituye `https://TU-PROYECTO.supabase.co` y `{{TELEGRAM_CHAT_ID}}`.
