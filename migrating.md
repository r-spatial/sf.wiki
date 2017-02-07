| sp command       |  sf command |
|------------------|-------------|
| `disaggregate`   | `st_cast`   |
| `plot(x)`        | `plot(st_geometry(x))` |
| `coordinates(x)` | `do.call(rbind, st_geometry(x))` |
| `coordinates(x)=~x+y` | `st_as_sf(x, coords = c("x","y"))` |
| `over(x,y,returnList=TRUE)` | `st_intersects(x,y)` |
| `over(x,y)` | `sapply(st_intersects(x,y), function(z) if (length(z)==0) NA_integer_ else z[1])` |
| `spDists(x,y)` | `st_distance(x,y)` |
| `aggregate(x,by,mean,areaWeighted = TRUE)` | `st_interpolate_aw(x,by,mean)` |
| `merge(x,y)` | `merge(x,y)` |
| `CRS(projargs)` | `st_crs(proj4string)` |
| `proj4string(x)` | `st_crs(x)` |
| `proj4string(x) <- p4s` | `st_crs(x) <- p4s` or `st_set_crs(x, p4s)`|
| `spTransform(x, CRSobj)` | `st_transform(x, crs)` |
| `bbox(x)` | `st_bbox(x)` or `matrix(st_bbox(x), 2)` to get the same output as `bbox`|

| rgeos command    |  sf command |
|------------------|-------------|
| `gLength(x, byid = TRUE)` | `st_length(x)` |


| rgdal command    |  sf command |
|------------------|-------------|
| `readOGR(dsn, layer)` | `st_read(dsn, layer)` |