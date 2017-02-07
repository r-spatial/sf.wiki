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
| `CRS(projargs)` | `st_crs(x)` |
| `spTransform(x, CRSobj)` | `st_transform(x, crs)` |
| `as(x, "Spatial")` | `st_as_sf(x)` |
| `bbox(x)` | `st_bbox(x)` |
| `rgeos::gLength(x, byid = TRUE)` | `st_length(x)` |