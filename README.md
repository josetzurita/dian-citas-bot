# Monitor de citas DIAN (Devoluciones, videoatencion)

Copia de andrewportilla1/dian-citas-bot. Avisa por WhatsApp (CallMeBot) cuando hay cita.
Revisa cada 5 minutos, lunes a viernes de 6:00 am a 8:00 pm (hora Colombia).

Secretos: `CALLMEBOT_PHONE`, `CALLMEBOT_APIKEY`.

Pruebas: `gh workflow run monitor.yml -f modo=prueba_aviso` (WhatsApp) o `-f modo=prueba` (una consulta).

Agendar: https://agendamiento.dian.gov.co/
