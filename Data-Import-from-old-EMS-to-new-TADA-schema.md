**First attempt at migration (Importing the whole DB):**

1. Get the dump.
2. Create a local db with that dump.
3. Rename the schools_relation and schools_institution tables to ems_table_name
4. Point your tada app to this populated db.
5. Run python manage.py migrate
6. The run the sql commands in the transform.sql file.

In this approach, old and new tables will co-exist in the same DB. Subha/Haris tried this and stalled at Step 3. schools_relation table has partitions and renaming table doesn't rename all partitions. So data migration has a chance of failing. Vinayak suggested that we just take the new table dump of CSV files (as he provides them) and then import.

Second attempt at migration (Importing individual tables via CSV): Jun 18, 2015.

**Meeting on Jun 18, 2015 @ 5 PM.**
**Attendees: Subha, Vinayak, Haris**

​- Some of the columns have data type mismatches (Int fields have char values. Eg. boundary_category_id). Why? Vinayak to explore EMS DB and get back. Subha worked around this temporarily by deleting these aberrant rows in the CSV file.

- We need the col sequencing of the tables as exported in CSV from EMS. There's a mismatch between the new DB and old EMS schema. Vinayak said he'd modify the models.py of TADA so it matches what's presently on EMS. ETA for this is Monday, Jun 22. If not possible, he will document the order of cols for tables so it is easier for Subha/Haris to do the import.

-​ Column sequencing issue can be resolved by specifying order of columns in the \copy command to correspond to exact order in CSV file. Subha confirmed this works.

- Data import still didn't work because of Foreign key constraint issues. Tables have to be imported in the correct order to avoid this. Subha/Haris to tackle this by looking at the EMS schema and Vinayak to help with it if going gets tough.

- Earlier, we tried to import the whole DB dump with a set of steps and that didn't work either. Subha will document these steps in Wiki so we have a record of what all we tried.

​- Team to document data import issues in Wiki as a primer for eventual production run. ​