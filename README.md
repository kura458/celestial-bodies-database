# 🌌 Celestial Bodies Database

A PostgreSQL database project that stores information about galaxies, stars, planets, moons, and planet types. Built as part of the freeCodeCamp Relational Database Certification.

## 📋 Project Overview

This project demonstrates relational database design using PostgreSQL. It includes five related tables, primary keys, foreign keys, unique constraints, and sample data.

## 🗂️ Database Tables

| Table | Description | Records |
|---|---|---:|
| `galaxy` | Stores galaxy information | 6 |
| `star` | Stores stars and their galaxy relationships | 6 |
| `planet` | Stores planets and their star relationships | 12 |
| `moon` | Stores moons and their planet relationships | 22 |
| `planet_types` | Stores different planet classifications | 5 |

**Total records: 51**

## 🔗 Database Relationships

- One galaxy can contain many stars.
- One star can have many planets.
- One planet can have many moons.
- The `planet_types` table stores planet classifications.

## 🛠️ Technologies Used

- PostgreSQL
- SQL
- Git
- GitHub
- GitHub Codespaces

## 📁 Project Files

- `universe.sql` — SQL database dump containing the database structure, relationships, constraints, and sample data.

## 🚀 How to Restore the Database

1. Make sure PostgreSQL is installed.
2. Open a terminal in the project directory.
3. Run:

```bash
psql -U postgres -f universe.sql
```

The SQL dump creates the `universe` database and restores its tables and data. The PostgreSQL user must have permission to create databases and use the `freecodecamp` role referenced in the dump, or the dump may need role adjustments.

## 🎯 Learning Objectives

- Create and manage relational databases.
- Design tables with primary and foreign keys.
- Establish relationships between tables.
- Insert and organize relational data.
- Export a PostgreSQL database using `pg_dump`.

## 👨‍💻 Author

**Kura Lemma**

GitHub: [@kura458](https://github.com/kura458)

---

*Completed as part of the freeCodeCamp Relational Database Certification curriculum.*
