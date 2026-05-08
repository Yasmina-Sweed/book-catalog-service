# Book Catalog Service — Design Document

---

## 1. SDLC Model

### Selected Model: Agile (Scrum)

The Book Catalog Service will follow the **Agile Scrum** methodology, organized in two-week sprints.

### Justification

| Factor | Why Agile Fits |
|---|---|
| Evolving requirements | API consumers (frontend, mobile) may request new fields or endpoints as the product grows |
| Iterative delivery | Core endpoints (GET, POST) can ship in Sprint 1; advanced features (filtering, pagination) in later sprints |
| Early feedback | Each sprint demo surfaces integration issues before they become expensive |
| Greenfield project | No legacy system to migrate; full freedom to iterate quickly |

### Sprint Roadmap (High Level)

- **Sprint 1:** Project setup, database schema, GET /books, GET /books/{isbn}
- **Sprint 2:** POST /books, PUT /books/{isbn}, input validation
- **Sprint 3:** DELETE /books/{isbn}, error handling, logging
- **Sprint 4:** Pagination, filtering, performance testing, documentation

---

## 2. Software Design Principles

### Principle 1 — Separation of Concerns (SoC)

The architecture is divided into four distinct layers, each with one exclusive responsibility:

```
┌─────────────────────────────────────────┐
│  API Layer         (HTTP routing only)  │
├─────────────────────────────────────────┤
│  Service Layer     (business logic)     │
├─────────────────────────────────────────┤
│  Repository Layer  (data access only)   │
├─────────────────────────────────────────┤
│  Database          (storage only)       │
└─────────────────────────────────────────┘
```

**In practice:** The Service Layer validates whether an ISBN is already registered. It does NOT write SQL. The Repository Layer writes SQL. It does NOT validate business rules. Each layer can be changed without breaking the others.

### Principle 2 — Modularity

Each architectural component is independently deployable and replaceable:

- The **Database** can be swapped from one engine to another by changing only the Repository Layer.
- The **API Gateway** can be replaced (e.g., from NGINX to AWS API Gateway) without touching service logic.
- The **Service Layer** can be extracted into a microservice in the future without redesigning the API contract.

This makes the system maintainable as it scales.

---

## 3. System Architecture Overview

```
[Client] → [API Gateway] → [Service Layer] → [Repository Layer] → [Database]
```

| Component | Responsibility |
|---|---|
| **Client** | Any consumer: browser, mobile app, or external service sending HTTP requests |
| **API Gateway** | Entry point — handles routing, authentication, rate limiting, and request validation |
| **Service Layer** | Business logic — ISBN uniqueness check, field validation, transformation |
| **Repository Layer** | Data access — all SQL queries, no business logic |
| **Database** | Persistent storage of book records |

---

## 4. API Endpoint Definitions

### Base URL
```
https://api.bookcatalog.com
```

---

### 4.1 GET /books — Retrieve All Books

**Description:** Returns a list of all books in the catalog.

**Request**
```http
GET /books
Authorization: Bearer <token>
```

**Query Parameters (optional)**

| Parameter | Type | Description |
|---|---|---|
| `page` | integer | Page number (default: 1) |
| `limit` | integer | Results per page (default: 20) |
| `genre` | string | Filter by genre |

**Response — 200 OK**
```json
{
  "status": "success",
  "total": 2,
  "page": 1,
  "data": [
    {
      "isbn": "978-0-13-468599-1",
      "title": "Clean Code",
      "author": "Robert C. Martin",
      "genre": "Software Engineering",
      "published_year": 2008,
      "available_copies": 5
    },
    {
      "isbn": "978-0-20-163361-5",
      "title": "The Pragmatic Programmer",
      "author": "Andrew Hunt",
      "genre": "Software Engineering",
      "published_year": 1999,
      "available_copies": 3
    }
  ]
}
```

**Error Responses**

| Status | Meaning |
|---|---|
| `401 Unauthorized` | Missing or invalid token |
| `500 Internal Server Error` | Unexpected server failure |

---

### 4.2 GET /books/{isbn} — Retrieve a Single Book

**Description:** Returns the details of one book by its ISBN.

**Request**
```http
GET /books/978-0-13-468599-1
Authorization: Bearer <token>
```

**Response — 200 OK**
```json
{
  "status": "success",
  "data": {
    "isbn": "978-0-13-468599-1",
    "title": "Clean Code",
    "author": "Robert C. Martin",
    "genre": "Software Engineering",
    "published_year": 2008,
    "available_copies": 5,
    "description": "A handbook of agile software craftsmanship."
  }
}
```

**Error Responses**

| Status | Meaning |
|---|---|
| `404 Not Found` | No book exists with that ISBN |
| `400 Bad Request` | ISBN format is invalid |
| `401 Unauthorized` | Missing or invalid token |

---

### 4.3 POST /books — Add a New Book

**Description:** Creates a new book record in the catalog.

**Request**
```http
POST /books
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body**
```json
{
  "isbn": "978-0-59-651798-1",
  "title": "Designing Data-Intensive Applications",
  "author": "Martin Kleppmann",
  "genre": "Software Engineering",
  "published_year": 2017,
  "available_copies": 10,
  "description": "The big ideas behind reliable, scalable systems."
}
```

**Required Fields:** `isbn`, `title`, `author`, `published_year`

**Response — 201 Created**
```json
{
  "status": "success",
  "message": "Book created successfully.",
  "data": {
    "isbn": "978-0-59-651798-1",
    "title": "Designing Data-Intensive Applications",
    "author": "Martin Kleppmann",
    "genre": "Software Engineering",
    "published_year": 2017,
    "available_copies": 10
  }
}
```

**Error Responses**

| Status | Meaning |
|---|---|
| `400 Bad Request` | Missing required fields or invalid data types |
| `409 Conflict` | A book with this ISBN already exists |
| `401 Unauthorized` | Missing or invalid token |
| `422 Unprocessable Entity` | Validation failed (e.g., published_year is in the future) |

---

### 4.4 PUT /books/{isbn} — Update a Book

**Description:** Updates the details of an existing book.

**Request**
```http
PUT /books/978-0-59-651798-1
Authorization: Bearer <token>
Content-Type: application/json
```

**Request Body** (send only fields to update)
```json
{
  "available_copies": 8,
  "description": "Updated description text."
}
```

**Response — 200 OK**
```json
{
  "status": "success",
  "message": "Book updated successfully.",
  "data": {
    "isbn": "978-0-59-651798-1",
    "title": "Designing Data-Intensive Applications",
    "author": "Martin Kleppmann",
    "available_copies": 8,
    "description": "Updated description text."
  }
}
```

**Error Responses**

| Status | Meaning |
|---|---|
| `400 Bad Request` | Invalid field values |
| `404 Not Found` | No book with that ISBN |
| `401 Unauthorized` | Missing or invalid token |

---

### 4.5 DELETE /books/{isbn} — Remove a Book

**Description:** Permanently deletes a book from the catalog.

**Request**
```http
DELETE /books/978-0-59-651798-1
Authorization: Bearer <token>
```

**Response — 200 OK**
```json
{
  "status": "success",
  "message": "Book with ISBN 978-0-59-651798-1 has been deleted."
}
```

**Error Responses**

| Status | Meaning |
|---|---|
| `404 Not Found` | No book with that ISBN |
| `401 Unauthorized` | Missing or invalid token |

---

## 5. Data Models

### Book Object

| Field | Type | Required | Description |
|---|---|---|---|
| `isbn` | string | ✅ | International Standard Book Number (primary key) |
| `title` | string | ✅ | Book title |
| `author` | string | ✅ | Author full name |
| `genre` | string | ❌ | Book genre/category |
| `published_year` | integer | ✅ | Year of publication |
| `available_copies` | integer | ❌ | Number of copies in stock (default: 0) |
| `description` | string | ❌ | Short description or summary |
| `created_at` | timestamp | auto | Record creation timestamp |
| `updated_at` | timestamp | auto | Last update timestamp |

### HTTP Status Code Reference

| Code | Name | When Used |
|---|---|---|
| `200` | OK | Successful GET, PUT, DELETE |
| `201` | Created | Successful POST (new resource created) |
| `400` | Bad Request | Client sent invalid data |
| `401` | Unauthorized | Missing or invalid auth token |
| `404` | Not Found | Resource does not exist |
| `409` | Conflict | Duplicate resource (same ISBN) |
| `422` | Unprocessable Entity | Data is valid JSON but fails business validation |
| `500` | Internal Server Error | Unexpected server-side failure |


