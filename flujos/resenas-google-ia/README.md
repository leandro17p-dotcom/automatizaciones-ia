# Reseñas de Google con IA

**Estado:** operativo a diario en todos los locales de Dulce Canela · **67 nodos** · el flujo más grande del sistema

![Flujo en n8n](../../img/resenas.png)

## El problema

Responder las reseñas de varios locales quitaba horas, y muchas se quedaban sin contestar o se contestaban tarde y con un tono distinto en cada local.

## Cómo funciona

1. **Cada hora** recorre la lista de locales y descarga sus reseñas desde la API de Google Business Profile.
2. **Filtra** solo las reseñas nuevas, sin responder y de las últimas 24 horas, con control de duplicados.
3. **Separa por nota:**
   - **4 y 5 estrellas:** la IA redacta la respuesta y se publica de forma automática.
   - **1 a 3 estrellas:** la IA prepara un borrador que llega a Telegram con los botones *Aprobar*, *Regenerar* y *Rechazar*.
4. **Aprende del negocio:** antes de redactar, inyecta como ejemplos hasta 5 respuestas aprobadas antes, para mantener el tono de la marca.
5. **Tolerancia a fallos:** si Gemini falla, la respuesta la genera Claude como reserva.
6. **Publica** la respuesta aprobada en Google, avisa por Telegram y guarda la reseña como ejemplo de aprendizaje.
7. **Informe semanal (lunes 9:00):** correo en HTML con indicadores por local, evolución de 4 semanas, gráfico y análisis de temas con IA.
8. **Limpieza:** borra los mensajes de aprobación pendientes con más de 48 horas.

## Tecnologías

n8n · Gemini · Claude (reserva) · API de Google Business Profile · bot de Telegram con botones · QuickChart · correo SMTP

## Para importarlo

Necesitas credenciales de Google Business Profile (OAuth2), Telegram, Gemini y Anthropic. Sustituye los marcadores `{{...}}` por tus identificadores de cuenta, ubicaciones y chat de Telegram.
