---
name: python-testing
description: Use when writing or reviewing Python tests. Covers pytest conventions, fixture design, mocking with unittest.mock, async testing, parametrize, integration testing against real databases and HTTP services, coverage configuration, and test isolation. Invoke when adding tests to a new module, debugging a flaky test, or establishing a testing strategy for a Python project.
license: MIT
metadata:
  domain: language
  triggers: pytest, Python testing, unittest.mock, AsyncMock, pytest fixture, parametrize, coverage, integration test, test isolation, hypothesis
  role: specialist
  scope: implementation
  output-format: code
  related-skills: python-best-practices, python-api-design
---

# Python Testing

Canonical testing practices for Python projects using **pytest**. These patterns apply to any domain — web APIs, data pipelines, CLIs, or libraries.

---

## Toolchain

```toml
# pyproject.toml — test dependencies and configuration
[project.optional-dependencies]
dev = [
    "pytest>=8",
    "pytest-asyncio>=0.24",
    "pytest-cov>=5",
    "respx>=0.21",       # mock httpx calls
    "factory-boy>=3.3",  # test data factories
    "freezegun>=1.5",    # freeze time.time() / datetime.now()
]

[tool.pytest.ini_options]
asyncio_mode = "auto"          # every async test/fixture runs automatically
testpaths = ["tests"]
addopts = "--tb=short -q"

[tool.coverage.run]
source = ["src"]
omit = ["*/migrations/*", "*/conftest.py"]

[tool.coverage.report]
fail_under = 80
show_missing = true
```

Run tests:

```bash
uv run pytest                            # all tests
uv run pytest tests/orders/              # one domain
uv run pytest -k "cancel"               # name filter
uv run pytest --cov --cov-report=term   # with coverage
```

---

## File Layout

Mirror the source tree exactly. One test file per source module.

```
src/
└── orders/
    ├── service.py
    ├── repository.py
    └── schemas.py

tests/
├── conftest.py              ← project-wide fixtures (db session, app client)
└── orders/
    ├── conftest.py          ← domain fixtures (sample orders, mock repos)
    ├── test_service.py
    ├── test_repository.py
    └── test_schemas.py
```

Every `tests/` subdirectory needs an `__init__.py` only if you have same-named test files in different directories (which you should avoid).

---

## Test Naming

Test names are documentation. A failing test name must explain the scenario without reading the body.

```python
# Bad — tells you nothing when it fails
def test_cancel():
def test_order_service():
def test_error():

# Good — subject + condition + expected outcome
def test_cancel_order_raises_when_status_is_shipped():
def test_cancel_order_sets_status_to_cancelled():
def test_create_order_fails_when_items_list_is_empty():
```

Pattern: `test_<unit>_<scenario>_<expected_result>`

Group related tests in a class only when they share fixtures that don't belong at the module level:

```python
class TestCancelOrder:
    def test_raises_when_not_found(self, service, mock_repo): ...
    def test_raises_when_wrong_customer(self, service, mock_repo): ...
    def test_sets_cancelled_status(self, service, mock_repo): ...
```

---

## Arrange / Act / Assert

Every test has exactly three phases, separated by blank lines. No blank lines within a phase.

```python
def test_create_order_calculates_correct_total():
    # Arrange
    items = [
        OrderItemIn(product_id=uuid4(), quantity=2, unit_price=Decimal("9.99")),
        OrderItemIn(product_id=uuid4(), quantity=1, unit_price=Decimal("4.50")),
    ]

    # Act
    order = build_order(items)

    # Assert
    assert order.total == Decimal("24.48")
```

One behaviour per test. If you need multiple unrelated `assert` statements, split into multiple tests. Asserting on several fields of the *same object* in one test is fine.

---

## Fixtures

Fixtures are the primary tool for setup and teardown. Never use `setUp`/`tearDown`.

### Basic fixture

```python
# tests/orders/conftest.py
import pytest
from uuid import uuid4
from decimal import Decimal
from orders.models import Order, OrderItem


@pytest.fixture
def pending_order() -> Order:
    return Order(
        id=uuid4(),
        customer_id=uuid4(),
        status="pending",
        items=[
            OrderItem(product_id=uuid4(), quantity=1, unit_price=Decimal("19.99"))
        ],
    )
```

### Fixture scope

```python
# function (default) — new instance per test
@pytest.fixture
def pending_order() -> Order: ...

# module — one instance shared across all tests in the file
@pytest.fixture(scope="module")
def read_only_catalog() -> list[Product]: ...

# session — one instance for the entire test run; use only for expensive setup
@pytest.fixture(scope="session")
def db_engine() -> AsyncEngine: ...
```

Use the **narrowest scope that works**. A `session`-scoped fixture with mutable state will cause cross-test contamination.

### Fixtures with teardown

```python
@pytest.fixture
async def db_session(db_engine) -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSession(db_engine) as session:
        yield session           # test runs here
        await session.rollback()  # undo every write the test made
```

Use `yield` to separate setup (before) from teardown (after). Teardown runs even if the test fails.

### Parameterising fixtures

```python
@pytest.fixture(params=["pending", "confirmed"])
def cancellable_order(request: pytest.FixtureRequest) -> Order:
    return Order(id=uuid4(), status=request.param, customer_id=uuid4())

# This single fixture causes every test that uses it to run twice
def test_cancel_succeeds_for_cancellable_statuses(cancellable_order: Order) -> None:
    result = service.cancel(cancellable_order)
    assert result.status == "cancelled"
```

---

## Mocking

Use `unittest.mock` — no third-party mock library needed. Patch at the **point of use**, not the point of definition.

```python
from unittest.mock import AsyncMock, MagicMock, patch


# Patch a dependency injected into the unit under test
def test_service_calls_repository(pending_order):
    mock_repo = MagicMock()
    mock_repo.get_by_id.return_value = pending_order

    service = OrderService(repo=mock_repo)
    service.cancel(pending_order.id, pending_order.customer_id)

    mock_repo.get_by_id.assert_called_once_with(pending_order.id)


# Async mocks — use AsyncMock for coroutines
async def test_async_service_calls_repository(pending_order):
    mock_repo = AsyncMock()
    mock_repo.get_by_id.return_value = pending_order

    service = OrderService(repo=mock_repo)
    await service.cancel(pending_order.id, pending_order.customer_id)

    mock_repo.get_by_id.assert_awaited_once_with(pending_order.id)
```

### Patch via decorator

```python
from unittest.mock import patch

# Patch the name as it is imported in the module under test
@patch("orders.service.send_confirmation_email")
def test_cancel_sends_email(mock_send, pending_order):
    service.cancel(pending_order.id, pending_order.customer_id)

    mock_send.assert_called_once_with(
        to=pending_order.customer_email,
        subject="Order cancelled",
    )
```

### Patch via context manager (preferred for one-off patches)

```python
def test_cancel_logs_on_failure(pending_order):
    with patch("orders.service.logger") as mock_logger:
        with pytest.raises(ExternalServiceError):
            service.cancel_with_payment_refund(pending_order.id)

        mock_logger.exception.assert_called_once()
```

### `spec=` prevents silent typos

Always pass `spec=` when mocking a class so that accessing non-existent attributes raises `AttributeError` instead of silently returning a new `MagicMock`:

```python
mock_repo = MagicMock(spec=OrderRepository)
mock_repo.get_by_idd(...)   # raises AttributeError — caught immediately
```

---

## Mocking HTTP with respx

Use `respx` to mock `httpx` calls without hitting the network.

```python
import respx
import httpx
import pytest


@pytest.fixture
def mock_payment_api():
    with respx.mock(base_url="https://payments.example.com") as mock:
        yield mock


async def test_charge_returns_transaction_id(mock_payment_api):
    mock_payment_api.post("/charge").mock(
        return_value=httpx.Response(200, json={"transaction_id": "txn_123"})
    )

    result = await payment_client.charge(amount=Decimal("19.99"), card_token="tok_abc")

    assert result.transaction_id == "txn_123"


async def test_charge_raises_on_gateway_error(mock_payment_api):
    mock_payment_api.post("/charge").mock(
        return_value=httpx.Response(502)
    )

    with pytest.raises(ExternalServiceError):
        await payment_client.charge(amount=Decimal("19.99"), card_token="tok_abc")
```

---

## Parametrize

Use `@pytest.mark.parametrize` to run the same assertion across multiple inputs. Avoids copy-paste tests.

```python
import pytest
from orders.schemas import CreateOrderRequest


@pytest.mark.parametrize("status,should_raise", [
    ("pending", False),
    ("confirmed", False),
    ("shipped", True),
    ("delivered", True),
    ("cancelled", True),
])
def test_cancel_eligibility_by_status(status: str, should_raise: bool, base_order):
    base_order.status = status

    if should_raise:
        with pytest.raises(BusinessRuleError):
            service.cancel(base_order)
    else:
        result = service.cancel(base_order)
        assert result.status == "cancelled"


# Parametrize with ids for readable test output
@pytest.mark.parametrize("email", [
    "",
    "not-an-email",
    "@nodomain.com",
    "missing@",
], ids=["empty", "no-at", "no-local", "no-tld"])
def test_invalid_emails_fail_validation(email: str):
    with pytest.raises(ValueError):
        UserRequest(email=email, name="Test")
```

---

## Async Testing

Every `async def` test runs automatically with `asyncio_mode = "auto"` in `pyproject.toml`. No `@pytest.mark.asyncio` decorator needed.

```python
async def test_create_order_persists_to_db(db_session: AsyncSession):
    service = OrderService(db_session)
    order = await service.create_order(CreateOrderRequest(
        customer_id=uuid4(),
        items=[OrderItemIn(product_id=uuid4(), quantity=1, unit_price=Decimal("9.99"))],
        shipping_address="123 Main St",
    ))

    fetched = await db_session.get(Order, order.id)
    assert fetched is not None
    assert fetched.status == "pending"
```

Async fixtures work the same way:

```python
@pytest.fixture
async def created_order(db_session: AsyncSession) -> Order:
    service = OrderService(db_session)
    return await service.create_order(sample_create_request())
```

---

## Integration Testing with a Real Database

Test the repository layer against a real database. Never mock the database in repository tests — mocks don't catch SQL errors, constraint violations, or N+1 queries.

```python
# tests/conftest.py
import pytest
from sqlalchemy.ext.asyncio import AsyncEngine, AsyncSession, async_sessionmaker, create_async_engine
from db.base import Base

TEST_DB_URL = "postgresql+asyncpg://postgres:postgres@localhost:5432/test_db"


@pytest.fixture(scope="session")
async def db_engine() -> AsyncGenerator[AsyncEngine, None]:
    engine = create_async_engine(TEST_DB_URL)
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield engine
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
    await engine.dispose()


@pytest.fixture
async def db_session(db_engine: AsyncEngine) -> AsyncGenerator[AsyncSession, None]:
    factory = async_sessionmaker(db_engine, expire_on_commit=False)
    async with factory() as session:
        yield session
        await session.rollback()   # every test starts with a clean slate
```

The `rollback()` in teardown means tests never need to clean up their own writes — the transaction is simply discarded.

```python
# tests/orders/test_repository.py
async def test_get_by_customer_returns_only_that_customers_orders(db_session):
    customer_a = uuid4()
    customer_b = uuid4()

    repo = OrderRepository(db_session)
    await repo.create(Order(id=uuid4(), customer_id=customer_a, status="pending"))
    await repo.create(Order(id=uuid4(), customer_id=customer_b, status="pending"))
    await db_session.flush()

    results = await repo.get_by_customer(customer_a)

    assert len(results) == 1
    assert results[0].customer_id == customer_a
```

---

## Testing FastAPI Endpoints

Use `httpx.AsyncClient` with `ASGITransport` — no network, no running server.

```python
# tests/conftest.py
import pytest
from httpx import AsyncClient, ASGITransport
from main import create_app
from core.security import create_access_token


@pytest.fixture
def app():
    return create_app()


@pytest.fixture
async def client(app, db_session) -> AsyncGenerator[AsyncClient, None]:
    # Override the DB dependency so the test client uses our transactional session
    app.dependency_overrides[get_db] = lambda: db_session

    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
        yield c


@pytest.fixture
def auth_headers() -> dict[str, str]:
    token = create_access_token(subject=str(uuid4()), extra={"roles": ["customer"]})
    return {"Authorization": f"Bearer {token}"}
```

```python
# tests/orders/test_router.py
async def test_create_order_returns_201(client, auth_headers):
    payload = {
        "customer_id": str(uuid4()),
        "items": [{"product_id": str(uuid4()), "quantity": 1, "unit_price": "9.99"}],
        "shipping_address": "123 Main St",
    }

    response = await client.post("/api/v1/orders/", json=payload, headers=auth_headers)

    assert response.status_code == 201
    body = response.json()
    assert "id" in body
    assert body["status"] == "pending"


async def test_create_order_returns_422_for_empty_items(client, auth_headers):
    payload = {
        "customer_id": str(uuid4()),
        "items": [],
        "shipping_address": "123 Main St",
    }

    response = await client.post("/api/v1/orders/", json=payload, headers=auth_headers)

    assert response.status_code == 422


async def test_cancel_order_returns_401_without_token(client, created_order):
    response = await client.delete(f"/api/v1/orders/{created_order.id}")

    assert response.status_code == 401
```

---

## Test Data Factories

Use `factory-boy` for complex models. Avoids brittle fixture duplication as models gain fields.

```python
# tests/factories.py
import factory
from factory import Faker, LazyFunction
from uuid import uuid4
from decimal import Decimal
from orders.models import Order, OrderItem


class OrderItemFactory(factory.Factory):
    class Meta:
        model = OrderItem

    product_id = LazyFunction(uuid4)
    quantity = factory.Faker("pyint", min_value=1, max_value=10)
    unit_price = Decimal("9.99")


class OrderFactory(factory.Factory):
    class Meta:
        model = Order

    id = LazyFunction(uuid4)
    customer_id = LazyFunction(uuid4)
    status = "pending"
    shipping_address = Faker("address")
    items = factory.List([factory.SubFactory(OrderItemFactory)])
```

```python
def test_cancel_with_factory():
    order = OrderFactory(status="pending")
    result = service.cancel(order)
    assert result.status == "cancelled"

# Override only what the test cares about
def test_cancel_shipped_order_raises():
    order = OrderFactory(status="shipped")
    with pytest.raises(BusinessRuleError):
        service.cancel(order)
```

---

## Freezing Time

Use `freezegun` when testing time-dependent logic. Never pass `datetime.now()` into the code under test — inject time so tests can control it.

```python
from freezegun import freeze_time
from datetime import datetime


@freeze_time("2024-01-15 10:00:00")
def test_order_expires_after_24_hours():
    order = OrderFactory(created_at=datetime(2024, 1, 14, 9, 0, 0))

    assert order_expiry_service.is_expired(order) is True


@freeze_time("2024-01-15 10:00:00")
async def test_expired_orders_are_cancelled():
    # freeze_time works with async too
    result = await order_service.expire_stale_orders()
    assert result.cancelled_count == 3
```

---

## Markers and Test Selection

Register custom markers in `pyproject.toml` to categorise tests and run subsets in CI.

```toml
[tool.pytest.ini_options]
markers = [
    "unit: fast, no I/O",
    "integration: requires a running database",
    "slow: takes longer than 2 seconds",
]
```

```python
import pytest

@pytest.mark.unit
def test_total_calculation(): ...

@pytest.mark.integration
async def test_repository_persists_order(db_session): ...

@pytest.mark.slow
async def test_bulk_import_10k_records(): ...
```

```bash
uv run pytest -m unit                  # fast feedback loop
uv run pytest -m "not slow"            # CI pre-merge
uv run pytest -m integration          # full integration suite
```

---

## Coverage

Target meaningful coverage, not 100% — untestable code paths that are force-covered produce tests with no assertions.

```bash
uv run pytest --cov --cov-report=term-missing
```

Exclude generated code and migration files:

```toml
[tool.coverage.run]
omit = [
    "*/migrations/*",
    "*/conftest.py",
    "src/db/base.py",   # ORM base class, no logic
]

[tool.coverage.report]
fail_under = 80
exclude_lines = [
    "pragma: no cover",
    "if TYPE_CHECKING:",
    "raise NotImplementedError",
    "\\.\\.\\.",           # abstract method stubs
]
```

Use `# pragma: no cover` sparingly and only on lines that are genuinely untestable (platform-specific branches, abstract stubs).

---

## Anti-Patterns

| Anti-pattern | Why it's a problem | Fix |
|---|---|---|
| Mocking the module under test | Tests pass regardless of what the code does | Only mock *dependencies*, never the unit being tested |
| Tests that depend on execution order | A passing test suite that fails when a single test is removed or reordered | Each test must be independently runnable with `pytest path/to/test.py::test_name` |
| One mega test that covers multiple behaviours | A single failure gives no signal about which behaviour broke | One test per behaviour |
| Asserting on too much | Fragile tests that break on unrelated changes | Assert only on what the test scenario is actually verifying |
| Mocking the database in repository tests | Masks SQL errors, constraint violations, and schema drift | Repository tests use a real database with a rolled-back transaction |
| `time.sleep()` in tests | Slow, non-deterministic | Use `freezegun` + time injection; or mock the sleeping function |
| Hardcoded UUIDs/IDs in tests | Tests interfere with each other if the ID collides in a shared database | Always generate IDs with `uuid4()` or a factory |
| Fixtures with `scope="session"` and mutable state | Cross-test contamination — one test's write breaks another test's read | Roll back mutations; use `scope="function"` unless the fixture is truly read-only |
| `assert mock.called` without checking arguments | The mock was called, but maybe with the wrong arguments | Use `assert_called_once_with(...)` or `assert_awaited_once_with(...)` |
| `try/except` inside a test to handle failures | Masks the actual failure and always makes the test pass | Let exceptions propagate; use `pytest.raises` when testing error paths |
