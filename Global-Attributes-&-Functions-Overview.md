The mssql_python module provides a set of global attributes and functions that are accessible across all connections and cursors created using mssql_python. These features are designed to work consistently, regardless of the specific connection or cursor instance, ensuring a unified experience when interacting with Microsoft SQL Server through Python.

## Global Attributes (Read-Only)

| Attribute              | Value       | Description                                                                 |
|------------------------|-------------|-----------------------------------------------------------------------------|
| **apilevel**           | `"2.0"`     | The DB API level supported (per [PEP 249](https://peps.python.org/pep-0249/)). |
| **paramstyle**         | `"pyformat"`| The default parameter style used in SQL queries. Supports both `pyformat` (`%(name)s`) and `qmark` (`?`) styles with automatic detection. |
| **threadsafety**       | `1`         | Indicates that threads may share the module but **not connections**. |
| **lowercase**          | `False`     | If `True`, column names returned from queries are automatically converted to lowercase. |
| **decimal_separator**  | `"."` (default) | The character used when parsing `NUMERIC`/`DECIMAL` values. Initialized at import from locale, defaults to `"."` if unavailable. |
| **native_uuid**        | `True` (default) | If `True`, UNIQUEIDENTIFIER columns are returned as `uuid.UUID` objects. If `False`, they are returned as pyodbc-compatible uppercase strings. Can also be set per-connection via `connect(native_uuid=...)`. |

### Parameter Styles

The `mssql_python` module supports two parameter styles for SQL queries:

| Style | Placeholder | Example | Parameters |
|-------|-------------|---------|------------|
| **pyformat** (default) | `%(name)s` | `SELECT * FROM T WHERE id = %(id)s` | `{"id": 1}` |
| **qmark** | `?` | `SELECT * FROM T WHERE id = ?` | `(1,)` or `[1]` |

The driver automatically detects which style is being used and converts as needed. This means you can use either style without any configuration changes:

```python
import mssql_python

conn = mssql_python.connect(conn_str)
cursor = conn.cursor()

# Using pyformat style (default) with dictionary parameters
cursor.execute(
    "SELECT * FROM users WHERE name = %(name)s AND age > %(age)s",
    {"name": "Alice", "age": 25}
)

# Using qmark style with tuple/list parameters
cursor.execute(
    "SELECT * FROM users WHERE name = ? AND age > ?",
    ("Alice", 25)
)
```

> **Note:** Both styles work interchangeably. The driver handles the conversion internally, ensuring backward compatibility with existing `qmark`-style code while enabling the more readable `pyformat` style.

## Functions

### `get_settings()`
Returns the global settings object.  

```python
import mssql_python

settings = mssql_python.get_settings()
print(settings.lowercase)         # False
print(settings.decimal_separator) # "."
```

### setDecimalSeparator(separator)
Sets the decimal separator character used when parsing `NUMERIC/DECIMAL` values.

Args
* `separator (str)`: Must be a single non-whitespace, non-control character string.

Raises
* `ValueError`: If the input is empty, longer than one character, whitespace, or a control character.
```python
import mssql_python

# Change separator to comma
mssql_python.setDecimalSeparator(",")
```

### getDecimalSeparator()

Returns the current decimal separator.
```python
import mssql_python

sep = mssql_python.getDecimalSeparator()
print(sep)   # "."
```

### pooling(max_size=100, idle_timeout=600, enabled=True)

Configures the connection pooling behavior.

Args
* `max_size (int)`: Maximum number of connections in the pool.
* `idle_timeout (int)`: Seconds before idle connections are closed.
* `enabled (bool)`: Enable (`True`) or disable (`False`) pooling.
```python
import mssql_python

# Enable pooling with defaults
mssql_python.pooling()

# Enable pooling with custom values
mssql_python.pooling(max_size=50, idle_timeout=300)

# Disable pooling
mssql_python.pooling(enabled=False)
```

> ⚠️ Security & Usage Notes
> * Be careful when changing the `decimal separator`: setting it incorrectly may cause numeric parsing issues or inconsistent behavior across environments.
> * When enabling `connection pooling`, ensure proper sizing of `max_size` and `idle_timeout` to avoid resource exhaustion or stale connections in long-running applications.

## Explicit Public API (`__all__`)

The `mssql_python` module defines an explicit `__all__` list, making all public symbols directly importable from the root module. This includes:

- **Core functions:** `connect`, `pooling`, `get_settings`, `setDecimalSeparator`, `getDecimalSeparator`
- **Classes:** `Connection`, `Cursor`, `Row`
- **SQL type constants:** `SQL_CHAR`, `SQL_VARCHAR`, `SQL_WCHAR`, `SQL_WVARCHAR`, `SQL_INTEGER`, `SQL_BIGINT`, `SQL_DECIMAL`, `SQL_GUID`, etc.
- **GetInfo constants:** Constants used with `Connection.getinfo()`
- **Authentication types:** Constants for Entra ID authentication methods
- **Exceptions:** `Error`, `DatabaseError`, `InterfaceError`, `ProgrammingError`, etc.

```python
# All public symbols can be imported directly
from mssql_python import connect, Row, SQL_VARCHAR, Error

# SQL type constants are available at the module level
import mssql_python
print(mssql_python.SQL_GUID)  # SQL type constant for UNIQUEIDENTIFIER
```

This explicit export list ensures:
- Full compatibility with static type checkers (mypy, pylance, pyright)
- Improved IDE autocompletion for module-level symbols
- Clear documentation of the public API surface