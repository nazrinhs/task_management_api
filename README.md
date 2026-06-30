# Task Management API

Bu layihə bir task management sistemi üçün sadə REST API-dir. Spring Boot ilə yazılıb və task-ları əlavə etmək, görmək, yeniləmək və silmək üçün lazımi endpoint-ləri özündə saxlayır.

## İstifadə olunan texnologiyalar

Java 21, Spring Boot, Spring Data JPA, MySQL və Maven istifadə olunub.

## Endpoint-lər

- POST /tasks → yeni task əlavə edir
- GET /tasks → bütün task-ları gətirir
- GET /tasks/{id} → konkret bir task-ı id-yə görə gətirir
- PUT /tasks/{id} → mövcud task-ı yeniləyir
- DELETE /tasks/{id} → task-ı silir

## Task strukturu

Hər task aşağıdakı sahələrdən ibarətdir:

- id
- title
- description
- status (Todo, In Progress və ya Done ola bilər)
- createdAt

## Layihəni necə işə salmaq olar

İlk növbədə MySQL-də bir database yaratmaq lazımdır:

```sql
CREATE DATABASE task_db;
```

Sonra `src/main/resources/application.properties` faylında öz MySQL istifadəçi adını və şifrəni daxil etmək lazımdır:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/task_db
spring.datasource.username=root
spring.datasource.password=öz_şifrən
```

Layihəni klonlamaq üçün:

```bash
git clone https://github.com/nazrinhs/task_management_api.git
cd task_management_api
```

Layihəni işə salmaq üçün isə:

```bash
mvn spring-boot:run
```

Server işə düşdükdən sonra http://localhost:8080 ünvanında əlçatan olur.

## Test etmək

Postman və ya IntelliJ-in daxili HTTP Client-i ilə yuxarıdakı endpoint-ləri test etmək olar. Məsələn, yeni task yaratmaq üçün:

```
POST http://localhost:8080/tasks
Content-Type: application/json

{
  "title": "Maven öyrən",
  "description": "Spring Boot ilə REST API",
  "status": "Todo"
}
```