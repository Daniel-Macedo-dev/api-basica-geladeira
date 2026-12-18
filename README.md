# api-basica-geladeira

API REST em Java e Spring Boot para gerenciar os alimentos de uma geladeira. Projeto de estudo com DTOs, mapper, tratamento global de exceções e H2 em memória.

## Stack

- Java 24 (`java.version` do `pom.xml`)
- Spring Boot 3.5.3 (Web, Data JPA)
- H2 em memória
- Lombok
- Maven (wrapper incluído)

## Estrutura

O projeto Maven fica na pasta `Fridge/`. Pacote base: `dev.java10x.Fridge`.

- `controller`: `FoodController`
- `service`: `FoodService`
- `dto` e `mapper`: `FoodDTO` (`id`, `name`, `expirationDate`, `quantity`) e `FoodMapper`
- `model`: entidade `Food` (guarda também um código interno que a API não expõe)
- `repository`: repositório JPA
- `exceptions`: `FoodNotFoundException`, `InvalidFoodDataException` e `GlobalExceptionHandler`
- `Swagger/openapi.yaml`: especificação OpenAPI escrita à mão, na raiz do repositório

## Como rodar

Requisito: JDK 24.

```bash
cd Fridge
./mvnw spring-boot:run        # Windows: .\mvnw.cmd spring-boot:run
```

A API sobe em `http://localhost:8080`. O console do H2 fica em `http://localhost:8080/h2-console` com JDBC URL `jdbc:h2:mem:testdb`, usuário `dael` e senha em branco. Os dados somem ao reiniciar.

## Endpoints

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/food` | Cadastra um alimento |
| `GET` | `/food` | Lista os alimentos |
| `GET` | `/food/{id}` | Busca um alimento |
| `PUT` | `/food/{id}` | Substitui os dados do alimento |
| `PATCH` | `/food/{id}` | Atualiza campos do alimento |
| `DELETE` | `/food/{id}` | Remove o alimento |
