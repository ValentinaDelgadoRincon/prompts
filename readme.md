# 👑✨Proyecto: Sistema de Gestión de Citas para Local de Belleza ✨👑

![Portada](./multimedia/PortadaIA.jpg)

## 1) Registrar Cliente

**Instrucción**: Registrar un cliente en específico.

**Contexto**: El sistema debe registrar un cliente con los datos obligatorios tales como: nombre completo, número de documento (o identificación), correo electrónico, teléfono, contraseña (y confirmar contraseña), fecha de nacimiento. Cada dato debe validar que un número sea un número positivo y no negativo o texto en el caso indicado, y que cada campo tenga una longitud mínima de 50 carácteres. Verificar duplicados, y validar formatos.

**Datos de entrada**: 

- nombre completo: Valentina Delgado Rincón
- número de documento: 1234567890
- correo electrónico: valen@gmail.com
- teléfono: 3004455210
- contraseña: ejemplo123
- confirmar contraseña: ejemplo123
- fecha de nacimiento: 14/03/2000

**Indicador de salida**:

Mostrar errores por campo (ej. "Documento ya registrado", "Correo inválido").

Si el correo ya existe pero no está verificado, permitir reenviar verificación.

Mensajes de registro exitoso.

---

## 2) Agendar Cita

**Instrucción**: Agendamiento de citas por cliente.

**Contexto**: El sistema debe permitir al cliente registrado elegir fecha, hora_inicio, y uno o varios servicios.
El sistema calcula hora_fin y verifica disponibilidad para esa franja.
El sistema debe comprobar que ningún otro registro use:
el mismo recurso (silla/estilista) en esa franja, o la misma hora exacta si la regla del negocio es “una sola cita por hora por cada trabajador”.


**Datos de entrada**: 

- fecha: 15/12/2025
- hora_inicio: 3:00pm
- servicios: maquillaje, pestañas, semis.

**Indicador de salida**:

Implementar comprobación de intervalo: una cita ocupa desde hora_inicio (inclusive) hasta hora_fin (exclusive). Cualquier superposición en una cita impide la reserva. Ejecutar la comprobación y la inserción en la base de datos dentro de una transacción.
Poner un índice único por recurso y franja horaria

---

## 3) Seleccionar servicios

**Instrucción**: Permitir al cliente elegir uno o varios servicios en una misma cita.

**Contexto**: El sistema debe mostrar una lista oficial de servicios del local de belleza.
Cada servicio contiene su nombre, duración estimada y precio.
El cliente puede seleccionar uno o varios servicios para recibirlos dentro de la misma hora o mismo bloque de cita.Permitir multiselección sin límite.
Validar que cada servicio exista y esté activo.
Verificar que el trabajador asignado esté disponible en la fecha y hora seleccionada.
Calcular la duración total sumando las duraciones de todos los servicios escogidos.
Calcular el precio total sumando los precios de cada servicio.


**Datos de entrada**: 

- Servicios seleccionados: uñas, cejas, depilación
- hora_inicio: 3:00pm
- fecha: 15/12/2025

**Indicador de salida**:

Mostrar duración total calculada y precio total calculado.
Indicar si algún servicio no está disponible.
Permitir continuar solo si todo está disponible para la fecha y hora seleccionada.

---

## 4) Validar disponibilidad de días

**Instrucción**: Mostrar únicamente los días en los que el local está habilitado para atender.

**Contexto**: El sistema debe contar con un calendario interno que distinga entre días hábiles, es decir, aquellos en los que el local está abierto al público, y días no hábiles, como cierres, festivos o jornadas de mantenimiento. Al momento en que el cliente seleccione una fecha, el sistema únicamente debe mostrar los días permitidos y nunca permitir que aparezcan como opción los días cerrados. Además, si el usuario intenta ingresar manualmente una fecha que no esté habilitada, el sistema debe rechazarla.


**Datos de entrada**: 

- fecha : 23/12/2025

**Indicador de salida**:
Mensaje “El local no atiende en esta fecha” y obligación de elegir un día permitido antes de continuar.

---

## 5) Cancelar o Reprogramar Cita

**Instrucción**: Permitir al cliente cancelar o modificar una cita previamente registrada.

**Contexto**: El sistema debe permitir que el cliente cambie la fecha, la hora o los servicios de una cita existente, siempre y cuando la nueva fecha y hora estén disponibles y las reglas del local lo permitan. También debe permitir la cancelación completa de la cita, siempre dentro de los plazos permitidos por el negocio. Al reprogramar, el sistema debe volver a verificar la disponibilidad, recalcular duración y precio de los servicios seleccionados y confirmar si el trabajador sigue disponible.


**Datos de entrada**: 

- nueva fecha: 18/12/2025
- nueva hora: 4:00 pm
- nuevos servicios: cejas, depilación

**Indicador de salida**:

Mensaje “La cita ha sido reprogramada correctamente” o mensajes específicos como “La nueva hora no está disponible” o “Uno de los servicios no está activo”.

---

## 6) Generar factura

**Instrucción**: Generar un comprobante para el cliente una vez la cita se haya confirmado.

**Contexto**: Cuando la reserva se realiza satisfactoriamente, el sistema debe generar un comprobante o factura digital que contenga los datos personales del cliente, la fecha y hora exacta de la cita, los servicios seleccionados, el precio individual de cada servicio, el precio total a pagar, el nombre del empleado que atenderá, la dirección del local y un número único de factura. Este comprobante debe ser visible y descargable desde la interfaz del cliente.


**Datos de entrada**: 

- nombre completo: Valentina Delgado Rincón
- número de documento: 1234567890
- teléfono: 3004455210
- Servicios seleccionados: uñas, cejas, depilación
- hora_inicio: 3:00pm
- fecha: 15/12/2025
- total calculado: 85.000
- empleada asignada: Deisy Sandoval
- dirección: Ciudadela del valle

**Indicador de salida**:

Facturar la cita, mostrar comprobante y permitir descarga. Mostrar mensaje “Cita agendada exitosamente. Su comprobante ha sido generado.”

---

## 7) Panel Admin

**Instrucción**: Permitir al personal autorizado administrar el sistema y su contenido.

**Contexto**: El sistema debe disponer de un panel exclusivo para empleados del local donde puedan gestionar servicios, precios, duraciones y todas las citas registradas. Desde esta área se puede modificar información de servicios, registrar nuevos trabajadores, gestionar disponibilidad del personal, consultar facturas generadas, verificar historial de clientes y marcar citas como completadas. El sistema debe impedir el acceso a este panel desde cuentas de clientes comunes.


**Datos de entrada**: 

- usuario administrador: admin@local.com
- permiso: modificar el precio del servicio “uñas acrílicas” a 45.000

**Indicador de salida**:

Mensaje “Precio actualizado correctamente” y registro de la acción en el historial administrativo. 

---

## 8) Notificaciones y recordatorios

**Instrucción**: Enviar al cliente avisos automáticos relacionados con sus citas.

**Contexto**: El sistema debe enviar notificaciones automáticas al cliente mediante correo electrónico. Estas notificaciones deben incluir confirmación de cita después del agendamiento, recordatorios previos a la fecha (por ejemplo, 24 horas antes), aviso de cambios en la reserva si el cliente o el local modifica algo, y notificación de cancelación en caso de que la cita se anule. El sistema debe garantizar que el mensaje se envíe únicamente al cliente correspondiente y que el contenido incluya la información esencial: fecha, hora, trabajador asignado y servicios. Si el correo del cliente es inválido o no está verificado, el sistema no debe enviar notificaciones.

**Datos de entrada**: 

- correo: valen@gmail.com
- fecha de cita: 15/12/2025
- hora: 3:00 pm
- estado de notificación: pendiente por enviar

**Indicador de salida**:

Mensaje “Notificación enviada correctamente” o mensaje “No se pudo enviar la notificación. Correo no verificado”.

---

## 9) Registrar trabajador

**Instrucción**: Administrar los datos de los trabajadores del local.

**Contexto**: El sistema debe permitir registrar, editar y desactivar trabajadores que trabajan en el local de belleza. Cada trabajador debe tener datos como nombre completo, documento, especialidades (uñas, maquillaje, pestañas, etc.), horario de trabajo, días disponibles y estado activo o inactivo. Estos datos se utilizan para asignar correctamente cada cita al trabajador adecuado. Solo el panel administrativo puede realizar cambios. Si un trabajador se desactiva, el sistema debe impedir asignarle nuevas citas y debe notificar al administrador si ese trabajador tenía citas futuras programadas.

**Datos de entrada**: 

- nombre del trabajdor: Deisy Sandoval
- especialidades: uñas, pestañas
- permiso: registrar nueva trabajadora

**Indicador de salida**:

Mostrar una vista con todas las citas pasadas del cliente. Si el cliente no tiene registros previos, mostrar “No se encontraron citas anteriores”.

---

## 10) Historial de citas del cliente

**Instrucción**: Mostrar al cliente su historial completo de citas anteriores.

**Contexto**: El sistema debe permitir que el cliente consulte todas las citas realizadas en el pasado, ya sean completadas, canceladas o no asistidas. Cada cita dentro del historial debe mostrar la fecha en la que fue atendida, los servicios que se realizaron, el total pagado, el trabajador que lo atendió y el estado final de la cita. El sistema debe permitir ordenar el historial por fecha o servicio y debe cargar únicamente el historial del cliente que inició sesión. No debe mostrarse información de otros usuarios bajo ninguna circunstancia.

**Datos de entrada**: 

- cliente: Valentina Delgado Rincón
- documento: 1234567890
- solicitud: ver historial completo

**Indicador de salida**:

Mostrar una vista con todas las citas pasadas del cliente. Si el cliente no tiene registros previos, mostrar “No se encontraron citas anteriores”.

---