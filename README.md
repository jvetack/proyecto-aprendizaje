# Proyecto aprendizaje.

## Sistema de Reserva con lista de espera inteligente.

Plataforma web de gestion de turnos que automatiza tanto la prevencion de reservas duplicadas como la reasignacion inmediata de horarios cancelados.

1. **Bloqueo ante reservas simultaneas**: Cuando un cliente selecciona un horario disponible para pagar 
la seña o confirmar, el sistema bloquea temporalmente ese registro en la base de datos durante unos minutos. Si otra persona intenta tomar ese mismo turno un milisegundo despues, el sistema le avisa que está en proceso de reserva, evitando asi duplicados.
2. **Lista de espera dinámica**: Si un día está completo, los usuarios pueden anotarse en una lista de espera indicando que franja horaria les sirve (ej. "hoy entre las 17:00hs y las 20:00hs")
3. **Disparador automático ante cancelaciones**: Cuando alguien cancela un turno, el sistema no lo vuelve a publicar en la web inmediatamente. En su lugar, activa una tarea de segundo plano que busca al primer usuario compatible en la lista de espera y le envia un mensaje automático (por Whatsapp o Gmail) con un enlace único de aviso.
4. **Control de vencimientos (Timeouts)**: Un reloj interno vigila ese turno. Si el usuario acepta dentro de los 15 minutos, el turno queda confirmado a su nombre. Si no responde a tiempo, el sistema cancela su invitación automáticamente y le envía el enlace al segundo de la lista, repitiendo el ciclo hasta cubrir el hueco.