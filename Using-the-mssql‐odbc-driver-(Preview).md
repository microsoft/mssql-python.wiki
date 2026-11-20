# Using the mssql-odbc Driver (Preview)

`mssql-python` loads one of two native ODBC providers:

| Provider | What it is | Status |
|---|---|---|
| `msodbcsql18` | Microsoft ODBC Driver 18 for SQL Server, the established C++ driver | Default, unchanged |
| `mssql-odbc` | A new ODBC driver written in Rust | **Preview**, opt-in |

This page covers the `mssql-odbc` driver shipped in **`mssql-python-rs` 0.5.0**
and what differs from `msodbcsql18`.

> **Note:** `mssql-odbc` is under active development and validation. It is not
> yet a complete replacement for Microsoft ODBC Driver 18, so keep
> `msodbcsql18` as your production default for now. We intend to close the preview
> gaps in upcoming releases, except for intentional exclusions explicitly
> identified below.

## Availability

The driver ships inside the `mssql-python-rs` package as prebuilt wheels for
CPython 3.10 and later:

| Platform | Architectures |
|---|---|
| Windows | x64; ARM64 on CPython 3.11+ |
| macOS | universal2 (x86_64 + arm64), macOS 15 or later |
| Linux (glibc) | x86_64, aarch64 — `manylinux_2_28` and `manylinux_2_34` |
| Linux (musl) | x86_64, aarch64 — `musllinux_1_2` |

## Enabling the driver

`mssql-python` already depends on `mssql-python-rs`, so a normal install brings
the Rust driver with it. Version 1.18.0 pins `mssql-python-rs==0.5.0`:

```bash
pip install mssql-python
```

If you install with `--no-deps` or from a private index, install
`mssql-python-rs` explicitly as well.

Select the provider **before the first connection**, either with an environment
variable:

```bash
# PowerShell
$env:MSSQL_PYTHON_NATIVE_PROVIDER = "mssql-odbc"

# bash, zsh
export MSSQL_PYTHON_NATIVE_PROVIDER=mssql-odbc
```

or from Python:

```python
import mssql_python

mssql_python.native_provider = "mssql-odbc"
```

Then connect as usual:

```python
connection = mssql_python.connect(
    "Server=localhost,1433;Database=testdb;UID=sa;PWD=<password>;"
    "Encrypt=Yes;TrustServerCertificate=Yes"
)
```

> **Note:** The environment variable wins when both are set, and a conflicting
> assignment raises a `RuntimeWarning`. The choice is frozen once the driver
> loads, so changing it after the first connection is ignored (also with a
> `RuntimeWarning`). Call `mssql_python.get_native_provider_info()` to see the
> provider details. Before connecting, this reports the selection, not proof
> that the native driver has loaded successfully.

To go back, unset the variable (or set it to `msodbcsql18`) and restart the
process.

### Multi-subnet failover defaults

The Rust provider defaults to `MultiSubnetFailover=Yes` for eligible TCP
connections. Set `MultiSubnetFailover=No` for sequential attempts. To change
the deployment default, set `MSSQL_RS_MULTISUBNET_FAILOVER_DEFAULT` to `true`
or `false` (case-insensitive) before first driver use. Other values cause an
error unless overridden for the connection.

The connection-string keyword overrides the environment default. The pre-connect
`SQL_COPT_SS_MULTISUBNET_FAILOVER` attribute (`1248`) overrides both.

The default excludes non-TCP transports, database mirroring, and named instances
that require SQL Server Browser discovery. These also reject explicit
`MultiSubnetFailover=Yes`.

On Windows, the default is also disabled for bare local targets such as `localhost`.
An explicit TCP prefix or port, such as `tcp:localhost` or `localhost,1433`, avoids
this local-target exclusion. Explicit `MultiSubnetFailover=Yes` also overrides it.

## What works today

`mssql-odbc` implements every ODBC function that `mssql-python` calls, so most
applications can switch providers without code changes. Check
[Known issues](#known-issues) for the remaining differences.

| Area | Notes |
|---|---|
| Connection lifecycle | Connect, `close()`, `with` blocks, login timeout, diagnostics, and changing the current database. Connection-string settings include `ApplicationIntent`, `MultiSubnetFailover`, `IpAddressPreference`, `PacketSize`, `KeepAlive`, and `ConnectRetryCount` / `ConnectRetryInterval` (idle connection resiliency). |
| Network resilience | Unlike `msodbcsql18`, eligible TCP connections use parallel address attempts by default. Parallel mode does not prioritize addresses by `IpAddressPreference` and rejects more than 64 resolved addresses. For sequential attempts and address-family ordering, see [Multi-subnet failover defaults](#multi-subnet-failover-defaults). The separate Transparent Network IP Resolution (TNIR) algorithm is not implemented. Server-assisted DNS caching enables cached-address fallback on DNS failure after a successful login where the server permits caching. Enhanced routing is used when negotiated with the server. |
| Authentication | SQL authentication (`UID` / `PWD`); Windows authentication (`Trusted_Connection=Yes`, using SSPI on Windows or Kerberos on Linux and macOS); and Microsoft Entra integrated, interactive, device code, service principal, managed identity, default credential, and access token. Entra integrated uses the Windows OS identity or Kerberos/ADFS on Linux and macOS, with the corresponding identity and tenant configuration. Entra password authentication is not supported; see Known issues. |
| TLS | `Encrypt`, `TrustServerCertificate`, `HostnameInCertificate`, and `ServerCertificate`. On macOS, `Encrypt=Strict` TCP connections can negotiate TLS 1.3 with a compatible server. |
| Query execution | Direct and prepared execution, prepared-plan reuse, `qmark` parameters, and the `pyformat` conversion `mssql-python` performs. |
| ODBC escape syntax | Function, date/time, outer-join, GUID, `LIKE ... {escape ...}`, interval, and `{encrypt ...}` escape forms. |
| Stored procedures | Call them with T-SQL or positional `{call ...}` syntax through `execute()`, read result sets, and advance with `nextset()`. |
| Input parameters | Scalar parameters, SQL `NULL`, `setinputsizes()`, and mixed regular/streamed parameters. |
| Large parameters | Large text and binary parameters stream to the server on the ordinary binding path. Explicit `SQL_SS_XML` and `SQL_SS_UDT` bindings through `setinputsizes()` also stream when Python selects data-at-execution: the declared size must exceed 4000 for `str` or 8000 for `bytes` or `bytearray`. UDT binding requires the server to describe the parameter's type. Some custom and mixed bindings still buffer; see Known issues. |
| `executemany()` | Batched with ODBC parameter arrays. Rows containing streamed values fall back to row-by-row execution. |
| Row fetching | `fetchone()`, `fetchmany()`, `fetchall()`, iteration, `fetchval()`, typed conversion, and large text/binary streaming. |
| Arrow fetching | `arrow_batch()`, `arrow()`, and `arrow_reader()`. Requires `pyarrow`. |
| Multiple result sets | `nextset()`, including results produced by parameter arrays. |
| Transactions | Autocommit, commit, rollback, the automatic commit (or rollback, if an error escaped) that happens when a `with connect(...)` block ends, and the read-uncommitted, read-committed, repeatable-read, serializable, and snapshot isolation levels. |
| Query timeout | Set `Connection.timeout` (in seconds) before creating a cursor to bound its statements; expiry raises `OperationalError`. `0` means no timeout. This is separate from the login timeout passed as `connect(timeout=...)`. |
| Connection-operation timeout | `conn.set_attr(mssql_python.SQL_ATTR_CONNECTION_TIMEOUT, seconds)` applies to connection-owned network requests, including commit, rollback, and catalog and isolation changes. Pooled reset defers the server reset to the following isolation-setting request; both that request and any preceding rollback use this timeout. `0` leaves those requests unbounded. This timeout is separate from login and query timeouts and is not a total pool-checkout deadline. Cancellation cleanup can add to elapsed call time. |
| Cursor cleanup | Closing a cursor cancels pending server work when needed instead of reading every remaining result. Prepared-statement cleanup honors the query timeout. Cancellation cleanup has an additional wait budget equal to the connection timeout, or 120 seconds when that timeout is `0`. |
| Connection pooling | The built-in `mssql-python` pool, including connection reset on checkout and separate pools per Microsoft Entra identity. |
| Multithreading | Concurrent connections and queries with a separate connection and cursor per worker. Do not share cursors between threads. |
| Metadata APIs | `tables()`, `columns()`, `primaryKeys()`, `foreignKeys()`, `statistics()`, `rowIdColumns()`, `rowVerColumns()`, `procedures()`, `getTypeInfo()`, and `getinfo()`. `SQL_USER_NAME` reports the database user rather than the connection-string `UID`. Capability values and packet-size-based limits can differ from `msodbcsql18`: `SQL_NEED_LONG_DATA_LEN` reports `"N"` because long input does not require a declared total length. Use the returned capabilities and limits. |
| Encoding and converters | Default wide-character encoding, output converters, collation-aware non-Unicode parameters, and narrow-character results in the platform's client encoding. Custom narrow-character decoding must match that encoding; a mismatch can produce incorrect text or `bytes`. Use `conn.setdecoding(mssql_python.SQL_CHAR)` to restore default wide-character decoding. For non-Unicode parameter substitution, see Known issues. |

### Data types

All SQL Server data types can be read, and all parameter types that
`mssql-python` binds are supported. `xml`, `json`, and `vector` values are
returned as `str` (`vector` as a JSON array), and CLR types such as `geometry`,
`geography`, and `hierarchyid` as `bytes`. For other Python mappings, see
[Data Type Conversion](https://github.com/microsoft/mssql-python/wiki/Data-Type-Conversion).
For type-specific limitations, see [Known issues](#known-issues).

## Known issues

Check these limitations before switching a workload from `msodbcsql18`.
Intentional exclusions are identified below.

| Issue | Details | Workaround |
|---|---|---|
| **Microsoft Entra password authentication (intentional exclusion)** | `Authentication=ActiveDirectoryPassword` is not supported, and support is not planned because this method cannot satisfy MFA. SQL authentication (`UID` / `PWD`) is unaffected. | Use another Entra method, such as a service principal, managed identity, or access token. |
| **`attrs_before` settings** | The numeric authentication selector (`SQL_COPT_SS_AUTHENTICATION`) and application-intent attribute remain unsupported. Multi-subnet failover and integrated-security attributes are implemented. Metadata identifier matching (`SQL_ATTR_METADATA_ID`) is also unsupported. | Use `Authentication` and `ApplicationIntent` connection-string keywords where applicable. |
| **`fork()` after connecting** | On Linux, a process forked after the parent has connected can hang when it uses the driver, even with a new connection. With pooling enabled, the parent can hang too. ([#566](https://github.com/microsoft/mssql-rs/issues/566)) | Use the `spawn` start method and connect inside each worker. |
| **Native tracing on Linux** | With native tracing enabled, Python can abort during driver cleanup at process exit. | Leave `MSSQL_TDS_TRACE` unset on Linux. |
| **Memory use with custom large-parameter bindings** | Data-at-execution values bound as fixed-width `SQL_CHAR`, `SQL_WCHAR`, or `SQL_BINARY` are buffered for conversion. Mixing buffered and streamed parameters can also buffer earlier large values while waiting for a later buffered value. | Prefer the default variable-length bindings; avoid large fixed-width overrides through `setinputsizes()` when memory use matters. |
| **Non-Unicode character substitution** | For characters outside a non-Unicode parameter's target code page, the driver can substitute `?` where `msodbcsql18` uses a best-fit character. | Prefer Unicode SQL types and the default Python string bindings when text must be preserved. |
| **Isolation changes after raw SQL** | After raw `SET TRANSACTION ISOLATION LEVEL`, setting the connection attribute to the driver's cached level can return success without restoring that level on the server. ([#798](https://github.com/microsoft/mssql-rs/issues/798)) | Avoid mixing raw SQL and attribute-based isolation changes; use an explicit `SET TRANSACTION ISOLATION LEVEL` when restoring the level. |
| **Out-of-memory failures** | Some driver allocation failures end the Python process instead of raising `MemoryError`. ([#484](https://github.com/microsoft/mssql-rs/issues/484)) | Limit the size of values you send and fetch. |
| **Large-value read performance** | Chunked reads of `varchar(max)` and `nvarchar(max)` data can be slower than with `msodbcsql18`. Results depend on the platform and workload. ([#473](https://github.com/microsoft/mssql-rs/issues/473)) | Benchmark your workload. |

This list is not exhaustive.

## Reporting problems

If you hit a bug, select `msodbcsql18`, restart the process, and check whether
the behavior still happens. Also remove any conflicting Python-side provider
assignment. The comparison helps isolate the problem; it does not by itself
prove its cause. Please include the output of
`mssql_python.get_native_provider_info()`, your platform, and the failing SQL or
error message:

- Rust driver issues: <https://github.com/microsoft/mssql-rs/issues>
- `mssql-python` issues: <https://github.com/microsoft/mssql-python/issues>

On Windows, set these variables in PowerShell before starting Python to collect
Rust-driver diagnostics. Reproduce the problem with `mssql-odbc` selected.
On Linux, leave `MSSQL_TDS_TRACE` unset because of the process-exit failure
described in [Known issues](#known-issues).

```powershell
$env:MSSQL_TDS_TRACE = "true"
$env:MSSQL_TDS_TRACE_LEVEL = "debug"
$env:MSSQL_TDS_TRACE_DIR = "./traces"
$env:MSSQL_TDS_TRACE_MAX_FILE_SIZE_MB = "100"
```

`MSSQL_TDS_TRACE` enables tracing, `MSSQL_TDS_TRACE_LEVEL` selects the log
filter, and `MSSQL_TDS_TRACE_DIR` writes per-process files instead of stderr.
`MSSQL_TDS_TRACE_MAX_FILE_SIZE_MB` sets the per-file rollover threshold
(100 MiB by default; accepts 1-1024). It is not a total disk-space cap:
individual files can exceed the threshold, and old files are not deleted.
The Rust companion package also creates log files under `mssql_python_logs` in
the current directory.
Restart Python after changing these settings. Traces can contain SQL text and
parameter values: review and redact sensitive data before sharing relevant
excerpts, and disable tracing after diagnosis.

## See also

- [Installation](https://github.com/microsoft/mssql-python/wiki/Installation)
- [Connecting Application to SQL Database](https://github.com/microsoft/mssql-python/wiki/Connection-to-SQL-Database)
- [Data Type Conversion](https://github.com/microsoft/mssql-python/wiki/Data-Type-Conversion)
- [Known Issues and Unsupported Features](https://github.com/microsoft/mssql-python/wiki/Known-Issues-and-Unsupported-Features)