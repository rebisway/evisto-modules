# Evisto modules

Optional modules of [Evisto](https://github.com/rebisway/evisto), downloaded from the application on request.

| Module | System | Content |
| --- | --- | --- |
| sqlite | Windows | Reads a SQLite database of the folder of a presentation, with an example |
| postgresql | Windows | Reads and writes a PostgreSQL database; brings libpq and its libraries, each under its own license (NOTICE.txt) |
| sqlserver | Windows | Reads and writes a SQL Server database, with the ODBC driver of the computer |

In Evisto, add a **Connection** widget, choose the **Database** protocol, then **Available modules**. Every package is signed, and Evisto installs no other.

[modules.txt](modules.txt) lists the modules; the packages are the files of the releases, one release per module and version.

## License

[GNU AGPL 3.0 or later](LICENSE), like Evisto. The source of the modules is in the [modules](https://github.com/rebisway/evisto/tree/main/modules) folder of its repository.
