# DulceBot, agente de IA para Meta Ads

**Estado:** operativo · **50 nodos**

![Flujo en n8n](../../img/dulcebot.png)

## El problema

Revisar cada día las campañas, las ventas y las reseñas de varios locales, y decidir qué pausar o escalar, exigía abrir muchas herramientas distintas.

## Cómo funciona

1. **Entrada por Telegram**, por texto o por audio. Los audios se transcriben con Gemini.
2. **Control de acceso:** solo responde a los usuarios autorizados de una lista blanca.
3. **Agente con llamadas a herramientas** (function calling). El modelo decide qué herramienta usar:
   - panel de indicadores, indicadores por local y tendencia de 4 semanas;
   - reseñas recientes de Google y premios canjeados;
   - campañas activas de Meta Ads;
   - ventas y productos de la tienda online (WooCommerce);
   - recordatorios y aprendizajes guardados como memoria;
   - **proponer subir o bajar presupuesto**, que siempre pide aprobación antes de tocar nada.
4. **Conversación de varios pasos:** hasta 4 iteraciones de herramienta y respuesta.
5. **Filtro antialucinaciones** antes de responder: las cifras tienen que salir de los datos consultados.
6. **Memoria:** guarda la conversación del usuario y del asistente.

## Tecnologías

n8n · Gemini (function calling y transcripción) · API de Meta (Graph) · API de WooCommerce · Google Sheets · bot de Telegram

## Para importarlo

Necesitas credenciales de Telegram, Gemini, Meta y Google Sheets. Sustituye los marcadores `{{...}}` (cuenta publicitaria, hojas de cálculo y chat de Telegram).
