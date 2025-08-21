# jbc_putz


Some backup file and notes taken in the process of cleaning the jbc project (Jardin Botanique de Champex) in which several issues were found in the data.

`data/jbc` contains the csv obtained from Qfieldcloud, via the qfieldcloud fetcher from project `a457f864-5c09-48bc-b4ca-dccc9bc93e0f` on 2025-08-21.

## QGIS

We have observed several types of issues.

### Duplicated entries (only digital)

First we have entries for which the `sample_id` column is not following the expected, regex controlled, format `dbgi_[0-9]{6}`. Apparently, these entries are duplicate generated when pushing data from different Qfield devices, at the same time, to the same project. The `sample_id` column is used as a unique identifier for each entry in the database, so these duplicates are problematic.

To filter for these we have extracted the dbgi_ids from the name of the pictures and saved it in th `extracted_id` column. We can then filter for entries where `sample_id` does not match the regex `dbgi_[0-9]{6}` and where `extracted_id` is not null.

For this we can create a new Virtual Layer in QGIS with the following SQL query:

```sql
SELECT j.*
FROM jbc AS j
WHERE
  -- one is NULL and the other isn't
  (extracted_id IS NULL AND sample_id IS NOT NULL)
  OR (extracted_id IS NOT NULL AND sample_id IS NULL)
  -- both present but different after trimming spaces
  OR (extracted_id IS NOT NULL AND sample_id IS NOT NULL
      AND TRIM(extracted_id) <> TRIM(sample_id));
```

This query returned 483 entries to be dropped.
Results are saved in [`data/jbc/jbc_id_mismatch.csv`](data/jbc/jbc_id_mismatch.csv).


### Duplicated entries corresponding to tubes being labelled with the same code.

When exploring the duplicates we observed that several entries corresponded to tubes being labelled with the same QR code. Likely two pages of labels have been printed.

In such a case we do not only want to remove the duplicaets in the QGis attribute table but we will also need to deprecate the falcon tubes containing the same code as it is no longer possible to distinguish them.

Here the query is a bit more complex as we need to group by the `extracted_id` and check that there are multiple entries for the same `extracted_id` with different `taxon_name` or `name_proposition`. We can do this with the following SQL query:


```sql
WITH jnorm AS (
  SELECT
    j.*,
    COALESCE(
      NULLIF(TRIM(taxon_name), ''),
      NULLIF(TRIM(name_proposition), '')
    ) AS eff_name
  FROM jbc AS j
)
SELECT j.*
FROM jnorm AS j
JOIN (
  SELECT extracted_id
  FROM jnorm
  WHERE eff_name IS NOT NULL
  GROUP BY extracted_id
  HAVING COUNT(DISTINCT eff_name) > 1
) AS bad
ON j.extracted_id = bad.extracted_id;
```

This query returned 53 entries to be dropped.
Results are saved in [`data/jbc/jbc_conflicts.csv`](data/jbc/jbc_conflicts.csv).

