# House Rental Management System (PHP)

A simple PHP + MySQL web application for managing house rentals, bookings, tenants, and owners.

## Requirements

- [XAMPP](https://www.apachefriends.org/) (Apache + MySQL + PHP), or PHP + MySQL separately
- PHP 7.x or 8.x
- MySQL / MariaDB

## Setup

1. Copy the `HouseRentalMg-PHP` folder into `C:\xampp\htdocs\` (or serve it with PHP’s built-in server).
2. Start **Apache** and **MySQL** in XAMPP.
3. Import the database:
   - Open [phpMyAdmin](http://localhost/phpmyadmin)
   - **Import** → choose `HouseRentalMg-PHP/DATABASE FILE/house_rental.sql`
4. Database settings are in `HouseRentalMg-PHP/connection.php` (default: `root` with no password, database `house_rental`).

## Run

**With XAMPP:**

```
http://localhost/HouseRentalMg-PHP/index.html
```

**With PHP built-in server (from repo root):**

```bash
cd HouseRentalMg-PHP
php -S localhost:8000
```

Then open: `http://localhost:8000/index.html` (MySQL must still be running).

## Demo logins

| Role   | Email                  | Password |
|--------|------------------------|----------|
| Owner  | harry@gmail.com        | password |
| Tenant | spellfrancis@gmail.com | password |

## VS Code

Use **Terminal → Run Task → Start PHP server (House Rental)** or follow the XAMPP URL above.

## Author

Megha Singh (original project)
