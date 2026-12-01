# Requisitos

## Contexto
Negocio: Futbol 5.
Duración de un turno: 1 hora.

## Roles
- **Cliente**: Persona que reserva la cancha para su grupo. Puede ver turnos libres, reservar, cancelar y anotarse en la lista de espera.
- **Dueño**: Administra la cancha.

## Historias de usuario
1. Como cliente quiero ver los turnos libres de los proximos 7 dias para elegir cuando reservar.
2. Como cliente quiero reservar un turno para asegurar la cancha.
3. Como cliente quiero anotarme en la lista de espera indicando franja horaria, para conseguir un turno si alguien lo cancela.
4. Como cliente en espera quiero recibir un email con un link cuando se libera un turno en mi franja horaria para poder confirmarlo.
5. Como cliente quiero cancelar mi turno para liberarlo.

### HU-01 Vista de turnos libres (MVP)
Como cliente quiero ver los turnos libres de los proximos 7 dias para elegir cuando reservar.

Criterios de aceptación:
- - Dado que entro a la página de turnos, cuando la cargo, entonces me aparecen los dias con horarios disponibles.
- Dado los dias con turnos disponibles, cuando selecciono un dia, entonces aparecen los horarios disponibles.
- Dado un turno reservado, bloqueado u ofrecido a la lista de espera, cuando veo la grilla, entonces aparece como no disponible.
- Dado un turno cuyo horario ya empezó, cuando veo la grilla, entonces no aparece como disponible.
- Dado un día sin turnos libres, cuando lo veo, entonces se muestra la opción de anotarme en la lista de espera.

### HU-02 Reservar un turno (MVP)
Como cliente quiero reservar un turno disponible para asegurarme el horario.

Criterios de aceptación:
- Dado un turno disponible, cuando lo selecciono, entonces queda bloqueado para mí durante 5 minutos.
- Dado un turno bloqueado por mí, cuando confirmo dentro de los 5 minutos, entonces queda reservado a mi nombre.
- Dado un turno bloqueado por mí, cuando pasan 5 minutos sin confirmar, entonces vuelve a estar libre.
- Dado un turno bloqueado por otra persona, cuando intento seleccionarlo, entonces veo un aviso de que está en proceso de reserva.
- Dado que dos clientes seleccionan el mismo turno libre al mismo tiempo, cuando el sistema procesa ambos pedidos, entonces solo uno lo bloquea y el otro recibe el aviso.
- Dado que ya tengo un turno futuro reservado, cuando intento reservar otro, entonces el sistema no lo permite e indica el motivo.
- Dado un turno a más de 7 días, cuando intento reservarlo, entonces el sistema no lo permite.


### HU-03 Lista de espera (MVP)
Como cliente quiero anotarme en la lista de espera indicando franja horaria, para conseguir un turno si alguien lo cancela.

Criterios de aceptacion:
- Dado un día sin turnos libres en mi franja, cuando me anoto indicando inicio y fin, entonces quedo en la lista de espera al final de la fila.
- Dado un día con turnos libres en mi franja, cuando intento anotarme, entonces el sistema no lo permite y me sugiere reservar.
- Dada una franja con el fin antes del inicio (por ejemplo, de 22 a 19 hs), cuando intento anotarme, entonces el sistema la rechaza.
- Dado que ya estoy anotado ese día, cuando intento anotarme otra vez, entonces se rechaza.
- Dado que ya tengo un turno futuro reservado, cuando intento anotarme, entonces no se permite.
- Dado que estoy en la lista, cuando el día termina sin que me ofrezcan un turno, entonces salgo de la lista automáticamente.
 
### HU-04 Aviso de turno disponible via email (MVP)
Como cliente en espera quiero recibir un email con un link cuando se libera un turno en mi franja horaria para poder confirmarlo.

Criterios de aceptacion:
- Dado que se cancela un turno dentro de mi franja y soy el primero compatible de la lista, cuando se confirma la cancelación, entonces recibo un email con un link único y el turno queda ofrecido a mí.
- Dado un turno ofrecido a mí, cuando acepto dentro de los 15 minutos, entonces queda reservado a mi nombre y salgo de la lista de espera.
- Dado un turno ofrecido a mí, cuando lo rechazo, entonces se ofrece al siguiente compatible de la lista.
- Dado un turno ofrecido a mí, cuando pasan 15 minutos sin respuesta, entonces se ofrece al siguiente y yo [DECISIÓN: sigo en la lista, o salgo].
- Dado que nadie más en la lista es compatible, cuando el último rechaza o no responde, entonces el turno vuelve a estar libre para cualquiera.
- Dado un link de invitación vencido o ya usado, cuando lo abro, entonces veo un aviso de que la invitación no está vigente.

### HU-05 Cancelacion de turno (MVP)
Como cliente quiero cancelar mi turno para liberarlo.

Criterios de aceptacion:
-  Dado que tengo un turno reservado, cuando lo cancelo, entonces la reserva queda cancelada y el turno ya no aparece en mis reservas.
- Dado que cancelo un turno y hay clientes en la lista de espera con una franja compatible, cuando se confirma la cancelación, entonces se envía una invitación por email al primero de la lista.
- Dado que cancelo un turno y no hay nadie compatible en la lista de espera, cuando se confirma la cancelación, entonces el turno vuelve a estar libre para cualquiera.
- Dado un turno que ya empezó o ya pasó, cuando intento cancelarlo, entonces el sistema no lo permite.

## Casos borde
- Se cancela un turno y la lista de espera está vacía: el turno vuelve a publicarse.
- Un cliente puede cancelar su reserva en cualquier momento, sin penalidad.

## Requisitos no funcionales
- RNF-01 Consistencia: un turno nunca puede quedar reservado ni ofrecido a dos clientes a la vez, aunque los pedidos lleguen al mismo tiempo.
- RNF-02 Tiempos: los bloqueos (5 minutos) y las invitaciones (15 minutos) vencen con un margen máximo de 1 minuto.
- RNF-03 Notificaciones: el email de invitación se envía dentro del minuto siguiente a la cancelación.
- RNF-04 Seguridad: cada link de invitación es único, no se puede adivinar y sirve una sola vez. Un cliente solo puede ver y cancelar sus propias reservas.
- RNF-05 Zona horaria: todos los horarios se muestran y se calculan en hora de Argentina (UTC-3).
- RNF-06 Uso desde el celular: la página de turnos se puede usar cómodamente desde el navegador de un celular.

## Fuera del MVP
- Funcionalidades del dueño: definir el horario de apertura, bloquear horarios y ver el listado de reservas del día.
- Reglas de cancelación configurables por el dueño (anticipación mínima, pérdida de seña).
- Pago de la seña online.
- Avisos por WhatsApp.
- Recordatorio automático antes del partido.
- Varias canchas o varios complejos en el mismo sistema.
- Registro e inicio de sesión con cuenta. En el MVP, el cliente se identifica con nombre, email y teléfono.

## Estados de un turno
- **Libre:** Se puede reservar.
- **Reservado:** Confirmado a nombre de un cliente.
- **Ofrecido:** Se canceló y se le ofreció a alguiende la lista de espera. (Máximo 15 minutos)