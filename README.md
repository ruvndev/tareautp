# Bot de WhatsApp para Vercel

Bot de demostración construido con WhatsApp Cloud API y Vercel Functions.

## Variables de entorno

- `VERIFY_TOKEN`: frase elegida por ti para validar el webhook.
- `WHATSAPP_TOKEN`: token temporal mostrado por Meta.
- `PHONE_NUMBER_ID`: identificador del número de prueba.
- `GRAPH_API_VERSION`: opcional; por defecto `v25.0`.

## Endpoints

- Salud: `/api`
- Webhook: `/api/webhook`
