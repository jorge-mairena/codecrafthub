# CodeCraftHub - Plataforma de Aprendizaje Personalizado

## Descripción general

CodeCraftHub es una aplicación backend REST desarrollada con Java y Spring Boot que permite a los desarrolladores gestionar los cursos que desean aprender.

La aplicación permite registrar cursos, consultar su información, actualizar su progreso y eliminarlos. Los datos se almacenan en un archivo JSON (`courses.json`), sin necesidad de utilizar una base de datos.

## Características principales

- Crear nuevos cursos.
- Consultar todos los cursos registrados.
- Consultar un curso específico mediante su ID.
- Actualizar la información de un curso.
- Eliminar cursos.
- Validar los campos obligatorios y los estados permitidos.
- Generar automáticamente identificadores y fechas de creación.
- Almacenar los datos localmente en un archivo JSON.
- Consultar estadísticas de los cursos.
- Buscar cursos por nombre o descripción.

## Tecnologías utilizadas

- **Java 17**
- **Spring Boot 3.2.0**
- **Spring Web**
- **Jackson** para el procesamiento de archivos JSON.
- **Maven** para la gestión de dependencias y construcción del proyecto.

## Requisitos previos

Antes de ejecutar la aplicación, asegúrate de tener instalado:

- Java Development Kit (JDK) 17 o superior.
- Apache Maven.
- Git (opcional, para clonar el repositorio).

Puedes verificar las instalaciones con:

```bash
java -version
mvn -version
```

## Instalación y ejecución

### 1. Obtener el proyecto

Clona el repositorio o descarga el código fuente del proyecto.

```bash
git clone <repository-url>
```

Accede al directorio del proyecto:

```bash
cd codecrafthub
```

### 2. Compilar el proyecto

Ejecuta el siguiente comando para compilar y verificar el proyecto:

```bash
mvn clean package
```

### 3. Ejecutar la aplicación

Inicia el servidor Spring Boot:

```bash
mvn spring-boot:run
```

La aplicación estará disponible en:

```text
http://localhost:8080
```

### 4. Almacenamiento de datos

Los cursos se almacenan en el archivo `courses.json`.

Si el archivo no existe, la aplicación lo crea automáticamente cuando necesita cargar los cursos por primera vez.

El archivo se genera en el directorio de trabajo desde el que se ejecuta la aplicación.

## Modelo de datos

Cada curso contiene los siguientes campos:

| Campo | Tipo | Descripción |
|---|---|---|
| `id` | Integer | Identificador autogenerado. |
| `name` | String | Nombre del curso. |
| `description` | String | Descripción del curso. |
| `target_date` | String | Fecha objetivo en formato `YYYY-MM-DD`. |
| `status` | String | Estado actual del curso. |
| `created_at` | String | Fecha y hora de creación autogenerada. |

Los estados permitidos son:

- `Not Started`
- `In Progress`
- `Completed`

Ejemplo de un curso en formato JSON:

```json
{
  "id": 1,
  "name": "Java y Spring Boot",
  "description": "Aprender desarrollo backend con Java y Spring Boot",
  "target_date": "2027-06-30",
  "status": "Not Started",
  "created_at": "2026-12-10 20:08:26"
}
```

## API REST - Endpoints

La API utiliza el prefijo `/api/courses` para gestionar los cursos.

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/courses` | Obtener todos los cursos. |
| GET | `/api/courses/{id}` | Obtener un curso por ID. |
| POST | `/api/courses` | Crear un nuevo curso. |
| PUT | `/api/courses/{id}` | Actualizar un curso. |
| DELETE | `/api/courses/{id}` | Eliminar un curso. |
| GET | `/api/courses/stats` | Consultar estadísticas. |
| GET | `/api/courses/search?q={query}` | Buscar cursos. |

### 1. Obtener todos los cursos

**GET** `/api/courses`

```bash
curl http://localhost:8080/api/courses
```

Ejemplo de respuesta:

```json
{
  "success": true,
  "count": 1,
  "courses": [
    {
      "id": 1,
      "name": "Java y Spring Boot",
      "description": "Aprender desarrollo backend con Java y Spring Boot",
      "target_date": "2027-06-30",
      "status": "Not Started",
      "created_at": "2026-12-10 20:08:26"
    }
  ]
}
```

### 2. Obtener un curso por ID

**GET** `/api/courses/{id}`

```bash
curl http://localhost:8080/api/courses/1
```

### 3. Crear un curso

**POST** `/api/courses`

```bash
curl -X POST http://localhost:8080/api/courses \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Python Basics",
    "description": "Learn Python fundamentals",
    "target_date": "2027-06-30",
    "status": "Not Started"
  }'
```

El identificador y la fecha de creación son generados automáticamente por la aplicación.

### 4. Actualizar un curso

**PUT** `/api/courses/{id}`

Permite actualizar los campos del curso. Se pueden enviar únicamente los campos que se desean modificar.

Ejemplo para actualizar el estado:

```bash
curl -X PUT http://localhost:8080/api/courses/1 \
  -H "Content-Type: application/json" \
  -d '{
    "status": "In Progress"
  }'
```

### 5. Eliminar un curso

**DELETE** `/api/courses/{id}`

```bash
curl -X DELETE http://localhost:8080/api/courses/1
```

### 6. Consultar estadísticas

**GET** `/api/courses/stats`

```bash
curl http://localhost:8080/api/courses/stats
```

Permite consultar el total de cursos y su distribución según el estado.

### 7. Buscar cursos

**GET** `/api/courses/search?q={query}`

```bash
curl "http://localhost:8080/api/courses/search?q=Java"
```

La búsqueda permite encontrar cursos por nombre o descripción.

## Validaciones y manejo de errores

La aplicación contempla las siguientes condiciones:

- Los campos obligatorios deben estar presentes al crear un curso.
- El estado debe corresponder a uno de los valores permitidos.
- Las consultas y operaciones sobre cursos inexistentes devuelven un error.
- Los errores de procesamiento y almacenamiento de datos se manejan desde la aplicación.

Las respuestas incluyen un indicador `success` para identificar si una operación se ejecutó correctamente.

## Estructura del proyecto

```text
codecrafthub/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── codecrafthub/
│       │           ├── CodeCraftHubApplication.java
│       │           ├── controller/
│       │           │   └── CourseController.java
│       │           ├── model/
│       │           │   └── Course.java
│       │           └── service/
│       │               └── CourseService.java
│       └── resources/
│           └── application.properties
├── courses.json
├── pom.xml
└── README.md
```

## Solución de problemas

**El puerto 8080 está ocupado**

Verifica que ninguna otra aplicación esté utilizando el puerto configurado en `application.properties`.

**No se encuentra Java o Maven**

Comprueba que JDK 17 o superior y Maven estén instalados y configurados correctamente en el sistema.

**Problema: `JAVA_HOME` no está configurado**

**Solución:** Establece la variable de entorno `JAVA_HOME` en la ruta de instalación de tu JDK.

**Problemas al compilar**

Ejecuta:

```bash
mvn clean package
```

Revisa los mensajes de error que proporciona Maven para identificar posibles problemas de compilación o dependencias.

**No se encuentran los cursos**

Comprueba que `courses.json` exista en el directorio de trabajo de la aplicación y que su contenido sea un JSON válido.

---

## Licencia

Este proyecto fue desarrollado con fines educativos como parte del proyecto final del curso de Inteligencia Artificial Generativa.