# First REST API - Spring Boot

A fully functional REST API built with Spring Boot, Spring Data JPA, H2 Database and Swagger UI.

## Technologies Used

- Java 17
- Spring Boot 4.0.6
- Spring Data JPA
- H2 In-Memory Database
- Swagger UI (springdoc-openapi 2.8.0)
- Maven

## Project Structure

```
src/main/java/pl/edu/vistula/firstrestapispring/
├── product/
│   ├── api/
│   │   ├── request/
│   │   │   ├── ProductRequest.java       # Handles incoming POST request body
│   │   │   └── UpdateProductRequest.java # Handles incoming PUT request body
│   │   ├── response/
│   │   │   └── ProductResponse.java      # Wraps outgoing response data
│   │   └── ProductController.java        # Handles all HTTP requests
│   ├── domain/
│   │   └── Product.java                  # JPA Entity mapped to PRODUCTS table
│   ├── repository/
│   │   └── ProductRepository.java        # Extends JpaRepository for DB access
│   ├── service/
│   │   └── ProductService.java           # Business logic layer
│   └── support/
│       ├── exception/
│       │   └── ProductNotFoundException.java
│       ├── ProductExceptionAdvisor.java  # Global exception handler
│       ├── ProductExceptionSupplier.java # Exception supplier helper
│       └── ProductMapper.java            # Maps between request/entity/response
└── shared/
    └── api/
        └── response/
            └── ErrorMessageResponse.java # Error response wrapper
```

## How to Run

1. Clone the repository
2. Open in IntelliJ IDEA
3. Run `FirstRestApiSpringApplication.java`
4. Application starts on `http://localhost:8080`

## Swagger UI

All endpoints can be tested via Swagger UI at:
`http://localhost:8080/swagger-ui/index.html`

![Swagger UI](screenshots/swagger-ui.png)

---

## API Endpoints

Base URL: `http://localhost:8080/api/v1/products`

### 1. Create a Product — POST

**URL:** `POST /api/v1/products`

**Request body:**
```json
{
  "name": "First Product"
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "name": "First Product"
}
```

![POST request](screenshots/post-request.png)

---

### 2. Get Product by ID — GET

**URL:** `GET /api/v1/products/{id}`

**Example:** `GET /api/v1/products/1`

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "First Product"
}
```

**Response if not found (404):**
```json
{
  "message": "Product with 1 not found"
}
```

![GET request](screenshots/get-request.png)

---

### 3. Get All Products — GET

**URL:** `GET /api/v1/products`

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "name": "First Product"
  }
]
```

---

### 4. Update a Product — PUT

**URL:** `PUT /api/v1/products/{id}`

**Request body:**
```json
{
  "name": "Updated Product",
  "id": 1
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "Updated Product"
}
```

![PUT request](screenshots/put-request.png)

---

### 5. Delete a Product — DELETE

**URL:** `DELETE /api/v1/products/{id}`

**Example:** `DELETE /api/v1/products/1`

**Response:** `204 No Content`

![DELETE request](screenshots/delete-request.png)

---

## H2 Database Console

1. Run the application
2. Open browser and go to: `http://localhost:8080/console/`
3. Set JDBC URL to: `jdbc:h2:mem:testdb`
4. Click **Connect**
5. Run SQL queries, for example:

```sql
SELECT * FROM PRODUCTS;
```

![H2 Console](screenshots/h2-console.png)

---

## Exception Handling

The API returns proper HTTP status codes:

| Situation | HTTP Status |
|-----------|-------------|
| Product created | 201 Created |
| Product found | 200 OK |
| All products retrieved | 200 OK |
| Product updated | 200 OK |
| Product deleted | 204 No Content |
| Product not found | 404 Not Found |

---

## How It Works — Request Flow

1. **Client** sends HTTP request (e.g. POST with JSON body)
2. **ProductController** receives the request, reads `@RequestBody` into `ProductRequest`
3. **ProductService** processes the business logic
4. **ProductMapper** converts between `ProductRequest` → `Product` entity
5. **ProductRepository** saves/reads from the H2 database using JPA
6. **ProductMapper** converts `Product` → `ProductResponse`
7. **ProductController** returns `ResponseEntity` with the response and HTTP status

---

## Key Annotations Explained

| Annotation | Description |
|-----------|-------------|
| `@RestController` | Marks class as REST controller, all methods return JSON |
| `@RequestMapping` | Sets base URL path for the controller |
| `@PostMapping` | Handles HTTP POST requests |
| `@GetMapping` | Handles HTTP GET requests |
| `@PutMapping` | Handles HTTP PUT requests |
| `@DeleteMapping` | Handles HTTP DELETE requests |
| `@RequestBody` | Reads JSON body from HTTP request |
| `@PathVariable` | Reads variable from URL path (e.g. `/products/{id}`) |
| `@Service` | Marks class as service layer component |
| `@Repository` | Marks class as data access layer component |
| `@Component` | Marks class as Spring-managed component |
| `@Entity` | Marks class as JPA database entity |
| `@Id` | Marks field as primary key |
| `@GeneratedValue` | Auto-generates primary key value |
| `@ControllerAdvice` | Global exception handler across all controllers |
| `@ExceptionHandler` | Handles specific exception type |
