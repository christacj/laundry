# Product Requirements Document (PRD)
# Laundry Management System (Web Dashboard)

---

## 1. Informasi Dokumen

| Item | Detail |
|---|---|
| Nama Produk | Laundry Management System |
| Tipe Aplikasi | Web-Based Dashboard Application |
| Platform | Browser Desktop & Mobile |
| Frontend | HTML5 + TailwindCSS (Play CDN Native) |
| Backend | API Based Architecture |
| Database | Relational Database |
| Responsive | Full Responsive |
| Tema UI | Modern Dashboard UI |
| Bahasa | Indonesia |
| Target Pengguna | Owner Laundry, Kasir, Admin Operasional, Kurir, Staff Produksi |
| Versi PRD | v1.0 |

---

# 2. Ringkasan Produk

Laundry Management System adalah aplikasi dashboard berbasis website untuk membantu operasional bisnis laundry secara digital dan terstruktur. Sistem dirancang untuk:

- Mengelola transaksi laundry
- Mengatur proses cucian
- Memantau status order
- Mengelola pelanggan
- Mengatur user dan role akses
- Monitoring keuangan
- Reporting operasional
- Meningkatkan keamanan data dan audit aktivitas

Aplikasi dibangun dengan konsep modern dashboard yang responsive, cepat, ringan, dan scalable.

---

# 3. Tujuan Produk

## Tujuan Utama

- Digitalisasi operasional laundry
- Meminimalisir human error
- Mempercepat proses transaksi
- Memudahkan monitoring bisnis
- Meningkatkan keamanan akses data
- Mendukung multi-role management

---

# 4. Scope Aplikasi

## In Scope

### Core System
- Authentication
- User Management
- Role & Permission Management
- Menu Management
- Laundry Order Management
- Customer Management
- Payment Management
- Reporting
- Audit Log
- Notification System

## Out of Scope (Future)
- Mobile Native Apps
- AI Analytics
- Marketplace Integration
- Franchise Multi Branch Enterprise
- IoT Washing Machine Integration

---

# 5. User Roles

## 5.1 Super Admin
Memiliki akses penuh terhadap seluruh sistem.

### Hak Akses
- CRUD User
- CRUD Role
- CRUD Menu
- Konfigurasi Sistem
- Monitoring Semua Cabang
- Audit Log
- Export Laporan

---

## 5.2 Owner
Pemilik bisnis laundry.

### Hak Akses
- Dashboard Analytics
- Monitoring Pendapatan
- Monitoring Order
- Reporting
- Customer Analytics

---

## 5.3 Admin Operasional
Mengelola operasional harian.

### Hak Akses
- Input Order
- Update Status Laundry
- Kelola Customer
- Cetak Invoice
- Kelola Pembayaran

---

## 5.4 Kasir
Mengelola transaksi pembayaran.

### Hak Akses
- Input Transaksi
- Payment Confirmation
- Cetak Struk
- View Customer

---

## 5.5 Staff Produksi
Mengelola proses pencucian.

### Hak Akses
- View Order
- Update Progress Laundry
- Update Status Selesai

---

## 5.6 Kurir
Mengelola pickup dan delivery.

### Hak Akses
- View Delivery Order
- Update Status Pengiriman
- Upload Bukti Delivery

---

# 6. Arsitektur Permission System

## 6.1 User

User memiliki:
- Nama
- Email
- Username
- Password Hash
- Role
- Status
- Last Login
- Avatar

---

## 6.2 Role

Role digunakan untuk menentukan hak akses user.

Contoh:
- Super Admin
- Owner
- Kasir
- Staff
- Kurir

---

## 6.3 Menu

Menu adalah halaman/modul yang dapat diakses berdasarkan role.

Contoh Menu:
- Dashboard
- Transaksi
- Customer
- Laundry Queue
- Report
- User Management
- Role Management
- Settings

---

## 6.4 Relationship

```text
User -> memiliki -> Role
Role -> memiliki -> Menu
Menu -> menentukan -> Permission Access
```

---

## 6.5 Permission Matrix

| Menu | Super Admin | Owner | Admin | Kasir | Staff | Kurir |
|---|---|---|---|---|---|---|
| Dashboard | Full | View | View | View | View | View |
| Transaksi | Full | View | Full | Full | No Access | No Access |
| Customer | Full | View | Full | View | No Access | No Access |
| Laundry Queue | Full | View | Full | View | Full | View |
| Report | Full | Full | View | View | No Access | No Access |
| User Management | Full | No Access | No Access | No Access | No Access | No Access |
| Role Management | Full | No Access | No Access | No Access | No Access | No Access |
| Delivery | Full | View | View | No Access | No Access | Full |

---

# 7. Fitur Utama Sistem

## 7.1 Authentication & Security Module

### Fitur
- Login
- Logout
- Forgot Password
- Reset Password
- Session Management
- Remember Login
- Multi Device Session
- Auto Logout

### Security Requirements
- Password Hashing
- CSRF Protection
- XSS Protection
- SQL Injection Prevention
- Rate Limiting
- Brute Force Protection
- Secure Cookie
- HTTPS Enforcement

---

## 7.2 Dashboard

### Fungsi
Menampilkan ringkasan operasional laundry.

### Widget Dashboard
- Total Order
- Pendapatan Hari Ini
- Laundry Diproses
- Laundry Selesai
- Laundry Diambil
- Customer Aktif
- Grafik Pendapatan
- Statistik Order

---

## 7.3 Customer Management

### Fitur
- Tambah Customer
- Edit Customer
- Delete Customer
- Customer History
- Customer Loyalty
- Search Customer
- Filter Customer
- Customer Notes

### Data Customer
- Nama
- Nomor HP
- Email
- Alamat
- Membership
- Total Order

---

## 7.4 Laundry Order Management

### Fitur
- Create Order
- Edit Order
- Cancel Order
- Order Tracking
- Generate Invoice
- Cetak Struk
- Upload Foto Barang
- Status Management

### Status Laundry
- Pending
- Diproses
- Dicuci
- Dikeringkan
- Disetrika
- Packing
- Siap Diambil
- Diantar
- Selesai

---

## 7.5 Payment Management

### Fitur
- Cash Payment
- QRIS Payment
- Transfer Bank
- Payment Verification
- Payment History
- Refund Management

### Status Pembayaran
- Unpaid
- Partial Paid
- Paid
- Refunded

---

## 7.6 Laundry Package Management

### Fitur
- CRUD Paket Laundry
- Harga Per Kg
- Harga Satuan
- Express Service
- Membership Pricing

### Contoh Paket
- Reguler
- Express
- Premium
- Dry Cleaning

---

## 7.7 Pickup & Delivery Module

### Fitur
- Pickup Request
- Delivery Request
- Driver Assignment
- Tracking Delivery
- Proof of Delivery
- Delivery Status

---

## 7.8 Notification System

### Notifikasi
- Order Selesai
- Pembayaran Berhasil
- Pickup Reminder
- Delivery Reminder
- Promo Notification

### Channel
- WhatsApp
- Email
- In App Notification

---

## 7.9 Reporting Module

### Laporan
- Pendapatan Harian
- Pendapatan Bulanan
- Order Report
- Customer Report
- Payment Report
- Employee Activity
- Laundry Productivity

### Export
- PDF
- Excel
- CSV

---

## 7.10 Audit Log System

### Fungsi
Mencatat seluruh aktivitas user.

### Data Audit
- Login Activity
- Create Data
- Update Data
- Delete Data
- Failed Login
- Permission Changes

---

# 8. UI/UX Requirements

## 8.1 Design Style

### Konsep Design
- Modern Minimalist Dashboard
- Clean Interface
- Soft Shadow
- Rounded Corner
- Smooth Interaction
- Responsive Layout

---

## 8.2 Color Palette

| Element | Color |
|---|---|
| Primary | Indigo |
| Secondary | Slate |
| Success | Emerald |
| Warning | Amber |
| Danger | Rose |
| Background | Gray Soft |
| Text | Dark Slate |

---

## 8.3 Typography

| Element | Font |
|---|---|
| Heading | Inter / Poppins |
| Body | Inter |
| Table | Inter |

---

## 8.4 Responsive Design

### Breakpoint
- Mobile
- Tablet
- Desktop
- Large Desktop

### Layout
- Sidebar Collapse
- Sticky Navbar
- Responsive Table
- Mobile Drawer Menu

---

## 8.5 Dashboard Components

### Components
- Sidebar Navigation
- Top Navbar
- Statistic Card
- Data Table
- Modal
- Dropdown
- Toast Notification
- Tabs
- Breadcrumb
- Chart Widget
- Search Bar

---

# 9. Technical Requirements

## 9.1 Frontend Requirements

### Technology
- HTML5
- TailwindCSS Play CDN
- Vanilla JavaScript

### UI Requirements
- SPA-like Experience
- Fast Rendering
- Reusable Component
- Accessible UI

---

## 9.2 Backend Requirements

### API Architecture
- REST API
- JWT Authentication
- Role Based Access Control (RBAC)

---

## 9.3 Database Requirements

### Database Table Utama

#### users
- id
- role_id
- name
- email
- password
- status

#### roles
- id
- name
- description

#### menus
- id
- name
- route
- icon

#### role_menus
- role_id
- menu_id

#### customers
- id
- name
- phone
- address

#### orders
- id
- customer_id
- invoice_number
- status
- total_price

#### payments
- id
- order_id
- payment_method
- payment_status

---

# 10. Non Functional Requirements

## 10.1 Performance
- Load Time < 3 Seconds
- Optimized Query
- Lazy Loading
- Pagination

---

## 10.2 Scalability
- Multi Branch Ready
- Cloud Deployable
- Modular Architecture

---

## 10.3 Security
- OWASP Standard
- Input Validation
- Secure Authentication
- Access Control
- Audit Trail

---

## 10.4 Availability
- 99.9% Uptime
- Backup Database
- Error Logging
- Disaster Recovery

---

# 11. Workflow Sistem

## 11.1 Order Workflow

```text
Customer Datang
    ↓
Input Order
    ↓
Generate Invoice
    ↓
Pembayaran
    ↓
Laundry Diproses
    ↓
Laundry Selesai
    ↓
Customer Ambil / Delivery
    ↓
Order Complete
```

---

# 12. Dashboard Navigation Structure

```text
Dashboard
│
├── Master Data
│   ├── Customer
│   ├── Paket Laundry
│   ├── User
│   ├── Role
│   └── Menu
│
├── Transaksi
│   ├── Order Laundry
│   ├── Pembayaran
│   └── Invoice
│
├── Operasional
│   ├── Laundry Queue
│   ├── Pickup
│   └── Delivery
│
├── Report
│   ├── Pendapatan
│   ├── Order
│   ├── Customer
│   └── Aktivitas
│
└── Settings
    ├── General
    ├── Security
    └── Notification
```

---

# 13. Modern UI Guidelines

## Sidebar
- Dark Mode Friendly
- Collapsible
- Icon Based Navigation

## Table
- Sticky Header
- Searchable
- Sortable
- Pagination

## Form
- Floating Label
- Validation State
- Inline Error Message

## UX Enhancement
- Loading Skeleton
- Toast Notification
- Confirmation Dialog
- Empty State Illustration

---

# 14. Cybersecurity Requirements

Sebagai sistem bisnis operasional, aplikasi wajib memiliki standar keamanan tinggi.

## Mandatory Security
- RBAC Enforcement
- Secure Session
- Access Token Expiration
- Refresh Token Rotation
- Input Sanitization
- Security Headers
- CSP Policy
- API Rate Limiting

## Monitoring
- Failed Login Alert
- Suspicious Activity Detection
- IP Logging
- Device Tracking

## Backup
- Daily Backup
- Encrypted Backup
- Disaster Recovery Plan

---

# 15. Future Enhancement

## Phase 2
- Mobile Apps
- WhatsApp Gateway
- AI Prediction
- Multi Outlet
- Inventory Management

## Phase 3
- Franchise System
- Employee Payroll
- Accounting Integration
- Customer Mobile App

---

# 16. Kesimpulan

Laundry Management System dirancang sebagai platform modern untuk digitalisasi operasional laundry dengan fokus utama:

- Kemudahan operasional
- Keamanan sistem
- Manajemen user dan role
- Monitoring bisnis real-time
- Responsive modern UI
- Skalabilitas jangka panjang

Sistem wajib menggunakan:
- HTML5
- TailwindCSS Play CDN
- Responsive Layout
- RBAC Security
- REST API Architecture
- Modern Dashboard UI

Dokumen PRD ini menjadi acuan utama dalam proses:
- UI/UX Design
- Frontend Development
- Backend Development
- Database Design
- Security Implementation
- QA Testing
- Deployment Infrastructure

