# Controle Financeiro API

REST API for personal finance management: accounts, categories, transactions,
transfers between accounts and spending reports.

Study project built with Java and Spring Boot. The plain Java version, with the
business rules, is in [controle-financeiro-java](https://github.com/Babino0/controle-financeiro-java).

## Technologies

- Java 21
- Spring Boot (Spring Web MVC, Bean Validation)
- Spring Data JPA with Hibernate
- H2 (in-memory database)
- JUnit 5 and Mockito
- Maven

## How to run

Requirement: JDK 21.

```
.\mvnw.cmd spring-boot:run
```

On Linux and macOS, use `./mvnw spring-boot:run`. The API starts at `http://localhost:8080`.

The H2 console is available at `http://localhost:8080/h2-console`
(JDBC URL `jdbc:h2:mem:controle`, user `sa`, empty password).
The database lives in memory, so the data is erased when the application stops.

## Project structure

```
controller/   HTTP layer: receives requests and returns responses
service/      business rules and transactions
repository/   database access (Spring Data JPA)
model/        JPA entities (Account, Category, Transaction)
dto/          request and response objects
exception/    custom exceptions and the global error handler
```

Flow of a request: `controller -> service -> repository -> database`.

## Endpoints

### Accounts

| Method | Path | Description | Responses |
| --- | --- | --- | --- |
| POST | `/accounts` | Creates an account | 201 |
| GET | `/accounts` | Lists accounts | 200 |
| GET | `/accounts/{id}` | Finds an account | 200, 404 |
| DELETE | `/accounts/{id}` | Deletes an account | 204 |

### Categories

| Method | Path | Description | Responses |
| --- | --- | --- | --- |
| POST | `/categories` | Creates a category | 201 |
| GET | `/categories` | Lists categories | 200 |
| GET | `/categories/{id}` | Finds a category | 200, 404 |
| DELETE | `/categories/{id}` | Deletes a category | 204 |

### Transactions

| Method | Path | Description | Responses |
| --- | --- | --- | --- |
| POST | `/transactions` | Registers an income or expense and updates the account balance | 201, 400, 404, 422 |
| GET | `/transactions?accountId=1` | Lists the transactions of an account, newest first | 200, 400, 404 |
| GET | `/transactions?accountId=1&from=2026-11-01&to=2026-11-30` | Same, filtered by period | 200, 400, 404 |

Period filter: `from` and `to` use the format `yyyy-MM-dd`, must be sent together,
and `from` cannot be after `to`. Both days are included.

Example request:

```
POST /transactions
{
  "accountId": 1,
  "categoryId": 2,
  "type": "EXPENSE",
  "amount": 30.00,
  "description": "Lunch"
}
```

Example response (201):

```
{
  "id": 7,
  "type": "EXPENSE",
  "amount": 30.00,
  "description": "Lunch",
  "dateTime": "2026-11-21T12:30:00",
  "accountId": 1,
  "categoryId": 2,
  "categoryName": "Food"
}
```

### Transfers

| Method | Path | Description | Responses |
| --- | --- | --- | --- |
| POST | `/transfers` | Moves money between two accounts | 204, 400, 404, 422 |

```
POST /transfers
{
  "fromAccountId": 1,
  "toAccountId": 2,
  "amount": 100.00
}
```

The transfer is atomic: the withdrawal and the deposit happen in the same
database transaction, so if anything fails, neither account changes.

### Reports

| Method | Path | Description | Responses |
| --- | --- | --- | --- |
| GET | `/reports/by-category?accountId=1` | Total spent per category in one account, biggest first | 200, 400, 404 |

Example response:

```
[
  { "categoryName": "Transport", "total": 180.00 },
  { "categoryName": "Food", "total": 50.00 }
]
```

## Business rules

- The amount of a transaction or transfer must be greater than zero.
- An expense or a transfer larger than the account balance is rejected.
- A transfer needs two different accounts.
- Required fields of transactions and transfers are validated before the request reaches the service.

## Error format

Errors raised by business rules and request validation return a JSON body with this shape:

```
{ "error": "Insufficient balance" }
```

| Status | When |
| --- | --- |
| 400 | invalid data (missing field, amount not positive, invalid period) |
| 404 | account or category not found |
| 422 | valid request that breaks a business rule (insufficient balance) |

## Tests

Unit tests (JUnit 5 and Mockito) cover the account rules, the transaction service
and the transfer service:

```
.\mvnw.cmd test
```

API check scripts (PowerShell) call a running application and verify status codes,
balances and error messages. Start the application first, then run:

```
.\scripts\run-all.ps1
.\scripts\transfer-check.ps1
.\scripts\transaction-check.ps1
```

## Project status

- [x] Category and account CRUD
- [x] Transactions with balance rules and validation
- [x] Listing, period filter and spending report by category
- [x] Transfers between accounts
- [x] Unit tests (JUnit 5 and Mockito)
- [ ] Validation and DTOs for accounts and categories
- [ ] Standard error format for framework and database errors
- [ ] Integration tests
- [ ] PostgreSQL
- [ ] JWT authentication (Spring Security)
- [ ] Docker and deploy
