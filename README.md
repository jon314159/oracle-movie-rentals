# Can the same movie copy go out twice?

My Oracle SQL course project passed [43 checks](Movie_Rental_Validation_Results.json). Then I tried renting copy 94 again while it was still out. The database accepted the second checkout, and my view listed the same copy twice.

[Walk through the test](https://jonathancapalbo.me/sql-movie-rental.html#validation) · [See the six-table schema](movie-rental-schema.svg) · [Read the fix](Movie_Rental_Improvements.sql)

## Why the original key allowed it

The [rental history table](Movie_Rental_Database.sql) uses the copy ID and checkout date as its primary key. That lets the store rent the same copy again on another date. It also lets staff record a second checkout before the first customer returns it.

I used AI assistance to write a separate revision and a follow-up audit. The revision adds two rules.

| Business rule | How Oracle enforces it |
| --- | --- |
| Each copy can have only one open rental. | A unique index includes the copy ID while the return date is null. A return frees the copy for another checkout. |
| A return can’t precede checkout. | A check constraint allows an empty return date or one at or after checkout. |

Two completed rentals can still overlap. The [read-only audit](Movie_Rental_Overlap_Audit.sql) compares each rental with later checkouts for the same copy. A return at the exact time of the next checkout is valid.

## Run the checks

Use SQL*Plus in a fresh, disposable Oracle schema with room for the sample data and permission to create tables, indexes, views, synonyms and sequences. The original script commits its sample rows. The validation scripts roll back their row changes, but sequences advance and schema changes persist.

From this folder, run the original project first. The public copy uses fictional customer details and illustrative casting examples.

```sql
ALTER SESSION SET NLS_DATE_LANGUAGE = 'ENGLISH';
@Movie_Rental_Database.sql
@Movie_Rental_Validation.sql
```

The last probes demonstrate the duplicate checkout and an early return. Run them before installing the new rules. Then apply the revision once and run its checks.

```sql
@Movie_Rental_Improvements.sql
@Movie_Rental_Improvements_Validation.sql
@Movie_Rental_Overlap_Audit.sql
```

The [recorded Oracle run](Movie_Rental_Improvements_Validation_Output.txt) passed all 20 revision checks, including blocking a second checkout and allowing a new rental after a return. The [results file](Movie_Rental_Improvements_Validation_Results.json) includes source hashes and the Oracle version. I tested one session at a time and didn’t measure performance.
