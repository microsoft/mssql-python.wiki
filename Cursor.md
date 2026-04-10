# Cursor Class

The `Cursor` class handles query execution and data retrieval, aligning with Python’s DB-API 2.0 specifications. It exposes methods such as `execute()` and `executemany()` for running SQL statements and binding parameters (either a single parameter set or multiple sets, respectively). Once a statement is executed, users can retrieve rows via `fetchone()`, which returns a single result row or None if none remain, `fetchmany(size=None)` to get up to a specified number of rows (defaulting to the cursor’s arraysize attribute), and `fetchall()` for reading all remaining rows at once. 

The `nextset()` method advances the cursor to subsequent result sets if a query returns more than one. Additionally, `close()` method ensures the cursor and its resources are released gracefully. Internally, the Cursor takes care of mapping Python objects onto compatible SQL types, making it simpler to pass parameters like integers, strings, dates, and more. Moreover, the cursor maintains attributes like `description`, which describes the columns of a result set, and `rowcount`, which indicates the number of rows affected or returned by the last execute(). Together, these methods and attributes enable standard Python database interactions, letting you prepare statements, send parameters, and read results in a way consistent with other DB-API 2.0–compliant libraries.

Cursors created from the same connection share visibility, meaning any changes made to the database by one cursor are immediately observable by the others. It's important to note that cursors do not handle database transactions; instead, transactions are committed and rolled back at the connection level. A single connection can spawn multiple cursors, each of which manages its own SQL statement and result set.

> ### Cursor Lifecycle Notes
>
> **Enhanced Context Manager Support:** Cursors support Python's `with` statement for automatic resource management. Upon exiting the context, cursors are automatically closed, ensuring proper cleanup.
>
> **Idempotent Close Behavior:** `mssql-python` implements idempotent close operations. Redundant `close()` calls are silently ignored, preventing cascading errors during cleanup and garbage collection.
> 
> These are behaviour changes for customers who are looking to migrate from pyodbc to mssql-python

## Attributes

### description

The description attribute provides a structured view of the columns in the current query result set, including each column’s name, data type, and other metadata. It is only set after a SQL query that returns rows has been executed. Each tuple in the description list typically follows the format (name, type_code, display_size, internal_size, precision, scale, null_ok), where, for instance, name is the column’s label, type_code maps to the DB-API or driver-specific data type, and null_ok indicates whether the column permits NULL values. This allows applications to adapt their handling of results at runtime, for example by dynamically constructing data models or validation steps.

```python
# Example usage of Cursor.description
cursor.execute("SELECT col_1, col_2, col_3 FROM T1")
print("Description of columns:")
for column_info in cursor.description:
    print(column_info)
    
# Sample output:
# ('id', <class 'int'>, None, 10, 10, 0, True)
# ('first_name', <class 'str'>, None, 50, 50, 0, True)
# ('last_name', <class 'str'>, None, 50, 50, 0, True)
```

### rowcount

The `rowcount` attribute reflects how many rows were affected or returned by the last successful SQL statement. For a SELECT query, it shows the total number of rows retrieved, or -1 if that count can’t be determined by the driver. For data modification statements such as INSERT, UPDATE, or DELETE, it indicates the number of rows changed, or -1 if that information is unavailable. This helps you quickly check the impact of your queries without having to gather all results when you only need the count. 

```python
cursor.execute("SELECT * FROM T1")
print("Number of rows returned:", cursor.rowcount)  # e.g., 5

cursor.execute("UPDATE T1 SET col_1 = 'Value' WHERE col_2 = 'X'")
print("Number of rows updated:", cursor.rowcount)   # e.g., 2
```

### arraysize

The arraysize attribute governs how many rows are returned when you call fetchmany() without explicitly stating the number of rows to fetch. By default, arraysize is set to 1, meaning fetchmany() will retrieve a single row per call if no size parameter is passed. You can change this value to optimize data retrieval in situations where you know you will need multiple rows, for example, setting arraysize = 10 to bring in ten rows at a time. This dynamic batch-fetch capability can help tailor performance by trading off memory usage against the number of round trips made to the database engine. By adjusting arraysize, you enable more efficient retrieval patterns based on your application’s particular data-handling needs.

```python
cursor.execute("SELECT col_1, col_2 FROM T1")

# Set the number of rows fetched using size parameter
rows = cursor.fetchmany(size=10)

for row in rows:
    print(row.col_1, row.col_2)
```

In this example, fetchmany(size=10) retrieves up to 10 rows from the result set. The size parameter specifies the maximum number of rows to fetch. If fewer than size rows are available, fetchmany() will return only the available rows.

```python
cursor.execute("SELECT col_1, col_2 FROM T1")

# Change the default fetch size using arrarysize
cursor.arraysize = 5

rows = cursor.fetchmany()
for row in rows:
    print(row.col_1, row.col_2)
```
In this example, fetchmany() retrieves up to 5 rows from the result set. The size parameter is not defined, however, arrarysize specifies the maximum number of rows to fetch which is 5.

### rownumber

The Cursor.rownumber attribute tells you which row you are currently on in the result set of your query. Think of it as a “row counter” that starts at 0 before you fetch any rows.

What it gives you:
* A number representing how many rows have been fetched so far.
* Updates automatically as you fetch rows with fetchone(), fetchall(), or iterate over the cursor.
* Useful for progress tracking, logging, or any logic that depends on the position in the result set.
* For example:
```python
cursor.execute("SELECT id, name FROM users")
	
print(cursor.rownumber)  # → 0 (no rows fetched yet)
	
row = cursor.fetchone()
print(cursor.rownumber)  # → 1 (one row fetched)
	
for row in cursor:
    print(cursor.rownumber, row.name)
```
* This attribute makes it easier to track how many rows have been processed or to detect the row position during iteration.

### messages

The messages attribute stores any informational or descriptive messages generated by the database driver while executing SQL statements, as described in `PEP-0249`.

These typically include:
* `PRINT` statements from SQL Server
* Diagnostic or log messages from the driver

The attribute is returned as a list of tuples where:
* The first element is the message type/code.
* The second element is the text of the message.

Example:

```python
conn = mssql_python.connect(conn_str, autocommit=True)
cursor = conn.cursor()
cursor.execute("PRINT 'Hello world!'")
print(cursor.messages)
```
Results:
```css
[('[01000] (0)', '[Microsoft][ODBC Driver 18 for SQL Server][SQL Server]Hello world!')]
```

As shown above, the text is prefixed with source information (driver, server, etc.) because messages are retrieved as diagnostic records from the driver using `SQLGetDiagRec`.

### connection
This read-only attribute return a reference to the Connection object on which the cursor was created.
The attribute simplifies writing polymorph code in multi-connection environments.

## Methods

### close()

Closes the cursor immediately and frees the associated resources.
Once closed, the cursor cannot be used again for additional SQL statements or fetch operations.

### execute(operation, *parameters, use_prepare, reset_cursor) 

Prepares and executes a SQL statement (e.g., SELECT, INSERT, DELETE, UPDATE).
operation is a string containing SQL; parameters can be provided as a dictionary (for pyformat style) or tuple/list (for qmark style).
If use_prepare is True, it optimizes repeated executions by preparing the statement once.
If reset_cursor is True, it frees and reinitializes the statement handle before running a new query.

#### Parameter Styles

The `execute()` method supports two parameter styles with automatic detection:

**Pyformat Style (Default)** - Uses named placeholders `%(name)s` with dictionary parameters:

```python
cursor.execute(
    "SELECT * FROM users WHERE name = %(name)s AND age > %(age)s",
    {"name": "Alice", "age": 25}
)
```

**Qmark Style** - Uses positional placeholders `?` with tuple/list parameters:

```python
SQL_STATEMENT = """
INSERT SalesLT.Product (
Name, 
ProductNumber, 
StandardCost, 
ListPrice, 
SellStartDate
) OUTPUT INSERTED.ProductID 
VALUES (?, ?, ?, ?, CURRENT_TIMESTAMP)
"""

cursor.execute(
    SQL_STATEMENT,
    (
        f'Example Product {productNumber}', 
        f'EXAMPLE-{productNumber}', 
        100,
        200
    )
)
```

> **Note:** The driver automatically detects the parameter style based on the SQL query and parameter types. Both styles work interchangeably without any configuration.
```
Return Value: Always returns the cursor object itself so that you can chain methods like fetchone(), fetchall(), or even iterate over the result set directly.

---

#### Streaming Support for Large Data Types

When inserting or updating very large fields such as `nvarchar(max)`, `varchar(max)` or `varbinary(max)`, the driver provides full **streaming** support.
Data exceeding a predefined threshold are transmitted incrementally rather than all at once, helping to reduce memory usage and ensure reliable performance across execution and fetch workflows.

**Key details:**

- **How streaming works:**  
  The driver computes the length of the input text (number of bytes or UTF-16 code units), if the length exceeds the threshold, the driver initiates streaming. For large inputs, the driver sends a special signal (via DAE (Data-at-Execution)) to indicate that the text data will be streamed.
The client then sends the data in smaller chunks, and the server processes it progressively. For `nvarchar(max)`, each character is encoded as UTF-16 during transmission.

- **Supported data types:**  
  - `varchar(max)` — non-Unicode text, efficient for ASCII or single-byte content  
  - `nvarchar(max)` — Unicode text, suitable for multilingual content, emojis, and special characters
  - `varbinary(max)` – Arbitrary binary data (e.g., files, blobs, media).

- **Supported Workflows:**
  - `execute()` – Streaming for single statement execution with large values.
  - `executemany()` – Streaming for batched parameterized execution (e.g., inserting multiple rows with large max types).
  - `Fetch APIs` – Streaming retrieval of large max data works seamlessly with:
     - fetchone() – retrieves a single row with streamed fields.
     - fetchall() – retrieves all rows while streaming large values row by row.
     - fetchmany() – retrieves batches of rows with large fields streamed incrementally.

- **Minimizes memory overhead on the client side:**  
  By streaming large inputs in manageable chunks, applications avoid loading the entire dataset into memory, enabling efficient handling of massive fields without compromising stability or performance.

---

### executemany(operation, seq_of_parameters: list)

This API executes a single SQL statement against multiple sets of parameters using a high-performance batch execution approach. It internally performs column-wise parameter binding and issues a single batched execute call, significantly improving performance for bulk inserts and updates. The parameter types are inferred from all input rows for correctness and efficiency, and this is ideal for large-scale data operations.

#### Parameter Styles

The `executemany()` method supports both parameter styles with automatic detection:

**Pyformat Style** - Uses named placeholders `%(name)s` with a list of dictionaries:

```python
users = [
    {"id": 2, "name": "Bob", "age": 25},
    {"id": 3, "name": "Charlie", "age": 28},
    {"id": 4, "name": "Diana", "age": 32},
]

cursor.executemany(
    "INSERT INTO users (id, name, age) VALUES (%(id)s, %(name)s, %(age)s)",
    users
)
```

**Qmark Style** - Uses positional placeholders `?` with a list of tuples/lists:

```python
users = [
    (2, "Bob", 25),
    (3, "Charlie", 28),
    (4, "Diana", 32),
]

cursor.executemany(
    "INSERT INTO users (id, name, age) VALUES (?, ?, ?)",
    users
)
```


### execute() vs executemany() - When to use What?

**Use `execute()`:**
When you are executing a single SQL statement with one set of parameters. For example, inserting a single row, running a single query, or fetching a specific record. 

```python
# Using pyformat style
cursor.execute(
    "INSERT INTO users (id, name, age) VALUES (%(id)s, %(name)s, %(age)s)",
    {"id": 1, "name": "Alice", "age": 30}
)

# Using qmark style
cursor.execute(
    "INSERT INTO users (id, name, age) VALUES (?, ?, ?)",
    (1, "Alice", 30)
)
```

**Use `executemany()`:**
When you are executing the same SQL statement multiple times with different sets of parameters. This is ideal for bulk inserts, updates, deletes, and other high-volume operations. 

```python
# Using pyformat style
users = [
    {"id": 2, "name": "Bob", "age": 25},
    {"id": 3, "name": "Charlie", "age": 28},
    {"id": 4, "name": "Diana", "age": 32},
]

cursor.executemany(
    "INSERT INTO users (id, name, age) VALUES (%(id)s, %(name)s, %(age)s)",
    users
)

# Using qmark style
users = [
    (2, "Bob", 25),
    (3, "Charlie", 28),
    (4, "Diana", 32),
]

cursor.executemany(
    "INSERT INTO users (id, name, age) VALUES (?, ?, ?)",
    users
)
```

### fetchone()

Fetches the next row of the result as a tuple.
Returns None if there are no more rows.
Raises an error if the command executed does not return rows (e.g., an INSERT without a RETURNING clause).

```python
SQL_STATEMENT = """
INSERT SalesLT.Product (
Name, 
ProductNumber, 
StandardCost, 
ListPrice, 
SellStartDate
) OUTPUT INSERTED.ProductID 
VALUES (?, ?, ?, ?, CURRENT_TIMESTAMP)
"""

cursor.execute(
    SQL_STATEMENT,
    (
        f'Example Product {productNumber}', 
        f'EXAMPLE-{productNumber}', 
        100,
        200
    )
)

resultId = cursor.fetchone()
print(f"Inserted Product ID : {resultId}")
```

### fetchmany(size)

Returns up to size rows (packaged as tuples) from the current result set.
Defaults to self.arraysize if size is omitted.
Returns an empty list if no more rows are available.


### fetchall()

Returns all remaining rows of the result as a list of tuples.
Returns an empty list if there are no rows left to retrieve.
If the statement executed does not produce rows, this will raise an error.

### fetchval()

The fetchval() method is a convenient way to retrieve the first column of the first row from the result set of a query. If the result set is empty, it returns None.
Example:
```python
count = cursor.execute('SELECT COUNT(*) FROM users').fetchval()
print(count)  # Outputs the number of users in the 'users' table
```
In this example, fetchval() executes the query and returns the value of the first column in the first row of the result set, which in this case is the count of users.

### arrow(batch_size=8192)

Fetches all remaining rows from the current result set as a [`pyarrow.Table`](https://arrow.apache.org/docs/python/generated/pyarrow.Table.html).

> **Requires:** `pyarrow` must be installed (`pip install pyarrow`). You do **not** need to `import pyarrow` in your own code — the driver imports it internally and raises an `ImportError` with a clear message if it is not installed.

**Parameters:**
- `batch_size` (int, optional): Number of rows per internal RecordBatch used to build the Table. Defaults to `8192`.

**Returns:** A `pyarrow.Table` containing all remaining rows.

```python
import mssql_python

conn = mssql_python.connect(conn_str)
cursor = conn.cursor()

cursor.execute("SELECT id, name, score FROM results")
table = cursor.arrow()

print(table.schema)
print(table.num_rows)
```

---

### arrow_batch(batch_size=8192)

Fetches a single [`pyarrow.RecordBatch`](https://arrow.apache.org/docs/python/generated/pyarrow.RecordBatch.html) of up to `batch_size` rows. Call repeatedly to page through the result set. Returns a batch with `num_rows == 0` when the result set is exhausted.

> **Requires:** `pyarrow` must be installed (`pip install pyarrow`). You do **not** need to `import pyarrow` in your own code — the driver imports it internally and raises an `ImportError` with a clear message if it is not installed.

**Parameters:**
- `batch_size` (int, optional): Maximum number of rows in the returned RecordBatch. Defaults to `8192`.

**Returns:** A `pyarrow.RecordBatch`.

```python
cursor.execute("SELECT id, value FROM sensor_data")

while True:
    batch = cursor.arrow_batch(batch_size=1000)
    if batch.num_rows == 0:
        break
    # process batch
    print(f"Fetched {batch.num_rows} rows")
```

---

### arrow_reader(batch_size=8192)

Returns a [`pyarrow.RecordBatchReader`](https://arrow.apache.org/docs/python/generated/pyarrow.RecordBatchReader.html) that lazily produces RecordBatches from the result set until all rows are consumed.

> **Requires:** `pyarrow` must be installed (`pip install pyarrow`). You do **not** need to `import pyarrow` in your own code — the driver imports it internally and raises an `ImportError` with a clear message if it is not installed.

**Parameters:**
- `batch_size` (int, optional): Number of rows per yielded RecordBatch. Defaults to `8192`.

**Returns:** A `pyarrow.RecordBatchReader`.

```python
cursor.execute("SELECT * FROM large_table")
reader = cursor.arrow_reader(batch_size=500)

# Iterate over batches lazily
for batch in reader:
    print(f"Batch: {batch.num_rows} rows")

# Or read all batches into a Table at once
cursor.execute("SELECT * FROM large_table")
reader = cursor.arrow_reader()
table = reader.read_all()
```

---

### nextset()

Advances the cursor to the next result set if the executed statement returns multiple sets of results.
Returns True if another result set is available, or False/None otherwise.
If no more result sets exist, fetching methods will not return additional rows.

### next()

The Cursor.next() method advances to and returns the next row from the currently executing SQL result set, mirroring the behavior of fetchone(). This method supports Python’s iterator protocol and simplifies row-by-row traversal of results.

Example Usage:

```python
cursor.execute("SELECT id, name FROM users")

# Using next() directly
try:
    while True:
        row = cursor.next()
        print(row.id, row.name)
except StopIteration:
    print("No more rows.")

# Equivalent Pythonic iteration
for row in cursor:
    print(row.id, row.name)
```

### commit()

Commits all SQL statements executed on the connection that created this cursor since the last `commit()` or `rollback()`.
* This affects all cursors created by the same connection.
* Functionally identical to calling `commit()` on the connection itself.

Benefit:
You can now work entirely with the cursor without explicitly tracking the connection object.

Example:

```python
cursor.execute("INSERT INTO users (name) VALUES ('Alice')")
cursor.commit()  # commits the transaction for all cursors on the connection
```

### rollback()

Rolls back all uncommitted SQL statements executed on the connection that created this cursor since the last `commit()` or `rollback()`.
* This affects all cursors created by the same connection.

Example:

```python
cursor.execute("INSERT INTO users (name) VALUES ('Bob')")
cursor.rollback()  # undoes the insert if not committed yet
```

### skip(count)

Skips the next count rows in the result set using `SQLFetchScroll` with `SQL_FETCH_NEXT`.
* `skip(0)` is valid and simply does nothing.

Example:

```python
cursor.execute("SELECT * FROM users")
cursor.skip(5)  # skip the first 5 rows
row = cursor.fetchone()  # fetches the 6th row
```

### scroll(value [, mode='relative'])

The `scroll()` method moves the cursor position within the current result set.
It helps you navigate rows without refetching the data.

Parameters:
* value (int):
  * If mode='`relative`' (default): value is the offset from the current row.
  * If mode='`absolute`': value is the absolute position in the result set (0-based index).
* mode (str, optional):
  * '`relative`' → Moves relative to current position.
  * '`absolute`' → Moves to the exact row number.

Behavior:
* If the position moves beyond available rows, an error is raised.
* Use with `fetchone()`, `fetchmany()`, or `fetchall()` to retrieve data after moving.

Example:

```python
# Assume cursor has results after executing a query
cursor.execute("SELECT * FROM Employees")

# Move 2 rows forward from current position
cursor.scroll(2, mode='relative')
row = cursor.fetchone()
print(row)  # Prints the 3rd row because initial position is before 1st row

# Move to the first row (absolute position)
cursor.scroll(0, mode='absolute')
row = cursor.fetchone()
print(row)  # Prints the 1st row
```
Returns:
* None → It only changes the position; to get data, use `fetch*` methods.

### setinputsizes(sizes)
Declare parameter types and sizes before calling `execute` or `executemany`.  
This can improve performance for bulk inserts and allows overriding automatic type inference.

Arguments  
- `sizes`: A list of tuples `(sql_type, precision, scale)` for each parameter.  
  - `sql_type`: SQL type constant (e.g. `SQL_WVARCHAR`, `SQL_INTEGER`, `SQL_DECIMAL`).  
  - `precision`: Maximum number of digits/length (0 if not applicable).  
  - `scale`: Decimal places (0 if not applicable).  

Example
```python
import mssql_python

conn = mssql_python.connect(connection_string)
cursor = conn.cursor()

sql = "INSERT INTO product (item, price) VALUES (?, ?)"
params = [
    ('bicycle', 499.99),
    ('ham', 17.95)
]

# Declare parameter types
cursor.setinputsizes([
    (mssql_python.SQL_WVARCHAR, 50, 0),   # NVARCHAR(50)
    (mssql_python.SQL_DECIMAL, 18, 4)     # DECIMAL(18,4)
])

cursor.executemany(sql, params)
```
> Note:
> * If fewer entries than parameters are given, remaining ones are inferred automatically.
> * If more entries are given, extras are ignored.
> * The input sizes apply only to the next `execute()` or `executemany()` call. After execution, they are reset automatically.

## Schema Discovery Functions

The following functions return metadata about database objects (`tables`, `columns`, `indexes`, `keys`, `procedures`, and `types`).
All of these functions return a Cursor object, which can be iterated over to access the metadata rows.

> ⚠️ Security Note:
> These functions expose database schema metadata. While execution of these functions is safe, the information returned may reveal database structure (`tables`, `columns`, `keys`, `procedures`, etc.).
> * Avoid exposing raw metadata to untrusted users or external systems.
> * Sanitize or restrict access when using these functions in multi-tenant or externally facing applications.

### tables(table=None, catalog=None, schema=None, tableType=None)
Returns information about tables matching the given criteria using `SQLTables`.
The table, catalog, and schema parameters interpret '_' and '%' as wildcards.

Attributes returned:
* `table_cat`
* `table_schem`
* `table_name`
* `table_type` (e.g., 'TABLE', 'VIEW', 'SYSTEM TABLE', etc.)
* `remarks`

Example:
```python
# List all tables
for row in conn.cursor().tables():
    print(row.table_name)

# Check if a table exists
if conn.cursor().tables(table="users").fetchone():
    print("yes it does")
```

### columns(table=None, catalog=None, schema=None, column=None)

Returns information about columns in the specified tables using `SQLColumns`.

Attributes returned:
* `table_cat`
* `table_schem`
* `table_name`
* `column_name`
* `data_type`
* `type_name`
* `column_size`
* `buffer_length`
* `decimal_digits`
* `num_prec_radix`
* `nullable`
* `remarks`
* `column_def`
* `sql_data_type`
* `sql_datetime_sub`
* `char_octet_length`
* `ordinal_position`
* `is_nullable (one of SQL_NULLABLE, SQL_NO_NULLS, SQL_NULLABLE_UNKNOWN)`

Example:
```python
# List columns in table 'users'
for row in conn.cursor().columns(table="users"):
    print(row.column_name, row.type_name)
```

### statistics(table, catalog=None, schema=None, unique=False, quick=True)

Returns index and statistics information for a table using SQLStatistics.
* `unique=True` → only unique indexes.
* `quick=True` → skips costly `CARDINALITY `and `PAGES `retrieval.

Attributes returned:
* `table_cat`
* `table_schem`
* `table_name`
* `non_unique`
* `index_qualifier`
* `index_name`
* `type`
* `ordinal_position`
* `column_name`
* `asc_or_desc`
* `cardinality`
* `pages`
* `filter_condition`

Example:
```python
stats = conn.cursor().statistics("users")
for row in stats:
    print(row.index_name, row.column_name)
```

### rowIdColumns(table, catalog=None, schema=None, nullable=True)

Returns columns that uniquely identify a row using `SQLSpecialColumns` with `SQL_BEST_ROWID`.

Attributes returned:
* `scope (SQL_SCOPE_CURROW, SQL_SCOPE_TRANSACTION, SQL_SCOPE_SESSION)`
* `column_name`
* `data_type (ODBC SQL data type constant, e.g., SQL_CHAR)`
* `type_name`
* `column_size`
* `buffer_length`
* `decimal_digits`
* `pseudo_column (SQL_PC_UNKNOWN, SQL_PC_NOT_PSEUDO, SQL_PC_PSEUDO)`

Example:
```python
for row in conn.cursor().rowIdColumns("users"):
    print("Row ID column:", row.column_name)
```

### rowVerColumns(table, catalog=None, schema=None, nullable=True)

Returns columns automatically updated when any row value changes, using `SQLSpecialColumns `with `SQL_ROWVER`.

Attributes returned:
* `scope (SQL_SCOPE_CURROW, SQL_SCOPE_TRANSACTION, SQL_SCOPE_SESSION)`
* `column_name`
* `data_type`
* `type_name`
* `column_size`
* `buffer_length`
* `decimal_digits`
* `pseudo_column`

Example:
```python
for row in conn.cursor().rowVerColumns("users"):
    print("Row version column:", row.column_name)
```

### primaryKeys(table, catalog=None, schema=None)

Returns the primary key columns of a table using `SQLPrimaryKeys`.

Attributes returned:
* `table_cat`
* `table_schem`
* `table_name`
* `column_name`
* `key_seq`
* `pk_name`

Example:
```python
pk = conn.cursor().primaryKeys("users")
for row in pk:
    print("Primary key:", row.column_name)
```

### foreignKeys(table=None, catalog=None, schema=None, foreignTable=None, foreignCatalog=None, foreignSchema=None)

Returns foreign key information for the specified table(s) using `SQLForeignKeys`.

Attributes returned:
* `pktable_cat`
* `pktable_schem`
* `pktable_name`
* `pkcolumn_name`
* `fktable_cat`
* `fktable_schem`
* `fktable_name`
* `fkcolumn_name`
* `key_seq`
* `update_rule`
* `delete_rule`
* `fk_name`
* `pk_name`
* `deferrability`

Example:
```python
fks = conn.cursor().foreignKeys(table="orders")
for row in fks:
    print(f"FK {row.fk_name}: {row.fkcolumn_name} -> {row.pktable_name}.{row.pkcolumn_name}")
```

### procedures(procedure=None, catalog=None, schema=None)

Returns metadata about stored procedures using `SQLProcedures`.

Attributes returned:
* `procedure_cat`
* `procedure_schem`
* `procedure_name`
* `num_input_params`
* `num_output_params`
* `num_result_sets`
* `remarks`
* `procedure_type`

Example:
```python
procs = conn.cursor().procedures()
for row in procs:
    print("Procedure:", row.procedure_name)
```

### getTypeInfo(sqlType=None)

Returns information about supported SQL data types using `SQLGetTypeInfo`.

If `sqlType` is provided → only that type.
Otherwise → all supported types.

Attributes returned:
* `type_name`
* `data_type`
* `column_size`
* `literal_prefix`
* `literal_suffix`
* `create_params`
* `nullable`
* `case_sensitive`
* `searchable`
* `unsigned_attribute`
* `fixed_prec_scale`
* `auto_unique_value`
* `local_type_name`
* `minimum_scale`
* `maximum_scale`
* `sql_data_type`
* `sql_datetime_sub`
* `num_prec_radix`
* `interval_precision`

Example:
```python
types = conn.cursor().getTypeInfo()
for row in types:
    print(row.type_name, row.data_type)
```

## Context Manager

Cursor objects also support the Python context manager syntax (with statement). The main difference is that the context here is tied to the cursor resource, not the transaction itself.

Using `with` on a cursor:
* Automatically closes the cursor when the block exits.
* Does not commit or rollback the transaction — that’s handled at the connection level.

```python
with conn.cursor() as cursor:
    cursor.execute("SELECT * FROM users")
    for row in cursor:
        print(row)
# Cursor is closed automatically here
```

This is roughly equivalent to:

```python
cursor = conn.cursor()
try:
    cursor.execute("SELECT * FROM users")
    for row in cursor:
        print(row)
finally:
    cursor.close()
```
How it behaves:
1. Entering the block
 * A new cursor is created.
 * Any SQL execution happens inside this block.
2. Exiting the block
 * The cursor is automatically closed.
 * Does NOT commit or rollback — that’s handled by the connection’s context manager or manually.

If you want the cursor to simply close after use without affecting transaction handling, with is the simplest approach.

***
