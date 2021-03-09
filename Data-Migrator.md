Use the Data Migrator feature to copy and transform data from one SQL Server database to another. This uses my [SqlMigrator](https://github.com/adamfoneil/SqlServerUtil/wiki/Using-SqlMigrator) component to perform "deep copy" or data cloning operations that involve many steps and foreign key mapping. Data Migrator makes it possible to execute complex migrations, offering robust error handling, retry and resume capability, along with detailed diagnostics. Access the feature under the Tools menu:

![img](https://adamosoftware.blob.core.windows.net/images/1GHDQM8FHI.png)

The first thing you do is indicate the source and destination connections for your migration. The connections come from your saved list.

![img](https://adamosoftware.blob.core.windows.net/images/TAPHUV3RBX.png)

Next, you create one or more Steps. A Step contains the parts of an INSERT...SELECT statement that defines the rows you want to copy. When creating a step, you indicate what table in your destination database you're inserting into.

![img](https://adamosoftware.blob.core.windows.net/images/AKP06I2III.png)

For each Step, you indicate what source data you're selecting FROM along with the column mappings. You must specify the identity columns in the source data as well as the target table. This is what enables `SqlMigrator` to guarantee that it copies every row exactly once. Your FROM clause can be any valid SQL. Your column mappings may use alias prefixes. For expression columns, prefix the source column with an equal sign as in this example in the **IsActive** column. For mapped columns -- that is, foreign key columns that get a new value as part of the migration -- fill in the **Map From Step** column with the name of the table from a prior Step.

![img](https://adamosoftware.blob.core.windows.net/images/1DR45W0KS7.png)

Note that your Step FROM clauses may use parameters. In the example above, note that I'm using `@libraryId` as a parameter. You must declare parameters on the Parameters tab, as shown, and provide a value. This is intended for migrating multi-tenant systems where you need to migrate one tenant at a time.

![img](https://adamosoftware.blob.core.windows.net/images/HOCS6KC5AG.png)

Typically, you specify just the FROM and WHERE clause in your Steps, but sometimes you may need a CTE or two. This requires you to use a complete SELECT statement. To make this work in Data Migrator, you must use `SELECT {columns} FROM` somewhere in your statement. The `{columns}` token tells Data Migrator where to inject the Step's column names. You can then use any `WITH` block that your Step relies on.

![img](https://adamosoftware.blob.core.windows.net/images/2MUUPMCCT3.png)

In the course of a large migration, you will likely try and troubleshoot many SQL insert variations. You can safely test any Step using the **Test** button. This will attempt to copy 10 rows not tested previously within a transaction that is always rolled back. Any SQL errors will show up, and give you chance to alter your mappings or FROM source as needed. When you're ready to perform an actual copy, use the **Run** button. To access the underlying SELECT and INSERT statements used, click the respective "Source SQL" and "Insert SQL" links. You can then paste those into your query window of choice to inspect and run as you need to.

![img](https://adamosoftware.blob.core.windows.net/images/91SMA9ULC1.png)

Because migrations can take a long time, and errors may lead to frequent interruptions, you can stop a migration at any time. When you start it again, it will automatically skip previously migrated rows.

![img](https://adamosoftware.blob.core.windows.net/images/04O3BFY8E4.png)

Moreover, because you'll likely start and stop Steps many times in the course of a large migration, it can help to see the overall progress in terms of the total and remaining (unmapped) number of rows. Use the **Progress** area in the lower right.

![img](https://adamosoftware.blob.core.windows.net/images/DTW7OUYTZZ.png)

The Key Map table referred to above is what records every source row identity value along with its corresponding identity value in the target database. Normally, this table lives in the target database. The `SqlMigrator` creates and manages this table internally. However, for diagnostic capability from the source database, we have to copy the Key Map table to the source database periodically. So, if you've done several migration Steps or parts of Steps, click the **Import Key Map** link. Beware it can take a few seconds because it can have a lot of rows.

![img](https://adamosoftware.blob.core.windows.net/images/E6H1LSIXSO.png)