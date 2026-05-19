# First REST API - Spring Boot

A REST API application built with Java and Spring Boot framework as part of the Vistula University project.

---

## Technologies Used

- Java 17
- Spring Boot 3.1.0
- Spring Data JPA
- H2 In-Memory Database
- Swagger UI (OpenAPI 3.0)
- Maven

---

## How to Run the Application

1. Clone the repository
2. Open the project in IntelliJ IDEA
3. Make sure Maven dependencies are loaded
4. Run `FirstRestApiSpringApplication.java`
5. Application starts on `http://localhost:8080`

---

## Project Structure

---

## API Documentation

Swagger UI is available at:
http://localhost:8080/swagger-ui/index.html

![Swagger UI](screenshots/swagger-ui.png)

---

## Database Console

H2 Console is available at:
http://localhost:8080/console
- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: *(leave empty)*

![H2 Console](screenshots/h2-console.png)

---

## API Endpoints

| Method | URL | Description | Status Code |
|--------|-----|-------------|-------------|
| POST | `/api/v1/products` | Create a new product | 201 Created |
| GET | `/api/v1/products` | Get all products | 200 OK |
| GET | `/api/v1/products/{id}` | Get product by ID | 200 OK |
| PUT | `/api/v1/products/{id}` | Update product | 200 OK |
| DELETE | `/api/v1/products/{id}` | Delete product | 204 No Content |

---

## Use Cases

### 1. Create a Product (POST)

**Request:**
- Method: `POST`
- URL: `http://localhost:8080/api/v1/products`
- Body:
```json
{
  "name": "First product"
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "name": "First product"
}
```

![POST Create Product](screenshots/post-create.png)

---

### 2. Get Product by ID (GET)

**Request:**
- Method: `GET`
- URL: `http://localhost:8080/api/v1/products/1`

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "First product"
}
```

![GET Product by ID](screenshots/get-by-id.png)

---

### 3. Get All Products (GET)

**Request:**
- Method: `GET`
- URL: `http://localhost:8080/api/v1/products`

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "name": "First product"
  },
  {
    "id": 2,
    "name": "Second product"
  }
]
```

![GET All Products](screenshots/get-all.png)

---

### 4. Update a Product (PUT)

**Request:**
- Method: `PUT`
- URL: `http://localhost:8080/api/v1/products/1`
- Body:
```json
{
  "name": "Updated product",
  "id": 1
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "Updated product"
}
```

![PUT Update Product](screenshots/put-update.png)

---

### 5. Delete a Product (DELETE)

**Request:**
- Method: `DELETE`
- URL: `http://localhost:8080/api/v1/products/1`

**Response: 204 No Content**

![DELETE Product](screenshots/delete.png)

---

### 6. Error Handling - Product Not Found (GET)

**Request:**
- Method: `GET`
- URL: `http://localhost:8080/api/v1/products/99`

**Response (404 Not Found):**
```json
{
  "message": "Product with 99 not found"
}
```

![404 Error](screenshots/error-404.png)

---

## Author

- Student at Akademia Finansów i Biznesu Vistula
- Subject: Spring Framework Apps
- Lecturer: mgr inż. Dominik Bielecki