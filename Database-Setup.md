# Database Setup

This page documents the installation and configuration of **MariaDB on Ubuntu (WSL)** and the database setup required for the project.

---

## Install MariaDB on Ubuntu (WSL)

MariaDB is used as the relational database management system for storing and managing application data.

### Update package index and install
```bash
sudo apt update
sudo apt install -y mariadb-server
```

### Start MariaDB service
```bash
sudo service mariadb start
```

### Secure MariaDB installation
```bash
sudo mysql_secure_installation
```
During the secure installation:
- Set a **root password**
- Remove anonymous users
- Disable remote root login
- Remove the test database

---

## Access MariaDB shell
```bash
sudo mysql -u root -p
```

---

## Project Database Configuration

Run the following SQL commands (in the MariaDB shell or via a `.sql` script) to create the project database, a dedicated user, and grant required privileges.

### Create database and user
```sql
CREATE DATABASE IF NOT EXISTS lost_and_found;
CREATE USER IF NOT EXISTS 'lf_user'@'localhost' IDENTIFIED BY 'your_password_here';
GRANT ALL PRIVILEGES ON lost_and_found.* TO 'lf_user'@'localhost';
FLUSH PRIVILEGES;
```

---

## Create Tables 

Use the SQL below as the minimal schema for the project.

### `users` table
```sql
CREATE TABLE IF NOT EXISTS users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(100) UNIQUE,
  phone VARCHAR(20),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### `items` table
```sql
CREATE TABLE IF NOT EXISTS items (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  category VARCHAR(100),
  image_url VARCHAR(255),
  status ENUM('lost','found','claimed') DEFAULT 'lost',
  reported_by INT,
  reported_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (reported_by) REFERENCES users(id) ON DELETE SET NULL
);
```

### `lost_reports` table
```sql
CREATE TABLE IF NOT EXISTS lost_reports (
  id INT AUTO_INCREMENT PRIMARY KEY,
  item_id INT NOT NULL,
  location VARCHAR(255),
  report_date DATE,
  contact_info VARCHAR(255),
  notes TEXT,
  FOREIGN KEY (item_id) REFERENCES items(id) ON DELETE CASCADE
);
```

### `found_reports` table
```sql
CREATE TABLE IF NOT EXISTS found_reports (
  id INT AUTO_INCREMENT PRIMARY KEY,
  item_id INT NOT NULL,
  location VARCHAR(255),
  report_date DATE,
  found_by INT,
  contact_info VARCHAR(255),
  notes TEXT,
  FOREIGN KEY (item_id) REFERENCES items(id) ON DELETE CASCADE,
  FOREIGN KEY (found_by) REFERENCES users(id) ON DELETE SET NULL
);
```

---

## Verify database setup
```sql
USE lost_and_found;
SHOW TABLES;
DESCRIBE users;
```