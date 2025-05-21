# 📚 Library API Documentation

## Daftar Isi
- [Overview](#-overview)
- [Authentication](https://github.com/lildwagz/LBS_restfulAPI/wiki/Authentication)
- [Endpoints](#-endpoints)
  - [Books](#-books)
  - [Loans](#-loans)
  - [Users](#-users)
  - [Analytics](#-analytics)
  - [Reports](#-reports)
- [Error Handling](#-error-handling)
- [Data Formats](#-data-formats)
- [Contoh Penggunaan](#-contoh-penggunaan)
- [Contributing](#-contributing)

## 🏠 Overview
API untuk sistem manajemen perpustakaan digital dengan fitur:
- Manajemen buku dan stok
- Sistem peminjaman dan pengembalian
- Analitik buku populer
- Laporan transaksi
- Manajemen pengguna

**Base URL**: `https://api.example.com/v1`

```http
X-API-Version: 1.0.0
```

## ✨ Key Features

### Core Features
| Feature               | Description                                  | Example Endpoint           |
|-----------------------|----------------------------------------------|----------------------------|
| **📚 Book Management** | Full CRUD operations with advanced filtering | `GET /books?year=2023`     |
| **🔐 RBAC System**     | Role-Based Access Control (Admin/User)       | `POST /users` (Admin only) |
| **📊 Real-time Stats** | Live dashboard with book popularity metrics  | `GET /analytics/popular`   |
| **⚡ High Performance**| Redis caching & connection pooling           | Avg. response: <300ms      |
| **📄 Audit Logging**   | Track all data changes with timestamps       | `GET /audit-logs`          |


