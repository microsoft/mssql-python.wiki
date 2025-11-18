**Python Parameters Sent to the Database**<br>
The following table explains how Python objects passed to Cursor.execute() as parameters are formatted and sent to the driver/database.


| Description      | Python Datatype       | ODBC Datatype                        |
|------------------|-----------------------|--------------------------------------|
| null             | None                  | SQL_VARCHAR                                 |
| boolean          | bool                  | BIT                                  |
| integer          | int                   | SQL_TINYINT, SQL_SMALLINT, SQL_INTEGER, SQL_BIGINT                           |
| floating point   | float                 | SQL_DOUBLE                          |
| decimal          | decimal.Decimal       | SQL_NUMERIC                          |
| string           | str                   | SQL_VARCHAR, SQL_WVARCHAR or SQL_LONGVARCHAR (and corresponding MAX types) |
| binary           | bytes, bytearray      | SQL_VARBINARY                        |
| date             | datetime.date         | SQL_TYPE_DATE                        |
| time             | datetime.time         | SQL_TYPE_TIME                        |
| timestamp        | datetime.datetime     | SQL_TYPE_TIMESTAMP                   |
| UUID / GUID      | uuid.UUID             | SQL_GUID                             |

---

> **Note on Large Text Data (`varchar(max)` / `nvarchar(max)`):**
> Large text inputs passed as Python `str` are mapped to `SQL_VARCHAR` or `SQL_WVARCHAR` in the database, consistent with smaller text values. However, when the content size exceeds a certain threshold (e.g., beyond 8000 bytes for `varchar` or 4000 characters for `nvarchar`), the driver may use streaming techniques during the `execute()` operation to efficiently transmit the data without buffering it entirely in memory. For more details on how this streaming is handled, see [Streaming Support for Large Text Data](https://github.com/microsoft/mssql-python/wiki/Cursor#streaming-support-for-large-data-types).
---
> Note on Integer types: TINYINT/SMALLINT/INTEGER/BIGINT are automatically selected based on the value range
---


_**Note on Description Column:**_  

The "Description" column in the table is intended to provide a generic label for the type, and does not always reflect the exact SQL Server data type name. Please refer to the SQL Server column type for precise behavior and compatibility.

_**Note on SQL Server's timestamp and rowversion types**_
- In SQL Server, the `timestamp` type is a deprecated alias for `rowversion`, which is a binary type (`binary(8)`) used for version-stamping table rows. _It does not represent a date or time value.
- The mapping table above may refer to "timestamp" as a generic type label, but this should _not_ be confused with SQL Server's `timestamp`/`rowversion` type.  
- At this time, `rowversion`/`timestamp` columns are not mapped to Python's `datetime.datetime` type; they should be treated as unsupported or as binary data.  
- For actual date/time values, use SQL Server types such as `datetime`, `datetime2`, `smalldatetime`, or `date`.

_**Caution**_  

If you need to use SQL Server's `rowversion`/`timestamp`, handle these columns as binary data in your Python code. They do not carry any date or time information.

***
**SQL Values Received from the Database**<br>
The following table describes how database results are converted to Python objects.

| Description        | ODBC Datatype                             | Python Datatype              |
|--------------------|-------------------------------------------|------------------------------|
| NULL               | any                                       | None                         |
| bit                | SQL_BIT                                   | bool                         |
| integers           | SQL_TINYINT, SQL_SMALLINT, SQL_INTEGER, SQL_BIGINT | int                          |
| floating point     | SQL_REAL, SQL_FLOAT, SQL_DOUBLE           | float                        |
| decimal, numeric   | SQL_DECIMAL, SQL_NUMERIC                  | decimal.Decimal              |
| 1-byte text        | SQL_CHAR                                  | str via UTF-8            |
| 2-byte text        | SQL_WCHAR                                 | str via UTF-16LE         |
| binary             | SQL_VARBINARY                             | bytes                        |
| date               | SQL_TYPE_DATE                             | datetime.date                |
| time               | SQL_TYPE_TIME                             | datetime.time                |
| timestamp          | SQL_TIMESTAMP                             | datetime.datetime            |
| UUID / GUID        | SQL_GUID                                  | uuid.UUID (16 byte binary format)  |
| datetimeoffset     | SQL_SS_TIMESTAMPOFFSET                    | datetime (with timezone)     |

































