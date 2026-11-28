# URL Shortener Service

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.1-brightgreen)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-21-blue)](https://www.oracle.com/java/technologies/downloads/)
[![Gradle](https://img.shields.io/badge/Gradle-9.2.1-blue)](https://gradle.org/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-orange)](https://www.mysql.com/)

A simple URL-shortening web application built with Spring Boot, Spring Data JPA, Thymeleaf, and MySQL. It provides a responsive browser interface for generating shareable short links and redirecting short codes to their original URLs.

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Database Setup](#database-setup)
- [Configuration](#configuration)
- [Run the Application](#run-the-application)
- [Using the Application](#using-the-application)
- [Routes](#routes)
- [Build and Test](#build-and-test)
- [Current Limitations](#current-limitations)
- [Security Notes](#security-notes)
- [Contributing](#contributing)

## Features

- Generate a random six-character Base62 short code
- Reuse the existing short code when shortening the same URL
- Persist URLs and short codes in MySQL
- Redirect short links to their original destinations
- Validate URL input on the server and in the browser
- Retry short-code generation when a database collision occurs
- Copy generated short URLs to the clipboard
- Responsive Thymeleaf-based web interface

## How It Works

1. A user enters a URL in the web form.
2. The controller validates the request.
3. The service checks whether the original URL already exists.
4. If it does not exist, the service generates a random six-character code using Base62 characters.
5. The service retries up to 10 times if a generated code already exists.
6. JPA saves the mapping to the `short_urls` table.
7. Visiting `/<shortCode>` performs a database lookup and redirects to the original URL.

## Technology Stack

| Area | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.0.1 |
| Web | Spring MVC |
| Templates | Thymeleaf |
| Data | Spring Data JPA / Hibernate |
| Database | MySQL |
| Validation | Jakarta Validation / Hibernate Validator |
| Boilerplate reduction | Lombok |
| Build | Gradle 9.2.1 |
| Testing dependencies | Spring Boot Test, JUnit Platform |

## Project Structure

```text
URL-shortener-spring-demo/
├── src/main/java/com/example/URLShortenerService/
│   ├── UrlShortenerServiceApplication.java
│   ├── controller/
│   │   └── HomeController.java
│   ├── entity/
│   │   └── ShortUrl.java
│   ├── model/
│   │   ├── ShortenUrlRequest.java
│   │   └── ShortenUrlResponse.java
│   ├── repository/
│   │   └── ShortUrlRepository.java
│   ├── service/
│   │   └── UrlShortenerService.java
│   └── util/
│       └── ShortCodeGenerator.java
├── src/main/resources/
│   ├── application.properties
│   └── templates/
│       ├── index.html
│       └── result.html
├── gradle/wrapper/
├── build.gradle
├── settings.gradle
├── gradlew
└── gradlew.bat
```

## Prerequisites

- JDK 21
- MySQL 8 or a compatible MySQL server
- Network access for the first Gradle dependency download

## Database Setup

Start MySQL and create the database:

```sql
CREATE DATABASE urlshortener;
```

Spring Boot and Hibernate create or update the `short_urls` table automatically because `spring.jpa.hibernate.ddl-auto=update` is configured.

The entity uses the following data shape:

| Column | Description |
|---|---|
| `id` | Auto-generated primary key |
| `short_code` | Unique Base62 short code |
| `original_url` | Original URL |
| `created_at` | Record creation time |
| `expires_at` | Optional expiration time |

## Configuration

The default server and database settings are in [`application.properties`](src/main/resources/application.properties).

The application is most safely configured with environment variables instead of committing database credentials:

```bash
export SERVER_PORT=8081
export SPRING_DATASOURCE_URL="jdbc:mysql://localhost:3306/urlshortener"
export SPRING_DATASOURCE_USERNAME="<database-user>"
export SPRING_DATASOURCE_PASSWORD="<database-password>"
```

You can also override properties one time at launch:

```bash
./gradlew bootRun \
  --args='--server.port=8081 --spring.datasource.url=jdbc:mysql://localhost:3306/urlshortener --spring.datasource.username=<database-user> --spring.datasource.password=<database-password>'
```

The active JPA configuration uses `ddl-auto=update`, SQL logging, and the MySQL dialect.

## Run the Application

Clone the repository and enter the project directory:

```bash
git clone https://github.com/singhsanket143/URL-shortener-spring-demo.git
cd URL-shortener-spring-demo
```

Start the application on macOS or Linux:

```bash
./gradlew bootRun
```

Start the application on Windows:

```bat
gradlew.bat bootRun
```

Open:

```text
http://localhost:8081/
```

## Using the Application

1. Enter a complete URL, such as `https://example.com/documentation`.
2. Submit the form.
3. The result page content displays:
   - Generated short URL
   - Original URL
   - Short code
4. Copy the short URL or open it in a browser.
5. The application redirects the short code to the original URL.

## Routes

| Method | Route | Description | Response |
|---|---|---|---|
| `GET` | `/` | Display the URL-shortening form | HTML |
| `POST` | `/shorten` | Validate and shorten a URL | HTML |
| `GET` | `/{shortCode}` | Resolve a short code | Redirect or HTTP 404 |

Example:

```text
GET http://localhost:8081/Ab3xQ9
```

If `Ab3xQ9` exists, the application responds with an HTTP redirect to its stored original URL. Unknown codes return an HTTP 404 response.

## Build and Test

Build the application:

```bash
./gradlew build
```

Run tests and the Gradle test lifecycle:

```bash
./gradlew test
```

Package a runnable Spring Boot JAR:

```bash
./gradlew bootJar
```

The generated JAR is written to `build/libs/`.

Run the packaged JAR:

```bash
java -jar build/libs/demo-0.0.1-SNAPSHOT.jar
```

> The repository does not currently contain files under `src/test`, although test dependencies are configured.

## Current Limitations

- No REST API or JSON response endpoint is currently provided.
- Short links are not configurable with custom aliases.
- URLs do not currently receive automatic expiration behavior.
- The service does not reserve short codes atomically in concurrent requests; a database unique constraint still prevents duplicate codes.
- No click analytics or rate limiting are implemented.
- No production-ready health checks, metrics, or OpenAPI documentation are configured.
- Database credentials and server settings should not be production-managed through a local properties file.

## Security Notes

- Do not commit real database credentials to source control.
- Override the default datasource credentials using environment variables or an external configuration source.
- Rotate credentials that may already have been committed to repository history.
- Validate or restrict protocols and hosts before deploying to a public or production environment.
- Run MySQL, TLS, logging, and firewall controls appropriate to the target environment.

## Contributing

1. Create a feature branch.
2. Follow the existing package and Spring component structure.
3. Add focused JUnit tests for new behavior.
4. Run `./gradlew test` before opening a pull request.
5. Avoid committing database credentials or build output.

## License

No license file is currently included in this repository. All rights remain with the repository owner unless a license is added.
