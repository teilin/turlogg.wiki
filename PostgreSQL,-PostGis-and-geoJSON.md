## Entity Framework

> Take a look at [PostGIS and Entity Framework](https://web.archive.org/web/20120328014136/http://www.devart.com/blogs/dotconnect/?p=385/). The main library for connecting .NET to PostgreSQL is Npgsql, which can be used with (e.g.) [SharpMap](http://sharpmap.codeplex.com/), [NetTopologySuite](https://github.com/NetTopologySuite/NetTopologySuite), [GdalOgrInCsharp](http://trac.osgeo.org/gdal/wiki/GdalOgrInCsharp), etc., depending on what you are doing.``

> Regarding geometry data types, Npgsql uses System.Byte[] in C# to represent WKB (Well-Known Binary). This byte array type can be selected from PostGIS SQL functions [ST_AsBinary(geom)](http://postgis.net/docs/ST_AsBinary.html) or [ST_AsEWKB(geom)](http://postgis.net/docs/ST_AsEWKB.html). Unless you are programming your own custom renderer or data converter, you generally won't need to understand WKB at the byte level. But WKB is useful to pass geometries to other libraries that understand the type without loosing precision of coordinates. [http://gis.stackexchange.com: .NET Entity Framework with PostGIS?](http://gis.stackexchange.com/questions/17103/net-entity-framework-with-postgis)

NpgSQL Entity Framework, [Entity Framework Core](http://www.npgsql.org/doc/efcore.html).

## NpgSQL Type Mappings

[Type mappings](http://www.npgsql.org/doc/types.html)

## Documentation

* [ST_AsGeoJSON: Geometry Outputs]()http://postgis.net/docs/manual-dev/ST_AsGeoJSON.html