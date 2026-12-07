
# Diagrama entidad-relación (ERD)

## 1. Información general

- Proyecto: Opción B - Préstamo de computadoras.
- Curso: COMP2053 - Integrat Web Dev.
- Autor: Jacob Fernandez Gochez.
- Modalidad: Individual.
- Motor de base de datos: MariaDB 10.11.20.
- Base de datos: fullstack_equipos.
- Motor de almacenamiento: InnoDB.

## 2. Diagrama de la base de datos

![Diagrama entidad-relación](diagrama_datos.png)

## 3. Descripción del modelo relacional

La base de datos está compuesta exactamente por tres tablas:
personas, recursos y reservas.

### Tabla personas

Almacena la información de las personas solicitantes.

| Campo | Tipo de dato | Restricciones |
|---|---|---|
| id | INT | PK, AUTO_INCREMENT, NOT NULL |
| nombre | VARCHAR(80) | NOT NULL |
| email | VARCHAR(120) | UNIQUE, NOT NULL |

### Tabla recursos

Almacena el catálogo de computadoras disponibles.

| Campo | Tipo de dato | Restricciones |
|---|---|---|
| id | INT | PK, AUTO_INCREMENT, NOT NULL |
| nombre | VARCHAR(80) | UNIQUE, NOT NULL |
| categoria | VARCHAR(60) | NOT NULL |

### Tabla reservas

Almacena las reservaciones realizadas por las personas.

| Campo | Tipo de dato | Restricciones |
|---|---|---|
| id | INT | PK, AUTO_INCREMENT, NOT NULL |
| persona_id | INT | FK, NOT NULL |
| recurso_id | INT | FK, NOT NULL |
| inicio | DATETIME | NOT NULL |
| motivo | VARCHAR(200) | NOT NULL |

## 4. Relaciones entre las tablas

### Personas y reservas (1:N)

Una persona puede tener cero o múltiples reservas.
Cada reserva pertenece a una sola persona.

Clave foránea:

reservas.persona_id → personas.id

### Recursos y reservas (1:N)

Una computadora puede tener cero o múltiples reservas
en diferentes horarios. Cada reserva corresponde a
una sola computadora.

Clave foránea:

reservas.recurso_id → recursos.id

## 5. Restricciones de integridad

| Restricción | Campos | Propósito |
|---|---|---|
| uq_persona_email | email | Evitar correos duplicados |
| uq_recurso_nombre | nombre | Evitar recursos duplicados |
| uq_recurso_inicio | recurso_id, inicio | Evitar reservas simultáneas de una computadora |
| uq_persona_inicio | persona_id, inicio | Evitar reservas simultáneas de una persona |

Las restricciones de unicidad permiten prevenir conflictos
de reservaciones, incluso cuando se reciben solicitudes
concurrentes.

La base de datos utiliza el conjunto de caracteres utf8mb4
y la intercalación utf8mb4_unicode_ci.

## 6. Catálogo inicial de computadoras

| Computadora | Categoría |
|---|---|
| Laptop EQ001 | Windows |
| Laptop EQ002 | Linux |
| Laptop EQ003 | Windows |
| Laptop EQ004 | Linux |

La computadora Laptop EQ004 fue incorporada como parte
de las personalizaciones realizadas al proyecto.

## 7. Capacidad diaria

Cada computadora dispone de nueve bloques diarios
de 60 minutos.

- Cantidad de computadoras: 4.
- Bloques diarios por computadora: 9.
- Capacidad diaria total: 36 bloques.

Capacidad diaria = 4 x 9 = 36 bloques.

## 8. Leyenda

- PK: Primary Key (clave primaria).
- FK: Foreign Key (clave foránea).
- UNIQUE: Restricción de unicidad.
- NOT NULL: Campo obligatorio.
- AUTO_INCREMENT: Identificador autoincremental.
- 1:N: Relación de uno a muchos.

## 9. Conclusión

El modelo relacional permite administrar el préstamo de
computadoras mediante una estructura de tres tablas.
Las claves primarias, claves foráneas y restricciones de
unicidad garantizan la integridad de los registros y
permiten prevenir conflictos de reservaciones.

La estructura también permite consultar la disponibilidad,
filtrar las reservas por computadora y calcular las
estadísticas de utilización diaria.

## 10. Script de implementación

[Script SQL de la base de datos](../codigo/sql/equipos.sql)
