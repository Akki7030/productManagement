# Product Management API

A small Spring Boot REST API for managing products. Built for testing with Postman.

## Setup

1. Create a MySQL database (default config expects `om_hardware`).
2. Update `src/main/resources/application.properties` with your DB username/password.
3. Run the app:
   ```
   ./mvnw spring-boot:run
   ```
4. App starts on `http://localhost:8082`

## API Endpoints (base URL: `http://localhost:8082/api/products`)

| Method | URL                          | Description                          | Body (JSON)                                                                 |
|--------|------------------------------|---------------------------------------|-------------------------------------------------------------------------------|
| GET    | `/api/products`             | Get all products                      | none                                                                          |
| GET    | `/api/products/{id}`        | Get a product by id                   | none                                                                          |
| POST   | `/api/products`             | Add a new product                     | `{ "name": "...", "price": "...", "brand": "...", "quntity": "...", "unit": "...", "category": "...", "discription": "..." }` |
| PUT    | `/api/products/{id}`        | Update an existing product            | same as POST body                                                             |
| DELETE | `/api/products/{id}`        | Delete a product by id                | none                                                                          |
| GET    | `/api/products/search?key=` | Search products by name/brand/category| none (query param `key`)                                                      |

## Example POST body

```json
{
  "name": "Hammer",
  "price": "250",
  "brand": "Stanley",
  "quntity": "10",
  "unit": "pcs",
  "category": "Tools",
  "discription": "Steel claw hammer"
}
```

## Response format

Every endpoint returns a consistent wrapper shape:

```json
{
  "success": true,
  "message": "Product fetched successfully",
  "data": { "id": 1, "name": "Hammer", "price": "250", "brand": "Stanley", "quntity": "10", "unit": "pcs", "category": "Tools", "discription": "Steel claw hammer" }
}
```

If something goes wrong (e.g. product not found), you'll get:

```json
{
  "success": false,
  "message": "Product not found with id: 99",
  "data": null
}
```
with an appropriate HTTP status code (e.g. `404 Not Found`).
