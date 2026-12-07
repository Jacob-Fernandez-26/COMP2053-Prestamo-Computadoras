# Sistema de préstamo de computadoras

## 1. Información del proyecto

- **Universidad:** Universidad Interamericana de Puerto Rico, Recinto de Arecibo.
- **Curso:** COMP 2053 — Integrat Web Dev.
- **Proyecto:** Proyecto Final Full-Stack.
- **Opción seleccionada:** B — Préstamo de computadoras.
- **Estudiante:** Jacob Fernandez Gochez.
- **Modalidad:** Individual.
- **Fecha de entrega:** 8 de diciembre de 2026.

## 2. Descripción del proyecto

El proyecto consiste en una aplicación web Full-Stack para administrar el préstamo y la reservación de computadoras. La aplicación permite registrar personas, consultar la disponibilidad de los equipos, crear reservas, cancelar reservas futuras y visualizar un resumen diario de la utilización de las computadoras.

El sistema integra una interfaz web desarrollada con HTML, CSS y JavaScript, un servidor Backend desarrollado con Python y Flask, y una base de datos relacional MariaDB. La comunicación entre el Frontend y el Backend se realiza mediante solicitudes AJAX a una API REST utilizando datos en formato JSON.

La aplicación está diseñada como un prototipo educativo de uso local para una persona operadora y utiliza exclusivamente datos ficticios.

## 3. Objetivos

- Integrar el Frontend, Backend y una base de datos relacional.
- Implementar una API REST para administrar personas, recursos y reservas.
- Consultar la disponibilidad de computadoras mediante solicitudes AJAX.
- Evitar conflictos de reservaciones mediante validaciones y restricciones de la base de datos.
- Presentar un resumen diario de la utilización de los equipos.
- Implementar una interfaz adaptable, clara y accesible.
- Verificar el funcionamiento mediante pruebas automatizadas y manuales.

## 4. Tecnologías utilizadas

| Tecnología | Versión o descripción |
|---|---|
| Python | 3.13.9 |
| Flask | 3.1.2 |
| Flask-SQLAlchemy | 3.1.1 |
| SQLAlchemy | 2.0.44 |
| MariaDB | 10.11.20 |
| PyMySQL | 1.1.2 |
| python-dotenv | 1.2.1 |
| pytest | 8.4.2 |
| HTML | HTML5 |
| CSS | CSS3 |
| JavaScript | JavaScript y Fetch API |
| HeidiSQL | 12.21.0.7344 |
| Visual Studio Code | Editor de código |
| Git y GitHub | Control de versiones |
| Google Chrome | Navegador utilizado para las pruebas |
| Windows PowerShell | Ejecución de comandos y pruebas de la API |

Las dependencias de Python se encuentran especificadas en el archivo `codigo/requirements.txt`.

## 5. Arquitectura de la aplicación

La aplicación utiliza una arquitectura dividida en tres capas:

### Frontend

Responsable de presentar la interfaz gráfica, recibir los datos introducidos por la persona operadora y mostrar los resultados de las solicitudes realizadas al servidor.

Archivos principales:

- `templates/index.html`
- `static/styles.css`
- `static/app.js`

### Backend

Responsable de procesar las solicitudes HTTP, validar los datos, aplicar las reglas del negocio, administrar las transacciones y devolver respuestas en formato JSON.

Archivos principales:

- `app.py`
- `models.py`

### Base de datos

Responsable de almacenar las personas, computadoras y reservas de manera persistente, aplicando restricciones de integridad y evitando reservaciones duplicadas.

Motor utilizado: MariaDB 10.11.20.

Base de datos: `fullstack_equipos`.

Script de instalación: `codigo/sql/equipos.sql`.

## 6. Modelo de base de datos

La base de datos contiene exactamente tres tablas.

### Tabla personas

| Campo | Descripción |
|---|---|
| id | Identificador único de la persona. |
| nombre | Nombre de la persona solicitante. |
| email | Correo electrónico único. |

### Tabla recursos

| Campo | Descripción |
|---|---|
| id | Identificador único del recurso. |
| nombre | Nombre único de la computadora. |
| categoria | Tipo o categoría del equipo. |

### Tabla reservas

| Campo | Descripción |
|---|---|
| id | Identificador único de la reserva. |
| persona_id | Clave foránea relacionada con personas. |
| recurso_id | Clave foránea relacionada con recursos. |
| inicio | Fecha y hora de inicio de la reserva. |
| motivo | Motivo de la reservación. |

Las relaciones entre las tablas son de uno a muchos. Una persona puede realizar múltiples reservas y una computadora puede estar asociada con múltiples reservas en diferentes horarios.

Se utilizan restricciones de unicidad para impedir que una persona o computadora tenga más de una reserva en el mismo bloque de tiempo.

## 7. Catálogo de computadoras

| Computadora | Categoría |
|---|---|
| Laptop EQ001 | Windows |
| Laptop EQ002 | Linux |
| Laptop EQ003 | Windows |
| Laptop EQ004 | Linux |

Se añadió Laptop EQ004 como cuarto recurso del proyecto.

Cada computadora dispone de nueve bloques diarios de 60 minutos, para una capacidad total de 36 bloques diarios.

## 8. Reglas del negocio

- Las reservas tienen una duración de 60 minutos.
- Los bloques comienzan desde las 08:00 hasta las 16:00.
- El último bloque termina a las 17:00.
- Se utiliza la hora local de Puerto Rico.
- Solo se permiten reservaciones futuras.
- Las reservaciones pueden realizarse hasta 30 días en adelante.
- Una computadora no puede tener dos reservas en el mismo horario.
- Una persona no puede reservar dos computadoras en el mismo horario.
- Los correos electrónicos deben ser únicos y normalizados.
- El nombre debe contener entre 2 y 80 caracteres.
- El correo electrónico puede contener hasta 120 caracteres.
- El motivo debe contener entre 5 y 200 caracteres.
- Solo se permite cancelar reservas futuras.
- La cancelación elimina el registro y libera el bloque correspondiente.

## 9. Requisitos de instalación

- Python 3.11 o posterior.
- MySQL 8.4 o MariaDB 10.11 o posterior.
- Un cliente para administrar la base de datos.
- Un navegador web moderno.
- Git.
- Una terminal de comandos.

Para el desarrollo de este proyecto se utilizó MariaDB 10.11.20 configurado en el puerto 3307. Esta configuración permitió mantener una instalación existente de XAMPP sin conflictos entre los servicios de base de datos.

## 10. Instalación y configuración

### Paso 1. Clonar el repositorio

Ejecutar los siguientes comandos:

```powershell
git clone https://github.com/Jacob-Fernandez-26/COMP2053-Prestamo-Computadoras.git
cd COMP2053-Prestamo-Computadoras
cd codigo
```

El acceso al repositorio privado requiere los permisos correspondientes.

### Paso 2. Crear el entorno virtual

```powershell
py -m venv .venv
```

### Paso 3. Instalar las dependencias

```powershell
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### Paso 4. Crear la base de datos

Iniciar el servicio de MariaDB y establecer una conexión mediante una cuenta administradora utilizando HeidiSQL u otro cliente SQL.

Abrir y ejecutar el archivo:

```text
sql/equipos.sql
```

Este archivo crea la base de datos `fullstack_equipos`, las tres tablas correspondientes y los datos ficticios iniciales.

La instalación inicial contiene dos personas, cuatro computadoras y ninguna reserva.

El script debe ejecutarse sobre una instalación nueva. No debe ejecutarse nuevamente sobre una base de datos existente que contenga información que se desee conservar.

### Paso 5. Configurar el usuario de la aplicación

Crear una copia local del script de configuración del usuario:

```powershell
Copy-Item .\sql\usuario_app.sql .\sql\usuario_app.local.sql
```

Editar la copia local para establecer una contraseña propia y configurar los permisos correspondientes a la base de datos `fullstack_equipos`.

Ejecutar el script modificado mediante la cuenta administradora.

La cuenta de la aplicación utiliza únicamente los permisos necesarios:

- SELECT
- INSERT
- DELETE

El archivo `usuario_app.local.sql` no debe incluirse en el repositorio.

### Paso 6. Configurar las variables de entorno

Crear una copia del archivo de ejemplo:

```powershell
Copy-Item .env.example .env
```

Configurar el archivo `.env` con los siguientes valores:

```env
PROYECTO=equipos
DB_HOST=127.0.0.1
DB_PORT=3307
DB_NAME=fullstack_equipos
DB_USER=fullstack_app
DB_PASSWORD=REEMPLAZAR_CON_CONTRASENA_LOCAL
```

El puerto debe coincidir con el utilizado por la instalación de MariaDB. Si se utiliza el puerto predeterminado 3306, se debe modificar el valor correspondiente.

La contraseña debe coincidir con la establecida para el usuario de la aplicación.

El archivo `.env` contiene información privada y no debe publicarse en GitHub.

### Paso 7. Ejecutar la aplicación

Desde la carpeta `codigo`, ejecutar:

```powershell
.venv\Scripts\python.exe -m flask --app app:create_app run
```

Abrir la siguiente dirección en el navegador:

```text
http://127.0.0.1:5000
```

La aplicación debe presentar el panel de préstamo de computadoras.

## 11. Funcionalidades de la aplicación

### Registrar una persona

Permite registrar una persona ficticia mediante su nombre y correo electrónico. El sistema valida los datos y evita correos duplicados.

### Crear una reserva

Permite seleccionar una persona, computadora, fecha, horario disponible y motivo de la reservación.

### Consultar disponibilidad

Presenta los bloques de tiempo disponibles, ocupados o transcurridos para la computadora y fecha seleccionadas.

### Consultar y cancelar reservas

Permite visualizar las reservas correspondientes a una fecha y cancelar aquellas que todavía no han comenzado.

### Filtrar por computadora

Permite seleccionar todas las computadoras o una computadora específica para consultar sus reservas.

El filtro afecta exclusivamente la lista de reservas y no modifica el resumen diario general.

### Resumen diario

Presenta la cantidad total de reservas, la capacidad diaria, el porcentaje de utilización y la distribución de reservas por computadora.

La fórmula utilizada es:

```text
Porcentaje = (Total de reservas / Capacidad diaria) × 100
```

Por ejemplo, una reserva entre 36 bloques diarios representa aproximadamente un 2.8 % de utilización.

## 12. Endpoints de la API REST

| Método | Endpoint | Función |
|---|---|---|
| GET | /api/personas | Consultar personas registradas. |
| POST | /api/personas | Registrar una persona. |
| GET | /api/recursos | Consultar las computadoras. |
| GET | /api/disponibilidad | Consultar los bloques de una computadora y fecha. |
| GET | /api/reservas | Consultar las reservas por fecha y recurso opcional. |
| POST | /api/reservas | Crear una reserva. |
| DELETE | /api/reservas/ID | Cancelar una reserva futura. |
| GET | /api/resumen | Consultar el resumen diario general. |

Las solicitudes POST utilizan objetos JSON y el encabezado `Content-Type: application/json`.

### Códigos de estado HTTP

| Código | Significado |
|---|---|
| 200 | Consulta realizada correctamente. |
| 201 | Registro creado correctamente. |
| 204 | Reserva cancelada correctamente. |
| 400 | Datos inválidos. |
| 404 | Registro o relación inexistente. |
| 409 | Conflicto o registro duplicado. |
| 503 | Fallo de conexión o disponibilidad de la base de datos. |

## 13. Personalizaciones realizadas

Durante el desarrollo se realizaron las siguientes adaptaciones al código de referencia:

- Incorporación de una cuarta computadora: Laptop EQ004, categoría Linux.
- Adaptación de los textos de la interfaz al préstamo de computadoras.
- Implementación de un filtro de reservas por computadora.
- Incorporación de la opción Todos en el filtro.
- Presentación del nombre y categoría de las computadoras.
- Separación de los parámetros de consulta de las reservas y del resumen diario.
- Incorporación de un mensaje específico cuando la computadora seleccionada no tiene reservas.
- Personalización de los estilos visuales de la aplicación.
- Incorporación de una prueba automatizada propia para verificar la capacidad de cuatro computadoras.

## 14. Decisión de diseño UX/UI

Se modificó la apariencia de la interfaz para mejorar la organización visual, la claridad y la experiencia de uso.

Se utilizaron tarjetas para separar las funciones principales, un encabezado azul oscuro, fondos claros, bordes redondeados y una jerarquía visual consistente.

Los botones principales utilizan el color azul, mientras que los botones de cancelación utilizan el color rojo para distinguir una acción que elimina una reserva. Las acciones también se identifican mediante etiquetas textuales, por lo que su significado no depende exclusivamente del color.

El resumen diario se presenta en un bloque destacado y las estadísticas de cada computadora se muestran de manera individual.

La interfaz conserva su diseño adaptable, permitiendo organizar los formularios en una columna para pantallas estrechas y en dos columnas para pantallas amplias.

## 15. Seguridad e integridad de los datos

El proyecto incorpora las siguientes medidas:

- Validación de datos en el Backend.
- Normalización de correos electrónicos.
- Restricciones de unicidad.
- Claves primarias y foráneas.
- Consultas mediante SQLAlchemy.
- Manejo de errores y recuperación de transacciones mediante rollback.
- Permisos limitados para el usuario de la base de datos.
- Exclusión de credenciales privadas del repositorio.
- Presentación de los datos introducidos por el usuario mediante textContent, evitando su interpretación como código HTML.

Estas medidas contribuyen a proteger la integridad de los datos dentro del alcance educativo del proyecto.

## 16. Pruebas realizadas

### Pruebas automatizadas

Para ejecutar las pruebas:

```powershell
.venv\Scripts\python.exe -m pytest -v
```

Resultado final obtenido:

```text
24 passed in 1.16s
```

| Resultado | Cantidad |
|---|---:|
| Pruebas originales aprobadas | 23 |
| Prueba propia aprobada | 1 |
| Total de pruebas aprobadas | 24 |
| Pruebas fallidas | 0 |

Las pruebas automatizadas utilizan SQLite en memoria y un reloj fijo. No modifican la base de datos MariaDB del proyecto.

### Prueba automatizada propia

Se incorporó la función `test_capacidad_cuatro_computadoras` en el archivo `codigo/tests/test_app.py`.

Esta prueba verifica:

- La existencia de cuatro computadoras.
- La capacidad de 36 bloques diarios.
- La creación de una reserva para la cuarta computadora.
- El cálculo correcto del porcentaje de utilización.
- El funcionamiento del filtro por computadora.
- La cancelación de la reserva.
- La actualización del resumen diario después de cancelar.

### Pruebas manuales

También se realizaron pruebas de integración utilizando MariaDB, PowerShell, HeidiSQL y Google Chrome.

Se verificaron las funcionalidades principales, los conflictos de reservaciones, la concurrencia, la recuperación después de errores, la conservación de datos, el diseño adaptable y la navegación mediante teclado.

El registro detallado de las pruebas se encuentra en:

[Registro de pruebas](documentacion/pruebas.md)

Las verificaciones de accesibilidad realizadas corresponden al alcance educativo del proyecto y no constituyen una auditoría completa de accesibilidad.

## 17. Estructura principal del proyecto

```text
COMP2053-Prestamo-Computadoras/
├── README.md
├── codigo/
│   ├── app.py
│   ├── models.py
│   ├── requirements.txt
│   ├── .env.example
│   ├── .gitignore
│   ├── templates/
│   │   └── index.html
│   ├── static/
│   │   ├── app.js
│   │   └── styles.css
│   ├── sql/
│   │   ├── equipos.sql
│   │   └── usuario_app.sql
│   └── tests/
│       └── test_app.py
├── documentacion/
│   └── pruebas.md
├── instrucciones/
└── plantillas/
```

Se presenta la estructura principal correspondiente a la variante seleccionada. El repositorio también puede conservar otros materiales de referencia del curso.

## 18. Limitaciones del proyecto

- Es un prototipo educativo de ejecución local.
- No incluye autenticación ni administración de cuentas de acceso.
- Las personas registradas representan solicitantes, no usuarios autenticados.
- No incluye multas, asistencia ni notificaciones automáticas.
- No conserva un historial de reservas canceladas.
- Las reservas tienen una duración fija de 60 minutos.
- No está diseñado para su publicación como servicio de producción.
- El desarrollo y las pruebas fueron realizados individualmente.

## 19. Fuentes y código reutilizado

El proyecto se desarrolló utilizando como punto de partida el código de referencia y los materiales educativos proporcionados por el profesor del curso COMP 2053.

Repositorio original de referencia:

https://github.com/javierdastas/comp2053

Se conservaron las funcionalidades principales de la arquitectura original y se realizaron las adaptaciones correspondientes a la opción de préstamo de computadoras, incluyendo el cuarto recurso, el filtro de reservas, las modificaciones visuales y la prueba automatizada propia.

Se utilizó ChatGPT como herramienta de asistencia para la comprensión de instrucciones, revisión de código, resolución de errores, preparación de pruebas y organización de la documentación. La implementación, ejecución y recopilación de evidencias se realizaron en el entorno local del estudiante.

## 20. Autor y repositorio

**Jacob Fernandez Gochez**

Universidad Interamericana de Puerto Rico, Recinto de Arecibo.

Curso COMP 2053 — Integrat Web Dev.

Proyecto realizado en modalidad individual.

Repositorio del proyecto:

https://github.com/Jacob-Fernandez-26/COMP2053-Prestamo-Computadoras

## Presentación final y evidencias de entrega

La presentación final incluye una explicación de la arquitectura Fullstack, el modelo de datos, la API REST, las funcionalidades de la aplicación, las pruebas realizadas, las decisiones de UX/UI y las contribuciones individuales.

La demostración fue grabada mediante OBS Studio y tiene una duración de 17 minutos y 31 segundos. Los subtítulos se generaron mediante Microsoft Clipchamp y se prepararon en formato WebVTT junto con la transcripción correspondiente.

### Archivos de presentación

- [Presentación PowerPoint](presentacion/resumen.pptx)
- [Transcripción](presentacion/transcripcion.txt)
- [Subtítulos](presentacion/subtitulos.vtt)
- [Índice de documentación](documentacion/README.md)

El video MP4 se entrega directamente mediante Blackboard. Debido a su tamaño, se excluye del repositorio GitHub mediante el archivo `.gitignore`.

### Control de versiones

- Rama principal: `main`.
- [Pull Request #1](https://github.com/Jacob-Fernandez-26/COMP2053-Prestamo-Computadoras/pull/1).
- Commit de implementación: `a2dc8d0`.
- Commit de integración: `8c92d12`.
- Etiqueta de entrega prevista: `v1.0-entrega`.

El SHA definitivo de la versión de entrega se proporcionará mediante Blackboard después de publicar el último commit y crear la etiqueta correspondiente.