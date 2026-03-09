# Todo list Springboot

![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring](https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white)
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)

This project is a to-do list built using **Java, Java Spring and PostgresSQL as the database** 

## Table of Contents

- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [Database](#database)

## Installation

1. Clone the repository:

```bash
git clone https://github.com/Amannu1/todo-List-Springboot
```

2. Install dependencies with Maven

3. Install [PostgresSQL](https://www.postgresql.org/)

## Usage

1. Start the application with Maven
2. The API will be accessible at http://localhost:8080


## API Endpoints
The API provides the following endpoints:

```markdown
GET /todos - Retrieve a list of all to-dos.

POST /todos - Register a new to-do list.

PUT /todos - Update a specific to-do.

DELETE /todos/{id} - Delete a specific to-do.
```
## Database
The project utilizes [PostgresSQL](https://www.postgresql.org/) as the database.
