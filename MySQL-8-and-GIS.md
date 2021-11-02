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
- https://blog.fortrabbit.com/geographic-features-spatial-data-mysql-8

```
Coordinate reference systems

A geometric object consists of points in space. 
To anchor a geographic feature within the real world, the corresponding geometric object needs to be linked to a known coordinate reference system. Such a system is also commonly called a "spatial reference system". 
Only when the coordinate reference systems for two geometric objects are known can we reason about the spatial relations between the two objects.

SRID 	Description 	Unit
4326 	GPS satellite navigation system; also used for NATO military geodetic surveying. 	degrees
3857 	Web mapping and visualization applications: Google Maps, Open Street Maps, etc. 	meters
```


# ESPG

## EPSG Dataset 9.3
- 4668 projected
- 483 geographic

## EPSG SRS
EPSG SRS:s are always lat-long


# Explanations

1. SRID -> Spatial Reference system IDentifier 
2. WKT ->  "Well-known Text"  representation of geometry
3. WKB -> "Well-Known Binary"  is a corresponding, machine-readable binary representation.
