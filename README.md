<div align="center">

# sdTarefa · API REST

**API REST de Sistemas Distribuídos com Spring Boot, JPA e Docker.**

![Java](https://img.shields.io/badge/Java-17-ed8b00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.0-6db33f?style=flat-square&logo=springboot&logoColor=white)
![H2](https://img.shields.io/badge/H2-banco_em_memória-1e3a8a?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-pronto-2496ed?style=flat-square&logo=docker&logoColor=white)

</div>

## Sobre

Trabalho da disciplina de Sistemas Distribuídos: uma API REST com Spring Web + Spring Data JPA, banco H2 e testes automatizados. Roda direto pelo Maven Wrapper ou dentro de um container.

## Como rodar

```bash
./mvnw clean package          # compila e roda os testes
./mvnw spring-boot:run        # http://localhost:8081
```

Com Docker:

```bash
./mvnw clean package
docker build -t sdtarefa .
docker run --rm -p 8081:8081 sdtarefa
```

## English

REST API built for a Distributed Systems course: **Spring Boot 3, Spring Data JPA, H2**, automated tests and a Dockerfile. Run with `./mvnw spring-boot:run` (port 8081) or via Docker.
