# Contacts API — Java 17, Spring Boot and PostgreSQL

A Java REST API example for managing contact records with Spring Boot, Spring Web, Spring Data JPA and PostgreSQL. The project demonstrates a small controller/service/repository structure, request-command objects, exception handling and relational persistence.

## Technology stack

- Java 17
- Spring Boot 3.1.3
- Spring Web and Spring Data JPA
- PostgreSQL
- Maven Wrapper
- Docker Compose for a local PostgreSQL service

## REST API

The implemented controller routes include:

| Method | Endpoint | Description |
|---|---|---|
| GET | /contacts | List all contacts |
| GET | /contacts/{id} | Retrieve one contact by ID; returns the not-found error when absent |
| POST | /contacts/create-contact | Create a contact from a CreateContactCommand request body |
| PUT | /contacts/update-contact | Update a contact from an UpdateContactCommand request body |
| DELETE | /contacts/delete-contact/{id} | Delete a contact by ID |

The controllers currently declare permissive CORS with origins = "*". Review and restrict this policy to the actual frontend origins before production deployment.

## Start PostgreSQL locally

The repository includes compose.yaml with a PostgreSQL service and a development database/user. Start it with:

```bash
docker compose up -d
```

The Compose file uses a development password and the latest PostgreSQL image tag. Change the credentials and pin a supported image version for any non-disposable environment. Ensure the container's port mapping and the application's datasource configuration agree before starting the API.

## Build and run

```bash
./mvnw test
./mvnw verify
./mvnw spring-boot:run
```

The application configuration sets the server port to 8086.

## Architecture overview

- presentation/: REST endpoints for listing, reading, creating, updating and deleting contacts.
- services/: contact service and command objects.
- repositories/: Spring Data persistence abstraction.
- entities/: JPA contact entity.
- exceptions/: domain exceptions and global exception handling.

## Scope and production considerations

This is a learning/starter API, not a hardened contact-management service. Before production use, configure secure secrets, restrict CORS, add authentication and authorization, validate request data, pin container versions and review database migration/backup strategy.

<!-- search-discovery-summary -->
