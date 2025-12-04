# ✅ **1. Gambaran Umum Sistem — WorkManage**

**WorkManage** adalah aplikasi manajemen tugas dan aktivitas berbasis web yang berfungsi untuk:

* Mengatur dan mencatat tugas.
* Menampilkan daftar tugas dalam tampilan tabel.
* Menampilkan kegiatan dalam bentuk **kalender jadwal**.
* Memberikan **notifikasi pengingat otomatis** (H-1, H-2, H-7 hari sebelum deadline).
* Mendukung mode terang/gelap.
* Mempunyai dashboard ringkasan aktivitas.

---

# ✅ **2. Teknologi yang Digunakan**

## **Frontend**

* **HTML5**
* **CSS3**
* **JavaScript**
* **Bootstrap 5**
* **Feather Icons / Bootstrap Icons**
* **FullCalendar.js** (untuk kalender)
* **AJAX / Fetch API** untuk komunikasi ke backend.

## **Backend**

* **PHP Native** (tanpa framework)
* **MySQL / MariaDB**
* **PHPMailer** (untuk mengirim email reminder)
* **CRON Job** untuk mengirim notifikasi otomatis.

## **Hosting**

* Shared Hosting / VPS
* cPanel (opsional) untuk CRON dan database

---

# ✅ **3. Fitur-Fitur Website**

## **A. Fitur User**

### **1. Task Management**

* Menambahkan task:

  * Nama tugas
  * Deskripsi
  * Prioritas (Low, Medium, High)
  * Due date
  * Status (Pending / Done)
* Mengedit task
* Menghapus task
* Menandai tugas sebagai selesai (checkbox)
* Filtering:

  * All
  * Completed
  * Pending

### **2. Calendar View**

Menggunakan FullCalendar untuk menampilkan:

* Tugas berdasarkan due date
* Event klik untuk melihat detail task
* Menunjukkan agenda yang akan datang

### **3. Reminder Notifications**

Pengingat otomatis:

* **H-1 hari**
* **H-2 hari**
* **H-7 hari (1 minggu)**
  Notifikasi dikirimkan via:
* Notifikasi internal dashboard
* Email (opsional, menggunakan PHPMailer)

### **4. User Profile**

* Update profile
* Ganti password

### **5. Mode Gelap/Terang**

* Save preference di local storage

---

# ✅ **4. Struktur Folder Proyek**

```
/workmanage/
│
├── index.php
├── login.php
├── register.php
├── logout.php
│
├── dashboard.php
│
├── tasks/
│   ├── index.php
│   ├── add.php
│   ├── edit.php
│   ├── delete.php
│   └── update-status.php
│
├── calendar/
│   └── index.php
│
├── notifications/
│   └── index.php
│
├── api/
│   ├── tasks.php
│   ├── notifications.php
│   └── calendar.php
│
├── includes/
│   ├── db.php
│   ├── auth.php
│   ├── header.php
│   ├── navbar.php
│   ├── sidebar.php
│   ├── footer.php
│   └── functions.php
│
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── main.js
│   │   ├── tasks.js
│   │   └── calendar.js
│   ├── img/
│   └── icons/
│
├── cron/
│   └── reminder.php
│
└── config/
    └── config.php

```

---

# ✅ **5. Desain Database (MySQL)**

## **Tabel: users**

| field      | type         | note   |
| ---------- | ------------ | ------ |
| id         | INT PK AI    |        |
| name       | VARCHAR(255) |        |
| email      | VARCHAR(255) | unique |
| password   | VARCHAR(255) |        |
| created_at | DATETIME     |        |

---

## **Tabel: tasks**

| field       | type                        | note     |
| ----------- | --------------------------- | -------- |
| id          | INT PK AI                   |          |
| user_id     | INT                         | FK users |
| title       | VARCHAR(255)                |          |
| description | TEXT                        |          |
| priority    | ENUM('Low','Medium','High') |          |
| due_date    | DATE                        |          |
| status      | ENUM('Pending','Done')      |          |
| created_at  | DATETIME                    |          |

---

## **Tabel: notifications**

| field     | type                 | note     |
| --------- | -------------------- | -------- |
| id        | INT PK AI            |          |
| task_id   | INT                  | FK tasks |
| user_id   | INT                  | FK users |
| message   | TEXT                 |          |
| send_date | DATETIME             |          |
| is_read   | TINYINT(1) default 0 |          |

---

# ✅ **6. API Specification (PHP Native)**

## **1. GET /api/tasks.php**

Mengambil semua task user.
**Response:**

```json
[
  {
    "id": 1,
    "title": "Design homepage UI",
    "priority": "High",
    "due_date": "2025-02-05",
    "status": "Pending"
  }
]
```

---

## **2. POST /api/tasks.php**

Menambah task baru.

Input:

```json
{
  "title": "",
  "description": "",
  "priority": "",
  "due_date": ""
}
```

---

## **3. PUT /api/tasks.php?id=1**

Edit task berdasarkan ID.

---

## **4. DELETE /api/tasks.php?id=1**

---

## **5. GET /api/calendar.php**

Data event untuk kalender:

```json
[
  {
    "title": "Task A",
    "start": "2025-02-08"
  }
]
```

---

## **6. GET /api/notifications.php**

Ambil notifikasi yang belum dibaca.

---

# ✅ **7. Reminder System (CRON Job)**

File: `/cron/reminder.php`

CRON Job dijalankan 1x sehari:

```
0 8 * * * php /home/user/workmanage/cron/reminder.php
```

Script akan:

1. Cek semua task dengan due date:

   * besok (H-1)
   * 2 hari lagi (H-2)
   * 7 hari lagi (H-7)
2. Insert notifikasi ke tabel `notifications`
3. Kirim email via PHPMailer (opsional)

---

# ✅ **8. Frontend Development Roadmap**

### **Phase 1 – Struktur Layout**

* Navbar
* Sidebar
* Dashboard
* Tasks page
* Calendar page
* Settings page

### **Phase 2 – Task Management UI**

* Tabel tasks
* Modal Add Task
* Modal Edit Task
* Priority badges
* Checkbox status

### **Phase 3 – Calendar UI**

* Integrasi FullCalendar
* Event klik detail task

### **Phase 4 – Notification UI**

* Icon notifikasi di navbar
* Dropdown notifikasi
* Penanda "unread"

---

# ✅ **9. Backend Development Roadmap**

### **Phase 1 – Database + Auth**

* Register & Login
* Session management
* db.php (koneksi database)

### **Phase 2 – Task CRUD**

* Implementasi endpoint API
* Validasi input
* Pagination (opsional)

### **Phase 3 – Calendar Endpoint**

* Endpoint untuk FullCalendar

### **Phase 4 – Reminder System**

* Cron job
* PHPMailer
* Insert notifikasi otomatis

---

# ✅ **10. Hosting Readiness Checklist**

| Kebutuhan               | Status     |
| ----------------------- | ---------- |
| Domain                  | Siapkan    |
| Hosting (dengan PHP 8+) | Wajib      |
| MySQL Database          | Wajib      |
| Cron Job                | Wajib      |
| SSL                     | Disarankan |

---

# 🎯 **Kesimpulan**

Dokumen di atas adalah **spesifikasi lengkap** untuk membangun sistem WorkManage versi produksi dengan:

* Frontend: HTML + CSS + JS + Bootstrap
* Backend: PHP Native
* Database: MySQL
* Fitur lengkap: task, kalender, reminder otomatis, notifikasi, dashboard.

Jika kamu ingin, aku bisa lanjutkan dengan:
✅ Membuat **ERD database lengkap**
✅ Membuat **flowchart sistem**
✅ Membuat **file struktur backend siap pakai**

---

# ERD

+-------------------+
|      USERS        |
+-------------------+
| id (PK)           |
| name              |
| email             |
| password          |
| created_at        |
+---------+---------+
          |
          | 1..N
          |
+---------v---------+
|      TASKS        |
+-------------------+
| id (PK)           |
| user_id (FK)      |
| title             |
| description       |
| priority          |
| due_date          |
| status            |
| created_at        |
+---------+---------+
          |
          | 1..N
          |
+---------v---------+
|   NOTIFICATIONS   |
+-------------------+
| id (PK)           |
| task_id (FK)      |
| user_id (FK)      |
| message           |
| send_date         |
| is_read           |
+-------------------+



Tinggal bilang: **"lanjutkan bagian X"**.
