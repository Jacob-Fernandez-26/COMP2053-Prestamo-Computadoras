
# Bitácora individual del proyecto

## 1. Información general

- Proyecto elegido: Opción B - Préstamo de computadoras.
- Curso: COMP2053 - Integrat Web Dev.
- Institución: Universidad Interamericana de Puerto Rico,
  Recinto de Arecibo.
- Integrante A: Jacob Fernandez Gochez.
- Modalidad: Individual.
- Fecha de entrega: 10 de diciembre de 2026.

## 2. Acuerdos de comunicación y revisión

Debido a que el proyecto se desarrolla individualmente,
el estudiante asume la responsabilidad de la planificación,
implementación, revisión, ejecución de pruebas y preparación
de la documentación.

Se establecieron los siguientes acuerdos de trabajo:

- Seguir las etapas establecidas en la guía del profesor.
- Verificar el funcionamiento de cada componente antes
  de continuar con la siguiente etapa.
- Documentar los errores encontrados y sus soluciones.
- Recopilar capturas de pantalla como evidencia.
- Utilizar Git y GitHub para el control de versiones.
- Proteger las credenciales de la base de datos.
- Utilizar exclusivamente datos ficticios.
- Realizar pruebas automatizadas y manuales.
- Revisar los archivos antes de publicar la entrega.

## 3. Distribución de tareas

Todas las tareas fueron asignadas al integrante A.
La revisión corresponde a una autorrevisión debido a
la modalidad individual del proyecto.

| Tarea | Responsable | Revisor | Esfuerzo previsto | Evidencia o archivo | Estado |
|---|---|---|---|---|---|
| T1 - Selección y planificación del proyecto | A | Autorrevisión | 3 | Guía del proyecto | Completado |
| T2 - Preparación del entorno y repositorio | A | Autorrevisión | 3 | VS Code, Git y GitHub | Completado |
| T3 - Instalación y configuración de MariaDB | A | Autorrevisión | 3 | HeidiSQL y evidencias | Completado |
| T4 - Modelo relacional y cuarto recurso | A | Autorrevisión | 3 | equipos.sql | Completado |
| T5 - Configuración del Backend | A | Autorrevisión | 3 | app.py, models.py y configuración local | Completado |
| T6 - Verificación de la API REST | A | Autorrevisión | 3 | PowerShell y evidencias HTTP | Completado |
| T7 - Adaptación del Frontend y AJAX | A | Autorrevisión | 3 | index.html y app.js | Completado |
| T8 - Filtro y personalización UX/UI | A | Autorrevisión | 3 | app.js y styles.css | Completado |
| T9 - Procesamiento y resumen diario | A | Autorrevisión | 3 | API e interfaz | Completado |
| T10 - Pruebas automatizadas y manuales | A | Autorrevisión | 3 | test_app.py y pruebas.md | Completado |
| T11 - Documentación técnica | A | Autorrevisión | 3 | README.md, diagrama y bitácora | Completado |
| T12 - Presentación y entrega final | A | Autorrevisión | 3 | GitHub, presentación, video y ZIP | Pendiente |

El esfuerzo previsto conserva el valor establecido
en la plantilla original del profesor. No representa
una medición de horas reales de trabajo.

## 4. Cierre de cada encuentro

El registro se organiza según las etapas de desarrollo
del proyecto. No se asignan fechas u horas específicas
a las actividades cuya fecha exacta no fue registrada.

### Encuentro 1 - Preparación del entorno

**Etapa:** 1.

**Actividades realizadas:**

- Lectura de las instrucciones del proyecto.
- Selección de la opción B: Préstamo de computadoras.
- Selección de la modalidad individual.
- Preparación de la carpeta de trabajo.
- Apertura del proyecto en Visual Studio Code.
- Verificación de las herramientas de desarrollo.
- Creación del entorno virtual de Python.
- Instalación de las dependencias.
- Creación del repositorio privado en GitHub.
- Configuración de los repositorios remotos de Git.

**Terminado y comprobación que pasó:**

Se verificó la instalación de las dependencias de Python
y se publicó correctamente el código de referencia en
el repositorio propio de GitHub.

**Bloqueo y mensaje observado:**

Se presentaron dificultades iniciales con el acceso a
GitHub y la configuración del repositorio remoto.
También aparecieron advertencias relacionadas con
archivos almacenados en OneDrive.

**Solución implementada:**

Se recuperó el acceso a GitHub, se conservó el repositorio
original como upstream y se configuró el repositorio
propio como origin.

**Cambio acordado en la distribución:**

El estudiante asumió todas las responsabilidades debido
a la modalidad individual.

**Script SQL seleccionado:**

codigo/sql/equipos.sql

**Evidencias:**

- Verificación de las herramientas instaladas.
- Instalación de dependencias.
- Configuración del repositorio GitHub.
- Publicación inicial del repositorio.

**Archivo y siguiente acción para retomar:**

equipos.sql. Preparar la base de datos correspondiente
al préstamo de computadoras.

---

### Encuentro 2 - Base de datos relacional

**Etapa:** 2.

**Actividades realizadas:**

- Verificación de la versión de MariaDB disponible.
- Instalación de MariaDB 10.11.20.
- Configuración del servicio MariaDB1011.
- Configuración del puerto 3307.
- Creación de una conexión administrativa en HeidiSQL.
- Modificación del archivo equipos.sql.
- Incorporación de Laptop EQ004, categoría Linux.
- Creación de la base de datos fullstack_equipos.
- Creación de las tablas personas, recursos y reservas.
- Verificación de los registros iniciales.
- Creación de una cuenta limitada para la aplicación.

**Terminado y comprobación que pasó:**

Se verificó que la base de datos contiene exactamente
tres tablas, dos personas ficticias, cuatro computadoras
y ninguna reserva al momento de la instalación inicial.

**Bloqueo y mensaje observado:**

La instalación de MariaDB incluida en XAMPP utilizaba
la versión 10.4.32, inferior a la versión mínima
requerida por el proyecto.

**Solución implementada:**

Se instaló MariaDB 10.11.20 como un servicio independiente
utilizando el puerto 3307. Esto permitió conservar
la instalación existente de XAMPP sin conflictos.

**Cambio acordado en la distribución:**

No se realizaron cambios en la distribución de tareas.

**Evidencias:**

- Versión y puerto de MariaDB.
- Creación de la base de datos.
- Tres tablas del modelo relacional.
- Cuatro computadoras registradas.
- Permisos de la cuenta de la aplicación.

**Archivo y siguiente acción para retomar:**

.env y usuario_app.local.sql. Configurar la conexión
entre Flask y MariaDB.

---

### Encuentro 3 - Configuración del Backend

**Etapa:** 3.

**Actividades realizadas:**

- Revisión de app.py y models.py.
- Creación del archivo local .env.
- Configuración de las variables de entorno.
- Configuración del proyecto equipos.
- Configuración de la conexión a MariaDB.
- Verificación de los permisos del usuario fullstack_app.
- Comprobación de la conexión mediante Python y PyMySQL.
- Ejecución del servidor Flask.
- Apertura de la aplicación en el navegador.

**Terminado y comprobación que pasó:**

Se estableció correctamente la conexión entre Python
y MariaDB. El servidor Flask inició y la aplicación
estuvo disponible en http://127.0.0.1:5000.

**Bloqueo y mensaje observado:**

Durante la comprobación inicial de la conexión se
presentó el error 1045 de MariaDB, relacionado con
la autenticación de la cuenta de la aplicación.

**Solución implementada:**

Se revisaron las credenciales, se restableció la
contraseña del usuario y se actualizó el archivo .env.

Se comprobó nuevamente la conexión hasta obtener
un resultado exitoso.

**Cambio acordado en la distribución:**

No se realizaron cambios en la distribución de tareas.

**Evidencias:**

- Permisos del usuario de la aplicación.
- Conexión exitosa mediante Python.
- Servidor Flask en ejecución.
- Interfaz inicial en el navegador.

**Archivo y siguiente acción para retomar:**

app.py. Verificar los endpoints de la API REST.

---

### Encuentro 4 - API REST y reglas del negocio

**Etapa:** 4.

**Actividades realizadas:**

- Consulta de personas mediante GET.
- Consulta de recursos mediante GET.
- Consulta de disponibilidad de las computadoras.
- Consulta de reservas por fecha.
- Consulta del resumen diario.
- Registro de una persona mediante POST.
- Creación de reservas mediante POST.
- Verificación de conflictos de horarios.
- Verificación de correos electrónicos duplicados.
- Cancelación de reservas mediante DELETE.
- Comprobación de la liberación de bloques.

**Terminado y comprobación que pasó:**

Los endpoints principales permitieron consultar,
registrar y cancelar información correctamente.

Se comprobó que el sistema rechaza las reservaciones
que generan conflictos y los correos duplicados.

**Bloqueo y mensaje observado:**

Durante las pruebas de validación se obtuvo el mensaje:

"Conflicto: la persona o el recurso ya tiene una
reserva a esa hora."

Este resultado corresponde al comportamiento esperado
del sistema y no a un defecto de implementación.

**Solución implementada:**

Se verificó que las restricciones de unicidad y las
validaciones del Backend impiden las reservaciones
simultáneas de una persona o computadora.

**Cambio acordado en la distribución:**

No se realizaron cambios en la distribución de tareas.

**Evidencias:**

- Respuestas JSON de los endpoints GET.
- Registro de una persona.
- Creación de reservas.
- Rechazo de reservaciones duplicadas.
- Cancelación de una reserva.
- Liberación de un bloque previamente ocupado.

**Archivo y siguiente acción para retomar:**

index.html y app.js. Adaptar la interfaz y verificar
la comunicación mediante AJAX.

---

### Encuentro 5 - Frontend, AJAX y diseño UX/UI

**Etapa:** 5.

**Actividades realizadas:**

- Adaptación de los textos al préstamo de computadoras.
- Revisión de los formularios.
- Verificación de las solicitudes AJAX.
- Personalización del encabezado.
- Personalización de las tarjetas y botones.
- Organización visual de los formularios.
- Diferenciación visual de las acciones principales
  y las acciones de cancelación.
- Verificación del diseño adaptable.

**Terminado y comprobación que pasó:**

La interfaz permitió realizar las operaciones principales
sin necesidad de recargar manualmente toda la página.

Se mejoró la presentación visual y la organización
de las funcionalidades del sistema.

**Bloqueo y mensaje observado:**

No se identificaron bloqueos adicionales en esta
etapa que impidieran continuar con el desarrollo.

**Decisión UX/UI:**

Se utilizó un encabezado azul oscuro, tarjetas claras,
botones azules para las acciones principales y botones
rojos para las cancelaciones.

La decisión busca establecer una jerarquía visual,
diferenciar las acciones y facilitar la navegación.

También se conservaron etiquetas textuales para evitar
que el significado de las acciones dependa únicamente
del color.

**Cambio acordado en la distribución:**

No se realizaron cambios en la distribución de tareas.

**Evidencias:**

- Interfaz personalizada.
- Formularios de registro y reservación.
- Mensajes de confirmación y validación.
- Distribución adaptable de los componentes.

**Archivo y siguiente acción para retomar:**

app.js e index.html. Implementar el filtro de reservas
por computadora.

---

### Encuentro 6 - Filtro y procesamiento de datos

**Etapa:** 6.

**Actividades realizadas:**

- Incorporación del filtro de reservas por computadora.
- Incorporación de la opción Todos.
- Presentación del nombre y categoría de los equipos.
- Separación de las consultas de reservas y resumen.
- Incorporación de mensajes cuando no existen reservas.
- Verificación de la capacidad diaria.
- Verificación del porcentaje de utilización.
- Comprobación de las estadísticas por computadora.

**Terminado y comprobación que pasó:**

El filtro permitió consultar las reservas de una
computadora específica sin modificar el resumen
general del día.

Se verificó que cuatro computadoras con nueve bloques
diarios cada una representan una capacidad de
36 bloques diarios.

También se comprobaron los siguientes resultados:

- 0 reservas: 0 %.
- 1 reserva: 2.8 %.
- 2 reservas: 5.6 %.
- 4 reservas: 11.1 %.

**Bloqueo y mensaje observado:**

Durante la implementación del filtro se presentó
el siguiente error de JavaScript:

"Cannot read properties of null (reading 'value')"

**Solución implementada:**

Se revisó la correspondencia entre el identificador
del elemento HTML y el utilizado en JavaScript.

Se corrigió la referencia al filtro de recursos y
se volvió a comprobar el funcionamiento de la interfaz.

**Cambio acordado en la distribución:**

No se realizaron cambios en la distribución de tareas.

**Evidencias:**

- Filtro por computadora.
- Opción Todos.
- Mensaje cuando no existen reservas.
- Resumen diario independiente del filtro.
- Estadísticas de utilización.

**Archivo y siguiente acción para retomar:**

tests/test_app.py. Incorporar una prueba automatizada
propia y ejecutar las pruebas de integración.

---

### Encuentro 7 - Pruebas e integración

**Etapa:** 7.

**Actividades realizadas:**

- Ejecución de las pruebas automatizadas originales.
- Incorporación de una prueba automatizada propia.
- Verificación de las cuatro computadoras.
- Verificación de la capacidad de 36 bloques.
- Verificación de los porcentajes de utilización.
- Pruebas de conflictos de recursos y personas.
- Pruebas de solicitudes concurrentes.
- Pruebas de recuperación después de conflictos.
- Pruebas de horarios inválidos.
- Pruebas de motivos inválidos.
- Pruebas de normalización de correos electrónicos.
- Pruebas de pérdida y recuperación de conexión.
- Verificación de la conservación de datos.
- Verificación de contenido HTML introducido por el usuario.
- Pruebas de navegación mediante teclado.
- Pruebas de diseño adaptable y ampliación al 200 %.

**Terminado y comprobación que pasó:**

Se aprobaron las 24 pruebas automatizadas del proyecto,
incluyendo 23 pruebas originales y una prueba propia.

Resultado:

24 passed in 1.16s

En la prueba de concurrencia se enviaron dos solicitudes
para reservar la misma computadora en el mismo horario.

Una solicitud obtuvo el código HTTP 201 y la otra
obtuvo el código HTTP 409.

Posteriormente se verificó mediante HeidiSQL que
solamente existía una reserva para ese recurso y horario.

**Bloqueo y mensaje observado:**

Durante las pruebas se provocaron intencionalmente
conflictos de reservas, entradas inválidas y pérdida
de conexión con MariaDB.

Estos escenarios se utilizaron para comprobar
el manejo de errores y la recuperación del sistema.

**Solución implementada:**

Se verificó que las validaciones, las restricciones
de la base de datos y el manejo de transacciones
permiten mantener la integridad de los registros.

**Cambio acordado en la distribución:**

No se realizaron cambios en la distribución de tareas.

**Evidencias:**

- Resultado de las 24 pruebas automatizadas.
- Resultado de la prueba propia.
- Respuestas HTTP 201 y 409.
- Consulta SQL de la prueba de concurrencia.
- Pruebas de validación de entradas.
- Pruebas de recuperación de conexión.
- Pruebas de teclado y diseño adaptable.

**Archivo y siguiente acción para retomar:**

documentacion/pruebas.md. Preparar la documentación
técnica y los entregables finales.

---

### Encuentro 8 - Documentación y preparación de entrega

**Etapa:** 8.

**Fecha de actualización:** 7 de diciembre de 2026.

**Actividades realizadas:**

- Organización de las evidencias recopiladas.
- Registro de las pruebas manuales y automatizadas.
- Creación del documento pruebas.md.
- Actualización del archivo README.md.
- Documentación de las versiones utilizadas.
- Elaboración del diagrama entidad-relación.
- Documentación de las tablas y restricciones.
- Incorporación de la imagen diagrama_datos.png.
- Preparación de la bitácora individual.
- Revisión de los archivos modificados mediante Git.

**Terminado y comprobación que pasó:**

Se verificó la existencia de los documentos técnicos
y se comprobó que Git reconoce las modificaciones
realizadas durante el desarrollo.

**Bloqueo y mensaje observado:**

Se identificó un archivo accidental que contenía
la salida de un comando git diff.

También se identificó una diferencia entre el nombre
de la imagen del diagrama y el nombre utilizado
en el documento Markdown.

**Solución implementada:**

Se eliminó el archivo accidental y se corrigió el
nombre de la imagen para mantener una referencia
consistente dentro de la documentación.

**Cambio acordado en la distribución:**

No se realizaron cambios en la distribución de tareas.

**Actividades pendientes:**

- Completar la ficha de entrega.
- Completar la lista de verificación.
- Preparar la presentación PowerPoint.
- Grabar el video demostrativo.
- Preparar la transcripción y los subtítulos.
- Publicar los cambios finales en GitHub.
- Crear la etiqueta v1.0-entrega.
- Obtener el SHA del commit final.
- Preparar el archivo ZIP de respaldo.
- Verificar los requisitos de entrega.

**Archivo y siguiente acción para retomar:**

plantillas/Ficha_entrega.md.
Completar los datos correspondientes a la entrega.

## 5. Evidencia individual

**Nombre:**

Jacob Fernandez Gochez.

### Código que implementé y decisión que tomé

Realicé las adaptaciones correspondientes a la opción
de préstamo de computadoras utilizando el código
de referencia proporcionado por el profesor.

Modifiqué equipos.sql para incorporar una cuarta
computadora al catálogo.

Adapté index.html y app.js para implementar el filtro
de reservas por computadora y mantener el resumen
diario independiente de dicho filtro.

También modifiqué styles.css para mejorar la
organización visual y la presentación de la interfaz.

Finalmente, incorporé una prueba automatizada propia
en test_app.py para verificar el funcionamiento del
sistema con cuatro computadoras.

### Contribución que revisé y observación realizada

Debido a la modalidad individual, realicé una
autorrevisión de las modificaciones del proyecto.

Revisé la correspondencia entre los identificadores
de los elementos HTML y las referencias utilizadas
en JavaScript.

Durante esta revisión se identificó un error
relacionado con la lectura del valor del filtro.
La corrección permitió restablecer su funcionamiento.

También revisé las restricciones de unicidad del
archivo SQL y comprobé que los conflictos de
reservaciones se manejan correctamente.

No se realizó una revisión de código por otro
integrante debido a la modalidad individual.

### Conexión que puedo explicar entre dos capas

La comunicación entre el Frontend y el Backend
se realiza mediante solicitudes HTTP utilizando
JavaScript y la Fetch API.

Cuando la persona operadora selecciona una computadora
y una fecha, JavaScript envía una solicitud GET
al endpoint correspondiente de Flask.

El Backend recibe los parámetros, valida los datos
y consulta la base de datos mediante SQLAlchemy.

Posteriormente, Flask devuelve una respuesta JSON
que JavaScript utiliza para actualizar los elementos
de la interfaz.

Este proceso permite consultar la disponibilidad
y actualizar las reservas sin recargar manualmente
toda la página.

### Prueba que diseñé o ejecuté y resultado

Diseñé e incorporé la prueba automatizada:

test_capacidad_cuatro_computadoras

La prueba verifica el funcionamiento del sistema
con cuatro computadoras, la capacidad de 36 bloques,
el porcentaje de utilización, el filtro de reservas
y la actualización del resumen después de cancelar.

La prueba fue aprobada correctamente.

También ejecuté una prueba de concurrencia utilizando
PowerShell y MariaDB. Dos solicitudes intentaron
reservar la misma computadora en el mismo horario.

Una solicitud fue aceptada con el código HTTP 201
y la otra fue rechazada con el código HTTP 409.

La consulta posterior en MariaDB confirmó que
solamente se almacenó una reserva.

El resultado general de las pruebas automatizadas
fue de 24 pruebas aprobadas y ninguna fallida.

## 6. Reflexión individual

El desarrollo de este proyecto me permitió comprender
la integración de los componentes principales de
una aplicación Full-Stack.

Durante el proceso pude aplicar conocimientos de
HTML, CSS, JavaScript, Python, Flask, bases de datos
relacionales y servicios REST.

Una de las experiencias más importantes fue comprender
que una aplicación puede presentar una interfaz
funcional, pero también necesita validaciones en
el servidor y restricciones en la base de datos
para garantizar la integridad de la información.

La prueba de concurrencia permitió demostrar la
importancia de las restricciones de unicidad
cuando se reciben múltiples solicitudes.

También pude aplicar conocimientos de diseño UX/UI
para mejorar la organización de los elementos
y facilitar la interacción con el sistema.

Las dificultades relacionadas con la configuración
de MariaDB, la conexión del Backend y las referencias
de JavaScript contribuyeron a fortalecer mis
habilidades de análisis y resolución de problemas.

Considero que este proyecto representa una aplicación
práctica de los conocimientos adquiridos durante
el curso y una oportunidad para desarrollar
habilidades relacionadas con la programación,
las pruebas y la documentación técnica.

## 7. Recursos y asistencia utilizada

- Guía instruccional del proyecto final.
- Código de referencia proporcionado por el profesor.
- Plantillas de documentación del curso.
- Visual Studio Code.
- Git y GitHub.
- MariaDB y HeidiSQL.
- Python y Flask.
- Google Chrome.
- Windows PowerShell.
- ChatGPT como herramienta de asistencia para la
  comprensión de instrucciones, revisión de código,
  resolución de errores, preparación de pruebas
  y organización de la documentación.

La ejecución de los comandos, la implementación
de los cambios, las verificaciones y la recopilación
de evidencias se realizaron en el entorno local
del estudiante.

## 8. Estado general del proyecto

| Etapa | Estado |
|---|---|
| 1 - Preparación del entorno | Completada |
| 2 - Base de datos relacional | Completada |
| 3 - Configuración del Backend | Completada |
| 4 - API REST | Completada |
| 5 - Frontend y AJAX | Completada |
| 6 - Procesamiento y filtro | Completada |
| 7 - Pruebas e integración | Completada |
| 8 - Documentación y entrega | En proceso |
 ## Registro de instalación independiente

Fecha: 7 de diciembre de 2026.

Responsable: Jacob Fernandez Gochez.

### Actividades completadas

- Clonación del repositorio desde GitHub.
- Creación de un entorno virtual independiente.
- Instalación de las dependencias.
- Creación de una base de datos de prueba.
- Configuración de un usuario independiente de MariaDB.
- Ejecución de Flask en el puerto 5001.
- Verificación de los endpoints de consulta.
- Ejecución exitosa de las 24 pruebas automatizadas.
- Verificación de dependencias y estado de Git.

### Bloqueo encontrado

Error 1045 de autenticación con MariaDB.

### Solución implementada

Corrección de las credenciales del usuario de prueba
y de la configuración del archivo .env.

### Resultado

La aplicación pudo ejecutarse desde una copia nueva
del repositorio. Las 24 pruebas automatizadas fueron
aprobadas en 1.49 segundos.

### Próxima actividad

Preparación de la presentación PowerPoint, video
demostrativo, transcripción y subtítulos.
---

## Cierre de la etapa 8 — Documentación y presentación final

**Fecha:** 7 de diciembre de 2026.

**Responsable:** Jacob Fernandez Gochez.

### Actividades completadas

- Preparación de la presentación PowerPoint de diez diapositivas utilizando la plantilla proporcionada por el profesor.
- Preparación del guion para explicar la arquitectura, el modelo de datos, la API REST y las funcionalidades implementadas.
- Configuración de OBS Studio para capturar la pantalla y la narración.
- Práctica de las operaciones de registro, reservación, prevención de conflictos, filtrado y cancelación.
- Grabación de la presentación final con demostraciones funcionales de la aplicación.
- Generación automática de subtítulos mediante Microsoft Clipchamp.
- Preparación de la transcripción en formato TXT y los subtítulos en formato WebVTT.
- Creación del README de documentación y actualización del README principal.
- Exclusión del archivo MP4 del repositorio mediante `.gitignore`, debido a su tamaño.

### Dificultades encontradas y soluciones

| Dificultad | Solución aplicada |
|---|---|
| La terminal nueva no reconocía la ruta del entorno virtual de Python. | Se corrigió el directorio de trabajo para ejecutar pytest desde la carpeta `codigo`. |
| La grabación superó la duración orientativa de la guía. | Se conservó la grabación completa tomando en consideración la orientación del profesor sobre la importancia de discutir correctamente el material. |
| El archivo MP4 supera el límite de tamaño de GitHub. | Se excluyó mediante `.gitignore` y se preparó para su entrega directa en Blackboard. |
| El reconocimiento automático presentó errores en términos técnicos. | Se realizaron correcciones textuales y se conservaron las marcas de tiempo originales. |

### Evidencias generadas

| Archivo | Descripción |
|---|---|
| `presentacion/resumen.pptx` | Presentación técnica del proyecto. |
| `presentacion/video.mp4` | Grabación de la presentación con una duración de 17 minutos y 31 segundos. |
| `presentacion/transcripcion.txt` | Transcripción de la narración. |
| `presentacion/subtitulos.vtt` | Subtítulos sincronizados en formato WebVTT. |
| `documentacion/README.md` | Índice de la documentación técnica. |
| `README.md` | Descripción general y documentación del proyecto. |

### Herramientas utilizadas

- Microsoft PowerPoint.
- OBS Studio.
- Microsoft Clipchamp.
- Visual Studio Code.
- Git y GitHub.
- ChatGPT como herramienta de asistencia para la organización, documentación y revisión textual.

### Reflexión final

El desarrollo de este proyecto permitió integrar los conocimientos adquiridos durante el curso sobre desarrollo Fullstack, bases de datos relacionales, API REST, JavaScript, AJAX y control de versiones. La implementación y las pruebas permitieron comprender la importancia de validar los datos tanto en la aplicación como en la base de datos. También se fortalecieron las destrezas relacionadas con la resolución de problemas, la documentación técnica y la reproducción de un entorno de desarrollo. La presentación final permitió demostrar el funcionamiento de la aplicación y explicar la relación entre sus diferentes componentes.

### Actividades finales pendientes

- Confirmar la revisión de los subtítulos contra el audio original.
- Actualizar la ficha y la lista de entrega.
- Realizar el commit final de la documentación y las evidencias.
- Publicar la etiqueta `v1.0-entrega` y obtener el SHA definitivo.
- Preparar y verificar el ZIP de respaldo.
- Realizar la entrega mediante Blackboard.

### Consideración sobre el trabajo individual

El proyecto fue desarrollado individualmente. Las actividades de implementación, comprobación, documentación y presentación fueron realizadas por el autor. Las revisiones técnicas corresponden a autorrevisiones y no a revisiones independientes de otro integrante.