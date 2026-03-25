### What is a Database Transaction?
For those familiar with databases, the concept of transactions is fundamental. A database transaction is a sequence of SQL statements that are executed together as a single unit of work. This ensures that either all the statements are committed to the database, or none of them are, maintaining the database's consistency. Transactions are crucial when multiple updates need to be made to a database, where each individual update could temporarily leave the database in an inconsistent state. A classic example is transferring money between bank accounts, where both the debit from one account and the credit to another must be committed together to avoid discrepancies.

### Autocommit Mode in mssql-python
In the mssql-python module, the default behavior is manual transaction management (autocommit=False), following the DB API 2.0 specification. This means that transactions must be explicitly committed or rolled back. For simpler operations, you can enable autocommit mode to have each SQL statement automatically committed as soon as it is executed.

### Example of Autocommit Mode
```python
from mssql_python import connect

# Establish a connection
conn = connect("Server=ServerAddress;Database=myDataBase;UID=myUsername;PWD=myPassword;Encrypt=yes;")

# Enable autocommit mode
conn.setautocommit(True)

# Create a cursor object
cursor = conn.cursor()

# Execute a SQL statement
cursor.execute("INSERT INTO Employees (name, age) VALUES ('John Doe', 30)")

# No need to call conn.commit() as autocommit is True
```

### Manual Transaction Management
By default, mssql-python uses manual transaction management (autocommit=False) as per the DB API 2.0 specification. This provides control over transactions, allowing you to explicitly start, commit, or roll back transactions as a single unit of work.

### Default Behavior (Autocommit=False)
The default behavior requires explicit transaction management:
```python
from mssql_python import connect

# Establish a connection (autocommit=False by default)
conn = connect("Server=ServerAddress;Database=myDataBase;UID=myUsername;PWD=myPassword;Encrypt=yes;")

# Create a cursor object
cursor = conn.cursor()

# Execute a SQL statement
cursor.execute("INSERT INTO Employees (name, age) VALUES ('Jane Doe', 25)")

# Commit the transaction
conn.commit()

# Close the connection
conn.close()
```

### Rolling Back Transactions
If an error occurs during a transaction, you can roll back the changes to maintain data integrity.
```python
from mssql_python import connect

try:
    # Establish a connection (autocommit=False by default)
    conn = connect("Server=ServerAddress;Database=myDataBase;UID=myUsername;PWD=myPassword;Encrypt=yes;")
    
    # Create a cursor object
    cursor = conn.cursor()
    
    # Execute multiple SQL statements
    cursor.execute("INSERT INTO Employees (name, age) VALUES ('Alice', 28)")
    cursor.execute("INSERT INTO Employees (name, age) VALUES ('Bob', 32)")
    
    # Commit the transaction
    conn.commit()
except Exception as e:
    # Roll back the transaction in case of error
    conn.rollback()
    print(f"Transaction failed: {e}")
finally:
    # Close the connection
    conn.close()
```

### Database Transactions in mssql-python
When using mssql-python with autocommit=False, you do not explicitly open a database transaction in your Python code. Instead, a transaction is implicitly started when a Connection object is created. This transaction is then either committed or rolled back by calling commit() or rollback(), respectively. After committing or rolling back, a new transaction is implicitly started. SQL statements are executed using the Cursor.execute() function. For example, the following SQL:

```sql
BEGIN TRANSACTION
  UPDATE T1 SET ...
  DELETE FROM T1 WHERE ...
  INSERT INTO T1 VALUES ...
COMMIT TRANSACTION
BEGIN TRANSACTION
  INSERT INTO T2 VALUES ...
  INSERT INTO T3 VALUES ...
COMMIT TRANSACTION
```

In Python would be:
```python
conn = connect('Server=ServerAddress;Database=myDataBase;UID=myUsername;PWD=myPassword;Encrypt=yes;', autocommit=False)
cursor = conn.cursor()
cursor.execute("UPDATE T1 SET ...")
cursor.execute("DELETE FROM T1 WHERE ...")
cursor.execute("INSERT INTO T1 VALUES ...")
conn.commit()
cursor.execute("INSERT INTO T2 VALUES ...")
cursor.execute("INSERT INTO T3 VALUES ...")
conn.commit()
conn.close()
```
As you can see, no database transaction is explicitly opened, but they are explicitly committed.

### Cursors Do NOT Control Database Transactions
It is important to understand that database transactions are managed through connections, not cursors. All cursors on a connection share the same transaction context. Cursors are simply tools to execute SQL statements and manage their results. Transactions are committed or rolled back at the connection level. While there is a commit() function on the Cursor object, it merely calls commit() on the cursor's parent Connection object. When commit() is called on a connection, all updates from all cursors on that connection are committed together. For example:

```python
conn = connect('Server=ServerAddress;Database=myDataBase;UID=myUsername;PWD=myPassword;Encrypt=yes;', autocommit=False)

# Create two cursors on the same connection
cursor1 = conn.cursor()
cursor2 = conn.cursor()

# Execute statements on both cursors
cursor1.execute("DELETE FROM T1 WHERE...")
cursor1.execute("UPDATE T1 SET ...")
cursor2.execute("DELETE FROM T2 WHERE...")
cursor2.execute("UPDATE T2 SET ...")

# Call "commit()" on the first cursor (note, not directly on the connection)
cursor1.commit()  # This commits the results of ALL FOUR cursor1 and cursor2 "execute" statements as one transaction

conn.close()
```

### Concurrent Database Transactions
If you need separate concurrent transactions, you will likely need to create a separate connection object for each transaction. For example:
```python
# Create two connections (with cursors), one for each transaction
conn1 = connect('Server=ServerAddress;Database=myDataBase;UID=myUsername;PWD=myPassword;Encrypt=yes;', autocommit=False)
cursor1 = conn1.cursor()
conn2 = connect('Server=ServerAddress;Database=myDataBase;UID=myUsername;PWD=myPassword;Encrypt=yes;', autocommit=False)
cursor2 = conn2.cursor()

# Execute the first transaction, but don't commit
cursor1.execute("DELETE FROM T1 WHERE...")
cursor1.execute("UPDATE T1 SET ...")

# While keeping the first transaction open, execute and commit a second transaction
cursor2.execute("DELETE FROM T2 WHERE...")
cursor2.execute("UPDATE T2 SET ...")
conn2.commit()  # Note: cursor2.commit() would have the same effect

# Finally, commit the first transaction
conn1.commit()

conn2.close()
conn1.close()
```

### Connection Pooling and Transactions
When using connection pooling (enabled by default), ensure transactions are properly committed or rolled back before connections return to the pool to avoid transaction leakage.

### Always Remember to Commit!
When autocommit is set to False, you must explicitly commit a transaction; otherwise, it will likely be rolled back eventually. For example, when a connection is closed using the close() function, a rollback is always issued. If a Connection object goes out of scope before being closed (e.g., due to an exception), it is automatically deleted by Python, and a rollback is issued as part of the deletion process. The default behavior of the database is to roll back transactions, so always remember to commit your transactions.

### Setting Transaction Isolation Level
You can set the transaction isolation level programmatically using the set_attr() method on a connection:
```python
conn = connect('Server=ServerAddress;Database=myDataBase;UID=myUsername;PWD=myPassword;)

# Set isolation level to SERIALIZABLE
conn.set_attr(SQL_ATTR_TXN_ISOLATION, SQL_TXN_SERIALIZABLE)
```

### Available Isolation Level Constants

Constant | Value | SQL Server Equivalent
-- | -- | --
SQL_TXN_READ_UNCOMMITTED | 1 | READ UNCOMMITTED
SQL_TXN_READ_COMMITTED | 2 | READ COMMITTED (default)
SQL_TXN_REPEATABLE_READ | 4 | REPEATABLE READ
SQL_TXN_SERIALIZABLE | 8 | SERIALIZABLE