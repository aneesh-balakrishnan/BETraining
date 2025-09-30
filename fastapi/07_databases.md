## Working with Databases

FastAPI itself does not mandate any particular database library or ORM.  You can use any relational or non‑relational database.  The official tutorial demonstrates integration using **SQLModel**, which combines SQLAlchemy and Pydantic and was created by the author of FastAPI.

### Overview

FastAPI does **not** require you to use a SQL database.  You can choose any database you want【664383427017282†L293-L305】.  SQLModel is used in the examples because it builds upon SQLAlchemy and Pydantic to provide a convenient way to declare tables and data models.  SQLModel works with many database engines including PostgreSQL, MySQL, SQLite, Oracle and Microsoft SQL Server【664383427017282†L307-L315】.

### Installing SQLModel

Install the package in your virtual environment:

```bash
pip install sqlmodel
```

### Creating the Database Model

Define a class that inherits from `sqlmodel.SQLModel` and set `table=True` to create a table model.  Each attribute becomes a column.  Use `Field(primary_key=True)` to designate the primary key:

```python
from typing import Annotated
from fastapi import FastAPI, Depends, HTTPException, Query
from sqlmodel import Field, Session, SQLModel, create_engine, select

class Hero(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    name: str = Field(index=True)
    age: int | None = Field(default=None, index=True)
    secret_name: str
```

### Creating the Engine and Tables

Create a database engine with `create_engine()`, optionally passing `connect_args` when using SQLite to allow multiple threads.  Then call `SQLModel.metadata.create_all(engine)` to create the tables【664383427017282†L354-L390】:

```python
sqlite_url = "sqlite:///./database.db"
connect_args = {"check_same_thread": False}
engine = create_engine(sqlite_url, connect_args=connect_args)

def create_db_and_tables():
    SQLModel.metadata.create_all(engine)
```

### Dependency for Database Session

Use a dependency to provide a database session to your endpoints.  The session is created and closed automatically for each request:

```python
def get_session():
    with Session(engine) as session:
        yield session

SessionDep = Annotated[Session, Depends(get_session)]
```

### CRUD Operations

Here is a complete example of an API with create, read and delete operations for heroes【664383427017282†L374-L433】:

```python
app = FastAPI()

@app.on_event("startup")
def on_startup():
    create_db_and_tables()

@app.post("/heroes/")
def create_hero(hero: Hero, session: SessionDep) -> Hero:
    session.add(hero)
    session.commit()
    session.refresh(hero)
    return hero

@app.get("/heroes/")
def read_heroes(
    session: SessionDep,
    offset: int = 0,
    limit: Annotated[int, Query(le=100)] = 100,
) -> list[Hero]:
    heroes = session.exec(select(Hero).offset(offset).limit(limit)).all()
    return heroes

@app.get("/heroes/{hero_id}")
def read_hero(hero_id: int, session: SessionDep) -> Hero:
    hero = session.get(Hero, hero_id)
    if not hero:
        raise HTTPException(status_code=404, detail="Hero not found")
    return hero

@app.delete("/heroes/{hero_id}")
def delete_hero(hero_id: int, session: SessionDep):
    hero = session.get(Hero, hero_id)
    if not hero:
        raise HTTPException(status_code=404, detail="Hero not found")
    session.delete(hero)
    session.commit()
    return {"ok": True}
```

### Notes on Production Databases

The example above uses SQLite for simplicity because it stores data in a single file and requires no server installation【664383427017282†L316-L318】.  For production, you should use a more robust database like PostgreSQL or MySQL【664383427017282†L319-L320】.  SQLModel works seamlessly with any engine supported by SQLAlchemy.【664383427017282†L307-L315】

### Alternatives

You are not limited to SQLModel.  You can use raw SQLAlchemy, another ORM, or even a NoSQL database.  The techniques shown here—creating a dependency to provide a session and performing operations inside path functions—can be adapted to any database library.