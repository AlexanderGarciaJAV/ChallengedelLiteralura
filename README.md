# LiterAlura

Aplicación de consola en Java y Spring Boot que busca libros en la API pública de Gutendex, los guarda en PostgreSQL y permite consultarlos por idioma, autor y popularidad. Challenge del programa Oracle Next Education (ONE) con Alura Latam.

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-Hibernate-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Base_de_datos-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Jackson](https://img.shields.io/badge/Jackson-JSON-1F6FEB?style=for-the-badge)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

## Descripción

LiterAlura es un catálogo personal de libros. El usuario busca un título desde un menú en consola, la aplicación consulta la API de Gutendex (https://gutendex.com/books/), convierte la respuesta JSON y guarda el primer resultado junto con su autor en la base de datos. Después se puede consultar el catálogo local sin volver a llamar a la API.

## Funcionalidades principales

El menú de la aplicación ofrece siete opciones:

| Opción | Acción |
|---|---|
| 1 | Buscar un libro nuevo por título en Gutendex y guardarlo (evita duplicados) |
| 2 | Mostrar los libros guardados |
| 3 | Buscar libros por idioma (código de dos letras, por ejemplo `en`, `fr`, `es`) con estadísticas de descargas: cantidad, mínimo, máximo, total y promedio |
| 4 | Buscar autores vivos en un año determinado |
| 5 | Mostrar todos los autores con sus libros |
| 6 | Mostrar el top 5 de libros más descargados |
| 7 | Salir |

- Validación de la entrada del menú, del código de idioma y del año.
- Autores únicos por nombre y relación uno a muchos entre autor y libros.

## Tecnologías

- Java 17 y Spring Boot 3.4.0 (ejecución como `CommandLineRunner`).
- Spring Data JPA con Hibernate y PostgreSQL.
- `HttpClient` de Java para consumir la API y Jackson para convertir el JSON.
- Maven (incluye Maven Wrapper).

## Arquitectura del proyecto

```text
LiterAlura_Jav/src/main/java/com/literatura/
├── LiteraturaApplication.java   punto de entrada (CommandLineRunner)
├── console/DriverLiteratura.java menú y flujo de la aplicación
├── dto/                          ApiResponse, BookDto, AuthorDto (records de la API)
├── models/                       entidades Book y Author
├── respository/                  BookRepository y AuthorRepository
└── service/
    ├── ConsumerApi.java          cliente HTTP hacia Gutendex
    ├── Adapter.java / IAdapter.java conversión de JSON a objetos
    ├── BookService.java
    └── AuthorSerivece.java
```

## Cómo ejecutarlo

Requisitos: JDK 17, Maven (o el wrapper incluido) y PostgreSQL.

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/AlexanderGarciaJAV/ChallengedelLiteralura.git
   cd ChallengedelLiteralura/LiterAlura_Jav
   ```

2. Crear la base de datos en PostgreSQL:

   ```sql
   CREATE DATABASE db_literatura;
   ```

3. Revisar `src/main/resources/application.properties` y ajustar usuario y clave de PostgreSQL a su entorno. La conexión por defecto es `jdbc:postgresql://localhost:5432/db_literatura` y las tablas se crean con `spring.jpa.hibernate.ddl-auto=update`.

4. Ejecutar la aplicación (requiere conexión a internet para buscar libros nuevos):

   ```bash
   ./mvnw spring-boot:run
   ```

## Lo que aprendí

- Consumir una API REST externa con `HttpClient` y mapear el JSON con Jackson y records.
- Modelar una relación autor-libro con JPA y consultas derivadas y con `@Query` (por ejemplo, autores vivos en un año).
- Usar `Collectors.summarizingDouble` para calcular estadísticas de descargas por idioma.
- Estructurar una aplicación de consola por capas (consola, servicios, repositorios y modelos) sobre Spring Boot.
- Manejar entradas inválidas del usuario sin que la aplicación se detenga.

## Créditos

Challenge LiterAlura del programa Oracle Next Education (ONE), en alianza con Alura Latam. Datos de libros: Gutendex, API sobre el catálogo de Project Gutenberg.

## Autor

**Javier Alexander García Mariño**, desarrollador full-stack.

- Portafolio: https://alexandergarciajav.github.io/CVJavierGarcia/
- LinkedIn: https://www.linkedin.com/in/javieralexandergarcia
- GitHub: https://github.com/AlexanderGarciaJAV
- Correo: javiergarcia200418@gmail.com
