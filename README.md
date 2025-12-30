# Airport Database Management System

## 📋 Deskripsi Project
Sistem database manajemen bandara yang komprehensif untuk mengelola operasional penerbangan, penumpang, bagasi, dan karyawan. Database ini dirancang untuk mendukung operasi bandara skala internasional dengan multiple airlines, terminals, dan flights.

## 🎯 Fitur Utama
- **Manajemen Maskapai**: Data 50 maskapai internasional dengan informasi kontak dan kode IATA
- **Manajemen Pesawat**: 200 aircraft dengan berbagai model dan kapasitas
- **Manajemen Terminal & Gate**: 10 terminal dengan 100 gate beserta status ketersediaan
- **Manajemen Penumpang**: 500 passenger records dengan data lengkap
- **Manajemen Penerbangan**: 300 flight schedules dengan status real-time
- **Sistem Tiket**: Ticketing system dengan class (economy, business, first)
- **Tracking Bagasi**: 500 baggage records dengan status tracking
- **Manajemen Karyawan**: 200 employee records dengan berbagai departemen

## 🗄️ Struktur Database

### Entity Relationship
```
Airline ──< Aircraft ──< Flight >── Gate ──< Terminal
                         ↓  ↑
                    Ticket  Baggage
                         ↓  ↑
                      Passenger
                      
Employee (Independent)
```

### Tabel Utama
1. **Airline** - Data maskapai penerbangan
2. **Aircraft** - Informasi pesawat dan maintenance
3. **Terminal** - Informasi terminal bandara
4. **Gate** - Gate penerbangan dengan status
5. **Passenger** - Data penumpang
6. **Flight** - Jadwal dan status penerbangan
7. **Ticket** - Pemesanan tiket
8. **Employee** - Data karyawan bandara
9. **Baggage** - Tracking bagasi penumpang

## 🚀 Cara Menggunakan

### Prerequisites
- MySQL 5.7 atau lebih tinggi
- MySQL Workbench (opsional, untuk visualisasi)

### Instalasi

1. **Clone repository**
```bash
git clone https://github.com/[username]/airport-database-management.git
cd airport-database-management
```

2. **Buka MySQL**
```bash
mysql -u root -p
```

3. **Import database**
```sql
SOURCE database/FP_ManBasDat_2025_024_030_031_Revisi.sql
```

4. **Verifikasi instalasi**
```sql
USE airport_db;
SHOW TABLES;
```

## 📊 Sample Queries

### 1. Melihat semua penerbangan hari ini
```sql
SELECT f.flight_id, 
       al.airline_name,
       f.departure_airport,
       f.arrival_airport,
       f.scheduled_departure,
       f.status
FROM Flight f
JOIN Aircraft ac ON f.aircraft_id = ac.aircraft_id
JOIN Airline al ON ac.airline_id = al.airline_id
WHERE DATE(f.scheduled_departure) = CURDATE()
ORDER BY f.scheduled_departure;
```

### 2. Status bagasi penumpang
```sql
SELECT p.first_name, p.last_name,
       b.baggage_id,
       b.tag_number,
       b.weight,
       b.status
FROM Passenger p
JOIN Baggage b ON p.passenger_id = b.passenger_id
WHERE p.passenger_id = 1;
```

### 3. Statistik penerbangan per maskapai
```sql
SELECT al.airline_name,
       COUNT(f.flight_id) as total_flights,
       SUM(CASE WHEN f.status = 'on-time' THEN 1 ELSE 0 END) as on_time,
       SUM(CASE WHEN f.status = 'delayed' THEN 1 ELSE 0 END) as delayed,
       SUM(CASE WHEN f.status = 'cancelled' THEN 1 ELSE 0 END) as cancelled
FROM Airline al
JOIN Aircraft ac ON al.airline_id = ac.airline_id
JOIN Flight f ON ac.aircraft_id = f.aircraft_id
GROUP BY al.airline_name
ORDER BY total_flights DESC;
```

### 4. Kapasitas terminal
```sql
SELECT t.terminal_name,
       t.capacity,
       COUNT(g.gate_id) as total_gates,
       SUM(CASE WHEN g.status = 'available' THEN 1 ELSE 0 END) as available_gates,
       SUM(CASE WHEN g.status = 'in-use' THEN 1 ELSE 0 END) as in_use_gates
FROM Terminal t
JOIN Gate g ON t.terminal_id = g.terminal_id
GROUP BY t.terminal_id;
```

## 📈 Statistik Database
- **Total Airlines**: 50
- **Total Aircraft**: 200
- **Total Passengers**: 500
- **Total Flights**: 300
- **Total Tickets**: 50
- **Total Baggage**: 500
- **Total Employees**: 200
- **Total Gates**: 100
- **Total Terminals**: 10

## 🔍 Use Cases
1. **Airline Operations**: Monitoring flight schedules, aircraft maintenance
2. **Passenger Services**: Ticketing, baggage tracking, check-in management
3. **Airport Management**: Gate allocation, terminal capacity planning
4. **HR Management**: Employee scheduling, department organization
5. **Analytics**: Flight statistics, passenger trends, operational efficiency

## 🛠️ Technology Stack
- **Database**: MySQL 8.0
- **Design Tool**: MySQL Workbench
- **Documentation**: Markdown

## 📝 Database Schema Features
- **Foreign Key Constraints**: Menjaga integritas referensial
- **ENUM Types**: Untuk status dan kategori yang terbatas
- **Indexed Fields**: Primary keys untuk performa optimal
- **Normalized Design**: 3NF (Third Normal Form)

## 👥 Contributors
- [Nama Anda] - Database Design & Implementation
- [Nama Anggota Tim 1] - Data Population & Testing
- [Nama Anggota Tim 2] - Query Optimization & Documentation

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact
- Email: [your.email@example.com]
- LinkedIn: [Your LinkedIn]
- Portfolio: [Your Portfolio Website]

## 🙏 Acknowledgments
- Project untuk Final Project Mata Kuliah Manajemen Basis Data
- Universitas: [Nama Universitas]
- Tahun: 2025

---
⭐ Jika project ini membantu, jangan lupa berikan star!
