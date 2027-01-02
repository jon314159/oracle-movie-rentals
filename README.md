# Can the same movie copy go out twice?

My NJIT team built a six-table Oracle database for a movie rental store. Our read-only SQL view joins movies, copies and rental history to show which copies are still out. Of the four sample rentals, only copy 94 of *The Shawshank Redemption* had no return date.

The original project passed [43 checks](Movie_Rental_Validation_Results.json). A separate test in the validation script tried to check out copy 94 again the next day. Oracle accepted the second rental, and the view listed the same copy twice.

[Walk through the test](https://jonathancapalbo.me/sql-movie-rental.html#validation) · [See the six-table schema](movie-rental-schema.svg) · [Read the fix](Movie_Rental_Improvements.sql)

## Why the original key allowed it

The [rental history table](Movie_Rental_Database.sql) uses the copy ID and checkout date as its primary key. That lets the store rent the same copy again on another date. It also lets staff record a second checkout before the first customer returns it.

## How I revised the rental rules

After the team project, I used AI assistance to write a [separate SQL revision](https://jonathancapalbo.me/sql-movie-rental.html#revision) and a follow-up audit. The revision leaves the original script intact and adds two rules.

| Business rule | How Oracle enforces it |
| --- | --- |
| Each copy can have only one open rental. | A conditional unique index includes the copy ID while the return date is null. A return frees the copy for another checkout. |
| A return can’t precede checkout. | A check constraint allows an empty return date or one at or after checkout. |

The [recorded Oracle run](Movie_Rental_Improvements_Validation_Output.txt) passed all 20 revision checks. Oracle blocked a second open rental and allowed a new checkout after a return. The [results file](Movie_Rental_Improvements_Validation_Results.json) includes source hashes and the Oracle version. The tests used one session at a time and did not measure performance.

## What the rules still allow

Suppose a clerk records a rental for October 13 to 14 while copy 94 is still out from October 12. Only one rental has a blank return date, so both rules pass. The dates still put the same copy in two places at once.

The [read-only audit](Movie_Rental_Overlap_Audit.sql) compares each rental with later checkouts for the same copy. It flags overlaps even between two completed rentals and allows a return at the exact time of the next checkout.

## Run the checks

Run `python -m unittest -v test_rental_overlap` from this folder for the [six overlap tests](test_rental_overlap.py). They run the query against an in-memory SQLite database using Python’s standard library. They cover open rentals, nested dates and exact handoffs. The Oracle scripts below check the schema and its constraints.

Use SQL*Plus in a fresh, disposable Oracle schema with room for the sample data and permission to create tables, indexes, views, synonyms and sequences. The original script commits its sample rows. The validation scripts roll back their row changes, but sequences advance and schema changes persist.

From this folder, run the original project first. The public copy uses fictional customer details and illustrative casting examples.

```sql
ALTER SESSION SET NLS_DATE_LANGUAGE = 'ENGLISH';
@Movie_Rental_Database.sql
@Movie_Rental_Validation.sql
```

The final tests demonstrate a duplicate checkout and a return dated before checkout. Run them before installing the new rules. Then apply the revision once and run its checks.

```sql
@Movie_Rental_Improvements.sql
@Movie_Rental_Improvements_Validation.sql
@Movie_Rental_Overlap_Audit.sql
```

The audit should return no rows for the four original rentals. The original validation script rolls back the extra checkout for copy 94.
