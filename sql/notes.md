# Sql Notes

## Database

```sql
-- To create a database
-- CREATE DATABASE <DATABASE_NAME>
CREATE DATABASE record_company;

-- To use the database created (Queries will run on this database now)
-- USE <DATABASE_NAME>
USE record_company;

-- To Drop a database if you've created it accidentally. (We generally don't use this)
-- DROP DATABASE <DATABASE_NAME>
DROP DATABASE record_company;
```

## Table

```sql
-- Tables

Create Table
CREATE TABLE test_table (
 test_column1 INT
)

-- Edit Table to add new columns (So that even if there is data in the table already it doesn't delete that. And just add new column)
-- We can use the CREATE_TABLE with new column but that will delete the current data in that table
ALTER TABLE test_table
ADD test_column2 VARCHAR(255)

-- To Delete a table
DROP TABLE test_table
```

## More Examples

```sql
CREATE TABLE bands(
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,

  PRIMARY KEY (id)
);

CREATE TABLE albums(
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,
  release_year INT,

  band_id INT NOT NULL,

  PRIMARY KEY (id),
  FOREIGN KEY (band_id) REFERENCES bands(id)
);

INSERT INTO bands (name)
VALUES ('coldplay');

INSERT INTO bands (name)
VALUES ('imagine dragons'), ('eminem'), ('jayz');

SELECT * FROM bands;
SELECT * FROM bands LIMIT 2;

SELECT name FROM bands;

SELECT id AS 'ID', name AS 'BAND NAME'
FROM bands;

SELECT * FROM bands ORDER BY name;
SELECT * FROM bands ORDER BY name DESC;

INSERT INTO albums (name, release_year, band_id)
values ("Coldplay album 1", 1980, 1), ("Coldplay album 2", 1987, 1), ("eminem album", 2002, 3), ('jayz album', NULL, 4), ('jayz album', 2004, 2), ('Test album', 2004, 1);

SELECT * FROM albums;
SELECT DISTINCT name FROM albums;

UPDATE albums
SET release_year = 2010
WHERE id = 1;

SELECT * FROM albums;

SELECT * FROM albums
WHERE release_year > 2000;

SELECT * FROM albums
WHERE name LIKE '%in%';

SELECT * FROM albums
WHERE name LIKE '%in%' OR band_id = 2;

SELECT * FROM albums
WHERE release_year = 1987 AND band_id = 1;

SELECT * FROM albums
WHERE release_year BETWEEN 2000 AND 2026;

SELECT * FROM albums
WHERE release_year IS NULL;

SELECT * FROM albums
WHERE release_year IS NULL;

DELETE FROM albums
WHERE id = 6;

SELECT * FROM albums;
```

## Advance Examples (Joins, Aggregate functions etc)

```sql
CREATE TABLE bands(
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,

  PRIMARY KEY (id)
);

CREATE TABLE albums(
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,
  release_year INT,

  band_id INT NOT NULL,

  PRIMARY KEY (id),
  FOREIGN KEY (band_id) REFERENCES bands(id)
);

INSERT INTO bands (name)
VALUES ('coldplay');

INSERT INTO bands (name)
VALUES ('imagine dragons'), ('eminem'), ('jayz'), ("Dr Dre");


INSERT INTO albums (name, release_year, band_id)
values ("Coldplay album 1", 1980, 1), ("Coldplay album 2", 1987, 1), ("eminem album", 2002, 3), ('jayz album', NULL, 4), ('jayz album', 2004, 2), ('Test album', 2004, 1);

UPDATE albums
SET release_year = 2010
WHERE id = 1;

DELETE FROM albums
WHERE id = 6;

-- ********************** Joins ********************** --

-- Inner Join / Join --

-- Inner Join / Join are both the same. And it gives us the results where both the table has the info present means bands has the id and albums has the band_id --
-- Means the relation exists on both the left (Table we write first in select) and right (Table we write second after JOIN) Only those entries will be returned --

SELECT * from bands
INNER JOIN albums ON bands.id = albums.band_id;

SELECT * from bands
JOIN albums ON bands.id = albums.band_id;


-- Left Join --

-- Left Join gives us the results for all the data from the left table (table we right first in select statement bands in this case) and from the right table(table we right second in the join after the JOIN keyword) only those where the relation id exists. --

SELECT * from bands
LEFT JOIN albums ON bands.id = albums.band_id;


-- Right Join --

-- Right Join is opposite of the left join. It gives us the results for all the data from the right table (table we right second in join statement bands in this case) and from the left table(table we right second in the select stament) only those where the relation id exists. --

SELECT * from albums
RIGHT JOIN bands ON albums.band_id = bands.id;


-- ****************** Aggregate function and Group By ****************** --

-- There are different Aggregate function available which helps us to Aggregate the results. --
-- For eg. Like AVG (To get the average) or SUM (To get the sum of the data) or COUNT (To get the count of the data) --
-- SELECT AVG(release_year) FROM albums;

SELECT SUM(release_year) FROM albums;

-- ****************** Aggregate Functions with Group By ****************** --

SELECT band_id, COUNT(band_id) from albums
GROUP BY band_id;

-- Aggregate functions with joins --

SELECT b.name AS band_name, COUNT(a.id) AS albums_count
from bands AS b
LEFT JOIN albums AS a ON a.band_id = b.id
GROUP BY b.id;

-- Aggregate functions with joins with having for filter on group by result --
-- HAVING works same as WHERE but it runs after 'GROUP BY' so we can query after the 'GROUP BY' is done and on it's result --
-- Where's the 'WHERE' works before the GROUP BY has done --
SELECT b.name AS band_name, COUNT(a.id) AS albums_count
from bands AS b
LEFT JOIN albums AS a ON a.band_id = b.id
GROUP BY b.id;
HAVING albums_count > 0;
```


