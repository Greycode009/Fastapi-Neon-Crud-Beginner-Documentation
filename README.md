# FastAPI + Neon + SQLAlchemy + Alembic Complete Beginner Guide

# Introduction

This documentation teaches you how to build a complete CRUD API using:

- FastAPI
- PostgreSQL (Neon)
- SQLAlchemy 2.0
- Alembic
- Pydantic v2
- Async database connection

By the end, you will understand:

- Project structure
- Database connection
- Models
- Schemas
- Services
- Routes
- Alembic migrations
- CRUD operations
- Error handling
- Testing with Swagger

This guide is written for absolute beginners.

---

# What We Are Building

We are building a User Management API.

The API can:

- Create users
- Get all users
- Get single user
- Update users
- Delete users

This is called CRUD:

| Letter | Meaning |
|---|---|
| C | Create |
| R | Read |
| U | Update |
| D | Delete |

---

# Technologies Used

| Technology | Purpose |
|---|---|
| FastAPI | Backend framework |
| Neon | Cloud PostgreSQL database |
| SQLAlchemy | ORM (Database toolkit) |
| Alembic | Database migration tool |
| Pydantic v2 | Data validation |
| asyncpg | Async PostgreSQL driver |
| psycopg2-binary | Alembic PostgreSQL driver |

---

# Step 1 — Create Project Folder

Create a folder:

```bash
mkdir fastapi-crud
cd fastapi-crud
```

---

# Step 2 — Create Virtual Environment

## Windows Git Bash

```bash
python -m venv venv
```

Activate:

```bash
source venv/Scripts/activate
```

If successful:

```bash
(venv)
```

will appear in terminal.

---

# Step 3 — Create requirements.txt

Before installing packages, create a `requirements.txt` file.

## requirements.txt

```text
fastapi[standard]
sqlalchemy
asyncpg
psycopg2-binary
alembic
pydantic
pydantic-settings
email-validator
```

Explanation:

| Package | Purpose |
|---|---|
| fastapi[standard] | FastAPI framework + uvicorn |
| sqlalchemy | ORM |
| asyncpg | Async PostgreSQL driver |
| psycopg2-binary | PostgreSQL driver for Alembic |
| alembic | Database migrations |
| pydantic | Data validation |
| pydantic-settings | Environment settings |
| email-validator | Email validation support |

---

# Step 4 — Install Dependencies

After creating `requirements.txt`, install all dependencies:

```bash
pip install -r requirements.txt
```

Explanation:

- `-r` means read packages from file
- Installs all project dependencies together
- Easier for project sharing and deployment

---

# Step 5 — Project Structure

Create this structure:

```text
app/
├── main.py
├── config/
│   └── settings.py
├── db/
│   ├── model.py
│   └── session.py
└── features/
    └── user/
        ├── schema.py
        ├── service.py
        └── route.py
```

---

# Step 6 — Create Neon Database

1. Go to:

https://console.neon.tech

2. Create project
3. Copy database connection string

Example:

```env
postgresql+asyncpg://USER:PASSWORD@HOST/DATABASE?ssl=true
```

---

# Step 7 — Create .env File (Using Pydantic Settings)

Create `.env`

```env
DATABASE_URL=postgresql+asyncpg://USER:PASSWORD@HOST/DATABASE?ssl=true
```

Important:

- Replace USER
- Replace PASSWORD
- Replace HOST
- Replace DATABASE

---

# Step 8 — Create Settings File

## app/config/settings.py

```python
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    database_url: str


settings = Settings()
```

Explanation:

- Pydantic Settings automatically reads environment variables
- No need to manually use python-dotenv
- DATABASE_URL is loaded automatically from `.env` file

---

# Step 9 — Create Database Session

## app/db/session.py

```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker
from app.config.settings import settings

engine = create_async_engine(settings.database_url, echo=True)

AsyncSessionLocal = async_sessionmaker(
    engine,
    expire_on_commit=False
)


async def get_db():
    async with AsyncSessionLocal() as session:
        yield session
```

Explanation:

- create_async_engine() creates DB connection
- async_sessionmaker() creates DB session
- get_db() provides session to routes

---

# Step 10 — Create Model

## app/db/model.py

```python
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from sqlalchemy import String, Integer, Date
from datetime import date


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    first_name: Mapped[str] = mapped_column(String)
    last_name: Mapped[str] = mapped_column(String)
    age: Mapped[int] = mapped_column(Integer)
    email: Mapped[str] = mapped_column(String, unique=True)
    phone: Mapped[str] = mapped_column(String, unique=True)
    dob: Mapped[date] = mapped_column(Date)
    gender: Mapped[str] = mapped_column(String)
    description: Mapped[str] = mapped_column(String)
```

Explanation:

- Model represents database table
- SQLAlchemy automatically creates columns
- `unique=True` prevents duplicate data

---

# Step 11 — Initialize Alembic

Run:

```bash
alembic init alembic
```

This creates:

```text
alembic/
alembic.ini
```

---

# Step 12 — Configure Alembic

## Open:

```text
alembic/env.py
```

Replace with:

```python
from logging.config import fileConfig

from sqlalchemy import engine_from_config
from sqlalchemy import pool

from alembic import context

from app.config.settings import settings
from app.db.model import Base
from app.db.model import User

config = context.config

config.set_main_option(
    "sqlalchemy.url",
    settings.database_url.replace("+asyncpg", "")
)

if config.config_file_name is not None:
    fileConfig(config.config_file_name)


target_metadata = Base.metadata


def run_migrations_offline() -> None:
    url = config.get_main_option("sqlalchemy.url")

    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )

    with context.begin_transaction():
        context.run_migrations()



def run_migrations_online() -> None:
    connectable = engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    with connectable.connect() as connection:
        context.configure(
            connection=connection,
            target_metadata=target_metadata,
        )

        with context.begin_transaction():
            context.run_migrations()


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

Explanation:

- Alembic needs model metadata
- Alembic needs database URL
- Alembic creates migrations from models

---

# Step 13 — Create Migration

Generate migration:

```bash
alembic revision --autogenerate -m "create users table"
```

Apply migration:

```bash
alembic upgrade head
```

Now database tables are created.

---

# Step 14 — Create Schema

## app/features/user/schema.py

```python
from pydantic import BaseModel, EmailStr
from datetime import date
from enum import Enum


class Gender(str, Enum):
    male = "male"
    female = "female"
    other = "other"


class UserCreate(BaseModel):
    first_name: str
    last_name: str
    age: int
    email: EmailStr
    phone: str
    dob: date
    gender: Gender
    description: str


class UserUpdate(BaseModel):
    first_name: str | None = None
    last_name: str | None = None
    age: int | None = None
    email: EmailStr | None = None
    phone: str | None = None
    dob: date | None = None
    gender: Gender | None = None
    description: str | None = None


class UserResponse(UserCreate):
    id: int

    model_config = {
        "from_attributes": True
    }
```

Explanation:

- Schemas validate request data
- UserCreate → POST request
- UserUpdate → PUT request
- UserResponse → response format

---

# Step 15 — Create Service Layer

## app/features/user/service.py

```python
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from sqlalchemy.exc import IntegrityError
from fastapi import HTTPException

from app.db.model import User
from app.features.user.schema import UserCreate, UserUpdate


class UserService:
    def __init__(self, db: AsyncSession):
        self.db = db

    async def create_user(self, user: UserCreate):
        db_user = User(**user.model_dump())

        try:
            self.db.add(db_user)
            await self.db.commit()
            await self.db.refresh(db_user)
            return db_user

        except IntegrityError:
            await self.db.rollback()
            raise HTTPException(400, "Email or phone already exists")

    async def get_all_users(self):
        result = await self.db.execute(select(User))
        return result.scalars().all()

    async def get_user(self, user_id: int):
        return await self.db.get(User, user_id)

    async def update_user(self, user_id: int, user_data: UserUpdate):
        db_user = await self.db.get(User, user_id)

        if not db_user:
            return None

        for key, value in user_data.model_dump(exclude_unset=True).items():
            setattr(db_user, key, value)

        try:
            await self.db.commit()
            await self.db.refresh(db_user)
            return db_user

        except IntegrityError:
            await self.db.rollback()
            raise HTTPException(400, "Update failed")

    async def delete_user(self, user_id: int):
        db_user = await self.db.get(User, user_id)

        if not db_user:
            return False

        await self.db.delete(db_user)
        await self.db.commit()

        return True
```

Explanation:

- Service layer contains business logic
- Keeps routes clean
- Handles database operations

---

# Step 16 — Create Routes

## app/features/user/route.py

```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.ext.asyncio import AsyncSession

from app.db.session import get_db
from app.features.user.schema import UserCreate, UserUpdate, UserResponse
from app.features.user.service import UserService

router = APIRouter(prefix="/users", tags=["Users"])


@router.post("/", response_model=UserResponse)
async def create_user(data: UserCreate, db: AsyncSession = Depends(get_db)):
    service = UserService(db)
    return await service.create_user(data)


@router.get("/", response_model=list[UserResponse])
async def get_users(db: AsyncSession = Depends(get_db)):
    service = UserService(db)
    return await service.get_all_users()


@router.get("/{user_id}", response_model=UserResponse)
async def get_user(user_id: int, db: AsyncSession = Depends(get_db)):
    service = UserService(db)
    user = await service.get_user(user_id)

    if not user:
        raise HTTPException(404, "User not found")

    return user


@router.put("/{user_id}", response_model=UserResponse)
async def update_user(user_id: int, data: UserUpdate, db: AsyncSession = Depends(get_db)):
    service = UserService(db)
    user = await service.update_user(user_id, data)

    if not user:
        raise HTTPException(404, "User not found")

    return user


@router.delete("/{user_id}")
async def delete_user(user_id: int, db: AsyncSession = Depends(get_db)):
    service = UserService(db)
    success = await service.delete_user(user_id)

    if not success:
        raise HTTPException(404, "User not found")

    return {"message": "User deleted successfully"}
```

Explanation:

- Routes receive requests
- Routes call service methods
- Routes return responses

---

# Step 17 — Create Main File

## app/main.py

```python
from fastapi import FastAPI
from app.features.user.route import router

app = FastAPI()

app.include_router(router)
```

Explanation:

- Creates FastAPI app
- Includes routes

---

# Step 18 — Run Server

```bash
uvicorn app.main:app --reload
```

Server starts:

```text
http://127.0.0.1:8000
```

---

# Step 19 — Swagger Documentation

Open:

```text
http://127.0.0.1:8000/docs
```

FastAPI automatically generates API documentation.

---

# Step 20 — Test POST Request

Sample JSON:

```json
{
  "first_name": "Dipesh",
  "last_name": "Shrestha",
  "age": 22,
  "email": "dipesh999@gmail.com",
  "phone": "9812345678",
  "dob": "2002-04-12",
  "gender": "male",
  "description": "Backend developer"
}
```

---

# Step 21 — API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /users/ | Create user |
| GET | /users/ | Get all users |
| GET | /users/{id} | Get single user |
| PUT | /users/{id} | Update user |
| DELETE | /users/{id} | Delete user |

---

# Common Errors and Solutions

# Error: No module named asyncpg

Install:

```bash
pip install asyncpg
```

---

# Error: No module named psycopg2

Install:

```bash
pip install psycopg2-binary
```

---

# Error: Target database is not up to date

Run:

```bash
alembic upgrade head
```

---

# Error: UserUpdate does not exist

Create UserUpdate schema.

---

# Error: Internal Server Error

Usually caused by:

- duplicate email
- missing table
- migration not applied

---

# Important Concepts

# What is ORM?

ORM = Object Relational Mapper

It converts:

Python objects ↔ Database tables

---

# What is Alembic?

Alembic manages database schema changes.

Example:

- Add column
- Create table
- Delete table

---

# What is Pydantic?

Pydantic validates incoming data.

Example:

- email format
- integer validation
- required fields

---

# What is Async?

Async allows multiple requests simultaneously.

Benefits:

- Faster APIs
- Better performance
- Non-blocking operations

---

# Final Result

You successfully built:

- FastAPI backend
- PostgreSQL database
- Async SQLAlchemy setup
- Alembic migrations
- CRUD API
- Validation system
- Error handling
- Swagger documentation

---

# Final Commands Cheat Sheet

## Run server

```bash
uvicorn app.main:app --reload
```

## Create migration

```bash
alembic revision --autogenerate -m "message"
```

## Apply migration

```bash
alembic upgrade head
```

## Install dependencies

```bash
pip install -r requirements.txt
```

---

# Congratulations

You now understand how a real backend project works using FastAPI, SQLAlchemy, Neon, Alembic, and Pydantic v2.

