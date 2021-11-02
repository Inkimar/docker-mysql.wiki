# MySQL 8.0
- spatial support is built in.
- No plugin, it works out of the box

## MySQL 8 and EOL
- https://endoflife.software/applications/databases/mysql
- April 2026

# Information from foss4g, video
https://www.youtube.com/watch?v=6zJ0swD17ow

## 'TABLE t' -> creating table 't'
- Here, locked to '4326' so that nobody can insert other coordinates by mistake.

```
create table t(
 id integer AUTO_INCREMENT PRIMARY KEY,
 pt POINT SRID 4326 NOT NULL
);
```

### create an INDEX

```
CREATE INDEX pt_idx ON t(pt);
```


###  describe table 't'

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

### INSERT into pt (POINT -> 4326)
- inserting 'latitude longitude' - in that order.

1. works

```
INSERT INTO t  (pt) VALUES (ST_GeomFromText('POINT(44.4355 26.1025)',4326));
```

2. insert, using variable @g1

```
SET @g1 = 'POINT(44.4355 26.1025)'; 
INSERT INTO t (pt) VALUES (ST_GeomFromText(@g1,4326));
```

3. or being explicit (lat-long is the default order)
```
 INSERT INTO t (pt) VALUES (ST_GeomFromText(@g1,4326,'axis-order=lat-long'));
```

### select pt from table 't'
```
SELECT ST_AsText(pt) FROM t;
```

### select , being explicit

1. The default order = 'axis-order=lat-long' 
```
mysql> select id, st_astext(pt,'axis-order=lat-long') from t;
+----+-------------------------------------+
| id | st_astext(pt,'axis-order=lat-long') |
+----+-------------------------------------+
|  1 | POINT(44.4355 26.1025)              |
|  2 | POINT(44.4355 26.1025)              |
|  3 | POINT(44.4355 26.1025)              |
+----+-------------------------------------+
3 rows in set (0.00 sec)

```

2.  Changing the order to => 'axis-order=long-lat'

```
mysql> select id, st_astext(pt,'axis-order=long-lat') from t;
+----+-------------------------------------+
| id | st_astext(pt,'axis-order=long-lat') |
+----+-------------------------------------+
|  1 | POINT(26.1025 44.4355)              |
|  2 | POINT(26.1025 44.4355)              |
|  3 | POINT(26.1025 44.4355)              |
+----+-------------------------------------+
3 rows in set (0.00 sec)
```

## select into variable

1. bukarest : select st_astext(pt,'axis-order=lat-long') into @g1 from t where id=1; 
2. stockholm : select st_astext(pt,'axis-order=lat-long') into @g4 from t where id=4; 

```
mysql> select @g1;
+------------------------+
| @g1                    |
+------------------------+
| POINT(44.4355 26.1025) |
+------------------------+
1 row in set (0.00 sec)
```

Stockholm
```
mysql> select @g4;
+------------------------+
| @g4                    |
+------------------------+
| POINT(59.3454 18.0699) |
+------------------------+
1 row in set (0.00 sec)




3. look at the variable
```
mysql> select @g1;
+------------+
| @g1        |
+------------+
| POINT(1 1) |
+------------+
1 row in set (0.01 sec)

```



# MySQL and GeoJSON
- if you are using leaflet or openlayers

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


# EPSG
- https://www.spatialreference.org/ref/epsg/

## EPSG Dataset 9.3
- 4668 projected
- 483 geographic

## EPSG SRS
EPSG SRS:s are always lat-long


# Explanations

1. SRID -> Spatial Reference system IDentifier 
2. WKT ->  "Well-known Text"  representation of geometry
3. WKB -> "Well-Known Binary"  is a corresponding, machine-readable binary representation.
