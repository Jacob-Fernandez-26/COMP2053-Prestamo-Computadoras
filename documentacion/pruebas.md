
# Registro de pruebas

## Información general

**Proyecto:** Opción B - Préstamo de computadoras
**Curso:** COMP2053 - Fullstack Development
**Responsable:** Jacob Fernandez Gochez
**Modalidad:** Proyecto individual
**Fecha de ejecución:** 6 y 7 de diciembre de 2026

## Entorno tecnológico

**Proyecto, motor y versión:**

- Proyecto: Préstamo de computadoras.
- Motor: MariaDB 10.11.20.
- Base de datos: fullstack_equipos.
- Puerto: 3307.
- Administrador de base de datos: HeidiSQL 12.21.0.7344.

**Python y dependencias:**

| Tecnología | Versión |
|---|---|
| Python | 3.13.9 |
| Flask | 3.1.2 |
| Flask-SQLAlchemy | 3.1.1 |
| SQLAlchemy | 2.0.44 |
| PyMySQL | 1.1.2 |
| python-dotenv | 1.2.1 |
| Pytest | 8.4.2 |
| Werkzeug | 3.1.9 |
| Jinja2 | 3.1.6 |
| Cryptography | 51.0.1 |
| pip | 25.2 |

**Fecha, navegador y tamaño de pantalla:**

- Fecha: 6 y 7 de diciembre de 2026.
- Sistema operativo: Windows.
- Navegador: Google Chrome.
- Resolución móvil: 360 x 800 píxeles.
- Resolución de escritorio: 1280 x 800 píxeles.
- Zoom de accesibilidad: 200 %.

**Responsable:** Jacob Fernandez Gochez.

## Matriz de pruebas

| ID | Datos o acciones | Esperado | Observado | Pasó o pendiente | Evidencia | Responsable |
|---|---|---|---|---|---|---|
| P1 - Instalación limpia | Ejecutar equipos.sql en una base nueva de MariaDB y verificar su estructura. | Exactamente tres tablas, dos personas iniciales, cuatro computadoras y ninguna reserva inicial. | Se crearon las tablas personas, recursos y reservas. Se verificó el catálogo de cuatro computadoras y la conexión con Flask. | Pasó | HeidiSQL, instalación SQL y consultas GET iniciales. | Jacob Fernandez Gochez |
| P2 - Alta y persistencia | Registrar a Estudiante Tres y crear una reserva para Laptop EQ004. Consultar nuevamente los registros. | La persona y la reserva permanecen almacenadas después de recargar la aplicación. | Se registró la persona y se creó la reserva #1. Los datos permanecieron disponibles en consultas posteriores. | Pasó | Registro de persona, creación de reserva y listado de reservas. | Jacob Fernandez Gochez |
| P3 - Correo duplicado | Intentar registrar una persona con el correo UNO@EXAMPLE.ORG, incluyendo espacios adicionales. | HTTP 409 y ninguna persona adicional registrada. | La aplicación reconoció el correo existente y rechazó el registro duplicado. La normalización también fue comprobada mediante Pytest. | Pasó | 58_Normalizacion_Correo_Duplicado.png | Jacob Fernandez Gochez |
| P4 - Recurso ocupado | Intentar reservar la misma computadora, fecha y hora con otra persona. | HTTP 409 y una sola reserva para ese bloque. | El servidor rechazó la solicitud por conflicto de recurso. La prueba automatizada también fue aprobada. | Pasó | PowerShell, conflicto de recurso y test_conflicto_recurso. | Jacob Fernandez Gochez |
| P5 - Persona ocupada | Intentar reservar otra computadora para la misma persona, fecha y hora. | HTTP 409. | La aplicación rechazó la solicitud e informó que la persona o el recurso ya tenía una reserva a esa hora. | Pasó | Mensaje de conflicto en la interfaz y test_conflicto_persona. | Jacob Fernandez Gochez |
| P6 - Hora y fecha | Enviar una reserva para el 8 de diciembre de 2026 a las 09:30. Probar fechas y horas inválidas mediante Pytest. | HTTP 400 y ninguna reserva insertada. | El servidor rechazó las 09:30 porque no corresponde a un bloque permitido. Las pruebas automatizadas de fechas y horas inválidas también fueron aprobadas. | Pasó | 56_Validacion_Horario_Invalido.png y resultados de Pytest. | Jacob Fernandez Gochez |
| P7 - Datos inválidos | Enviar una reserva con motivo vacío. Probar identificadores inexistentes y JSON malformado mediante Pytest. | HTTP 400 o 404, según el dato inválido. | El servidor rechazó el motivo vacío e indicó que debe contener entre 5 y 200 caracteres. Las pruebas automatizadas adicionales fueron aprobadas. | Pasó | 57_Validacion_Datos_Invalidos.png y resultados de Pytest. | Jacob Fernandez Gochez |
| P8 - Cancelación | Cancelar la reserva #4 y consultar nuevamente la disponibilidad y el resumen. | HTTP 204, eliminación de la reserva, liberación del horario y reducción del conteo. | El servidor devolvió HTTP 204. La reserva desapareció del listado y el horario volvió a estar disponible. | Pasó | 27_Cancelacion_Reserva_DELETE.png, 28_Horario_Liberado.png y 29_Peticion_DELETE_Flask.png | Jacob Fernandez Gochez |
| P9 - Resumen | Crear dos reservas y posteriormente cancelar una. Comparar los conteos y porcentajes. | Capacidad de 36 bloques. Dos reservas representan 5.6 % y una representa 2.8 %. | El resumen mostró los valores esperados antes y después de la cancelación. | Pasó | Capturas del resumen diario antes y después de cancelar. | Jacob Fernandez Gochez |
| P10 - Accesibilidad | Probar navegación con Tab, Shift + Tab y Enter, resolución de 360 y 1280 píxeles y zoom al 200 %. | Controles utilizables, foco visible, textos legibles y distribución adaptable. | Se verificó la navegación mediante teclado, la adaptación de los formularios y la conservación de la funcionalidad en las resoluciones y el zoom probados. | Pasó | Capturas 50A, 50B, 51, 52 y 53 de accesibilidad. | Jacob Fernandez Gochez |
| P11 - Dos solicitudes | Enviar dos solicitudes concurrentes mediante trabajos de PowerShell para Laptop EQ002, el 7 de diciembre de 2026 a las 14:00, utilizando personas diferentes. | Una respuesta HTTP 201, otra HTTP 409 y una sola fila almacenada. | La persona 1 recibió HTTP 201 y la persona 2 recibió HTTP 409. La consulta SQL confirmó exactamente una reserva para ese bloque. | Pasó | Captura de concurrencia en PowerShell y 55_Verificacion_SQL_Concurrencia.png | Jacob Fernandez Gochez |
| P12 - Pérdida de conexión | Completar el formulario, detener Flask e intentar enviar la reserva. Restablecer el servidor y repetir el envío. | Mensaje de error, conservación de los datos introducidos y recuperación del funcionamiento. | El formulario conservó los datos introducidos durante la pérdida de conexión. Después de restablecer Flask, fue posible completar la operación. | Pasó | 59_Conservacion_Datos_Sin_Conexion.png y 60_Recuperacion_Formulario.png | Jacob Fernandez Gochez |
| P13 - Texto como datos | Crear una reserva utilizando el motivo `<b>prueba</b>`. | Las etiquetas deben mostrarse literalmente sin interpretarse como HTML. | La reserva #10 mostró literalmente las etiquetas y su contenido. El uso de textContent evitó su interpretación como HTML en este caso. | Pasó | 47_Seguridad_HTML_Como_Texto.png | Jacob Fernandez Gochez |
| P14 - Recuperación | Después de recibir un conflicto HTTP 409, enviar una nueva reserva válida para otro horario. | HTTP 201 y sesión de base de datos utilizable después del rollback. | Se creó correctamente la reserva #6 para Laptop EQ004 a las 11:00. La prueba automatizada también confirmó la recuperación. | Pasó | Captura de recuperación en PowerShell y test_conflicto_recurso. | Jacob Fernandez Gochez |
| Prueba propia - Capacidad de cuatro computadoras | Agregar dos recursos a la base aislada de pruebas para completar cuatro. Verificar capacidad, porcentaje, filtro y cancelación. | Capacidad de 36 bloques, ocupación de 2.8 % con una reserva y 0 % después de cancelar. | La prueba test_capacidad_cuatro_computadoras fue aprobada y confirmó los resultados esperados. | Pasó | Resultados de la prueba personalizada y ejecución completa de Pytest. | Jacob Fernandez Gochez |

## Pruebas automatizadas

Las pruebas automatizadas se ejecutaron desde la carpeta codigo utilizando el entorno virtual de Python.

Comando utilizado:

```powershell
.venv\Scripts\python.exe -m pytest -v
```

### Resultados

| Concepto | Resultado |
|---|---:|
| Pruebas originales | 23 |
| Pruebas personalizadas | 1 |
| Total de pruebas ejecutadas | 24 |
| Pruebas aprobadas | 24 |
| Pruebas fallidas | 0 |
| Porcentaje de aprobación | 100 % |
| Tiempo de ejecución final | 1.16 segundos |

Resultado de la terminal:

```text
24 passed in 1.16s
```

Las pruebas automatizadas utilizaron SQLite en memoria y un reloj fijo para obtener resultados independientes de la fecha de ejecución. Estas pruebas no modificaron la base de datos principal de MariaDB.

También se realizaron pruebas manuales de integración utilizando Flask, MariaDB, Google Chrome, PowerShell y HeidiSQL para comprobar el funcionamiento de la aplicación en su entorno real.

Los casos adicionales de fechas inválidas, identificadores inexistentes y JSON malformado se verificaron mediante las pruebas automatizadas.

## Prueba personalizada

**Nombre:** test_capacidad_cuatro_computadoras.

**Archivo:** codigo/tests/test_app.py.

**Objetivo:**

Verificar que la incorporación de una cuarta computadora actualiza correctamente la capacidad diaria, el porcentaje de ocupación y el filtro de reservas.

**Procedimiento:**

1. Agregar dos recursos adicionales a los dos recursos iniciales de la base aislada de pruebas.
2. Verificar que existen cuatro computadoras.
3. Comprobar que la capacidad diaria es de 36 bloques.
4. Crear una reserva para la cuarta computadora.
5. Verificar que el resumen muestra una reserva y una ocupación de 2.8 %.
6. Filtrar las reservas por la cuarta computadora.
7. Comprobar que otra computadora no presenta reservas.
8. Cancelar la reserva.
9. Verificar que el resumen vuelve a mostrar cero reservas y conserva la capacidad de 36 bloques.

**Resultado:** Prueba aprobada.

La prueba personalizada permite comprobar que la modificación del catálogo de recursos no afecta negativamente el funcionamiento del sistema.

## Verificación del procesamiento de datos

Cada computadora dispone de nueve bloques diarios de 60 minutos, con horas de inicio desde las 08:00 hasta las 16:00.

La capacidad diaria se calcula mediante la siguiente fórmula:

Capacidad diaria = cantidad de computadoras x bloques diarios.

Capacidad diaria = 4 x 9 = 36 bloques.

El porcentaje de ocupación se calcula de la siguiente manera:

Porcentaje de ocupación = (reservas registradas / capacidad diaria) x 100.

| Escenario | Reservas | Capacidad | Ocupación |
|---|---:|---:|---:|
| Estado inicial | 0 | 36 | 0 % |
| Primera reserva | 1 | 36 | 2.8 % |
| Segunda reserva | 2 | 36 | 5.6 % |
| Después de cancelar una reserva | 1 | 36 | 2.8 % |
| Durante las pruebas posteriores | 4 | 36 | 11.1 % |

Los resultados observados en la aplicación coincidieron con los cálculos manuales.

El resumen constituye un procesamiento de datos porque agrupa los registros por recurso, calcula la cantidad total de reservas y determina el porcentaje de ocupación diaria.

## Verificación del filtro de computadoras

Se incorporó un selector que permite consultar las reservas de una computadora específica sin modificar el resumen diario.

Durante la prueba se utilizaron las siguientes opciones:

| Filtro | Resultado observado |
|---|---|
| Todos | Se mostraron las reservas de la fecha seleccionada. |
| Laptop EQ004 - Linux | Se mostró la reserva correspondiente a esta computadora. |
| Laptop EQ001 - Windows | Se presentó un mensaje indicando que no existían reservas para la computadora seleccionada. |

El resumen diario mantuvo la capacidad de 36 bloques y el conteo general de reservas al cambiar el filtro.

Esto confirma que el filtro afecta únicamente el listado de reservas y no altera los cálculos generales del sistema.

## Verificación SQL de concurrencia

Después de ejecutar dos solicitudes concurrentes para el mismo recurso y horario, se realizó la siguiente consulta en MariaDB:

```sql
SELECT COUNT(*) AS total_reservas
FROM reservas
WHERE recurso_id = 2
AND inicio = '2026-12-07 14:00:00';
```

Resultado obtenido:

| total_reservas |
|---:|
| 1 |

La primera solicitud recibió HTTP 201 y la segunda recibió HTTP 409.

El resultado demuestra que las restricciones de unicidad de la base de datos impidieron almacenar dos reservas para la misma computadora y horario durante la prueba.

## Defecto encontrado

**Descripción:**

Durante la implementación del filtro de computadoras, la aplicación presentó un error de JavaScript que impedía cargar correctamente los datos iniciales.

Mensaje observado:

```text
Cannot read properties of null (reading 'value')
```

**Cómo reproducirlo:**

Abrir la aplicación durante la implementación inicial del filtro y ejecutar la función listar() antes de que el elemento filtro-recurso estuviera disponible en el documento HTML cargado.

**Archivo o capa implicada:**

- codigo/templates/index.html.
- codigo/static/app.js.
- Capa de presentación e integración AJAX.

**Corrección:**

Se verificó que el elemento select del filtro tuviera el identificador filtro-recurso y que estuviera disponible en el HTML servido por Flask.

Se comprobó la correspondencia entre el identificador utilizado en JavaScript y el elemento HTML. Posteriormente, se volvió a cargar la aplicación con los cambios realizados.

También se utilizaron parámetros independientes para las solicitudes del listado de reservas y del resumen diario.

**Prueba repetida y resultado:**

Después de verificar los cambios, la aplicación cargó correctamente las personas, las computadoras y las reservas.

Se comprobó el funcionamiento del filtro utilizando una computadora con reservas y otra sin reservas. El resumen diario permaneció sin cambios.

Finalmente, se revisó la consola de Chrome y no se observaron errores activos.

**Estado:** Resuelto.

## Instalación por otro integrante

**Quién la hizo:**

Jacob Fernandez Gochez realizó la instalación y configuración inicial del proyecto de manera individual.

**Base nueva utilizada:**

fullstack_equipos, creada mediante el archivo codigo/sql/equipos.sql en MariaDB 10.11.20.

**Pasos del README que debieron corregirse:**

Durante la instalación inicial fue necesario utilizar MariaDB 10.11.20 en lugar de la versión anterior incluida en XAMPP.

Se configuró el puerto 3307 para evitar conflictos con el servicio existente en el puerto 3306.

También fue necesario verificar las credenciales del usuario de la aplicación y la configuración del archivo .env para establecer correctamente la conexión con MariaDB.

Estos ajustes deben quedar reflejados en las instrucciones de instalación del proyecto.

**Resultado del recorrido completo:**

La instalación inicial permitió ejecutar Flask, establecer la conexión con MariaDB, registrar personas, consultar disponibilidad, crear reservas, detectar conflictos, cancelar reservas y generar el resumen diario.

**Limitación:**

El proyecto fue desarrollado individualmente. No se realizó una instalación independiente por otra persona que no hubiera participado en la configuración inicial. Esta comprobación permanece pendiente.

## Verificación de instalación desde una copia nueva

Fecha: 7 de diciembre de 2026.

Se realizó una clonación nueva del repositorio de GitHub
para comprobar la reproducibilidad del proyecto.

- Rama: main.
- Commit evaluado: 8c92d12.
- Entorno virtual creado desde cero.
- Motor de base de datos: MariaDB 10.11.20.
- Puerto de MariaDB: 3307.
- Base de datos independiente: fullstack_equipos_prueba.
- Puerto del servidor Flask: 5001.
- Endpoints GET: funcionamiento confirmado.
- Pruebas automatizadas: 24 de 24 aprobadas.
- Tiempo de ejecución: 1.49 segundos.
- Verificación de dependencias: sin conflictos.
- Estado del repositorio Git: limpio.

Durante la configuración inicial se presentó un error
1045 de autenticación con MariaDB. El inconveniente
se resolvió corrigiendo la configuración de las
credenciales del usuario de prueba.

La instalación fue realizada por el autor del proyecto
desde una copia nueva, sin reutilizar el entorno virtual
ni la base de datos del proyecto original.

Resultado: instalación y pruebas automatizadas exitosas.

## Conclusión de las pruebas

Las pruebas realizadas permitieron comprobar el funcionamiento de las diferentes capas de la aplicación de préstamo de computadoras. Se verificó la integración entre la interfaz web, JavaScript, la API REST, Flask, SQLAlchemy y MariaDB.

Las 24 pruebas automatizadas fueron aprobadas sin errores. Las pruebas manuales permitieron comprobar la persistencia de los datos, las restricciones de unicidad, la recuperación después de conflictos, la concurrencia y el procesamiento del resumen diario.

También se verificaron las personalizaciones del proyecto, incluyendo la cuarta computadora, el filtro independiente de reservas y las mejoras visuales de la interfaz.

Las pruebas de accesibilidad confirmaron que la aplicación puede utilizarse mediante el teclado y adaptarse a diferentes tamaños de pantalla y niveles de zoom.

Los resultados obtenidos demuestran que el prototipo cumple con las funcionalidades principales comprobadas durante el desarrollo. La instalación independiente por otra persona permanece pendiente y se reconoce como una limitación de la verificación realizada.
