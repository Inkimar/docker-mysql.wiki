# MySQL 8.0
- spatial support is built in.
- No plugin, it works out of the box

## MySQL 8 and EOL
- https://endoflife.software/applications/databases/mysql
- April 2026

# Information from foss4g, video
https://www.youtube.com/watch?v=6zJ0swD17ow

## creating table 't'


```
create table t(
 id integer AUTO_INCREMENT PRIMARY KEY,
 pt POINT SRID 4326 NOT NULL
);
```

## create an INDEX

```
CREATE INDEX pt_idx ON t(pt);
```


## describe table 't'

```
mysql> desc t;
+-------+-------+------+-----+---------+----------------+
| Field | Type  | Null | Key | Default | Extra          |
+-------+-------+------+-----+---------+----------------+
| id    | int   | NO   | PRI | NULL    | auto_increment |
| pt    | point | NO   |     | NULL    |                |
+-------+-------+------+-----+---------+----------------+
2 rows in set (0.00 sec)
```




# Spatial Reference Systems


# ESPG

## EPSG Dataset 9.3
- 4668 projected
- 483 geographic

## EPSG SRS
EPSG SRS:s are always lat-long
