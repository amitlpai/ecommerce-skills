---
name: python-api-design
description: Use when designing or building Python REST APIs. Covers project structure, the Router → Service → Repository layer split, Pydantic request/response schemas, dependency injection, async patterns, error handling, and authentication. Invoke when scaffolding a new FastAPI service, adding an endpoint, designing a repository layer, or wiring auth middleware. Primary framework is FastAPI; Flask and Django REST Framework patterns noted where they diverge.
license: MIT
metadata:
  domain: backend
  triggers: FastAPI, Python API, REST API Python, Pydantic, APIRouter, dependency injection Python, async Python, Python microservice
  role: specialist
  scope: design-and-implementation
  output-format: code
  related-skills: go-kit, python-testing
---

# Python API Application Design

Design pattern for building production-grade Python REST APIs. The canonical stack is **FastAPI + Pydantic v2 + SQLAlchemy 2 (async)**, but the layer model applies to any Python web framework.

## Core Architecture

Every API is built in three strictly separated layers. Never let a later layer import from an earlier one in the wrong direction, and never skip a layer to "save boilerplate."

```
Router (HTTP)  →  Service (business logic)  →  Repository (data access)
```

| Layer | Responsibility | Must NOT contain |
|---|---|---|
| **Router** | Parse HTTP request, validate input schema, call service, return response schema | Business rules, database calls, SQL |
| **Service** | Orchestrate domain logic, call repositories, raise domain errors | HTTP objects (`Request`, `Response`), ORM models, SQL |
| **Repository** | Execute queries, return ORM models or raw dicts | Business rules, HTTP concepts, validation |

### Why this split matters

- The Service is testable without HTTP — call it directly in unit tests.
- The Repository can be swapped (Postgres → DynamoDB) without touching business logic.
- The Router can be moved to a different framework (FastAPI → gRPC) without rewriting services.

---

## Project Structure

```
src/
├── main.py                  ← FastAPI app factory + router registration
├── config.py                ← Settings via pydantic-settings
├── dependencies.py          ← Shared FastAPI dependencies (db session, auth)
│
├── {domain}/                ← One package per business domain (orders, users, products)
│   ├── router.py            ← APIRouter, endpoint functions
│   ├── service.py           ← Business logic class/functions
│   ├── repository.py        ← Database queries (SQLAlchemy / raw SQL)
│   ├── schemas.py           ← Pydantic request/response models
│   └── models.py            ← SQLAlchemy ORM models
│
├── core/
│   ├── errors.py            ← Domain exception hierarchy + exception handlers
│   ├── security.py          ← JWT helpers, password hashing
│   └── middleware.py        ← Logging, correlation IDs, rate limiting
│
└── db/
    ├── session.py           ← Async engine + session factory
    └── migrations/          ← Alembic migration scripts
```

---

## The Three Layers in Code

### 1. Schemas (Pydantic v2)

Define request and response models first — they are the contract. Never reuse an ORM model as an API schema.

```python
# orders/schemas.py
from datetime import datetime
from decimal import Decimal
from pydantic import BaseModel, Field, model_validator
from uuid import UUID


class OrderItemIn(BaseModel):
    product_id: UUID
    quantity: int = Field(gt=0)
    unit_price: Decimal = Field(ge=0, decimal_places=2)


class CreateOrderRequest(BaseModel):
    customer_id: UUID
    items: list[OrderItemIn] = Field(min_length=1)
    shipping_address: str

    @model_validator(mode="after")
    def total_must_be_positive(self) -> "CreateOrderRequest":
        total = sum(i.unit_price * i.quantity for i in self.items)
        if total <= 0:
            raise ValueError("order total must be positive")
        return self


class OrderItemOut(BaseModel):
    product_id: UUID
    quantity: int
    unit_price: Decimal
    subtotal: Decimal


class OrderResponse(BaseModel):
    id: UUID
    customer_id: UUID
    status: str
    total: Decimal
    items: list[OrderItemOut]
    created_at: datetime

    model_config = {"from_attributes": True}  # allows ORM model → schema
```

Key rules:
- Separate `*Request` (input) from `*Response` (output) — they evolve independently.
- Use `model_config = {"from_attributes": True}` on response schemas that are populated from ORM instances.
- Put validation logic in `@model_validator` or `@field_validator`, not in the router.

### 2. Repository

All database access lives here. Return domain objects or typed dicts — never expose `Session` to the service.

```python
# orders/repository.py
from uuid import UUID
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from orders.models import Order, OrderItem


class OrderRepository:
    def __init__(self, session: AsyncSession) -> None:
        self._session = session

    async def get_by_id(self, order_id: UUID) -> Order | None:
        result = await self._session.execute(
            select(Order).where(Order.id == order_id)
        )
        return result.scalar_one_or_none()

    async def get_by_customer(self, customer_id: UUID) -> list[Order]:
        result = await self._session.execute(
            select(Order).where(Order.customer_id == customer_id)
        )
        return list(result.scalars().all())

    async def create(self, order: Order) -> Order:
        self._session.add(order)
        await self._session.flush()  # assigns PK without committing
        await self._session.refresh(order)
        return order
```

- Accept `AsyncSession`; never manage transactions here — that's the service's job.
- Use `flush()` + `refresh()` to get the DB-assigned ID before the service commits.
- Keep every method narrow: one query, one purpose.

### 3. Service

Orchestrates domain logic. Commits transactions. Raises typed domain errors.

```python
# orders/service.py
from uuid import UUID, uuid4
from decimal import Decimal
from sqlalchemy.ext.asyncio import AsyncSession
from orders.models import Order, OrderItem
from orders.repository import OrderRepository
from orders.schemas import CreateOrderRequest
from core.errors import NotFoundError, BusinessRuleError


class OrderService:
    def __init__(self, session: AsyncSession) -> None:
        self._repo = OrderRepository(session)
        self._session = session

    async def create_order(self, payload: CreateOrderRequest) -> Order:
        order = Order(
            id=uuid4(),
            customer_id=payload.customer_id,
            shipping_address=payload.shipping_address,
            status="pending",
        )
        for item in payload.items:
            order.items.append(
                OrderItem(
                    product_id=item.product_id,
                    quantity=item.quantity,
                    unit_price=item.unit_price,
                )
            )

        created = await self._repo.create(order)
        await self._session.commit()
        return created

    async def cancel_order(self, order_id: UUID, customer_id: UUID) -> Order:
        order = await self._repo.get_by_id(order_id)
        if order is None:
            raise NotFoundError(f"order {order_id} not found")
        if order.customer_id != customer_id:
            raise BusinessRuleError("cannot cancel another customer's order")
        if order.status not in ("pending", "confirmed"):
            raise BusinessRuleError(f"cannot cancel an order in status '{order.status}'")

        order.status = "cancelled"
        await self._session.commit()
        await self._session.refresh(order)
        return order
```

### 4. Router

Thin HTTP adapter. Parse input, call service, map to response schema. No logic beyond that.

```python
# orders/router.py
from uuid import UUID
from fastapi import APIRouter, Depends, status
from sqlalchemy.ext.asyncio import AsyncSession
from dependencies import get_db, get_current_user
from orders.schemas import CreateOrderRequest, OrderResponse
from orders.service import OrderService
from core.auth import CurrentUser

router = APIRouter(prefix="/orders", tags=["orders"])


@router.post("/", response_model=OrderResponse, status_code=status.HTTP_201_CREATED)
async def create_order(
    payload: CreateOrderRequest,
    db: AsyncSession = Depends(get_db),
    current_user: CurrentUser = Depends(get_current_user),
) -> OrderResponse:
    service = OrderService(db)
    order = await service.create_order(payload)
    return OrderResponse.model_validate(order)


@router.delete("/{order_id}", status_code=status.HTTP_204_NO_CONTENT)
async def cancel_order(
    order_id: UUID,
    db: AsyncSession = Depends(get_db),
    current_user: CurrentUser = Depends(get_current_user),
) -> None:
    service = OrderService(db)
    await service.cancel_order(order_id, current_user.id)
```

---

## App Factory

```python
# main.py
from fastapi import FastAPI
from contextlib import asynccontextmanager
from db.session import engine
from core.errors import add_exception_handlers
from core.middleware import add_middleware
from orders.router import router as orders_router
from users.router import router as users_router


@asynccontextmanager
async def lifespan(app: FastAPI):
    yield                        # startup logic goes before yield
    await engine.dispose()       # cleanup on shutdown


def create_app() -> FastAPI:
    app = FastAPI(title="My API", lifespan=lifespan)

    add_middleware(app)
    add_exception_handlers(app)

    app.include_router(orders_router, prefix="/api/v1")
    app.include_router(users_router, prefix="/api/v1")

    return app


app = create_app()
```

---

## Error Handling

Define a typed exception hierarchy and register handlers once in the app factory.

```python
# core/errors.py
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from pydantic import ValidationError


class AppError(Exception):
    status_code: int = 500
    error_code: str = "internal_error"

    def __init__(self, message: str) -> None:
        self.message = message
        super().__init__(message)


class NotFoundError(AppError):
    status_code = 404
    error_code = "not_found"


class BusinessRuleError(AppError):
    status_code = 422
    error_code = "business_rule_violation"


class UnauthorizedError(AppError):
    status_code = 401
    error_code = "unauthorized"


def add_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(AppError)
    async def app_error_handler(request: Request, exc: AppError) -> JSONResponse:
        return JSONResponse(
            status_code=exc.status_code,
            content={"error": exc.error_code, "message": exc.message},
        )

    @app.exception_handler(ValidationError)
    async def validation_error_handler(request: Request, exc: ValidationError) -> JSONResponse:
        return JSONResponse(
            status_code=422,
            content={"error": "validation_error", "detail": exc.errors()},
        )
```

Rules:
- Raise domain errors from the **Service** layer only — never from routers or repositories.
- Use specific exception subclasses; never `raise HTTPException` from service code.
- The router's job is to let exceptions propagate — the handler converts them to HTTP responses.

---

## Dependency Injection

Centralize shared dependencies so routers stay clean.

```python
# dependencies.py
from typing import Annotated, AsyncGenerator
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from sqlalchemy.ext.asyncio import AsyncSession
from db.session import AsyncSessionLocal
from core.security import decode_jwt
from core.auth import CurrentUser

bearer = HTTPBearer()


async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSessionLocal() as session:
        yield session


async def get_current_user(
    credentials: Annotated[HTTPAuthorizationCredentials, Depends(bearer)],
    db: Annotated[AsyncSession, Depends(get_db)],
) -> CurrentUser:
    payload = decode_jwt(credentials.credentials)
    if payload is None:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED)
    return CurrentUser(id=payload["sub"], roles=payload.get("roles", []))


# Convenience type aliases for router signatures
DB = Annotated[AsyncSession, Depends(get_db)]
AuthUser = Annotated[CurrentUser, Depends(get_current_user)]
```

Use `Annotated` type aliases in router parameters — keeps signatures short and avoids repeating `Depends(...)` everywhere.

---

## Authentication

JWT-based auth wired as a dependency. Never put JWT parsing inside a route function.

```python
# core/security.py
from datetime import datetime, timedelta, timezone
from typing import Any
import jwt
from passlib.context import CryptContext
from config import settings

pwd_context = CryptContext(schemes=["bcrypt"])


def hash_password(plain: str) -> str:
    return pwd_context.hash(plain)


def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)


def create_access_token(subject: str, extra: dict[str, Any] | None = None) -> str:
    payload = {
        "sub": subject,
        "exp": datetime.now(timezone.utc) + timedelta(minutes=settings.jwt_expiry_minutes),
        **(extra or {}),
    }
    return jwt.encode(payload, settings.jwt_secret, algorithm="HS256")


def decode_jwt(token: str) -> dict[str, Any] | None:
    try:
        return jwt.decode(token, settings.jwt_secret, algorithms=["HS256"])
    except jwt.PyJWTError:
        return None
```

---

## Settings

Use `pydantic-settings` — values come from environment variables with full type validation.

```python
# config.py
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    database_url: str
    jwt_secret: str
    jwt_expiry_minutes: int = 60
    debug: bool = False

    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")


settings = Settings()
```

---

## Async Database Session

```python
# db/session.py
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from config import settings

engine = create_async_engine(settings.database_url, echo=settings.debug)
AsyncSessionLocal = async_sessionmaker(engine, expire_on_commit=False)
```

Always use `expire_on_commit=False` in async sessions — accessing attributes after commit on an expired async ORM instance causes implicit I/O that breaks with async engines.

---

## Testing Pattern

Test the **Service** layer directly (no HTTP, no test client overhead for unit tests). Test the **Router** with `AsyncClient` for integration/contract tests.

```python
# tests/orders/test_service.py
import pytest
from unittest.mock import AsyncMock, MagicMock
from uuid import uuid4
from orders.service import OrderService
from core.errors import NotFoundError, BusinessRuleError


@pytest.fixture
def mock_session():
    session = AsyncMock()
    session.commit = AsyncMock()
    session.refresh = AsyncMock()
    return session


@pytest.mark.asyncio
async def test_cancel_order_not_found(mock_session):
    repo_mock = AsyncMock()
    repo_mock.get_by_id.return_value = None

    service = OrderService(mock_session)
    service._repo = repo_mock

    with pytest.raises(NotFoundError):
        await service.cancel_order(uuid4(), uuid4())


@pytest.mark.asyncio
async def test_cancel_order_wrong_customer(mock_session):
    order = MagicMock(customer_id=uuid4(), status="pending")
    repo_mock = AsyncMock()
    repo_mock.get_by_id.return_value = order

    service = OrderService(mock_session)
    service._repo = repo_mock

    with pytest.raises(BusinessRuleError, match="cannot cancel another"):
        await service.cancel_order(order.id, uuid4())  # different customer


# tests/orders/test_router.py — integration test hitting the full stack
import pytest
from httpx import AsyncClient, ASGITransport
from main import app


@pytest.mark.asyncio
async def test_create_order_returns_201():
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as client:
        response = await client.post(
            "/api/v1/orders/",
            json={
                "customer_id": str(uuid4()),
                "items": [{"product_id": str(uuid4()), "quantity": 2, "unit_price": "9.99"}],
                "shipping_address": "123 Main St",
            },
            headers={"Authorization": "Bearer <test-token>"},
        )
    assert response.status_code == 201
    assert "id" in response.json()
```

---

## Anti-Patterns to Avoid

| Anti-pattern | What goes wrong | Fix |
|---|---|---|
| Business logic in a router function | Untestable without HTTP; couples domain to transport | Move it to the service layer |
| SQLAlchemy `Session` passed to the service | Transaction management bleeds across layers | Service creates/controls the session via the dependency |
| ORM model returned directly as API response | Internal schema becomes the public contract; breaks on rename | Always map to a Pydantic response model |
| `raise HTTPException` inside service code | Service becomes aware of HTTP; forces `httpx` in service unit tests | Raise domain errors; let the handler convert them |
| Synchronous database driver in an async app | Blocks the event loop under load | Use `asyncpg` (Postgres) or `aiomysql`, never `psycopg2` in async FastAPI |
| One giant `schemas.py` with all models | High coupling, long scroll | One `schemas.py` per domain package |
| Skipping Pydantic validation in a shortcut path | Silent bad data reaches the database | All external input goes through a schema |
| `session.commit()` inside a repository method | Prevents multi-repo transactions in a single service call | Commit only in the service layer |

---

## References

- FastAPI docs: https://fastapi.tiangolo.com/
- Pydantic v2 docs: https://docs.pydantic.dev/latest/
- SQLAlchemy async docs: https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html
- `pydantic-settings`: https://docs.pydantic.dev/latest/concepts/pydantic_settings/
