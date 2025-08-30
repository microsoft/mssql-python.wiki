# Connection Class

The `connect()` function simplifies creating a connection to SQL Server by returning a Connection object. Internally, it initializes and configures connection handle, processes the provided connection string, and attempts to establish a session with the target database. 

The Connection Class itself supports fundamental DB-API 2.0 features, you can create cursors to run SQL statements, control transactional behavior via methods like `commit` and `rollback`, and close the connection once you’re done. By default, `autocommit` mode is set to `True`, meaning all statements are committed immediately—if you need explicit transactional control, simply set `setautocommit(False)` and invoke `commit` or `rollback` as needed. 

The connection string traditionally indicates the database server, the specific database to connect to, driver settings, and security details (e.g., Trusted Connection). You can include a port number in `server port` syntax. If only a server name is included, port 1433 is assumed.

Following are the methods and attributes exposed through `Connection Class`:

## Connection Functions

### connect()

Creates a new Connection object.

```python
from mssql_python import connect

conn_str = "Server=<your_server_name>,<port>;Database=<your_db_name>;Trusted_Connection=yes;"
conn = connect(conn_str)
```


### cursor()

Creates and returns a cursor object for executing SQL commands.

```python
cursor = conn.cursor()
cursor.execute("SELECT * FROM T1")
rows = cursor.fetchall()
```

### commit()

Commits the current transaction. Only necessary if `autocommit` is off.

```python
conn.commit()
```

### rollback()

Rolls back the current transaction. Only necessary if autocommit is off.

```python
conn.rollback()
```

### close()

Closes the connection, freeing any resources. No further operations can be performed afterward.

```python
conn.close()
```

### setencoding()

```python
conn.setencoding(encoding=None, ctype=None)
```

Sets the text encoding for SQL statements and text parameters.

Parameters:
* `encoding`: Python encoding used to convert text to bytes before sending to the database.
  Default: "utf-16le" for Unicode text.
* `ctype`: C data type for text values:
  * `mssql_python.SQL_CHAR`
  * `mssql_python.SQL_WCHAR` (default for UTF-16 encodings)

Example:
```python
# Use UTF-8 for all text communication
conn.setencoding(encoding='utf-8')
```

Defaults:
| Type | Encoding  | CType      |
|------|-----------|------------|
| str  | utf-16le  | SQL_WCHAR  |

### setdecoding()

```python
conn.setdecoding(sqltype, encoding=None, ctype=None)
```

Sets the text decoding when reading `SQL_CHAR` or `SQL_WCHAR` data from the database.

Parameters:
* `sqltype`: One of
  * `mssql_python.SQL_CHAR`
  * `mssql_python.SQL_WCHAR`
  * `mssql_python.SQL_WMETADATA` (for column name metadata)
* `encoding`: Python encoding to decode database text into Python str
* `ctype`: C data type for `SQLGetData`.

Example:
```python
# Decode all CHAR/WCHAR data using UTF-8
conn.setdecoding(mssql_python.SQL_CHAR, encoding='utf-8')
conn.setdecoding(mssql_python.SQL_WCHAR, encoding='utf-8')
```

Defaults:
| SQL Type      | Encoding  | CType      |
|---------------|-----------|------------|
| SQL_CHAR      | utf-8     | SQL_CHAR   |
| SQL_WCHAR     | utf-16le  | SQL_WCHAR  |
| SQL_WMETADATA | utf-16le  | SQL_WCHAR  |


## Connection Attribute

### Autocommit

The `autocommit` is a read_only attribute which determines whether SQL statements are committed to the database automatically or only when explicitly requested. By default, `autocommit` is set to True, meaning any changes made (such as INSERT, UPDATE, or DELETE commands) are immediately committed and cannot be rolled back. 

The `setautocommit()` function enables or disables autocommit mode for the current connection. 

Behavior:

* When `autocommit` is True, each DML statement (INSERT, UPDATE, DELETE) completes as soon as it is executed.
* When `autocommit` is False, all changes remain in a temporary state until commit is called. If an error occurs, you can roll back pending changes.
* You can switch autocommit mode at any time by calling `setautocommit(True)` or `setautocommit(False)`.
* You can check the current mode via the autocommit property; it returns True if autocommit is enabled or False if disabled.

```python
from mssql_python import connect

# By default, autocommit is True
conn = connect("Server=<your_server_name>,<port>;Database=<your_db_name>;Trusted_Connection=yes;")
# Prints True since autocommit is enabled
print("Autocommit:", conn.autocommit)

# Disable autocommit
conn.setautocommit(False)
cursor = conn.cursor()
cursor.execute("INSERT INTO T1 (col_1) VALUES (?)", "1234")
# Changes remain uncommitted until explicitly committed
conn.commit()
```

## Context Manager Support
Connection objects now support the Python context manager syntax (with statement). 
Using `with` on a Connection object ensures:
* Automatic commit if everything succeeds.
* Automatic rollback if an exception occurs.
* The connection is always closed when leaving the block.

```python
from mssql_python import connect

with connect(connection_string) as conn:
    cursor = conn.cursor()
    cursor.execute("INSERT INTO users (name) VALUES ('Alice')")
    # If no exception → commit happens automatically
    # If exception → rollback happens automatically
# Connection is closed automatically here
```
This is roughly equivalent to:
```python
conn= connect(connection_string)
try:
    cursor = conn.cursor()
    cursor.execute("INSERT INTO users (name) VALUES ('Alice')")
    if not conn.autocommit:
        conn.commit()
except:
    if not conn.autocommit:
        conn.rollback()
    raise
finally:
    conn.close()
```
How It Behaves
1. Entering the block
 * A connection is opened and assigned to conn.
 * Any operations inside the block run using this connection.
2. When the block exits:  
 * No Exception:
    * If `autocommit = False`, all transactions since the last commit are automatically committed.
    * If `autocommit = True`, no commit happens because every statement is already committed automatically.
 * Exception Raised:
    * If `autocommit = False`, all uncommitted changes are rolled back automatically.
    * The exception propagates upward unless you handle it.
3. Connection Cleanup:
 * The connection is always closed after the block exits — even if an error occurs.
 * This prevents resource leaks (open connections that aren’t properly closed).

This makes transaction handling simpler and reduces boilerplate code.

## Exception Support
The DB-API 2.0 standard defines a set of exception classes—such as `Error`, `ProgrammingError`, `DatabaseError`, `OperationalError`, and more—that are essential for robust database error handling.

You can now catch exceptions using a connection instance,
Example:
```python
try:
    conn.cursor().execute("…")
except conn.ProgrammingError:
    # handle programming error
    ...
```
All the standard DB-API 2.0 exceptions are exposed on the connection, including:
* `Warning`
* `Error`
* `InterfaceError`
* `DatabaseError`
* `DataError`
* `OperationalError`
* `IntegrityError`
* `InternalError`
* `ProgrammingError`
* `NotSupportedError`

## Connection Pooling
Connecting to a database server typically consists of several time-consuming steps. A physical channel such as a socket or a named pipe must be established, the initial handshake with the server must occur, the connection string information must be parsed, the connection must be authenticated by the server, checks must be run for enlisting in the current transaction, and so on.
In practice, most applications use only one or a few different configurations for connections. This means that during application execution, many identical connections will be repeatedly opened and closed. To minimize the cost of opening connections, `mssql_python` uses an optimization technique called `connection pooling`.

Now, `mssql_python` driver provides built-in support for `connection pooling`, which helps improve performance and scalability by reusing active database connections instead of creating a new connection for every request.
This document describes how you can **configure** and use it effectively.

### **Default Behavior**
Connection pooling is enabled by `default` when the first connection is created. It uses the following default configuration:
* `max_size = 100`
* `idle_timeout = 600 seconds` (10 minutes)

### **Manually Configuring or Disabling Pooling**
You can explicitly enable or disable pooling using the `pooling()` API before any connections are created.
```python
import mssql_python

# Enabling pooling here with a maximum of 50 connections
# and idle timeout of 300 seconds (5 minutes)
mssql_python.pooling(max_size=50, idle_timeout=300)
```

To **disable pooling** explicitly:
```python
import mssql_python

mssql_python.pooling(enabled=False)
```

* If `enabled=False` is passed, no pooling will be used — connections will always be created and destroyed per use.
* Pooling must be enabled before establishing a connection. It has no effect if called after connections are already created.

### **Parameters**
* `max_size (int)` – Maximum number of pooled connections per unique connection string.  
* `idle_timeout (int)` – Time (in seconds) after which idle connections are evicted from the pool.  
* `enabled (bool)` – Whether to enable or disable pooling. Defaults to True.

### **Benefits**
* Faster performance for applications making frequent connections. 
* Reduced load on the database server. 
* Transparent and compatible with the standard DBAPI interface. 

**Note:** 
Connection pooling in mssql_python works consistently across all SQL Server-based environments, including Azure SQL Database, Azure SQL Managed Instance, and SQL Server (on-premises or in virtual machines (VMs)). The pooling mechanism is entirely client-side and functions identically across these platforms. However, service-specific factors can influence pooling efficiency: Azure SQL Database enforces connection limits based on the selected service tier (e.g., Basic, Standard, Premium), while Azure SQL Managed Instance ties connection limits to the instance's allocated resources, such as vCores and memory. In contrast, SQL Server on VMs has no enforced limits beyond hardware and licensing constraints, offering the most flexibility


