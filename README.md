# Car Rental Management System 
# Car Rental Management System (Pakistan Edition) 🇵🇰

Developed in accordance with the Software Requirements Specification (SRS) submitted by:
*Department*: Department of Computer Science, Quaid-i-Azam University, Islamabad

---

##  Key Features & Pakistani Customization

1. **Pakistani Localization & Legal Verification**:
   - Currency in **Pakistani Rupee (PKR / ₨)** with proper thousand-separator formatting.
   - Pakistani Cities: **Islamabad, Rawalpindi, Lahore, Karachi, Peshawar, Multan, Faisalabad**.
   - Identity verification: **13-digit NADRA CNIC** (`XXXXX-XXXXXXX-X`) and Pakistani Driving License numbers.
   - Contact verification: **11-digit mobile phone numbers** (`03XX-XXXXXXX`).
   - Popular Pakistani fleet: Suzuki Alto 660cc, Suzuki Cultus AGS, Toyota Yaris ATIV X, Honda City Aspire, Toyota Corolla Altis Grande, Honda Civic RS Turbo, KIA Sportage AWD, Toyota Fortuner Legender 4x4, and Toyota Hiace Grand Cabin (14-seater).
   - **Driver / Chauffeur Service Option**: **₨ 3,000 / day** flat fee.
   - Popular Pakistani payment channels: **JazzCash, EasyPaisa, SadaPay/NayaPay, Credit/Debit Card, and Cash on Delivery/Pickup**.

2. Owner Features & Audit Logging (Requested):
Daily Business Records File: The owner can inspect any day's transactions, revenue, and bookings, and download a complete daily_records_YYYY-MM-DD.csv file in 1 click.
User Login Audit Trail**: Every login attempt (Admin or Customer) is logged with timestamp, user name, email, IP address, device info, and status (Success/Failed), and can be downloaded as a **`login_audit_records.csv`** file.
   Sign In / Registration Portal: Clear sign-in/register gateway right at the start with pre-filled demo accounts for easy testing.

3. Customer Portal (SRS FR001, FR002, FR003, UC001, UC002):
   - Vehicle Search & Multi-filter (City, Category, Brand, Transmission, Price Range).
   - Dynamic real-time rental cost calculator.
   - Promo coupon discounts (`AZADI2026`, `QAU2026`, `WELCOME10`).
   - Travel accessories add-ons (Child safety seat, GPS navigation, Motorway M-Tag).
   - Digital tax invoice & printable booking voucher.
   - "My Bookings" dashboard with booking cancellation & vehicle review/rating system.

4. Admin / Management Module (SRS Section 1.7, 1.11, DFD Level 1 & 2):
   - Real-time KPI metrics (Total Revenue, Active Rentals, Fleet Status, Pending Approvals).
   - Fleet Management (CRUD: Add, Edit, Delete vehicle with specs, photo, and registration plate).
   - Booking lifecycle manager (Approve, Handover Car, Mark Returned, Cancel).
   - Customer account directory with verified CNIC & spending history.
   - Monthly revenue analytics & top rented car reports.

---

## 🗄️ Database Architecture & Storage

The system provides two production-grade database files:
1. car_rental_pk.db`** (SQLite): Ready out of the box, zero configuration required.
2. schema.sql (SQLite): Standard schema script.
3. schema_mysql.sql (MySQL): Fully compatible with MySQL / phpMyAdmin / XAMPP / WAMP for university submission or external deployment.

### Relational Schema Tables:
- `users`: Customer and administrator accounts.
- `login_logs`: Security and login audit trail for the owner.
- `categories`: Hatchback, Compact Sedan, Executive Sedan, SUV, Van.
- `cars`: Vehicle inventory with registration plates, specs, status, and daily rates in PKR.
- `accessories`: Add-on items (Baby seat, GPS, M-Tag).
- `coupons`: Promo codes and discount rules.
- `bookings`: Reservations linking customer, vehicle, duration, driver fee, and total PKR.
- `payments`: Payment records, transaction IDs, and methods (JazzCash, EasyPaisa, etc.).
- `reviews`: Customer ratings (1-5 stars) and feedback.

---

## 🚀 How to Run the Software

### Option 1: One-Click Launch (Opens directly in your browser)
Simply double-click:
```bat
run.bat
```
> *This automatically initializes the database, opens your default web browser at `http://127.0.0.1:5000`, and starts the Python backend server.*

Or double-click:
```vbs
open_app_silently.vbs
```
> *Runs the server silently in the background and opens the website directly in your browser without showing any terminal window.* (To stop it later, run `stop_server.bat`).

### Option 2: Command Line
1. Install requirements:
   ```bash
   pip install -r requirements.txt
   ```
2. Initialize & seed database (creates `car_rental_pk.db`):
   ```bash
   python database_setup.py
   ```
3. Start web application:
   ```bash
   python app.py
   ```
4. Open your browser and navigate to:
   ```
   http://127.0.0.1:5000
   ```

---

## 🔑 Default Login Credentials

| Role | Email | Password | Access / Privileges |
|------|-------|----------|---------------------|
| **System Owner / Admin** | `admin@rentacar.pk` | `admin123` | Full dashboard, fleet CRUD, daily records export, login audit log |
| **Customer Demo Account** | `samiullah@qau.edu.pk` | `password123` | Book vehicles, view bookings, print invoices, submit reviews |
| **Customer Demo Account 2** | `fazal@qau.edu.pk` | `password123` | Standard customer privileges |

