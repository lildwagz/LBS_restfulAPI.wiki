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
```bash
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
```
Possible Errors:

* 400 Validation Error: Quantity bukan integer
* 404 Not Found: Buku tidak ada

## 📥 Loans

### 1. Create Loan (Pinjam Buku)
```http
POST /peminjaman
```
Role Required: User/Admin
Request Body:
```json
{
  "book_id": 1,
  "user_id": 5  // (Opsional, Admin only)
}
```
Validasi:
* book_id wajib
* User biasa tidak bisa pinjam untuk user lain

#### Contoh Response Success (201 Created):
```json
{
  "id": 15,
  "message": "Peminjaman berhasil dibuat"
}
```
Possible Errors:

* 400 Validation Error: Query <2 karakter
* 404 Not Found: Buku/user tidak ada
* 403 Forbidden: User biasa mencoba pinjam untuk orang lain
 
### 2. Get All Loans (Admin Only)
```http
GET /peminjaman
```
#### 📌 Query Parameters

| Parameter     | Type  | Default |Description               |
|---------------|-------|---------|---------------------------|
| `page`        | int   | 1       |  Nomor halaman            |
| `per_page`    | int   | 10      | item per halaman  |
#### Contoh Response:
```json
{
  "data": [
    {
      "id": 15,
      "user_id": 5,
      "book_id": 1,
      "status": "dipinjam"
    }
  ],
  "pagination": {
    "total_items": 100,
    "total_pages": 10
  }
}
```
### 3. Get Loan Details
```http
GET /peminjaman/{peminjaman_id}
```
Authorization:

* Admin bisa akses semua
* User hanya bisa akses milik sendiri
#### Response Success:
```json
{
  "id": 15,
  "book_id": 1,
  "user_id": 5,
  "tanggal_pinjam": "2023-08-15",
  "tanggal_kembali": null,
  "status": "dipinjam"
}
```
Possible Errors:

* 403 Forbidden: Mencoba akses data orang lain
* 404 Not Found: ID peminjaman tidak valid
### 4. Return Book (Pengembalian)
```http
POST /peminjaman/{peminjaman_id}/kembalikan
```
Workflow:

* Update status jadi "dikembalikan"
* Tambah stok buku
* Hitung denda jika ada
#### Response Success:
```json
{
  "message": "Buku berhasil dikembalikan",
  "peminjaman_id": 15,
  "denda": 0  // Dalam IDR
}
```
#### Contoh cURL:
```bash
curl -X POST "https://api.example.com/v1/peminjaman/15/kembalikan" \
  -H "Authorization: Bearer YOUR_TOKEN"
```
### 5. Get User Loans
```http
GET /users/{user_id}/peminjaman
```
Authorization:

* Admin: Akses semua user
* User: Hanya akses diri sendiri

#### 📌 Query Parameters

| Parameter     | Type  | Default |Description               |
|---------------|-------|---------|---------------------------|
| `page`        | int   | 1       |  Nomor halaman            |
| `per_page`    | int   | 10      | item per halaman  |
| `status       | string | -      | dipinjam/dikembalikan|

#### Contoh Response
```json
{
  "data": [
    {
      "id": 15,
      "book_title": "Clean Code",
      "loan_date": "2023-08-15",
      "due_date": "2023-09-15"
    }
  ]
}
```
#### 🔒 Permissions Matrix

| Endpoint     |  User     | Admin               |
|---------------|---------------------|---------------------------|
| POST /peminjaman |✅           |                   ✅             |
| GET /peminjaman    | ❌	       |  ✅|
|GET /peminjaman/{id}	|✅*|✅|
|POST /peminjaman/{id}/kembalikan	|✅*|✅|

*Hanya untuk data milik sendiri

#### 📌 Contoh Implementasi
##### Python: Create Loan

```python
import requests

headers = {"Authorization": "Bearer USER_TOKEN"}
data = {"book_id": 1}

response = requests.post(
    "https://api.example.com/v1/peminjaman",
    json=data,
    headers=headers
)

if response.status_code == 201:
    print("Loan ID:", response.json()["id"])
```
#### cURL: Return Book (Admin)
```bash
curl -X POST "https://api.example.com/v1/peminjaman/15/kembalikan" \
  -H "Authorization: Bearer ADMIN_TOKEN"
```
