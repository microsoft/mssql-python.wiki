# Known Issues

Currently, we are tracking known issues and bugs through "Github Issues" section here: https://github.com/microsoft/mssql-python/issues


# Unsupported Features

1. Following [Cursor Methods](https://peps.python.org/pep-0249/#cursor-methods) DBAPIs:
   
   Methods: `setinputsize()`, `setoutputsize()`, `callproc()`
  
   Param Types: `Inputoutput`, `Output`
   
   [Optional DB APIs Extensions](https://peps.python.org/pep-0249/#optional-db-api-extensions):
   
   Methods: `Connection.xid()`, `Connection.tpc_begin(xid)`, `Connection.tpc_prepare()`, `Connection.tpc_commit([ xid ])`, `Connection.tpc_rollback([ xid ])`, `Connection.tpc_recover()`


2. SQL Data Types (the support of these types are in the roadmap for future releases):
    
    geography, geometry, hierarchyid, json, vector, rowversion, sql_variant, table


