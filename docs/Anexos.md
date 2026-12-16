# Anexos

Secciones que la guía pide en `docs/Proyecto.md` (pág. 10) y que se han sacado de ese documento
por petición expresa. Se conservan aquí para no perderlas: el inventario, la trazabilidad, los
supuestos, las decisiones de diseño y la matriz regla → escenario son puntos de la lista final de
la guía (pág. 29).

## Inventario del enunciado

Cada regla (R) numerada con el texto del enunciado. El enunciado **no da ningún mensaje al
cliente (N) ni ningún ejemplo resuelto (E)**: los textos de los avisos y todos los datos de los
escenarios los propone este proyecto y están en Supuestos (S14, S3).

| #   | Tipo  | Texto del enunciado |
|-----|-------|---------------------|
| R1  | Regla | Los salones ofrecen servicios que se diferencian por tipo, duración y área de especialidad |
| R2  | Regla | El salón emplea peluqueros, estilistas, artistas y otros especialistas |
| R3  | Regla | El cliente elige el local, la hora y el especialista |
| R4  | Regla | El cliente puede reservar varios especialistas a la vez |
| R5  | Regla | El calendario muestra las horas libres y los especialistas disponibles de varios locales |
| R6  | Regla | El cliente indica los servicios que quiere y la hora que prefiere; el sistema informa si esa hora está libre |
| R7  | Regla | Si la hora no está libre, el sistema ofrece alternativas |
| R8  | Regla | El cliente puede cambiar la hora y la duración de su cita |
| R9  | Regla | El cliente puede anular su cita |
| R10 | Regla | En cada reserva, anulación o cambio el sistema avisa automáticamente al personal y al cliente |
| R11 | Regla | Los avisos se mantienen sincronizados entre el cliente y el especialista |
| R12 | Regla | Los recordatorios ayudan a que el cliente llegue a tiempo y reducen las ausencias |
| R13 | Regla | El especialista puede anotar notas y comentarios en la cita |
| R14 | Regla | Los especialistas pueden reasignarse las tareas entre ellos |
| R15 | Regla | El administrador mantiene la lista de servicios y sus duraciones |
| R16 | Regla | El administrador programa los días laborables y los días festivos |
| R17 | Regla | El administrador genera informes y ve las horas trabajadas de los empleados |
| R18 | Regla | El personal lleva la relación con el cliente con el historial de citas, el registro de preferencias, el aviso de las citas futuras y los datos de contacto |

---

## Usuarios objetivo

- El cliente que reserva su visita.
- El especialista del salón (peluquero, estilista, artista).
- El administrador del negocio.

## Trazabilidad

| Objetivo | Capacidad (actor) | Característica y archivo |
|----------|-------------------|--------------------------|
| 1. Reducir las visitas reservadas en una hora en que el especialista no está libre a menos de 1 de cada 100 | 1.1 Reserva de la cita (cliente) | 1.1.1 Calcular el fin de la cita — `tests/Reserva_cita/Feature/calcular_fin_cita.feature`<br>1.1.2 Reservar la cita — `tests/Reserva_cita/Feature/reservar_cita.feature`<br>1.1.3 Reservar varios especialistas en una visita — `tests/Reserva_cita/Feature/reservar_varios_especialistas.feature` |
| | 1.2 Búsqueda de una hora libre (cliente) | 1.2.1 Proponer horas alternativas — `tests/Busqueda_hora_libre/Feature/proponer_alternativas.feature` |
| 2. Reducir los clientes que no llegan a su cita a menos del 5 % | 2.1 Seguimiento de la cita (cliente) | 2.1.1 Recordar la cita al cliente — `tests/Seguimiento_cita/Feature/recordar_cita.feature` |
| | 2.2 Cambio de la cita reservada (cliente) | 2.2.1 Cambiar la cita reservada — `tests/Cambio_cita/Feature/cambiar_cita.feature`<br>2.2.2 Anular la cita — `tests/Cambio_cita/Feature/anular_cita.feature` |
| 3. Reducir las horas de jornada sin visita asignada a menos del 20 % | 3.1 Reasignación del trabajo (especialista) | 3.1.1 Reasignar la cita a otro especialista — `tests/Reasignacion_trabajo/Feature/reasignar_cita.feature` |
| | 3.2 Control de la jornada ocupada (administrador) | 3.2.1 Informar las horas ocupadas del especialista — `tests/Control_jornada/Feature/informar_horas_ocupadas.feature` |
| 4. Reducir los clientes que no vuelven al salón a menos del 25 % | 4.1 Historial del cliente (especialista) | 4.1.1 Anotar la observación de la visita — `tests/Historial_cliente/Feature/anotar_observacion.feature`<br>4.1.2 Consultar el historial del cliente — `tests/Historial_cliente/Feature/consultar_historial.feature` |

## Supuestos

Todo lo que el enunciado no dice y este proyecto decidió, con el escenario que lo fija y la
pregunta para el cliente.

| #   | Supuesto | Escenario que lo fija | Pregunta para el cliente |
|-----|----------|-----------------------|--------------------------|
| S1  | Hoy la agenda se lleva por teléfono y a mano (la alternativa de la visión); el enunciado solo dice que las empresas "necesitan un sistema de reservas" | Ninguno | ¿Cómo se reservan hoy las visitas? |
| S2  | Las cuatro cifras de los objetivos | Ninguno | Confirmar las cifras |
| S3  | El catálogo: corte 30 min (área corte), color 90 min (color), peinado 45 min (peinado), barba 20 min (barba) | Duración y fin según los servicios pedidos | ¿Cuál es el catálogo real, con sus duraciones y sus áreas? |
| S4  | Los servicios de una visita se atienden uno tras otro, sin pausa entre ellos | Cada especialista atiende su servicio uno tras otro | ¿Puede haber una pausa entre dos servicios de la misma visita? |
| S5  | Cada especialista trabaja en un solo local | El especialista no trabaja en el local que pide el cliente | ¿Un especialista puede atender en más de un local? |
| S6  | La jornada del especialista es la misma todos los días que el salón atiende | La cita debe caber entera en la jornada del especialista | ¿La jornada cambia según el día? |
| S7  | El salón atiende de lunes a sábado; el domingo y los feriados suizos no atiende | El salón no reserva en un día que no atiende | ¿Qué días y qué feriados atiende cada local? |
| S8  | La cita debe caber entera dentro de la jornada: no continúa después del cierre ni empieza antes de la apertura | La cita debe caber entera en la jornada del especialista (filas 09:00, 08:30, 16:30 y 16:31) | Confirmar |
| S9  | Se proponen como máximo 3 alternativas, del mismo especialista y el mismo día, en pasos de 30 minutos; a igual distancia de la hora pedida gana la más temprana | La hora pedida está ocupada y hay horas libres antes y después | ¿Cuántas alternativas, y de qué especialistas y días? |
| S10 | El recordatorio sale 24 horas antes del inicio, una sola vez, al cliente y al especialista, cualquier día de la semana | A las 24 horas del inicio se recuerda la cita; El recordatorio no se repite | ¿Cuántos recordatorios, con cuánta antelación y en qué días? |
| S11 | El cliente cambia o anula sin plazo mínimo, mientras la cita siga reservada | Una cita anulada no se cambia; Una cita ya anulada no se anula otra vez | ¿Hay un plazo mínimo antes de la cita para cambiarla o anularla? |
| S12 | Al cambiar la cita el especialista se mantiene y la duración se vuelve a calcular con los servicios nuevos | Un servicio más largo alarga la cita en la misma hora | ¿El cliente puede cambiar también de especialista? |
| S13 | Una visita con varios especialistas no se cambia: el enunciado no dice qué debería pasar con los demás tramos, así que el sistema la rechaza en lugar de rehacerla sobre el primer especialista | Una visita con varios especialistas no se cambia | ¿Cómo se cambia una visita con varios especialistas: se mueven todos los tramos en bloque o se vuelve a elegir la visita entera? |
| S14 | El texto de los nueve avisos: el enunciado no da ninguno | Todos los escenarios que comprueban avisos | Aprobar los textos de los avisos |
| S15 | La cita no se marca como atendida; el historial separa anteriores de futuras comparando el inicio con el momento de la consulta, y una cita que empieza en ese momento ya es anterior | Una cita que empieza en el momento de la consulta ya es una visita anterior | ¿Se registra la asistencia del cliente? |
| S16 | Las horas ocupadas son la suma de las duraciones de las citas reservadas de ese día; las anuladas no cuentan y un día que el salón no atiende no tiene horas de jornada | Las citas anuladas no ocupan horas de la jornada; Un día que el salón no atiende no tiene horas de jornada | ¿La jornada incluye pausas o tiempo de limpieza entre visitas? |
| S17 | La observación no guarda quién la escribió | El especialista anota una observación en la cita | ¿Hace falta saber qué especialista escribió cada observación? |
| S18 | El contacto del cliente es un solo dato (el correo) | El historial separa las visitas anteriores de las citas futuras | ¿Qué datos de contacto se guardan? |
| S19 | Aceptar una reserva no reserva recursos del local (sillón, lavacabezas) | Ninguno | ¿Hay recursos del local que limiten las reservas? |
| S20 | Un servicio que no está en el catálogo no se puede reservar | El catálogo no tiene el servicio pedido | Confirmar |

## Decisiones de diseño

- **D1 — ¿Quién ejecuta las revisiones periódicas y cada cuánto?** Un proceso del sistema recorre
  cada hora las citas en estado `RESERVADA` y llama a `revisar(momento)` en cada una; la cita
  decide si envía el recordatorio y no lo repite. Ningún escenario pide ese proceso todavía, así
  que no se programa: queda escrito como decisión.
- **D2 — Configuración, no características.** El catálogo de servicios, los locales, los feriados
  y la jornada son datos que mantiene el administrador (R15, R16): viven en `src/catalogo.py`,
  `src/calendario.py` y `src/especialista.py`. Sus reglas se comprueban en los escenarios de
  *Reservar la cita* y *Calcular el fin de la cita*. El enunciado no describe ninguna regla propia
  de ese mantenimiento, así que no hay un `.feature` para él.
- **D3 — La interfaz queda fuera.** El calendario y el mapa que muestra el caso de estudio son la
  interfaz. Aquí se comprueba el dato que esa interfaz muestra (las horas libres y las horas
  ocupadas), no el dibujo.
- **D4 — Dónde vive cada acción.** La reserva, el cambio y la reasignación pasan por el salón
  (`Salon.pedir`, `Salon.cambiar`, `Salon.reasignar`) porque necesitan la agenda y los
  especialistas. La anulación y la observación viven en la cita (`Cita.anular`, `Cita.anotar`)
  porque no necesitan la agenda.
- **D5 — Estados como constantes.** `PENDIENTE`, `RECHAZADA`, `RESERVADA` y `ANULADA` son
  constantes en mayúscula en `src/cita.py`; los `.feature` usan los mismos valores.
- **D6 — Regla del equipo.** Una cita aceptada queda en `RESERVADA` y una rechazada en
  `RECHAZADA`. Los `Dado` que arman esos estados lo comprueban con `obtener_estado()`.
- **D7 — Un solo motivo de rechazo por estado.** Cambiar, anular, reasignar y anotar responden
  `rechazada porque la cita no está reservada` en cualquier estado que no sea `RESERVADA`, en
  lugar de un mensaje por estado: el enunciado no distingue esos casos.
- **D8 — Lo que no está definido se rechaza, no se adivina.** `Salon.cambiar` está definido para
  la visita de un especialista. Ante una visita con varios responde
  `rechazada porque la visita tiene varios especialistas` en lugar de rehacerla sobre el primero:
  un «no» explícito y probado es preferible a perder un tramo en silencio (S13).

## Matriz regla → escenario

| #   | Regla | Escenario | ¿Qué error detecta? |
|-----|-------|-----------|---------------------|
| R1  | Servicios con tipo, duración y área | Duración y fin según los servicios pedidos (3 filas); El especialista no atiende el área del servicio pedido | La duración es fija o es la del primer servicio; cualquier especialista atiende cualquier área |
| R2  | El salón emplea varios especialistas | La cita pasa a un especialista libre que atiende el área; Cada especialista atiende su servicio uno tras otro | Un solo especialista por local |
| R3  | El cliente elige local, hora y especialista | La hora que pide el cliente está libre; El especialista no trabaja en el local que pide el cliente | El local no se comprueba; cualquier especialista atiende en cualquier local |
| R4  | Varios especialistas en una visita | Cada especialista atiende su servicio uno tras otro | Todos los tramos empiezan a la misma hora; el aviso nombra solo al primero |
| R5  | El calendario muestra horas libres y especialistas disponibles | La hora pedida está ocupada y hay horas libres antes y después; Las citas reservadas del día suman las horas ocupadas | Se proponen horas que no caben antes del cierre; las horas libres no descuentan las citas |
| R6  | El sistema informa si la hora pedida está libre | La cita no puede cruzarse con otra del mismo especialista (filas 09:30, 09:59, 10:29, 10:30) | Intervalos cerrados: dos citas pegadas se cruzan; solo se compara la hora de inicio |
| R7  | Si la hora no está libre, se ofrecen alternativas | La hora pedida está ocupada y hay horas libres antes y después; La hora pedida está libre; Sin ninguna hora libre no se propone nada | Se proponen alternativas aunque la hora esté libre; desempate en orden inverso; no hay tope de alternativas |
| R8  | El cliente cambia la hora y la duración | El cliente mueve su cita a una hora libre; Un servicio más largo alarga la cita en la misma hora; La hora que deja la cita queda libre; La cita nueva se revisa con las mismas reglas de la reserva (3 filas); Una visita con varios especialistas no se cambia | El cambio no revisa las reglas; la propia cita se bloquea a sí misma; la hora anterior queda ocupada; el cambio rehace la visita sobre el primer especialista y pierde a los demás |
| R9  | El cliente anula su cita | El cliente anula su cita; La hora de una cita anulada queda libre; Una cita ya anulada no se anula otra vez | Anular sin marcar el estado; se anula dos veces; la hora anulada sigue ocupada |
| R10 | Avisos automáticos en reserva, cambio y anulación | La hora que pide el cliente está libre; El cliente mueve su cita a una hora libre; El cliente anula su cita; La cita pasa a un especialista libre que atiende el área | Un aviso de más o con otro texto; falta el aviso de uno de los dos destinatarios |
| R11 | Avisos sincronizados entre cliente y especialista | Los mismos cuatro escenarios de R10, que comprueban la lista completa de cada destinatario | Solo se avisa al cliente, o solo al especialista |
| R12 | Recordatorios para que el cliente llegue | A las 24 horas del inicio se recuerda la cita; Faltando más de 24 horas no hay recordatorio; El recordatorio no se repite; Una cita que ya empezó no se recuerda; Una cita anulada no se recuerda | Recordatorio con otra antelación, repetido, de una cita ya empezada o de una anulada |
| R13 | El especialista anota notas en la cita | El especialista anota una observación en la cita; Las observaciones se guardan en el orden en que se anotan; Una cita anulada no recibe observaciones | Las observaciones se pierden, se desordenan, o se anota en una cita anulada |
| R14 | Los especialistas se reasignan las tareas | La cita pasa a un especialista libre que atiende el área; La hora del especialista anterior queda libre; los cuatro escenarios de rechazo; Una cita anulada no se reasigna | La reasignación avisa pero no cambia el especialista; no revisa al nuevo (ocupado, área, local, jornada); reasigna una cita anulada |
| R15 | El administrador mantiene los servicios y sus duraciones | El catálogo no tiene el servicio pedido; El catálogo no tiene el servicio que pide el cliente; Duración y fin según los servicios pedidos | Todo servicio existe; el cambio no revisa el catálogo |
| R16 | El administrador programa días laborables y festivos | El salón no reserva en un día que no atiende (filas 2027-03-14 domingo y 2027-01-01 feriado); La cita nueva se revisa con las mismas reglas de la reserva (fila 2027-03-14) | Los feriados no cuentan; el domingo cuenta como laborable; el cambio no revisa el día |
| R17 | Informes de las horas trabajadas | Las citas reservadas del día suman las horas ocupadas; Las citas anuladas no ocupan horas de la jornada; Las citas de otro día no ocupan horas de la jornada; Un día que el salón no atiende no tiene horas de jornada | Se suman las citas anuladas o las de otro día; un día no laborable informa la jornada completa |
| R18 | Historial, preferencias, citas futuras y contacto | El historial separa las visitas anteriores de las citas futuras; Una cita que empieza en el momento de la consulta ya es una visita anterior; El historial muestra las observaciones de las visitas anteriores; Una cita anulada no está en el historial | Anteriores y futuras mal separadas en el borde; el historial incluye las anuladas; las observaciones no llegan al historial |

## Estructura del proyecto

```
Salon/
  docs/
    Proyecto.md                  visión, objetivos, capacidades, supuestos, matriz...
    Informe_final.md             verificación y prueba con mutantes
  src/
    calendario.py                días laborables y feriados
    catalogo.py                  servicios: duración y área de especialidad
    especialista.py              local, especialidades, jornada y horas de inicio
    agenda.py                    ocupación de los especialistas
    cita.py                      estados, avisos, anulación, observaciones y recordatorio
    salon.py                     reserva, cambio, reasignación, alternativas e informes
    informe.py                   informe de jornada e historial del cliente
  tests/
    Reserva_cita/Feature/        capacidad 1.1
    Busqueda_hora_libre/Feature/ capacidad 1.2
    Seguimiento_cita/Feature/    capacidad 2.1
    Cambio_cita/Feature/         capacidad 2.2
    Reasignacion_trabajo/Feature/capacidad 3.1
    Control_jornada/Feature/     capacidad 3.2
    Historial_cliente/Feature/   capacidad 4.1
    steps/cargar_steps.py        junta los steps de todas las carpetas
    pasos_comunes.py             pasos que usan varias capacidades
    reporte.py                   formateador del reporte HTML
    main.py                      ejecuta todo y genera el reporte
  reportes/reporte.html          se genera al ejecutar main.py
  .gitignore
  behave.ini
  requirements.txt
```

## Cómo ejecutar

| Para | Comando (desde la carpeta `Salon`) | Resultado |
|------|------------------------------------|-----------|
| Todo, con reporte | `python tests/main.py` | Consola + `reportes/reporte.html` |
| Todo, sin reporte | `behave` | Consola |
| Una capacidad | `behave tests/Control_jornada/Feature` | Consola |

