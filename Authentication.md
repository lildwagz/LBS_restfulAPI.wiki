# 🔐 Authentication

## Overview
Sistem autentikasi menggunakan JSON Web Token (JWT) dengan skema Bearer. Setiap request ke endpoint yang diproteksi memerlukan token yang valid di header request.

## Cara Kerja
1. User login dengan username/password
2. Server mengembalikan JWT token
3. Gunakan token di header request untuk akses endpoint

## Get Access Token

```http
POST /login```

## Request Body:
```{
  "username": "your_username",
  "password": "your_password"
}```
