
# Comprobación de entrega del proyecto individual

## 1. Información general

- Proyecto: Opción B - Préstamo de computadoras.
- Estudiante: Jacob Fernandez Gochez.
- Curso: COMP2053 - Integrat Web Dev.
- Modalidad: Individual.
- Fecha de entrega: 10 de diciembre de 2026.
- Última actualización: 7 de diciembre de 2026.

## 2. Lista de comprobación oficial

- [x] Un proyecto elegido e integrantes identificados.
- [x] Código Python, HTML, CSS y JavaScript completo.
- [x] SQL de base, exactamente tres tablas, restricciones y semillas de la variante.
- [x] Cuarto recurso, filtro del listado y al menos una prueba propia.
- [ ] requirements.txt, .env.example y README probado por otra persona.
- [x] Flujo completo, errores y resumen verificados en el motor de entrega.
- [x] Bitácora con implementación y revisión individual.
- [ ] PowerPoint comprensible sin ver el video.
- [ ] Video con aplicación ejecutándose y evidencia técnica individual.
- [ ] Subtítulos revisados y transcripción.
- [ ] Enlaces accesibles al docente.
- [ ] ZIP sin .env, .venv, cachés ni datos personales.
- [x] Fuentes y limitaciones declaradas.
- [ ] Repositorio propio en GitHub con código visible y acceso verificado para el docente.
- [ ] Etiqueta v1.0-entrega y SHA entregados en el espacio del curso.
- [ ] Al menos un pull request técnico y una revisión por integrante.

### Observaciones sobre requisitos parcialmente completados

- Los archivos requirements.txt y .env.example están disponibles.
- Se verificó la instalación desde una copia nueva del repositorio.
- La instalación fue realizada por el autor del proyecto.
- El README definitivo permanece pendiente de publicación y verificación.
- El repositorio propio está creado y contiene la implementación técnica.
- El Pull Request técnico #1 fue creado, revisado por el autor e integrado a main.
- La revisión por otra persona y el acceso del docente permanecen pendientes de confirmación.

## 3. Comprobación técnica

### Entorno de desarrollo

- [x] Python 3.13.9 instalado.
- [x] Entorno virtual configurado.
- [x] Dependencias instaladas.
- [x] MariaDB 10.11.20 instalado.
- [x] Servicio de MariaDB configurado en el puerto 3307.
- [x] Conexión mediante HeidiSQL.
- [x] Visual Studio Code configurado.
- [x] Git y GitHub configurados.

### Base de datos

- [x] Base de datos fullstack_equipos.
- [x] Tabla personas.
- [x] Tabla recursos.
- [x] Tabla reservas.
- [x] Claves primarias.
- [x] Claves foráneas.
- [x] Restricciones de unicidad.
- [x] Cuatro computadoras en el catálogo inicial.
- [x] Dos personas ficticias en los datos iniciales.
- [x] Usuario de aplicación con permisos limitados.
- [x] Conexión exitosa entre Flask y MariaDB.

### Backend y API REST

- [x] Servidor Flask funcionando.
- [x] Consulta de personas.
- [x] Registro de personas.
- [x] Consulta de recursos.
- [x] Consulta de disponibilidad.
- [x] Consulta de reservas.
- [x] Creación de reservas.
- [x] Cancelación de reservas.
- [x] Consulta del resumen diario.
- [x] Validación de datos.
- [x] Manejo de conflictos.
- [x] Manejo de errores de conexión.

### Frontend y UX/UI

- [x] Interfaz adaptada al préstamo de computadoras.
- [x] Formularios funcionales.
- [x] Comunicación mediante AJAX.
- [x] Filtro de reservas por computadora.
- [x] Opción Todos en el filtro.
- [x] Mensaje cuando no existen reservas.
- [x] Resumen diario independiente del filtro.
- [x] Capacidad diaria de 36 bloques.
- [x] Cálculo del porcentaje de utilización.
- [x] Personalización visual de la interfaz.
- [x] Diseño adaptable a diferentes pantallas.
- [x] Navegación mediante teclado.

### Pruebas

- [x] Pruebas automatizadas originales.
- [x] Prueba automatizada propia.
- [x] 24 pruebas automatizadas aprobadas.
- [x] Pruebas manuales de integración.
- [x] Prueba de concurrencia.
- [x] Verificación de conflictos de reservaciones.
- [x] Verificación de recuperación después de errores.
- [x] Verificación de conservación de datos.
- [x] Verificación de entradas inválidas.
- [x] Verificación de contenido HTML como texto.
- [x] Verificación en pantalla de 360 píxeles.
- [x] Verificación en pantalla de 1280 píxeles.
- [x] Verificación de ampliación al 200 %.
- [x] Registro de resultados en pruebas.md.
- [x] Instalación desde una copia nueva realizada por el autor.

### Verificación de reproducibilidad

- [x] Clonación nueva desde GitHub.
- [x] Verificación de ausencia inicial de archivos privados.
- [x] Creación de un entorno virtual independiente.
- [x] Instalación de dependencias.
- [x] Creación de la base de datos fullstack_equipos_prueba.
- [x] Configuración de un usuario de prueba.
- [x] Configuración de un archivo .env independiente.
- [x] Resolución del error 1045 de autenticación.
- [x] Conexión exitosa con MariaDB.
- [x] Ejecución de Flask en el puerto 5001.
- [x] Funcionamiento de los endpoints GET.
- [x] 24 pruebas automatizadas aprobadas en la copia nueva.
- [x] Verificación de dependencias mediante pip check.
- [x] Verificación del estado limpio del repositorio.
- [ ] Confirmación de creación y cancelación manual de una reserva en la copia nueva.
- [ ] Verificación de instalación por otra persona.

Resultados de la instalación desde una copia nueva:

- Fecha: 7 de diciembre de 2026.
- Rama: main.
- Commit evaluado: 8c92d12.
- Pruebas aprobadas: 24 de 24.
- Pruebas fallidas: 0.
- Tiempo de ejecución: 1.49 segundos.
- Dependencias: Sin conflictos.
- Estado de Git: Limpio.
- Responsable: Autor del proyecto.

## 4. Documentación técnica

- [x] README.md principal.
- [ ] documentacion/README.md.
- [x] documentacion/pruebas.md.
- [x] documentacion/diagrama.md.
- [x] documentacion/diagrama_datos.png.
- [x] documentacion/bitacora.md.
- [x] documentacion/ficha_entrega.md.
- [x] documentacion/lista_entrega.md.
- [x] Versiones de las tecnologías documentadas.
- [x] Fuentes y código reutilizado identificados.
- [x] Limitaciones del sistema documentadas.
- [ ] Referencias y enlaces internos verificados.
- [ ] Evidencias organizadas para la entrega.
- [ ] Actualización final del README.
- [ ] Actualización final de la bitácora.
- [ ] Actualización final de la ficha de entrega.

## 5. Control de versiones y GitHub

- [x] Repositorio propio creado.
- [x] Repositorio original conservado como upstream.
- [x] Repositorio propio configurado como origin.
- [x] Publicación inicial del código de referencia.
- [x] Modificaciones locales identificadas mediante Git.
- [x] Creación de rama de desarrollo.
- [x] Commit de las modificaciones técnicas.
- [x] Publicación de la rama de desarrollo.
- [x] Pull request técnico.
- [x] Autorrevisión del pull request.
- [x] Integración de los cambios en main.
- [x] Sincronización de la rama main local.
- [x] Pruebas automatizadas posteriores a la integración.
- [x] Clonación nueva del repositorio.
- [x] Verificación inicial de exclusión de archivos privados.
- [ ] Publicación de la documentación final.
- [ ] Verificación del acceso del docente.
- [ ] Verificación final de exclusión de archivos privados.
- [ ] Creación de la etiqueta v1.0-entrega.
- [ ] Publicación de la etiqueta en GitHub.
- [ ] Obtención del SHA del commit final.

### Información del repositorio

- Repositorio:

  https://github.com/Jacob-Fernandez-26/COMP2053-Prestamo-Computadoras

- Visibilidad: Privado.
- Rama principal: main.
- Rama de desarrollo: feature/prestamo-computadoras.
- Commit técnico: a2dc8d0.
- Commit de integración: 8c92d12.
- Pull Request: #1.
- Estado del Pull Request: Integrado a main.
- Revisión: Autorrevisión técnica.
- Etiqueta final: Pendiente.
- SHA final: Pendiente.

Enlace al Pull Request:

https://github.com/Jacob-Fernandez-26/COMP2053-Prestamo-Computadoras/pull/1

## 6. Presentación y materiales audiovisuales

- [ ] Carpeta presentacion.
- [ ] Presentación resumen.pptx.
- [ ] Explicación del propósito del proyecto.
- [ ] Explicación de la arquitectura Full-Stack.
- [ ] Diagrama entidad-relación.
- [ ] Explicación de la API REST.
- [ ] Evidencias de las funcionalidades.
- [ ] Explicación del filtro y resumen diario.
- [ ] Resultados de las pruebas.
- [ ] Explicación de la prueba de concurrencia.
- [ ] Decisiones de diseño UX/UI.
- [ ] Aportaciones individuales.
- [ ] Reflexión y limitaciones.
- [ ] Video demostrativo.
- [ ] Transcripción del video.
- [ ] Subtítulos revisados.
- [ ] Verificación de los archivos audiovisuales.

### Rutas previstas

- presentacion/resumen.pptx
- presentacion/video.mp4 o enlace accesible.
- presentacion/transcripcion.txt
- presentacion/subtitulos.vtt

## 7. Seguridad y preparación del ZIP

### Comprobaciones realizadas durante el desarrollo

- [x] Verificación de exclusión del archivo .env.
- [x] Verificación de exclusión de la carpeta .venv.
- [x] Verificación de exclusión de usuario_app.local.sql.
- [x] Verificación de ausencia de estos archivos en la copia nueva.
- [x] Usuario de MariaDB con permisos limitados.
- [x] Uso de datos ficticios en la base de datos.
- [x] Estado limpio de Git en la copia nueva.

### Comprobaciones finales del ZIP

- [ ] Verificar exclusión del archivo .env.
- [ ] Verificar exclusión de la carpeta .venv.
- [ ] Verificar exclusión de usuario_app.local.sql.
- [ ] Verificar exclusión de otros scripts SQL locales.
- [ ] Verificar exclusión de __pycache__.
- [ ] Verificar exclusión de .pytest_cache.
- [ ] Verificar ausencia de contraseñas.
- [ ] Verificar ausencia de datos personales ajenos al proyecto.
- [ ] Revisar las capturas para evitar divulgar credenciales.
- [ ] Crear el archivo ZIP de respaldo.
- [ ] Verificar el contenido del ZIP.

## 8. Entrega definitiva

- [ ] Verificar funcionamiento de la aplicación.
- [ ] Verificar las pruebas automatizadas finales.
- [ ] Verificar la documentación completa.
- [ ] Verificar la presentación PowerPoint.
- [ ] Verificar el video demostrativo.
- [ ] Verificar la transcripción y los subtítulos.
- [ ] Verificar el acceso del docente al repositorio.
- [ ] Verificar la etiqueta v1.0-entrega.
- [ ] Verificar el SHA del commit final.
- [ ] Entregar la URL del repositorio.
- [ ] Entregar la etiqueta y el SHA.
- [ ] Entregar el ZIP de respaldo.
- [ ] Confirmar la entrega en la plataforma del curso.

## 9. Observaciones sobre la modalidad individual

El proyecto fue desarrollado individualmente.

Las actividades de implementación, revisión,
pruebas y documentación fueron realizadas por
el estudiante.

La revisión de código se realizó mediante
autorrevisión técnica del Pull Request #1,
debido a la ausencia de otros integrantes.

Se realizó una instalación desde una copia nueva
del repositorio de GitHub utilizando un entorno
virtual nuevo, una base de datos independiente
y un usuario de prueba.

La aplicación pudo ejecutarse correctamente y
las 24 pruebas automatizadas fueron aprobadas
en 1.49 segundos.

La instalación fue realizada por el propio autor
del proyecto en el mismo equipo de trabajo.

No se declara como una instalación verificada
por otra persona ni como una revisión externa
del código.

La adaptación de estos requisitos a la modalidad
individual queda sujeta a las instrucciones
del profesor.

## 10. Estado actual

Las etapas 1 a 7 se encuentran completadas.

La etapa 8, correspondiente a la documentación
y preparación de la entrega, se encuentra
en proceso.

### Actividades completadas

- Desarrollo de la aplicación Full-Stack.
- Configuración de MariaDB.
- Implementación de la API REST.
- Personalización del frontend.
- Implementación del filtro de reservas.
- Incorporación de una cuarta computadora.
- Implementación de una prueba automatizada propia.
- Pruebas manuales y automatizadas.
- Elaboración del README principal.
- Elaboración del registro de pruebas.
- Elaboración del diagrama entidad-relación.
- Elaboración de la bitácora individual.
- Elaboración de la ficha de entrega.
- Elaboración de la lista de comprobación.
- Publicación de la implementación técnica en GitHub.
- Creación y autorrevisión del Pull Request #1.
- Integración de los cambios a main.
- Instalación desde una copia nueva.
- Verificación de los endpoints GET en la copia nueva.
- Verificación de las 24 pruebas en la copia nueva.

### Actividades pendientes

- Confirmar creación y cancelación manual de una
  reserva en la copia nueva.
- Preparar la presentación PowerPoint.
- Grabar el video demostrativo.
- Elaborar la transcripción.
- Elaborar y revisar los subtítulos.
- Completar el README dentro de documentacion.
- Revisar y organizar las evidencias.
- Actualizar la documentación definitiva.
- Publicar la documentación final en GitHub.
- Verificar el acceso del docente.
- Crear y publicar la etiqueta v1.0-entrega.
- Obtener el SHA del commit final.
- Generar y verificar el ZIP de respaldo.
- Realizar la entrega definitiva.

Esta lista será actualizada conforme se completen
los requisitos pendientes.

---

## Verificación final — 7 de diciembre de 2026

### Desarrollo y documentación

- [x] Proyecto seleccionado e identificado.
- [x] Código fuente funcional.
- [x] Script SQL de la variante seleccionada.
- [x] Modelo de datos con tres tablas.
- [x] Cuarto recurso incorporado.
- [x] Filtro de reservas por computadora.
- [x] Personalización de la interfaz y decisión de UX documentada.
- [x] Prueba automatizada propia.
- [x] 24 pruebas automatizadas aprobadas.
- [x] Pruebas funcionales documentadas.
- [x] README principal actualizado.
- [x] README de documentación creado.
- [x] Diagrama entidad-relación.
- [x] Bitácora actualizada.
- [x] Ficha de entrega actualizada.
- [x] Instalación verificada desde una copia nueva por el autor.

### Presentación

- [x] PowerPoint preparado.
- [x] Grabación de la presentación completada.
- [x] Demostración funcional realizada.
- [x] Video MP4 preparado para Blackboard.
- [x] Transcripción TXT generada.
- [x] Subtítulos VTT generados.
- [ ] Revisión definitiva de los subtítulos contra el audio original.

### GitHub y control de versiones

- [x] Repositorio GitHub creado.
- [x] Rama de implementación publicada.
- [x] Pull Request creado.
- [x] Autorrevisión técnica documentada.
- [x] Pull Request integrado a la rama principal.
- [x] Video MP4 excluido mediante `.gitignore`.
- [ ] Verificar que el profesor tenga acceso al repositorio.
- [ ] Commit final de documentación y presentación.
- [ ] Publicar los cambios definitivos.
- [ ] Crear y publicar la etiqueta `v1.0-entrega`.
- [ ] Obtener el SHA definitivo.

### Entrega final

- [ ] Crear el ZIP de respaldo.
- [ ] Verificar que el ZIP no incluya credenciales, entornos virtuales ni archivos temporales.
- [ ] Verificar los archivos definitivos.
- [ ] Subir el video a Blackboard.
- [ ] Entregar el ZIP de respaldo.
- [ ] Entregar el enlace del repositorio, la etiqueta y el SHA.
- [ ] Confirmar que la entrega fue recibida correctamente.

### Observaciones

El proyecto fue desarrollado individualmente. La revisión técnica y la instalación desde una copia nueva fueron realizadas por el autor. No se realizó una revisión independiente por otro integrante.

El video tiene una duración de 17 minutos y 31 segundos y se entregará directamente mediante Blackboard. No se incluye en GitHub debido a su tamaño.