# 🚗 Fleet & Transport Management System
**Project Status:** 🔴 Not Started  
**Priority:** ⭐⭐⭐⭐ High  
**Target Market:** Truck companies, school van services, delivery fleets, ride services, tour operators  
**Tech Stack (Planned):** Node.js + SQLite + HTML/CSS/JS + WhatsApp Bot

---

## 📋 Project Overview

Pakistan mein lakhs of transport businesses hain — truck companies, school van services,
courier fleets, rent-a-car, tour operators. Koi bhi inka proper digital management nahi 
kar raha. Driver ka record, fuel ka hisaab, vehicle maintenance, trip logs, payments — 
sab kuch paper pe hota hai. 

TripSync-2.0 ka core logic extend kar ke yeh system ban sakta hai.

---

## ✅ Features To Develop (Kya Banana Hai)

### 1. 🔐 Login & User Roles
- [ ] Admin / Owner login
- [ ] Manager login
- [ ] Driver app (simple mobile interface)
- [ ] Accountant (view reports only)

### 2. 🚛 Vehicle Management
- [ ] Vehicle registration (Number plate, Model, Type, Year, Capacity)
- [ ] Vehicle photos upload
- [ ] Vehicle documents tracking (Fitness, Route Permit, Insurance, Token)
- [ ] Document expiry alerts (15/30 days before)
- [ ] Vehicle status: Active / Under Maintenance / Off-road
- [ ] Vehicle assignment to driver

### 3. 👨‍✈️ Driver Management
- [ ] Driver profile (Name, CNIC, Phone, Address, License No.)
- [ ] License type & expiry date
- [ ] Driver photo upload
- [ ] Driver assignment to vehicle
- [ ] Driver salary structure
- [ ] Driver performance notes

### 4. 🗺️ Trip / Route Management
- [ ] Trip creation (From, To, Date, Vehicle, Driver, Customer)
- [ ] Trip types: One-way, Round-trip, Monthly contract
- [ ] Trip status: Scheduled / In Progress / Completed / Cancelled
- [ ] Distance & estimated fuel calculation
- [ ] Trip cost calculation
- [ ] Trip history per vehicle / driver

### 5. ⛽ Fuel Management
- [ ] Fuel purchase entry (date, vehicle, liters, price, station)
- [ ] Fuel given to driver log
- [ ] Fuel efficiency calculation (KM per liter)
- [ ] Fuel expense report per vehicle
- [ ] Fuel cost per trip calculation

### 6. 🔧 Vehicle Maintenance
- [ ] Maintenance schedule (next oil change, tyre, service)
- [ ] Maintenance log (what was done, cost, date)
- [ ] Upcoming maintenance alerts
- [ ] Mechanic/workshop records
- [ ] Spare parts cost tracking

### 7. 💳 Customer / Party Management
- [ ] Customer list (company/individual)
- [ ] Contract rates per customer
- [ ] Monthly contract customers
- [ ] Customer outstanding balance
- [ ] Customer statement

### 8. 🧾 Billing & Invoicing
- [ ] Trip invoice generation
- [ ] Monthly contract invoice
- [ ] Payment recording
- [ ] Outstanding balance tracking
- [ ] Invoice print / share via WhatsApp

### 9. 💸 Expense Management
- [ ] Driver advance / kharch entry
- [ ] Road expenses (Toll, Dacoit charges — sad but real)
- [ ] Loading/unloading charges
- [ ] Driver daily allowance (Per diem)
- [ ] Expense approval workflow

### 10. 💰 Driver Salary & Payroll
- [ ] Monthly salary calculation
- [ ] Trip-based incentive calculation
- [ ] Advance deductions
- [ ] Salary slip generation
- [ ] Salary payment history

### 11. 📊 Reports & Analytics
- [ ] Fleet summary (vehicles, drivers, active trips)
- [ ] Vehicle-wise revenue & expense report
- [ ] Driver-wise trip report
- [ ] Fuel consumption report
- [ ] Maintenance cost report
- [ ] Profit per trip analysis
- [ ] Customer outstanding report
- [ ] Monthly P&L for transport business

### 12. 📱 WhatsApp Integration
- [ ] Trip assignment notification to driver
- [ ] Customer payment reminder
- [ ] Vehicle document expiry alert to owner
- [ ] Daily fleet summary to owner
- [ ] Maintenance due alert

### 13. 🗓️ School Van Special Module (Sub-module)
- [ ] Student pickup/drop route management
- [ ] Monthly fee collection from parents
- [ ] Route-wise student list
- [ ] Attendance marking per trip
- [ ] Monthly fee reminder to parents via WhatsApp

### 14. ⚙️ Settings
- [ ] Company name, logo, address
- [ ] Default fuel rate
- [ ] Driver allowance rules
- [ ] Notification preferences
- [ ] Backup & restore

### 15. 🔒 Licensing
- [ ] 15-day trial
- [ ] License key per company
- [ ] Network version for large fleets

---

## 🛠️ Tech Stack Details

| Layer | Technology |
|-------|-----------|
| Backend | Node.js + Express |
| Database | SQLite |
| Frontend | HTML + CSS + JS |
| Maps | Leaflet.js (free, offline maps) |
| WhatsApp | Baileys |
| Packaging | Electron (.exe) |

---

## 📁 Planned Folder Structure

```
Fleet-Transport-Management/
├── index.js                  # Main Node backend
├── database.js
├── db_config.json
├── index.html                # Dashboard
├── vehicles.html             # Vehicle management
├── drivers.html              # Driver management
├── trips.html                # Trip log
├── fuel.html                 # Fuel management
├── maintenance.html          # Maintenance log
├── customers.html            # Customer ledger
├── billing.html              # Invoices
├── expenses.html             # Expense tracking
├── payroll.html              # Driver salary
├── reports.html              # All reports
├── settings.html
├── whatsapp/
│   └── wa-server.js
├── 1. Start_App.bat
├── 1. End_App.bat
└── PROJECT_PLAN.md
```

---

## 💰 Monetization Plan

| Plan | Price | Features |
|------|-------|----------|
| Trial | Free (15 days) | Up to 3 vehicles |
| Small Fleet (5 vehicles) | Rs. 8,000 - 12,000 | |
| Medium Fleet (20 vehicles) | Rs. 20,000 - 30,000 | |
| Large Fleet (unlimited) | Rs. 40,000+ | Network version |
| Annual Maintenance | Rs. 3,000 - 5,000/year | |

---

## 🎯 Development Phases

| Phase | Tasks | Status |
|-------|-------|--------|
| Phase 1 | Vehicles + Drivers + Trips | 🔴 Not Started |
| Phase 2 | Fuel + Maintenance management | 🔴 Not Started |
| Phase 3 | Customer billing + Invoicing | 🔴 Not Started |
| Phase 4 | Expenses + Driver Payroll | 🔴 Not Started |
| Phase 5 | Reports + Analytics | 🔴 Not Started |
| Phase 6 | School Van module | 🔴 Not Started |
| Phase 7 | WhatsApp + Licensing | 🔴 Not Started |

---

## 📝 Notes & Ideas

- Naam rakhein: **FleetPak** ya **TransportPro** ya **SafariyatPro**
- TripSync-2.0 ka tour/booking logic reuse karo
- School van module = completely separate product bhi ban sakta hai
- GPS tracking integration Phase 2 mein (low-cost GPS device + SIM)
- Truck unions aur transport companies ke owners direct target karo

---

## 🔐 Final Phase: Security & Licensing System (Launch Se Pehle Lazim)

> **Is phase ko complete kiye baghair software sell nahi karna!**
> **Note:** SmartFlow/TripSync jaisi same Node.js architecture.

### Steps:

#### Step 1 — PC ID Generation (Node.js)
- [ ] `node-machine-id` → SHA256 → 16-char PC ID
- [ ] Fleet size based pricing enforce karo (5 vehicles, 20 vehicles, unlimited)

#### Step 2 — Trial (Server-Side, 15 days, 3 vehicles max)
- [ ] "Trial — X days, 3 vehicles maximum"
- [ ] Server pe register, file nahi

#### Step 3 — License Activation
- [ ] `XXXX-XXXX-XXXX-XXXX` key (Small/Medium/Large Fleet)
- [ ] `POST /api/activate` → `{key, pc_id, fleet_size}` → encrypted save

#### Step 4 — Startup Validation
- [ ] PC ID verify + expiry + fleet size check
- [ ] Har 3 din online + 7-din offline grace

#### Step 5 — Deactivation + Lock
#### Step 6 — Code Protection (JS obfuscator + Electron)
#### Step 7 — Admin License Panel (fleet size track karo)

### Phase Table:
| Phase | Tasks | Status |
|-------|-------|--------|
| Phase 8 | PC ID + Trial (3 vehicle limit) | 🔴 Not Started |
| Phase 8 | License activation (fleet size) | 🔴 Not Started |
| Phase 8 | Startup validation | 🔴 Not Started |
| Phase 8 | Deactivation + lock | 🔴 Not Started |
| Phase 8 | Admin license panel | 🔴 Not Started |
| Phase 8 | JS obfuscation + Electron build | 🔴 Not Started |
