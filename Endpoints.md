# 📡 API Endpoints

## Daftar Isi
- [Books](#-books)
- [Loans](#-loans)
- [Users](#-users)
- [Analytics](#-analytics)
- [Reports](#-reports)
- [HTTP Methods](#-http-methods)
- [Permissions Matrix](#-permissions-matrix)

---

## 📚 Books

### 1. Get All Books
```http
GET /books
```
#### 📌 Query Parameters

| Parameter     | Type  | Default | Allowed Values      | Description               |
|---------------|-------|---------|---------------------|---------------------------|
| `page`        | int   | 1       | ≥ 1                 | Nomor halaman            |
| `per_page`    | int   | 10      | 1-100               | Jumlah item per halaman  |


#### Contoh Request:
```python 
import requests
response = requests.get("https://api.example.com/books?page=2&per_page=5")
```
#### Contoh Response Success (200 OK):

```json
{
  "data": [
    {
      "id": 1,
      "judul": "Belajar Python",
      "pengarang": "John Doe",
      "stok": 5,
      "tahun_terbit": 2020
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 10,
    "total_items": 100
  }
}
```
### 2. Create Book (Admin Only)
```http
POST /books
```
#### Validation Rules:

```json
{
  "judul": "string (2-200 karakter, unique)",
  "pengarang": "string",
  "stok": "integer ≥ 0",
  "tahun_terbit": "integer (1900 - tahun sekarang +1)"
}
```
#### Contoh Request

```python
import requests

headers = {"Authorization": "Bearer ADMIN_TOKEN"}
data = {
    "judul": "API Design Patterns",
    "pengarang": "Jane Smith",
    "stok": 15,
    "tahun_terbit": 2023
}

response = requests.post("https://api.example.com/books", json=data, headers=headers)
print(response.json())  # {"id": 2, "message": "Buku berhasil ditambahkan"}
```
Possible Errors:

* 400 Validation Error: Data tidak valid
* 409 Duplicate Entry: Judul sudah ada
* 403 Forbidden: Bukan admin

### 3. Get Book by ID
```http
GET /books/{book_id}
```
#### Response Success (200 OK)
```json
{
  "id": 1,
  "judul": "Belajar Python",
  "pengarang": "John Doe",
  "stok": 5,
  "tahun_terbit": 2020
}
```
Possible Errors:

* 404 Not Found: Buku tidak ditemukan
### 4. Update Book (Admin Only)
```http
PUT /books/{book_id}
```

#### Partial Update Allowed:
```json
{
  "judul": "Python Advanced (optional)",
  "pengarang": "John Doe (optional)",
  "stok": 10 (optional),
  "tahun_terbit": 2021 (optional)
}
```
#### Contoh cURL
```markdown
curl -X PUT "https://api.example.com/v1/books/1" \
  -H "Authorization: Bearer ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"stok": 20}'
```
Possible Errors:

* 400 Validation Error: Data tidak valid
* 404 Not Found: Buku tidak ada
* 409 Duplicate Entry: Judul sudah digunakan
### 5. Delete Book (Admin Only)
```http
DELETE /books/{book_id}
```
#### Response Success (200 OK)
```json
{
  "message": "Buku berhasil dihapus",
  "book_id": 1
}
```
### 6. Search Books
```http
GET /books/search
```
#### 📌 Query Parameters

| Parameter     | Type  |  Validation      | Description               |
|---------------|-------|---------------------|---------------------------|
| `q`           | string |≥ 2 karakte         | Kata Kunci Pencarian         |
#### Contoh Response
```json
{
  "data": [
    {
      "id": 1,
      "judul": "Belajar Python",
      "pengarang": "John Doe",
      "match_score": 0.95
    }
  ],
  "meta": {
    "search_term": "python",
    "result_count": 1
  }
}
```
### 7. Adjust Book (Admin Only)
```http
PATCH /books/{book_id}/stock
```
#### Request Body
```json
{
  "quantity": 5
}
Possible Errors:

* 400 Validation Error: Quantity bukan integer
* 404 Not Found: Buku tidak ada

