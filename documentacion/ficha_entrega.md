
# Ficha de entrega del proyecto individual

## 1. Información del proyecto

- Proyecto: Opción B - Préstamo de computadoras.
- Estudiante: Jacob Fernandez Gochez.
- Modalidad: Individual.
- Curso: COMP2053 - Integrat Web Dev.
- Institución: Universidad Interamericana de Puerto Rico,
  Recinto de Arecibo.
- Fecha de entrega: 10 de diciembre de 2026.

## 2. Repositorio GitHub

- URL del repositorio:

  https://github.com/Jacob-Fernandez-26/COMP2053-Prestamo-Computadoras

- Visibilidad: Privado.
- Rama principal: main.
- Rama de desarrollo: feature/prestamo-computadoras.
- Pull Request técnico: #1.
- Estado del Pull Request: Integrado a la rama main.
- Commit de implementación técnica: a2dc8d0.
- Commit de integración: 8c92d12.
- Etiqueta de entrega prevista: v1.0-entrega.
- Estado de la etiqueta: Pendiente de creación.
- SHA del commit final: Pendiente de generación.

Enlace al Pull Request:

https://github.com/Jacob-Fernandez-26/COMP2053-Prestamo-Computadoras/pull/1

Después del último commit, se indicará su SHA en el
espacio de entrega del curso junto con la URL del
repositorio y la etiqueta v1.0-entrega.

## 3. Presentación y video demostrativo

- Enlace al video con demostración: Pendiente.
- Ruta prevista de la presentación: presentacion/resumen.pptx.
- Ruta prevista de la transcripción: presentacion/transcripcion.txt.
- Ruta prevista de los subtítulos: presentacion/subtitulos.vtt.

Los archivos y enlaces serán verificados antes de
realizar la entrega definitiva.

## 4. Motor y versiones probadas

- Motor de base de datos: MariaDB.
- Versión: 10.11.20.
- Motor de almacenamiento: InnoDB.
- Puerto utilizado: 3307.
- Base de datos principal: fullstack_equipos.
- Base de datos de prueba: fullstack_equipos_prueba.
- Python: 3.13.9.
- Flask: 3.1.2.
- Flask-SQLAlchemy: 3.1.1.
- SQLAlchemy: 2.0.44.
- PyMySQL: 1.1.2.
- python-dotenv: 1.2.1.
- pytest: 8.4.2.
- HeidiSQL: 12.21.0.7344.

## 5. Resultado de instalación desde una copia nueva

### 5.1. Instalación inicial

La instalación inicial del proyecto se realizó
correctamente en el entorno local del estudiante.

Se creó el entorno virtual de Python, se instalaron
las dependencias, se configuró MariaDB y se ejecutó
el script SQL correspondiente a la opción seleccionada.

Se verificó la conexión entre Flask y MariaDB,
la ejecución del servidor y el funcionamiento
de la aplicación mediante el navegador.

Resultados obtenidos:

- Conexión con MariaDB: Exitosa.
- Ejecución del servidor Flask: Exitosa.
- Tablas de la base de datos: 3.
- Computadoras disponibles: 4.
- Capacidad diaria: 36 bloques.
- Pruebas automatizadas aprobadas: 24.
- Pruebas automatizadas fallidas: 0.
- Pruebas manuales de integración: Realizadas.

### 5.2. Instalación desde una nueva clonación

El 7 de diciembre de 2026 se realizó una nueva
clonación del repositorio de GitHub para verificar
la reproducibilidad del proyecto.

La instalación se realizó en un directorio diferente
al del proyecto original, utilizando un entorno virtual
nuevo, una base de datos independiente y un usuario
de MariaDB destinado exclusivamente a las pruebas.

Resultados obtenidos:

- Fecha de verificación: 7 de diciembre de 2026.
- Rama evaluada: main.
- Commit evaluado: 8c92d12.
- Clonación del repositorio: Exitosa.
- Creación del entorno virtual: Exitosa.
- Instalación de dependencias: Exitosa.
- Base de datos: fullstack_equipos_prueba.
- Motor de base de datos: MariaDB 10.11.20.
- Puerto de MariaDB: 3307.
- Puerto del servidor Flask: 5001.
- Conexión con MariaDB: Exitosa.
- Ejecución del servidor Flask: Exitosa.
- Endpoints GET de la API: Funcionales.
- Pruebas automatizadas aprobadas: 24 de 24.
- Pruebas automatizadas fallidas: 0.
- Tiempo de ejecución de las pruebas: 1.49 segundos.
- Verificación de dependencias: Sin conflictos.
- Estado del repositorio Git: Limpio.

### 5.3. Incidencia y solución

Durante la configuración de la copia nueva se presentó
un error 1045 de autenticación con MariaDB.

El inconveniente se resolvió mediante la corrección
de las credenciales del usuario de prueba y de la
configuración del archivo .env.

Después de solucionar el problema, se verificó
el funcionamiento de los endpoints de consulta
y se ejecutaron satisfactoriamente las 24 pruebas
automatizadas.

### 5.4. Resultado de reproducibilidad

Resultado: Exitoso para la instalación, las consultas
de la API y las pruebas automatizadas realizadas.

La aplicación pudo ejecutarse desde una copia nueva
del repositorio sin reutilizar el entorno virtual
ni la base de datos del proyecto original.

La verificación fue realizada por el autor del proyecto
debido a su modalidad individual. No se realizó una
verificación independiente por otra persona.

La creación y cancelación manual de una reserva
en la copia nueva queda pendiente de confirmación.

## 6. Evidencia individual

| Integrante | Pull request técnico | Revisión a otra persona | Evidencia en bitácora |
|---|---|---|---|
| Jacob Fernandez Gochez (A) | [PR #1 - Integrado](https://github.com/Jacob-Fernandez-26/COMP2053-Prestamo-Computadoras/pull/1) | No realizada por modalidad individual; se efectuó autorrevisión técnica | [bitacora.md](bitacora.md) |

### 6.1. Aportaciones individuales

- Incorporación de una cuarta computadora al catálogo.
- Configuración de MariaDB y conexión con Flask.
- Adaptación de la interfaz al préstamo de computadoras.
- Implementación del filtro de reservas por computadora.
- Personalización del diseño UX/UI.
- Verificación del resumen diario de utilización.
- Incorporación de una prueba automatizada propia.
- Ejecución de pruebas manuales y de concurrencia.
- Elaboración de la documentación técnica.
- Recopilación de evidencias del desarrollo.
- Creación de una rama de desarrollo en GitHub.
- Creación y autorrevisión del Pull Request técnico.
- Integración de los cambios a la rama principal.
- Verificación de instalación desde una copia nueva.

### 6.2. Evidencia de control de versiones

- Rama de desarrollo: feature/prestamo-computadoras.
- Commit técnico: a2dc8d0.
- Pull Request: #1.
- Estado: Integrado a main.
- Commit de integración: 8c92d12.
- Pruebas posteriores a la integración: 24 aprobadas.
- Pruebas en una nueva clonación: 24 aprobadas.

La revisión técnica fue realizada por el propio
estudiante. No se presenta como una revisión
o aprobación realizada por otro integrante.

## 7. Documentación complementaria

- [README del proyecto](../README.md)
- [Registro de pruebas](pruebas.md)
- [Bitácora individual](bitacora.md)
- [Modelo entidad-relación](diagrama.md)
- [Imagen del diagrama](diagrama_datos.png)
- [Instrucciones de instalación](../instrucciones/02-INSTALACION.md)
- [Instrucciones de entrega](../instrucciones/04-ENTREGA.md)

## 8. Estado de la entrega

La aplicación se encuentra desarrollada y probada.

La implementación técnica fue publicada en GitHub
mediante una rama de desarrollo y un Pull Request
integrado satisfactoriamente a la rama principal.

Se verificó la reproducibilidad de la instalación
desde una nueva clonación del repositorio mediante
la ejecución de la aplicación, las consultas de la API
y las 24 pruebas automatizadas.

### Actividades completadas

- Desarrollo de la aplicación Full-Stack.
- Configuración de la base de datos.
- Implementación de las funcionalidades requeridas.
- Personalización de la interfaz.
- Implementación del filtro de reservas.
- Pruebas automatizadas y manuales del proyecto original.
- Elaboración de la documentación técnica principal.
- Elaboración del diagrama entidad-relación.
- Publicación del código técnico en GitHub.
- Creación e integración del Pull Request.
- Instalación desde una copia nueva.
- Verificación de las 24 pruebas automatizadas
  en la nueva instalación.

### Actividades pendientes

- Confirmación de creación y cancelación manual
  de una reserva en la copia nueva.
- Elaboración de la presentación PowerPoint.
- Grabación del video demostrativo.
- Elaboración de la transcripción.
- Elaboración y revisión de los subtítulos.
- Publicación de la documentación definitiva.
- Verificación de acceso del profesor al repositorio.
- Creación de la etiqueta v1.0-entrega.
- Obtención del SHA del commit final.
- Generación del archivo ZIP de respaldo.
- Verificación final de los archivos y enlaces.
- Entrega en la plataforma del curso.

Esta ficha será actualizada antes de etiquetar
la versión final del proyecto.

## Actualización final de la ficha de entrega

**Fecha:** 7 de diciembre de 2026.

### Repositorio y contribuciones

- Repositorio: https://github.com/Jacob-Fernandez-26/COMP2053-Prestamo-Computadoras
- Pull Request: https://github.com/Jacob-Fernandez-26/COMP2053-Prestamo-Computadoras/pull/1
- Estado del Pull Request: integrado a la rama principal.
- Commit de implementación: `a2dc8d0`.
- Commit de integración: `8c92d12`.
- Etiqueta de entrega prevista: `v1.0-entrega`.

El SHA definitivo será informado en Blackboard después de realizar el último commit y publicar la etiqueta.

### Presentación final

La presentación fue grabada mediante OBS Studio y tiene una duración de 17 minutos y 31 segundos. Incluye la explicación técnica del proyecto y la demostración funcional de la aplicación.

El video se entregará directamente mediante Blackboard y se excluye del repositorio GitHub debido a su tamaño.

Archivos correspondientes:

- [PowerPoint](../presentacion/resumen.pptx).
- [Transcripción](../presentacion/transcripcion.txt).
- [Subtítulos WebVTT](../presentacion/subtitulos.vtt).
- Video: `presentacion/video.mp4`, disponible en la copia local para su entrega en Blackboard.

Los subtítulos fueron generados mediante Microsoft Clipchamp y corregidos textualmente con asistencia de ChatGPT.

### Verificación de instalación

Se realizó una instalación desde una copia nueva del repositorio, utilizando un entorno virtual independiente, MariaDB 10.11.20, una base de datos de prueba separada y una instancia de Flask en el puerto 5001.

Se verificó el funcionamiento de la aplicación y de las consultas GET. Las 24 pruebas automatizadas fueron aprobadas y no se encontraron dependencias incompatibles mediante `pip check`.

### Evidencia individual

| Integrante | Pull Request | Revisión | Bitácora |
|---|---|---|---|
| Jacob Fernandez Gochez | PR #1 | Autorrevisión técnica documentada en GitHub | [Bitácora del proyecto](bitacora.md) |

El proyecto se desarrolló individualmente. Por esta razón, la revisión técnica y la verificación de instalación fueron realizadas por el autor y no por otro integrante independiente.