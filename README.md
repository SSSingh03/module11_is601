# Module 11 – Calculation Model with Validation and CI/CD

## Overview
This project extends a FastAPI application by implementing a Calculation model using SQLAlchemy, validating input with Pydantic schemas, and integrating testing and CI/CD workflows.

The application supports basic arithmetic operations (Add, Subtract, Multiply, Divide) with proper validation and database integration.

---

## Features

### ✅ Calculation Model (SQLAlchemy)
- Fields: `id`, `a`, `b`, `type`, `result`
- Stored in PostgreSQL database
- Supports persistence and querying

### ✅ Pydantic Schemas
- `CalculationCreate` for input validation
- `CalculationRead` for output serialization
- Prevents invalid operations (e.g., division by zero)

### ✅ Factory Pattern
- Handles operation selection (Add, Subtract, Multiply, Divide)
- Keeps logic modular and extensible

### ✅ User Authentication System
- Password hashing using `passlib`
- JWT token creation and verification
- User registration and authentication
- Validation for duplicate users and weak passwords

### ✅ API Endpoints
- `/add`, `/subtract`, `/multiply`, `/divide`
- `/users/` for user creation

### ✅ Testing
- Unit tests for operations and validation
- Integration tests for database and authentication
- Core test suite passes successfully

Run tests locally:
```bash
pytest -k "not e2e" -v
CI/CD Pipeline

GitHub Actions is configured to:

Install dependencies
Spin up PostgreSQL service
Run tests automatically on push

Workflow file:

.github/workflows/test.yml
Docker

Build and run locally:

docker compose up --build

Docker Hub Repository:

https://hub.docker.com/r/ssingh1119/module11_is601
Project Structure
app/
├── models/
│   ├── user.py
│   └── calculation.py
├── schemas/
│   ├── user.py
│   └── calculation.py
├── operations/
│   └── calculation_factory.py
├── auth/
├── database.py
├── main.py

tests/
├── unit/
├── integration/
└── e2e/
Reflection

In this module, I implemented a Calculation model using SQLAlchemy and added validation using Pydantic schemas. This helped ensure that only valid data is processed and stored, particularly for edge cases such as division by zero.

I also implemented a factory pattern to organize calculation logic in a scalable way. This made it easier to manage different operation types while keeping the code modular.

One of the main challenges was configuring the development environment, including Docker, PostgreSQL, and GitHub Actions. Debugging dependency issues and ensuring tests ran consistently in CI required careful setup of the workflow and requirements.

Overall, this project improved my understanding of backend development, database integration, validation, testing, and CI/CD pipelines.
