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

### Get All Books
```http
GET /books
```

#### Example Request:
```bash 
import requests
response = requests.get("https://api.example.com/books?page=2&per_page=5")
```
#### 