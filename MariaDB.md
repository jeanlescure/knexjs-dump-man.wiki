## Avoiding Foreign Key Constraint Error

Before running `knexdm --load` on a dump file, be sure of the following:

### 1. Your tables are empty (on the database you're loading the data into)

The easiest way to do this is by running the following command:

```
$ mysql -N -s -e 'show tables' DATABASE_NAME | while read table; do mysql -e "SET FOREIGN_KEY_CHECKS = 0; TRUNCATE TABLE $table; SET FOREIGN_KEY_CHECKS = 1;" DATABASE_NAME; done
```

_where `DATABASE_NAME`is the name of your database_

### 2. You have turned off `FOREIGN_KEY_CHECKS` globally

The data dumped by `knexdm` will include all foreign key references by default, so there's no real danger in turning off the check while you load the data.

To turn foreign key checks globally run the following command:

```
$ mysql -e "SET GLOBAL FOREIGN_KEY_CHECKS = 0;"
```

And be sure to run the following command to turn the foreign key checks back on, **after** you run `knexdm --load`:

```
$ mysql -e "SET GLOBAL FOREIGN_KEY_CHECKS = 1;"
```

If you adhere to the previously detailed steps you will avoid this error:

```
Error: ER_NO_REFERENCED_ROW_2: Cannot add or update a child row: a foreign key constraint fails
code: 'ER_NO_REFERENCED_ROW_2'
errno: 1452
sqlState: '23000'
```