---
name: python-best-practices
description: Use when writing, reviewing, or refactoring Python code. Covers the non-negotiable practices that apply to every Python project regardless of framework — type hints, toolchain setup, naming conventions, error handling, logging, testing hygiene, and security basics. Invoke before scaffolding a new module, during code review, or when establishing standards for a new Python project.
license: MIT
metadata:
  domain: language
  triggers: Python best practices, Python standards, Python code quality, Python typing, Python linting, mypy, ruff, uv, pyproject.toml, Python project setup
  role: specialist
  scope: implementation
  output-format: code
  related-skills: python-api-design, python-testing
---

# Python Best Practices

Practices that apply to every Python module, regardless of framework. These are not style preferences — they are the minimum bar for production-grade Python code.

---

## Toolchain (non-negotiable)

Use these tools on every project. Configure them all in `pyproject.toml` so there is one config file and no hidden per-tool dotfiles.

| Tool | Purpose | Install |
|---|---|---|
| **uv** | Fast dependency management and virtual envs | `pip install uv` |
| **ruff** | Linting + formatting (replaces flake8, isort, pyupgrade, black) | `uv add --dev ruff` |
| **mypy** | Static type checking | `uv add --dev mypy` |
| **pytest** | Test runner | `uv add --dev pytest pytest-asyncio` |
| **pre-commit** | Run checks before every commit | `uv add --dev pre-commit` |

### Canonical `pyproject.toml`

```toml
[project]
name = "my-service"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115",
    "pydantic>=2.0",
]

[project.optional-dependencies]
dev = [
    "ruff>=0.6",
    "mypy>=1.11",
    "pytest>=8",
    "pytest-asyncio>=0.24",
]

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = [
    "E",   # pycodestyle errors
    "F",   # pyflakes
    "I",   # isort
    "UP",  # pyupgrade
    "B",   # flake8-bugbear
    "SIM", # flake8-simplify
    "TCH", # flake8-type-checking (move type-only imports under TYPE_CHECKING)
]
ignore = ["E501"]  # line length enforced by formatter, not linter

[tool.ruff.format]
quote-style = "double"

[tool.mypy]
python_version = "3.12"
strict = true
ignore_missing_stubs = true

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
```

Run everything with:

```bash
uv run ruff check .       # lint
uv run ruff format .      # format
uv run mypy .             # type check
uv run pytest             # tests
```

---

## Type Hints

Type every function signature. No `Any` without a comment explaining why it is unavoidable. Use `from __future__ import annotations` at the top of every file to enable deferred evaluation and avoid circular import issues from type hints.

```python
from __future__ import annotations

from collections.abc import Sequence
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from uuid import UUID  # import only used in annotations → stays out of runtime


# Always annotate: parameters, return type, and class attributes.
def get_active_users(limit: int = 100) -> list[str]:
    ...


# Use built-in generics (Python 3.9+) — not typing.List / typing.Dict
def process_items(items: list[dict[str, int]]) -> dict[str, int]:
    ...


# Use `|` union syntax (Python 3.10+) — not Optional[X] or Union[X, Y]
def find_user(user_id: UUID) -> User | None:
    ...


# Use TypeAlias for complex repeated types
type UserId = UUID          # Python 3.12+
type Matrix = list[list[float]]


# Use dataclasses or Pydantic for structured data — never plain dicts for domain objects
from dataclasses import dataclass, field

@dataclass(frozen=True)   # frozen = immutable value object
class Money:
    amount: float
    currency: str = "USD"
```

### What to avoid

```python
# Bad — untyped function
def calculate(x, y):
    return x + y

# Bad — Optional is verbose legacy syntax
from typing import Optional
def find(id: Optional[str]) -> Optional[int]: ...

# Bad — Any without justification silences the type checker entirely
from typing import Any
def process(data: Any) -> Any: ...

# Good — narrow the type, or document why Any is genuinely needed
def deserialize_legacy_payload(raw: bytes) -> dict[str, object]: ...
```

---

## Naming Conventions

Follow PEP 8. These are the cases people most often get wrong:

| Construct | Convention | Example |
|---|---|---|
| Module / package | `snake_case` | `order_service.py` |
| Class | `PascalCase` | `OrderRepository` |
| Function / method / variable | `snake_case` | `get_by_id`, `user_count` |
| Constant | `UPPER_SNAKE_CASE` | `MAX_RETRIES = 3` |
| Private (module-internal) | leading `_` | `_build_query()` |
| Type alias | `PascalCase` | `UserId`, `Matrix` |
| TypeVar | `T`, or descriptive `T_co`, `KT` | `T = TypeVar("T")` |

Name things by **what they are**, not **how they are implemented**:

```python
# Bad — exposes the implementation detail
user_list: list[User]
user_dict: dict[str, User]

# Good — describes what the collection represents
users: list[User]
users_by_email: dict[str, User]
```

Boolean names must read as assertions:

```python
# Bad
active: bool
check: bool

# Good
is_active: bool
has_permission: bool
can_retry: bool
```

---

## Error Handling

Raise specific exception types. Catch the narrowest type possible. Never swallow exceptions silently.

```python
# core/errors.py — project-wide exception hierarchy
class AppError(Exception):
    """Base for all application-defined errors."""


class NotFoundError(AppError):
    """Resource does not exist."""


class ValidationError(AppError):
    """Input violates a business rule."""


class ExternalServiceError(AppError):
    """A third-party call failed unrecoverably."""
```

```python
# Raising — be specific
def get_user(user_id: UUID) -> User:
    user = db.find(user_id)
    if user is None:
        raise NotFoundError(f"user {user_id} not found")
    return user


# Catching — narrow and deliberate
try:
    result = call_payment_api(payload)
except httpx.TimeoutException as exc:
    raise ExternalServiceError("payment API timed out") from exc
except httpx.HTTPStatusError as exc:
    raise ExternalServiceError(f"payment API returned {exc.response.status_code}") from exc


# Never do this — catches and buries everything including KeyboardInterrupt
try:
    risky_call()
except Exception:
    pass


# Never do this — hides the original traceback
try:
    risky_call()
except SomeError as exc:
    raise AnotherError("something went wrong")   # missing `from exc`


# Correct — chain exceptions to preserve the traceback
try:
    risky_call()
except SomeError as exc:
    raise AnotherError("something went wrong") from exc
```

### Context managers for cleanup

Always use context managers instead of try/finally for resource cleanup:

```python
# Bad
f = open("data.txt")
try:
    data = f.read()
finally:
    f.close()

# Good
with open("data.txt") as f:
    data = f.read()

# Custom context manager for any resource
from contextlib import contextmanager

@contextmanager
def managed_transaction(session: Session):
    try:
        yield session
        session.commit()
    except Exception:
        session.rollback()
        raise
```

---

## Immutability and Data Classes

Default to immutable data structures. Only use mutable state when mutability is genuinely required.

```python
from dataclasses import dataclass, field
from typing import ClassVar


@dataclass(frozen=True)    # immutable value object
class Address:
    street: str
    city: str
    country: str = "US"


@dataclass
class ShoppingCart:          # mutable entity — owns its state changes
    items: list[str] = field(default_factory=list)
    MAX_ITEMS: ClassVar[int] = 50

    def add(self, item: str) -> None:
        if len(self.items) >= self.MAX_ITEMS:
            raise ValidationError("cart is full")
        self.items.append(item)
```

Use `field(default_factory=...)` for any mutable default — never `items: list = []` (that's a mutable class-level default shared across all instances).

---

## Logging

Use `logging`, not `print`. Configure once at the application entry point. Never configure logging inside a library module.

```python
# In a library / module — get a named logger, do not configure it
import logging

logger = logging.getLogger(__name__)  # name == "mypackage.orders.service"

def process_order(order_id: str) -> None:
    logger.info("processing order", extra={"order_id": order_id})
    try:
        _do_work(order_id)
    except ExternalServiceError:
        logger.exception("payment failed", extra={"order_id": order_id})
        raise
```

```python
# In main.py / app entry point — configure once
import logging
import sys

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
    stream=sys.stdout,
)
```

Rules:
- `logger.debug` — detailed internals, off in production.
- `logger.info` — normal operational events (request received, record created).
- `logger.warning` — something unexpected but recoverable.
- `logger.error` — a specific operation failed; the process continues.
- `logger.exception` — same as `error` but also captures the current traceback. Call only inside an `except` block.
- `logger.critical` — the process cannot continue.

Never log sensitive data (passwords, tokens, PII). Log IDs and correlation tokens instead.

---

## Imports

```python
# Order: stdlib → third-party → local. Ruff enforces this automatically.
from __future__ import annotations

import os
import sys
from pathlib import Path
from collections.abc import Iterator

import httpx
from pydantic import BaseModel

from myapp.core.errors import NotFoundError
from myapp.orders.models import Order


# Move imports only needed for type checking under TYPE_CHECKING
# to avoid circular imports and reduce runtime overhead.
from typing import TYPE_CHECKING
if TYPE_CHECKING:
    from myapp.users.models import User
```

Never use wildcard imports (`from module import *`) — they pollute the namespace and break static analysis.

---

## Functions and Classes

### Functions

- One function, one responsibility. If you need "and" to describe what a function does, split it.
- Keep functions short enough to read without scrolling. If you can't, extract a helper.
- Prefer returning a value over mutating an argument in place.

```python
# Bad — does two things, mutates input
def validate_and_normalize(data: dict) -> None:
    if "email" not in data:
        raise ValidationError("email required")
    data["email"] = data["email"].strip().lower()


# Good — separated concerns, no mutation
def validate_user_input(data: dict[str, str]) -> None:
    if "email" not in data:
        raise ValidationError("email required")

def normalize_email(email: str) -> str:
    return email.strip().lower()
```

### Classes

Use classes only when you need to encapsulate **state + behaviour together**. If a class has no `__init__` state, it should be a module with functions.

```python
# Bad — stateless class, should be a module
class StringUtils:
    @staticmethod
    def to_slug(text: str) -> str:
        return text.lower().replace(" ", "-")

# Good — just a function in utils/strings.py
def to_slug(text: str) -> str:
    return text.lower().replace(" ", "-")


# Good — class with genuine state
class RateLimiter:
    def __init__(self, max_calls: int, period_seconds: float) -> None:
        self._max_calls = max_calls
        self._period = period_seconds
        self._calls: list[float] = []

    def is_allowed(self) -> bool:
        ...
```

---

## Comprehensions and Generators

Prefer comprehensions over `map`/`filter`. Use generators when you don't need the full list at once.

```python
# List comprehension — when you need a list
active_ids = [u.id for u in users if u.is_active]

# Generator expression — when you're iterating once (saves memory)
total = sum(item.price for item in order.items)

# Dict comprehension
by_id = {u.id: u for u in users}

# Avoid nested comprehensions deeper than two levels — use a loop instead
# Bad
matrix = [[cell * 2 for cell in row if cell > 0] for row in grid if len(row) > 0]

# Good — readable loop when the logic is complex
result = []
for row in grid:
    if not row:
        continue
    result.append([cell * 2 for cell in row if cell > 0])
```

---

## Async Code

Use `async`/`await` consistently. Never mix blocking I/O into an async function.

```python
import asyncio
import httpx


# Good — fully async
async def fetch_product(product_id: str) -> dict:
    async with httpx.AsyncClient() as client:
        response = await client.get(f"/products/{product_id}")
        response.raise_for_status()
        return response.json()


# Bad — blocks the event loop
import requests  # synchronous

async def fetch_product_bad(product_id: str) -> dict:
    response = requests.get(f"/products/{product_id}")  # blocks!
    return response.json()


# Running CPU-bound work without blocking the event loop
async def process_image(path: str) -> bytes:
    loop = asyncio.get_running_loop()
    return await loop.run_in_executor(None, _blocking_image_transform, path)

def _blocking_image_transform(path: str) -> bytes:
    ...  # pure CPU work, safe in a thread
```

If a function is `async`, every caller must `await` it. Never create unawaited coroutines.

---

## Security Basics

| Practice | Rule |
|---|---|
| Secrets | Never hardcode. Read from environment variables via `pydantic-settings`. Never commit `.env` files with real values. |
| Passwords | Hash with `bcrypt` (via `passlib`). Never store or log plaintext passwords. |
| SQL | Use parameterised queries always. Never f-string or `.format()` SQL. |
| Subprocess | Never pass user input to `shell=True`. Use `subprocess.run([...])` with a list. |
| YAML | Never use `yaml.load()` — use `yaml.safe_load()`. |
| Pickle | Never deserialise untrusted pickle data — it executes arbitrary code. |
| Dependencies | Run `uv run pip-audit` regularly. Pin dependency versions in production. |

```python
# Bad — SQL injection vector
query = f"SELECT * FROM users WHERE email = '{email}'"

# Good — parameterised
result = await session.execute(
    select(User).where(User.email == email)  # SQLAlchemy handles parameterisation
)

# Bad — command injection
import subprocess
subprocess.run(f"convert {filename} output.png", shell=True)

# Good
subprocess.run(["convert", filename, "output.png"], check=True)
```

---

## Testing Hygiene

- One test file per source module: `orders/service.py` → `tests/orders/test_service.py`.
- Test names describe what behaviour is being verified, not the method name.
- Arrange / Act / Assert — one blank line between each phase.
- No production code should know it is being tested; avoid `if testing:` branches.

```python
# Bad test name — tells you nothing when it fails
def test_cancel():
    ...

# Good test name — failure message is self-documenting
def test_cancel_order_raises_when_already_shipped():
    ...

# Arrange / Act / Assert
def test_cancel_order_raises_when_already_shipped():
    order = Order(status="shipped", customer_id=uuid4())

    with pytest.raises(BusinessRuleError, match="cannot cancel"):
        service.cancel(order)
```

Use `pytest.fixture` for shared setup. Never use `setUp`/`tearDown` (that's unittest style).

```python
@pytest.fixture
def pending_order() -> Order:
    return Order(id=uuid4(), status="pending", customer_id=uuid4())

def test_cancel_pending_order_succeeds(pending_order: Order) -> None:
    result = service.cancel(pending_order)

    assert result.status == "cancelled"
```

---

## Anti-Patterns

| Anti-pattern | Why it's a problem | Fix |
|---|---|---|
| Mutable default arguments (`def f(items=[])`) | The default is shared across all calls — mutations persist between invocations | `def f(items: list \| None = None)` then `items = items or []` |
| Catching `Exception` broadly and continuing | Masks bugs and swallows unexpected errors | Catch the narrowest type; re-raise if you can't handle it |
| `print()` for observability | Not structured, no levels, no way to filter in production | `logging.getLogger(__name__)` |
| Bare `except:` | Catches `SystemExit`, `KeyboardInterrupt`, and `GeneratorExit` | Always name the exception type |
| `import *` | Pollutes namespace, breaks static analysis | Explicit imports only |
| Global mutable state | Causes subtle cross-request / cross-test contamination | Inject dependencies; use function-scoped state |
| `type(x) == SomeClass` | Breaks with subclasses | `isinstance(x, SomeClass)` |
| String formatting SQL or shell commands | SQL injection / command injection | Parameterised queries; `subprocess.run` with a list |
| Nesting functions 3+ levels deep | Unreadable; hard to test inner logic | Extract named functions |
| `pass` in an `except` block | Silent failure — the error disappears | At minimum, `logger.exception(...)` and re-raise |
