# Documentación del proyecto final — COMP2053

## Préstamo de computadoras

**Autor:** Jacob Fernandez Gochez
**Curso:** COMP2053 — Integrat Web Dev
**Institución:** Universidad Interamericana de Puerto Rico, Recinto de Arecibo
**Modalidad:** Proyecto individual
**Proyecto seleccionado:** Opción B — Préstamo de computadoras

## 1. Descripción del proyecto

El proyecto consiste en una aplicación web Fullstack para gestionar el préstamo de computadoras mediante reservas de una hora. Permite registrar estudiantes, consultar la disponibilidad de equipos, crear y cancelar reservas, prevenir conflictos de horarios y visualizar un resumen diario de utilización.

## 2. Documentación técnica

- [README principal del proyecto](../README.md)
- [Instrucciones de instalación](../instrucciones/02-INSTALACION.md)
- [Código fuente](../codigo/)
- [Script SQL de la variante seleccionada](../codigo/sql/equipos.sql)
- [Descripción del modelo de datos](diagrama.md)
- [Diagrama entidad-relación](diagrama_datos.png)
- [Bitácora de desarrollo](bitacora.md)
- [Plan y resultados de pruebas](pruebas.md)
- [Ficha de entrega](ficha_entrega.md)
- [Lista de verificación](lista_entrega.md)

## 3. Presentación y evidencia audiovisual

- [Presentación PowerPoint](../presentacion/resumen.pptx)
- [Transcripción de la presentación](../presentacion/transcripcion.txt)
- [Subtítulos en formato WebVTT](../presentacion/subtitulos.vtt)

La grabación de la presentación tiene una duración aproximada de 17 minutos y 31 segundos. El archivo de video se entrega directamente mediante Blackboard y se excluye del repositorio GitHub debido a su tamaño.

## 4. Resultados del desarrollo

- Cuatro computadoras disponibles para reservación.
- Tres tablas relacionadas mediante claves primarias y foráneas.
- Capacidad diaria de 36 bloques de reservación.
- Validación de datos y prevención de reservas duplicadas.
- Filtro de reservas por computadora.
- Interfaz adaptable a diferentes tamaños de pantalla.
- 24 pruebas automatizadas aprobadas.
- Verificación de instalación desde una copia nueva del repositorio.
- Pull Request de implementación integrado a la rama principal.

## 5. Repositorio y control de versiones

Repositorio:

https://github.com/Jacob-Fernandez-26/COMP2053-Prestamo-Computadoras

Pull Request de implementación:

https://github.com/Jacob-Fernandez-26/COMP2053-Prestamo-Computadoras/pull/1

Etiqueta de entrega prevista: `v1.0-entrega`.

El SHA definitivo se proporcionará en Blackboard después de realizar el último commit y crear la etiqueta correspondiente.

## 6. Consideraciones

El sistema constituye un prototipo educativo que utiliza datos ficticios. No incluye autenticación de usuarios ni administración de la entrega física de computadoras.

El desarrollo se realizó individualmente. Las comprobaciones de instalación y las revisiones técnicas fueron realizadas por el autor, sin revisión independiente de otro integrante.
