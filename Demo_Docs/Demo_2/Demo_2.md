# Bookstore API Integration Guide
Welcome to the Bookstore API. This guide will teach you how to retrieve our inventory, add new books, and delete old books.

**Base URL:** `https://api.bookstore.com/v1`

---

## 1. Get All Books
Use this endpoint to fetch the current inventory. 

**Request:**
* **Method:** `GET`
* **Path:** `/books`

**Response (`200 OK`):**
Returns a JSON array of book objects.
| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | Integer | System-generated unique ID. |
| `title` | String | The title of the book. |
| `author` | String | The author of the book. |

---

## 2. Delete a Book

Use this endpoint to remove a book. You must know the specific id of the book you want to delete and place it directly in the URL path.
Request:
Method: DELETE
Path: /books/{id}
Path Parameters:
| Parameter | Required? | Description |
| :--- | :--- | :--- |
| id | Yes | The numerical ID of the book to delete (e.g., /books/101). |
Responses:
204 No Content: The book was deleted successfully.
404 Not Found: The ID provided does not exist in the database.
---
## 2. Add a New Book
Use this endpoint to add a new book to the store. You must send the `title` and `author` in your request body. The system will automatically generate the `id`.

**Request:**
* **Method:** `POST`
* **Path:** `/books`

**Example cURL Request:**
```bash
curl -X POST https://api.bookstore.com/v1/books \
-H "Content-Type: application/json" \
-d '{"title": "Dune", "author": "Frank Herbert"}'

Response (201 Created):
Indicates the book was successfully added to the database.
---



## 3. Delete ##
Use this endpoint to remove a book. You must know the specific id of the book you want to delete and place it directly in the URL path.
Request:
Method: DELETE
Path: /books/{id}
Path Parameters:
| Parameter | Required? | Description |
| :--- | :--- | :--- |
| id | Yes | The numerical ID of the book to delete (e.g., /books/101). |
Responses:
204 No Content: The book was deleted successfully.
404 Not Found: The ID provided does not exist in the database.

