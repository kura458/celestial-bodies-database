# 🌌 Celestial Bodies Database

A PostgreSQL relational database that models galaxies, stars, planets, moons, and planet classifications. The project demonstrates how related astronomical data can be organized using primary keys, foreign keys, constraints, and SQL.

## Project overview

The database contains five related tables and sample records representing astronomical objects and their relationships.

## Database tables

| Table | Purpose | Records |
|---|---|---:|
| `galaxy` | Stores galaxy details | 6 |
| `star` | Stores stars and the galaxies they belong to | 6 |
| `planet` | Stores planets and their host stars | 12 |
| `moon` | Stores moons and their planets | 22 |
| `planet_types` | Stores planet classifications and descriptions | 5 |

**Total sample records: 51**

## Relationships

- One galaxy can contain many stars.
- One star can have many planets.
- One planet can have many moons.
- Each planet is associated with a planet classification recorded in `planet_types`.

The `star`, `planet`, and `moon` tables use foreign keys to connect the astronomical objects. Primary keys identify records, while unique constraints help prevent duplicate names.

## Technologies

- PostgreSQL
- SQL
- Git and GitHub
- GitHub Codespaces

## Project files

- `universe.sql` — PostgreSQL database dump containing the schema, sequences, constraints, relationships, and sample data.

## Requirements

- PostgreSQL
- A PostgreSQL user with permission to create databases and tables

## Restore the database

1. Clone the repository:

   ```bash
   git clone https://github.com/kura458/celestial-bodies-database.git
   cd celestial-bodies-database
   ```

2. Restore the database:

   ```bash
   psql -U postgres -f universe.sql
   ```

   The dump creates the `universe` database and expects the `freecodecamp` role referenced in its ownership statements. Make sure the role exists and has appropriate permissions, or adjust the dump for your PostgreSQL environment.

   **Important:** Review SQL dump commands before running them on a system with existing data. The dump starts with `DROP DATABASE universe;`, which can delete an existing database named `universe`.

3. Connect to the restored database:

   ```bash
   psql -U postgres -d universe
   ```

## Example queries

List all planets:

```sql
SELECT name, planet_type
FROM planet
ORDER BY name;
```

Find moons and their parent planets:

```sql
SELECT moon.name AS moon, planet.name AS planet
FROM moon
INNER JOIN planet USING (planet_id)
ORDER BY planet.name, moon.name;
```

List stars and their galaxies:

```sql
SELECT star.name AS star, galaxy.name AS galaxy
FROM star
INNER JOIN galaxy USING (galaxy_id)
ORDER BY galaxy.name, star.name;
```

## Learning objectives

- Create and restore a PostgreSQL database.
- Design relational tables with primary keys and foreign keys.
- Model one-to-many relationships.
- Apply unique and NOT NULL constraints.
- Insert, organize, and query related records.
- Use SQL joins to retrieve connected information.

## Author

**Kura Lemma** · [GitHub](https://github.com/kura458)

---
*Completed as part of the freeCodeCamp Relational Database Certification.*
