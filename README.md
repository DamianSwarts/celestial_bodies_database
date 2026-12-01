# celestial_bodies_database
A PostgreSQL database that models a universe containing galaxies, stars, planets, moons, and asteroid belts.

## Project Overview
This project was created as part of a database design exercise using PostgreSQL. The database demonstrates the use of:

Primary keys

Foreign keys

One-to-many relationships

Data types such as INT, NUMERIC, VARCHAR, TEXT, and BOOLEAN

UNIQUE and NOT NULL constraints

## Database Structure
### Galaxy
Stores information about galaxies.

### Star
Stores information about stars and links each star to a galaxy.

### Planet
Stores information about planets and links each planet to a star.

### Moon
Stores information about moons and links each moon to a planet.

### Asteroid Belt
Stores information about asteroid belts associated with galaxies.

## Relationships
Galaxy → Star → Planet → Moon

One galaxy can contain many stars.

One star can contain many planets.

One planet can contain many moons.

## Technologies Used
PostgreSQL

SQL

Git

GitHub

## Database Dump
The complete database schema and data are included in:

universe.sql

## How to Restore the Database
Create the database from the dump file:

psql -U postgres < universe.sql
