Use the Data Migrator feature to copy and transform data from one SQL Server database to another. This uses my [SqlMigrator](https://github.com/adamfoneil/SqlServerUtil/wiki/Using-SqlMigrator) component to perform "deep copy" or data cloning operations that involve many steps and foreign key mapping. Access the feature under the Tools menu:

![img](https://adamosoftware.blob.core.windows.net/images/1GHDQM8FHI.png)

The first thing you do is indicate the source and destination connections for your migration. The connections come from your saved list.

![img](https://adamosoftware.blob.core.windows.net/images/TAPHUV3RBX.png)

Next, you create one or more Steps. A Step contains the parts of an INSERT...SELECT statement that defines the rows you want to copy. When creating a step, you indicate what table in your destination database you're inserting into.

![img](https://adamosoftware.blob.core.windows.net/images/AKP06I2III.png)

Next, you indicate what source data you're selecting FROM along with the column mappings. You must specify the identity columns in the source data as well as the target table. This is what enables `SqlMigrator` to guarantee that it copies every row exactly once. Your FROM clause can be any valid SQL. Your column mappings may use alias prefixes. For expression columns, prefix the source column with an equal sign as in this example in the **IsActive** column. For mapped columns, use a value from 

![img](https://adamosoftware.blob.core.windows.net/images/1DR45W0KS7.png)