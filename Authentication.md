# 🔐 Authentication

## Overview
Sistem autentikasi menggunakan JSON Web Token (JWT) dengan skema Bearer. Setiap request ke endpoint yang diproteksi memerlukan token yang valid di header request.

## Cara Kerja
1. User login dengan username/password
2. Server mengembalikan JWT token
3. Gunakan token di header request untuk akses endpoint

## Get Access Token

```bash
http
POST /login
```

### Request Body:

```bash
{
  "username": "your_username",
  "password": "your_password"
}
```

#### Response Success (200 OK):
```bash
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "admin",
    "role": "admin"
  }
}
```

#### Response Error (400 Bad Request):

```bash
{
  "error": "Validation Error",
  "message": "kombinasi username/password salah"
}
```
## Menggunakan Token
Tambahkan header berikut ke setiap request:

```bash
Authorization: Bearer <your_token>
```
Contoh:

```bash
curl -X GET "https://api.example.com/v1/users/me" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```
## Token Expiration
Token akan kadaluarsa setelah 8 jam. Untuk memperpanjang sesi, user harus login ulang.

| Role       | Permissions                                                                 | Access Level     |
|------------|-----------------------------------------------------------------------------|------------------|
| 👑 **Admin**  | 🛠️ Manage all system features<br>👥 CRUD operations for users<br>📚 Manage book inventory<br>- Statistik dan Report | Full Access      |
| 👤 **User**   | 👀 View book list<br>📥 Borrow books<br>📤 Return books<br>🔍 Search books              | Limited Access   |

## Error Handling
### 401 Unauthorized
```bash
{
  "error": "Unauthorized",
  "message": "Missing or invalid token"
}
```
### 403 Forbidden
```bash
{
  "error": "Forbidden",
  "message": "Insufficient permissions"
}
```

## Security Practices

* Simpan token di tempat yang aman
* Jangan bagikan token ke pihak lain
* Gunakan password yang kuat (min 8 karakter, kombinasi huruf besar, angka)

## Contoh Implementasi

```bash