# Informe final

Verificación del proyecto **Sistema de Reserva de Citas en Salón** contra la lista final de la
guía (pág. 29).

## 1. Ejecución de behave

```
11 features passed, 0 failed, 0 skipped
59 scenarios passed, 0 failed, 0 skipped
303 steps passed, 0 failed, 0 skipped
```

- Primera ejecución, antes de escribir `src/`: todos los escenarios en rojo (`undefined` /
  `ModuleNotFoundError: No module named 'src.salon'`).
- Ejecución final: **todo en verde**.
- `reportes/reporte.html` generado con esta misma versión del código mediante
  `python tests/main.py`.

## 2. Prueba de la mentira con mutantes

Un mutante por cada fila de la matriz regla → escenario (pág. 11) y por cada guarda del código.
Para cada uno se cambió **una sola línea** de `src/` en una copia del proyecto, se ejecutó
`behave` y se deshizo el cambio.

**39 mutantes, 39 detectados, 0 sobrevivientes.**

| Cambio en el código | Escenario que lo detecta |
|---------------------|--------------------------|
| Intervalos cerrados: dos citas pegadas se cruzan | La hora pedida está ocupada y hay horas libres antes y después |
| La duracion es la del primer servicio, no la suma | Duración y fin según los servicios pedidos (fila 1.3) |
| La cita puede terminar despues del fin de la jornada | La cita nueva se revisa con las mismas reglas de la reserva (fila 1.3) |
| La cita puede empezar antes del inicio de la jornada | El especialista cuya jornada no cubre la hora no recibe la reasignación |
| Los feriados no cuentan como dias no laborables | El salón no reserva en un día que no atiende (fila 1.2) |
| El domingo cuenta como dia laborable | La cita nueva se revisa con las mismas reglas de la reserva (fila 1.2) |
| Cualquier especialista atiende cualquier area | El especialista que no atiende el área no recibe la reasignación |
| Cualquier especialista atiende en cualquier local | Una cita rechazada no se anula |
| Todo servicio existe en el catalogo | El catálogo no tiene el servicio que pide el cliente |
| La agenda no distingue las citas activas de las demas | La hora de una cita anulada queda libre |
| La ocupacion mira todas las citas de la agenda | La hora de una cita anulada queda libre |
| Rechazar sin marcar el estado RECHAZADA | Una cita rechazada no se anula |
| Desempate de alternativas en orden inverso | La hora pedida está ocupada y hay horas libres antes y después |
| Se proponen todas las horas libres, sin tope | La hora pedida está ocupada y hay horas libres antes y después |
| Se proponen alternativas aunque la hora pedida este libre | La hora pedida está libre |
| Se proponen horas que no caben antes del cierre | Las horas propuestas caben antes del fin de la jornada |
| El recordatorio se envia faltando 25 horas | Faltando más de 24 horas no hay recordatorio |
| El recordatorio se repite en cada revision | El recordatorio no se repite |
| Se recuerda una cita que ya empezo | Una cita que ya empezó no se recuerda |
| Se recuerda una cita anulada | Una cita anulada no se recuerda |
| Se anula una cita que no esta reservada | Una cita ya anulada no se anula otra vez |
| Anular sin marcar el estado ANULADA | El cliente anula su cita |
| La propia cita se bloquea a si misma al cambiarla | Un servicio más largo alarga la cita en la misma hora |
| El cambio no revisa las reglas de la reserva | La cita nueva se revisa con las mismas reglas de la reserva (fila 1.1) |
| El cambio rehace la visita sobre el primer especialista | Una visita con varios especialistas no se cambia |
| Se cambia una cita que no esta reservada | Una cita anulada no se cambia |
| La reasignacion no revisa al nuevo especialista | El especialista que ya tiene otra cita a esa hora no recibe la reasignación |
| Se reasigna una cita que no esta reservada | Una cita anulada no se reasigna |
| La reasignacion avisa pero no cambia el especialista | La cita pasa a un especialista libre que atiende el área |
| Las horas ocupadas suman las citas de cualquier dia | Las citas de otro día no ocupan horas de la jornada |
| Las citas anuladas suman horas ocupadas | Las citas anuladas no ocupan horas de la jornada |
| Un dia no laborable informa la jornada completa | Un día que el salón no atiende no tiene horas de jornada |
| La cita que empieza en el momento de la consulta va a futuras | Una cita que empieza en el momento de la consulta ya es una visita anterior |
| El historial incluye las citas anuladas | Una cita anulada no está en el historial |
| Se anota en una cita que no esta reservada | Una cita anulada no recibe observaciones |
| Un aviso de mas al confirmar la reserva | La hora que pide el cliente está libre |
| El aviso nombra solo al primer especialista | Cada especialista atiende su servicio uno tras otro |
| Todos los tramos empiezan a la misma hora | Una visita con varios especialistas no se cambia |
| Solo se revisa el primer tramo de la cita | Si un especialista no está libre no se reserva ningún tramo |

### Mutante equivalente descartado

Se probó además *«la cita rechazada entra igual en la agenda»* (añadir `self._agenda.agregar(cita)`
en la rama de rechazo de `Salon.pedir`). **Sobrevivió**, y no por falta de pruebas: la agenda filtra
siempre por `Cita.esta_activa()`, así que una cita en estado `RECHAZADA` no ocupa la hora aunque
esté en la lista. El cambio no altera ningún comportamiento observable: es un mutante equivalente.

La guarda real es `esta_activa()`, y sí está probada: quitarla (`return True`) o recorrer
`self._citas` en lugar de `citas_activas()` hace fallar *La hora de una cita anulada queda libre*.
Las dos mutaciones están en la tabla de arriba.

A raíz de esto se **borró** el escenario *«Una cita rechazada deja la hora libre para otra
reserva»* de `reservar_cita.feature`: ningún error distinto quedaría pasar sin él, y la guía
(pág. 14) manda borrar el escenario que no detecta un error propio. El estado `RECHAZADA` sigue
comprobado en *El especialista no trabaja en el local que pide el cliente* y en *Una cita rechazada
no se anula*.

## 3. Fallo encontrado al revisar los supuestos

Con todo en verde y los mutantes pasados, el repaso de la tabla de Supuestos destapó un fallo que
**ningún mutante podía encontrar, porque ningún escenario pisaba ese camino**.

S13 decía que el cambio «está definido solo para la visita de un especialista», como si el caso no
ocurriera. Ocurría: `Salon.cambiar` tomaba `obtener_especialistas()[0]` y reconstruía un solo
tramo, así que al cambiar una visita de dos especialistas el segundo tramo **desaparecía en
silencio**. El aviso «se movió» recorre los tramos nuevos, de modo que el especialista perdido ni
se enteraba y su hora quedaba libre sin que nadie lo supiera.

```
reserva: reservada | especialistas: ['Lena', 'Marco'] | 10:00 -> 12:00
cambio : cambiada
queda  : ['Lena'] | fin 14:30     <- Marco desaparecio
```

**Arreglo**: una guarda en `Salon.cambiar` que responde
`rechazada porque la visita tiene varios especialistas` (decisión de diseño D8), el escenario
*Una visita con varios especialistas no se cambia* en `cambiar_cita.feature`, y el mutante *«el
cambio rehace la visita sobre el primer especialista»*, que ese escenario detecta. S13 pasó de
«Ninguno» a tener escenario propio.

Lección para la lista de control: **un supuesto sin escenario no es solo documentación pendiente,
es código sin probar.** De los cuatro supuestos sin escenario, en uno se escondía un fallo.

## 4. Lista final antes de entregar

| Punto de la lista (pág. 29) | Estado |
|-----------------------------|--------|
| Visión: 6 partes, PARA a quien tiene el problema, un beneficio | ✔ El PARA son las cadenas de salones, no el cliente ni el especialista (que son usuarios objetivo) |
| Objetivos: fórmula completa, miden un resultado del negocio | ✔ Los 4 empiezan por *Reducir* y miden visitas, clientes u horas, no la ejecución de una función |
| Capacidades con actor, sin repetidas | ✔ 7 capacidades, cada una con actor y con la prueba «¿a mano?» respondida |
| Características con verbo, sin pantallas ni «y» | ✔ 11 características, verbo + objeto |
| Numeración 1 → 1.1 → 1.1.1 y nombres idénticos en todos lados | ✔ El nombre coincide en `Proyecto.md`, en `Característica:` y en el archivo |
| Supuestos, decisiones de diseño y matriz regla → escenario | ✔ 20 supuestos, 8 decisiones, 18 reglas en la matriz |
| Nada agregado que no pida la situación; nada copiado del ejemplo | ✔ Ninguna regla, cifra ni nombre del despacho de Almacenes Hogar aparece aquí |
| `.feature` desde el negocio, en español, `Quiero` con disparador | ✔ Todos con `# language: es` y un `cuando...` en el `Quiero` |
| Un `Cuando`, un problema; `Entonces`: lo que hace el sistema | ✔ El sujeto de cada `Entonces` es el sistema o la cita |
| Un término y una frase por concepto; estados como constantes | ✔ Siempre «cita», «especialista», «local», «servicio»; los 4 estados son constantes |
| El mínimo de escenarios: cada fila detecta un error distinto | ✔ Comprobado con los mutantes; un escenario redundante fue borrado (§2) |
| Datos genéricos salvo los que cambian el resultado | ✔ El nombre del producto, el precio y el teléfono no aparecen; sí las horas, los días y las duraciones |
| Filas que distinguen reglas parecidas; reglas «no» con valor distinto de 0 | ✔ Las filas 09:30 y 10:30 separan «se cruzan» de «se tocan»; 16:30 y 16:31 el borde del cierre |
| Sin `pass`, sin `in` ni `[-1]` en avisos, sin atributos escritos en steps | ✔ Los avisos se comparan con la lista completa (`previos + [aviso]`); ningún step escribe un `_atributo` |
| Sin código que nunca actúa; behave en verde | ✔ Cada `if` y cada guarda tiene su mutante detectado |
| Cada regla detectada por un mutante | ✔ 39/39 |
| `reportes/reporte.html` generado con la última versión | ✔ |

## 5. Lo que queda abierto

- Las 20 filas de **Supuestos** son preguntas reales para el cliente: el caso de estudio no da
  ninguna cifra, ningún texto de aviso ni ningún ejemplo resuelto. Si el cliente responde distinto,
  cambian los escenarios, no el diseño.
- **S9 es el supuesto más frágil**: el número de alternativas, el paso de 30 minutos, el desempate
  y el limitarse al mismo especialista y el mismo día son invención de este proyecto. El enunciado
  dice que el calendario muestra «las horas libres *y los especialistas disponibles*», así que la
  alternativa esperada podría ser otro especialista a la hora pedida, cosa que hoy no se propone.
- **S10 tiene un hueco**: reservar dentro de la ventana de 24 horas hace que el recordatorio salga
  justo después de la confirmación. Ningún escenario cubre ese caso.
- **S15 choca con el objetivo 2**: el sistema no registra la asistencia, así que no puede calcular
  el porcentaje de clientes que no llegan. Según la guía eso es correcto (el objetivo mide el
  negocio, no el sistema), pero la cifra tiene que salir de fuera.
- El proceso que llama a `revisar(momento)` (D1) está decidido pero no programado: ningún escenario
  lo pide todavía.
- La interfaz (el calendario y el mapa del caso de estudio) queda fuera (D3).
