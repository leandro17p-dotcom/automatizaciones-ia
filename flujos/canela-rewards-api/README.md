# Canela Rewards, API del programa de fidelización

**Estado:** operativo · **17 nodos**

![Flujo en n8n](../../img/rewards.png)

## El problema

El local no tenía base de datos de clientes ni una forma de conseguir que volvieran.

## Cómo funciona

Es el backend que usan las páginas del programa: la ruleta QR del mostrador, los cupones y la tarjeta de sellos.

1. **Dos webhooks** (GET y POST) reciben las peticiones de las páginas.
2. **Preparar:** valida y normaliza la petición.
3. **Enrutador por tipo de operación:**
   - **directo:** respuesta inmediata;
   - **rpc:** llama a funciones de Supabase (registrar giro de ruleta, validar cupón con PIN del empleado, sumar sellos…);
   - **wallet:** genera o actualiza la tarjeta en Google Wallet mediante Apps Script;
   - **datos:** consulta los datos del cliente y, si lo pide, se los envía por correo.

La lógica sensible, como el antifraude y el PIN del empleado, vive en el servidor y en la base de datos, no en el navegador.

## Tecnologías

n8n · Supabase (PostgreSQL, RPC y seguridad a nivel de fila) · Google Wallet · Google Apps Script · correo SMTP

## Para importarlo

Necesitas un proyecto de Supabase con las funciones del programa, una credencial SMTP y un despliegue de Apps Script para Wallet. Sustituye `https://TU-PROYECTO.supabase.co` y `{{APPS_SCRIPT_ID}}`.
