Dooly uses a SQLite database. To tell Dooly what database to use, create a `.env` file at the root of the directory with the following fields:

```
DATABASE_URL="db.sqlite"
```

Next, run `diesel setup`.

## Creating Migrations
To generate a new migration for the database, run:
```
diesel migration generate <migration_name>
```

Then, in the `up.sql` file, make whatever changes to your schema. In `down.sql`, ensure that you provide sufficient code to _undo_ anything you're modifying in `up.sql`. Then, to apply the migration, run:
```bash
diesel migration run
```

## Manual Schema Updating
If your schema does not automatically generate, run:
```
diesel print-schema > src/schema.rs
```