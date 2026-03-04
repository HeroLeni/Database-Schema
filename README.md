Database Schema

Relational database schema for a basic e-commerce/order management system, featuring users, categories, products, and orders.
🗂️ Table of Contents

    Overview

    Tables

    Compatibility

    How to Use

Overview

This database act1 defines 4 core tables with constraints, default values, and auto-incremented primary keys. It's designed as a foundational schema for practicing relational database design and SQL queries.
Tables
users

Stores registered users.

| Column     | Type         | Constraints               |
| ---------- | ------------ | ------------------------- |
| id         | INT          | PK, AUTO_INCREMENT        |
| full_name  | VARCHAR(100) | NOT NULL                  |
| email      | VARCHAR(100) | NOT NULL, UNIQUE          |
| is_active  | BOOLEAN      | NOT NULL, DEFAULT true    |
| created_at | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP |

categories

Stores product categories.

| Column      | Type         | Constraints               |
| ----------- | ------------ | ------------------------- |
| id          | INT          | PK, AUTO_INCREMENT        |
| name        | VARCHAR(50)  | NOT NULL, UNIQUE          |
| description | VARCHAR(150) | NULL                      |
| created_at  | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP |

products

Stores available products.

| Column     | Type          | Constraints                     |
| ---------- | ------------- | ------------------------------- |
| id         | INT           | PK, AUTO_INCREMENT              |
| name       | VARCHAR(100)  | NOT NULL                        |
| price      | DECIMAL(10,2) | NOT NULL, DEFAULT 0, CHECK >= 0 |
| stock      | INT           | NOT NULL, DEFAULT 0, CHECK >= 0 |
| created_at | TIMESTAMP     | DEFAULT CURRENT_TIMESTAMP       |

orders

Stores customer orders.

| Column       | Type          | Constraints                     |
| ------------ | ------------- | ------------------------------- |
| id           | INT           | PK, AUTO_INCREMENT              |
| order_number | VARCHAR(20)   | NOT NULL, UNIQUE                |
| total        | DECIMAL(10,2) | NOT NULL, DEFAULT 0, CHECK >= 0 |
| status       | VARCHAR(20)   | NOT NULL, DEFAULT 'PENDING'     |
| created_at   | TIMESTAMP     | DEFAULT CURRENT_TIMESTAMP       |

⚙️ Compatibility

| Engine     | Min Version | Notes                                                                                             |
| ---------- | ----------- | ------------------------------------------------------------------------------------------------- |
| MySQL      | 5.7+        | Full support with AUTO_INCREMENT                                                                  |
| PostgreSQL | 10+         | Replace AUTO_INCREMENT with SERIAL or GENERATED ALWAYS AS IDENTITY; BOOLEAN is natively supported |

How to Use
MySQL

CREATE DATABASE act1;
USE act1;
-- then run the CREATE TABLE statements

PostgreSQL

CREATE DATABASE act1;
\c act1
-- then run the CREATE TABLE statements with SERIAL instead of AUTO_INCREMENT

Compatible with MySQL 5.7+ and PostgreSQL 10+.

Made By:
Juan Eduardo Zorrilla Chavez
Github: HeroLeni
Telegram: KaenNoYami