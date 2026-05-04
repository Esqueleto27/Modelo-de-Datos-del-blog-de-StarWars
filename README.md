# 🌌 Star Wars Blog Database Design

In this project, I designed and implemented the database structure for a Star Wars blog application. The main goal was to understand how to model real-world data using Entity-Relationship Diagrams (ERD) and translate that into a working database using Python and SQLAlchemy.

## 🚀 Project Overview

The idea behind this project is to simulate a blog where users can explore Star Wars content and save their favorite planets and characters.

To achieve this, I built a relational database that handles:

- User registration and authentication
- Storage of Star Wars characters and planets
- A system for users to save their favorites
- Relationships between all entities

This project focuses heavily on backend logic and database design rather than frontend development.

## 🧠 What I Learned

- How to design a database from scratch based on application requirements
- Understanding relationships:
  - One-to-One
  - One-to-Many
  - Many-to-Many
- Using **SQLAlchemy** to define models and relationships
- Generating UML diagrams from code
- Structuring clean and scalable database schemas

## 🛠️ Technologies Used

- Python
- SQLAlchemy
- Pipenv
- UML / ER Diagrams
- Quick Database Diagrams (for planning)

## 🧩 Database Structure

The database includes at least the following models:

### 1. User

Stores user information:

- Email
- Password
- First name
- Last name
- Subscription date

### 2. Planet

Stores information about Star Wars planets:

- Name
- Climate
- Population

### 3. Character

Stores information about characters:

- Name
- Gender
- Height

### 4. Favorite

Handles the relationship between users and their favorite items:

- User reference
- Planet or Character reference

This allows users to save multiple favorites, creating a **many-to-many relationship**.

## 🔗 Relationships

- A user can have many favorites
- A planet can be favorited by many users
- A character can be favorited by many users

## ⚙️ Installation & Setup

1. Clone the repository:

```bash
git clone https://github.com/your-username/galactic-blog-database-design.git
```
