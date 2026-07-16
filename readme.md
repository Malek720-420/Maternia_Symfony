# 🌸 Maternia

> A comprehensive maternity health management platform built with **Symfony 6** and **JavaFX**, designed to support mothers, doctors, and administrators throughout the maternity journey.

---

## 📋 Table of Contents

- [About](#about)
- [Modules](#modules)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Network Setup](#network-setup)
- [Team](#team)

---

## About

Maternia is a full-stack maternity health platform that connects mothers, doctors, and system administrators through a unified web and desktop experience. The platform covers the full maternity lifecycle — from finding a doctor and booking consultations, to tracking baby development, shopping for maternity products, and hiring babysitters.

The system consists of two applications sharing a single MySQL database:
- **Symfony Web App** — browser-based interface for all users
- **JavaFX Desktop App** — native desktop client with full CRUD capabilities

Both applications stay fully synchronized in real time through a shared database hosted on a dedicated machine.

---

## Modules

### 👤 User Management
- Role-based access control: **Mothers**, **Doctors**, and **System Admins**
- Secure authentication with reCAPTCHA protection
- Face recognition login powered by **CompreFace** and **Luxand API**
- Profile management and account settings

### 🛒 Marketplace
- Maternity product listings with categories and search
- Shopping cart and order management
- Integrated **Stripe** payment processing (EUR)
- Shipping integration with **DHL** and **Aramex**
- Distance calculation via **OpenRouteService**

### 📅 Events
- Motherhood-focused events (yoga, promenades, café meetups, group activities)
- Event registration and calendar management
- Online event support via **Google Meet**

### 🩺 Consultations
- Doctor discovery and appointment booking
- **Google Calendar** integration for scheduling
- **Twilio SMS** notifications for appointment reminders
- Online consultations via **Google Meet**
- AI-powered baby cry classification

### 📈 Baby Follow-up
- Baby development tracking by stage
- Health metrics and milestone logging
- AI recommendations via **Gemini API**
- Doctor notes and follow-up scheduling

### 👶 Babysitting
- Browse and hire verified babysitters
- Availability scheduling and booking
- Messaging system between parents and caretakers
- Rating and review system

---

## Tech Stack

### Web Application (Symfony)
| Technology | Version | Purpose |
|---|---|---|
| PHP | 8.4 | Backend language |
| Symfony | 6.4 | Web framework |
| Doctrine ORM | 2.x | Database abstraction |
| Twig | 3.x | Templating engine |
| MySQL | 8.0 | Database |
| Stripe | Latest | Payment processing |
| Twilio | Latest | SMS notifications |
| Google Meet API | v2 | Video consultations |
| CompreFace | 1.2.0 | Face recognition |
| Gemini API | Latest | AI recommendations |

### Desktop Application (Java)
| Technology | Version | Purpose |
|---|---|---|
| Java | 17 (LTS) | Backend language |
| JavaFX | 17.0.14 | UI framework |
| Maven | 3.x | Build tool |
| MySQL Connector | 8.0.30 | Database connectivity |
| Scene Builder | Latest | FXML visual editor |

---

## Architecture

```
┌─────────────────────────┐         ┌─────────────────────────┐
│   Laptop 2 (Windows)    │         │   Laptop 1 (Zorin OS)   │
│                         │         │                         │
│  ┌───────────────────┐  │         │  ┌───────────────────┐  │
│  │  Symfony Web App  │──┼─────────┼─►│   MySQL 8.0       │  │
│  │  PHP 8.4 / WSL2   │  │         │  │   maternia_java   │  │
│  └───────────────────┘  │         │  └───────────────────┘  │
│                         │         │                         │
│  ZT: 10.237.230.196     │         │  ZT: 10.237.230.119     │
└─────────────────────────┘         └─────────────────────────┘
           ▲                                    ▲
           │                                    │
           └──────────────┬─────────────────────┘
                          │
            ┌─────────────▼───────────┐
            │   Desktop (Windows)     │
            │                         │
            │  ┌─────────────────┐    │
            │  │  JavaFX App     │    │
            │  │  Java 17        │    │
            │  └─────────────────┘    │
            │  ┌─────────────────┐    │
            │  │  Browser        │    │
            │  └─────────────────┘    │
            │                         │
            │  ZT: 10.237.230.175     │
            └─────────────────────────┘

     All traffic encrypted via ZeroTier VPN
```

---

## Prerequisites

### All Machines
- [ZeroTier](https://www.zerotier.com/) installed and joined to the project network

### Laptop 1 — Database Server (Zorin OS / Linux)
- MySQL 8.0
- ZeroTier (snap)

### Laptop 2 — Web Server (Windows + WSL2)
- WSL2 with Debian
- PHP 8.4
- Composer 2.x
- Symfony CLI
- ZeroTier for Windows

### Desktop — Client Machine (Windows)
- Java 17 (JDK)
- JavaFX SDK 17
- IntelliJ IDEA
- ZeroTier for Windows
- A modern browser

---

## Installation

### 1. Database (Laptop 1)

```bash
# Install MySQL
sudo apt update && sudo apt install mysql-server -y
sudo systemctl enable mysql
sudo systemctl start mysql

# Create database and user
sudo mysql -u root -p
```

```sql
CREATE DATABASE maternia_java;
CREATE USER 'appuser'@'%' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON maternia_java.* TO 'appuser'@'%';
FLUSH PRIVILEGES;
EXIT;
```

```bash
# Import schema
sudo mysql -u root -p maternia_java < /path/to/schema.sql

# Allow remote connections — edit mysqld.cnf
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
# Set: bind-address = 10.237.230.119
# Add: ssl=0 / skip_ssl

sudo systemctl restart mysql

# Firewall — allow only Laptop 2
sudo ufw allow from 10.237.230.196 to any port 3306
sudo ufw enable
```

### 2. Symfony Web App (Laptop 2 — WSL2)

```bash
# Install dependencies
sudo apt install php php-cli php-mbstring php-xml php-curl php-mysql php-zip curl unzip -y

# Install Composer
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer

# Install Symfony CLI
curl -1sLf 'https://dl.cloudsmith.io/public/symfony/stable/setup.deb.sh' | sudo -E bash
sudo apt install symfony-cli -y

# Clone / navigate to project
cd ~/Maternia
composer install
```

### 3. Java Desktop App (Desktop)

```bash
# In IntelliJ, open the project and let Maven resolve dependencies
# Ensure pom.xml has:
# - mysql-connector-java 8.0.30
# - javafx-controls 17.0.14
# - javafx-fxml 17.0.14
```

---

## Configuration

### Symfony — `.env`

```env
DATABASE_URL="mysql://appuser:your_password@10.237.230.119:3306/maternia_java?serverVersion=8.0&charset=utf8mb4"
```

### Java — `config.properties`

```properties
db.url=jdbc:mysql://10.237.230.119:3306/maternia_java?useSSL=false&allowPublicKeyRetrieval=true&autoReconnect=true
db.user=appuser
db.password=your_password
```

Place this file in both:
- Project root directory
- `src/main/resources/config.properties`

---

## Running the Application

### Start Symfony (Laptop 2)

```powershell
# Run the startup script (PowerShell as Admin)
PowerShell -ExecutionPolicy Bypass -File C:\maternia-start.ps1
```

```bash
# Then in WSL2
cd ~/Maternia
php -S 0.0.0.0:8000 -t public/
```

Access at: `http://10.237.230.196:8000`

### Start Java App (Desktop)

Run `Launcher.java` from IntelliJ IDEA with the following VM options:

```
--module-path "C:\Java\javafx-sdk-17\lib" --add-modules javafx.controls,javafx.fxml
```

---

## Network Setup

| Machine | OS | ZeroTier IP | Role |
|---|---|---|---|
| Laptop 1 | Zorin OS (Linux) | `10.237.230.119` | MySQL Database |
| Laptop 2 | Windows + WSL2 | `10.237.230.196` | Symfony Web Server |
| Desktop | Windows | `10.237.230.175` | Client + Java App |

All machines communicate over a private **ZeroTier** VPN network, providing stable IPs regardless of physical network changes.

---

## Key Integrations

| Service | Purpose | Module |
|---|---|---|
| Stripe | Payment processing | Marketplace |
| Twilio | SMS notifications | Consultations |
| Google Meet | Video consultations | Consultations, Events |
| Google Calendar | Appointment scheduling | Consultations |
| CompreFace | Face recognition login | User Management |
| Luxand API | Face detection | User Management |
| Gemini API | AI recommendations | Baby Follow-up |
| DHL API | Shipping & tracking | Marketplace |
| Aramex | Shipping rates | Marketplace |
| OpenRouteService | Distance calculation | Marketplace |
| Geoapify | Geolocation | Marketplace |
| reCAPTCHA | Bot protection | User Management |

---

## Team

Developed by **ESPRIT 3A35** — Maternia Team

---

*Maternia — Supporting every step of the maternity journey* 🌸

