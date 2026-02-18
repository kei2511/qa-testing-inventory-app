# 🧪 QA Testing — Inventory Management App

> Quality Assurance portfolio project showcasing **manual testing** and **automation testing** for a Product Inventory Management application.

![QA Testing](https://img.shields.io/badge/QA-Testing-blue?style=for-the-badge)
![Manual Testing](https://img.shields.io/badge/Manual-Testing-green?style=for-the-badge)
![API Testing](https://img.shields.io/badge/API-Testing-orange?style=for-the-badge)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

---

## 📋 About

This repository contains comprehensive QA testing artifacts for the **Inventory Management App**, covering:

- ✅ **Manual Testing** — Functional, UI, and edge case testing
- 🔗 **API Testing** — REST API endpoint validation using Postman
- 🗄️ **Database Verification** — SQL query validation and data integrity checks
- 🐛 **Bug Reports** — Documented bugs with evidence

### Application Under Test

| Layer    | Technology         |
|----------|--------------------|
| Frontend | Next.js (React)    |
| Backend  | Next.js API Routes |
| Database | Neon PostgreSQL    |
| Deploy   | Vercel             |

### 📸 App Screenshots

| Dashboard | Login | Register |
|-----------|-------|----------|
| ![Dashboard](./manual-testing/evidence/app-dashboard.png) | ![Login](./manual-testing/evidence/app-login.png) | ![Register](./manual-testing/evidence/app-register.png) |

---

## �️ Database Schema (ER Diagram)

```mermaid
erDiagram
    USERS {
        int id PK
        varchar name
        varchar email UK
        varchar password
        varchar role
        timestamp created_at
    }

    CATEGORIES {
        int id PK
        varchar name UK
        text description
    }

    PRODUCTS {
        int id PK
        varchar name
        text description
        decimal price
        int stock
        int category_id FK
        int created_by FK
        timestamp created_at
        timestamp updated_at
    }

    USERS ||--o{ PRODUCTS : "creates"
    CATEGORIES ||--o{ PRODUCTS : "has"
```

---

## �📁 Project Structure

```
qa-testing-inventory-app/
 ├── manual-testing/
 │   ├── documentation/
 │   │   └── Test_Suite_Inventory_App.pdf     ← Test Suite document
 │   └── evidence/
 │       ├── TC-01_1.png                      ← Screenshots by TC ID
 │       ├── TC-01_2.png
 │       ├── TC-02_1.png
 │       └── ...
 ├── automation-testing/
 │   ├── openapi-spec/                        ← OpenAPI Specification (Swagger)
 │   │   └── swagger.json
 │   ├── postman-collections/
 │   │   ├── Inventory_App_API.postman_collection.json
 │   │   └── Local_Environment.postman_environment.json
 │   └── scripts/                             ← Coming Soon
 ├── .gitignore
 └── README.md
```

---

## 📝 Test Suite Summary

<!-- TODO: Test suite table akan diisi setelah user share data dari Google Sheets -->

| TC ID | Module | Test Case | Type | Status |
|-------|--------|-----------|------|--------|
| **TC-01** | Register | Sukses Daftar (Positive) | API | ✅ PASS |
| **TC-02** | Register | Verifikasi Data (Positive) | SQL | ✅ PASS |
| **TC-03** | Register | Daftar via Tampilan (Positive) | UI | ✅ PASS |
| **TC-04** | Register | Password < 6 Karakter (Negative) | API | ✅ PASS |
| **TC-05** | Register | Email Sudah Terdaftar (Duplikat) | API | ✅ PASS |
| **TC-06** | Register | Field Wajib Kosong | API | ✅ PASS |
| **TC-07** | Login | Login Berhasil (Positive) | API | ✅ PASS |
| **TC-08** | Login | Login Gagal (Wrong Password) | API | ✅ PASS |
| **TC-09** | Create Product | Sukses Tambah Produk (Positive) | API | ✅ PASS |
| **TC-10** | Create Product | Verifikasi Database (Positive) | SQL | ✅ PASS |
| **TC-11** | Create Product | Tambah Produk via Tampilan | UI | ✅ PASS |
| **TC-12** | Create Product | Tambah Produk Tanpa Token (Security) | API | ✅ PASS |
| **TC-13** | Get Product | Lihat Detail Produk berdasarkan ID | API | ✅ PASS |
| **TC-14** | Update Product | Ubah Detail Produk | API | ✅ PASS |
| **TC-15** | Delete Product | Hapus Produk (Positive) | API | ✅ PASS |
| **TC-16** | Product Privacy | Akses Produk User Lain (Negative) | API | ❌ FAIL |

> 📌 Full test suite documentation available in [`manual-testing/documentation/`](./manual-testing/documentation/)

---

## 🔗 API Endpoints Tested

> 📌 **Full OpenAPI Specification:** [`automation-testing/openapi-spec/swagger.json`](./automation-testing/openapi-spec/swagger.json)

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register` | ❌ | Register new user |
| POST | `/api/auth/login` | ❌ | Login, returns JWT token |
| GET | `/api/auth/me` | ✅ | Get current user info |
| GET | `/api/products` | ✅ | List products (search, filter, pagination) |
| GET | `/api/products/:id` | ✅ | Product detail |
| POST | `/api/products` | ✅ | Create product |
| PUT | `/api/products/:id` | ✅ | Update product |
| DELETE | `/api/products/:id` | ✅ | Delete product |
| GET | `/api/categories` | ✅ | List categories |
| POST | `/api/categories` | ✅ | Create category |

---

## 📖 Swagger UI (API Documentation)

The application provides interactive API documentation via **Swagger UI**, allowing you to explore and test all available endpoints directly from the browser.

![Swagger UI](./manual-testing/evidence/swagger-ui.png)


---

## 🐛 Bug Reports

<!-- TODO: Isi dengan bug yang ditemukan selama testing -->

| Bug ID | Title | Severity | Steps to Reproduce | Expected | Actual | Related TC | Evidence |
|--------|-------|----------|---------------------|----------|--------|------------|----------|
| **BUG-01** | **IDOR: User can access other user's product** | 🔴 High | 1. Login as User A (create product ID 1)<br>2. Login as User B<br>3. Hit GET /products/1 with User B token | 403 Forbidden or 404 Not Found | 200 OK (Product details visible) | TC-16 | [TC-16_1.png](./manual-testing/evidence/TC-16_1.png) |



---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Google Sheets | Test case management |
| Postman | API testing & automation |
| Chrome DevTools | UI inspection & network monitoring |
| pgAdmin / Neon Console | Database verification |
| Snipping Tool | Evidence capture |

---

## 📸 Evidence

All test evidence (screenshots) are stored in the [`manual-testing/evidence/`](./manual-testing/evidence/) directory.

**Naming convention:**
```
TC-{ID}_{sequence}.png

Examples:
  TC-01_1.png   → Test Case 01, screenshot 1
  TC-01_2.png   → Test Case 01, screenshot 2
  TC-02_1.png   → Test Case 02, screenshot 1
```

---

## 🚀 How to Use This Repository

1. **Browse test cases** → Check the [Test Suite Summary](#-test-suite-summary) or the [full PDF](./manual-testing/documentation/Test_Suite_Inventory_App.pdf)
2. **View evidence** → Screenshots are organized by TC ID in [`manual-testing/evidence/`](./manual-testing/evidence/)
3. **Import Postman collection** → Import files from [`automation-testing/postman-collections/`](./automation-testing/postman-collections/) into Postman
4. **Review bugs** → See the [Bugs Found](#-bugs-found) section

---

## 👤 Author

**Keisy** — Aspiring QA Engineer

---

*This portfolio is part of my journey learning Quality Assurance. Feedback and suggestions are welcome!* 🙌
