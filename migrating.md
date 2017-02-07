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
| `gArea` | `st_area` |
| `gBinarySTRtreeQuery` | |
| `gBoundary` | `st_boundary` |
| `gBuffer` | `st_buffer` |
| `gCentroid` | `st_centroid` |
| `gContains` | `st_contains` |
| `gContainsProperly` | `st_contains_properly` |
| `gConvexHull` | `st_convex_hull` |
| `gCoveredBy` | `st_covered_by` |
| `gCovers` | `st_covers` |
| `gCrosses` | `st_crosses` |
| `gDelaunayTriangulation` | `st_triangulate` |
| `gDifference` | `st_difference` |
| `gDisjoint` | `st_disjoint` |
| `gDistance` | `st_distance` |
| `gEnvelope` | |
| `gEquals` | `st_equals` |
| `gEqualsExact` | `st_equals_exact` |
| `getScale` | `st_precision`, `st_set_precision` |
| `gInterpolate` | see `st_line_sample` |
| `gIntersection` | `st_intersection` |
| `gIntersects` | `st_intersects` |
| `gIsEmpty` | |
| `gIsRing` | |
| `gIsSimple` | `st_is_simple` |
| `gIsValid` | `st_is_valid` |
| `gLength` | `st_length` |
| `gLineMerge` | `st_linemerge` |
| `gNearestPoints` | |
| `gNode` | |
| `gOverlaps` | `st_overlaps` |
| `gPointOnSurface` | |
| `gPolygonize` | `st_polygonize` |
| `gProject` | |
| `gRelate` | `st_relate` |
| `gSimplify` | `st_simplify` |
| `gSymdifference` | `st_sym_difference` |
| `gTouches` | `st_touches` |
| `gUnarySTRtreeQuery` | |
| `gUnaryUnion` | `st_union` |
| `gUnion` | `st_union` |
| `gWithin` | `st_within` |
| `gWithinDistance` | `st_within` |
| `readWKT` | `st_as_sf` |
| `setScale` | `st_precision`, `st_set_precision` |
| `version_GEOS` | `sf::sf_extSoftVersion()["GEOS"]` |
| `version_GEOS0` | |
| `writeWKT` | `st_as_text` |


| rgdal command    |  sf command |
|------------------|-------------|
| `checkCRSArgs` | `st_crs` | 
| `CRSargs` | `st_crs` | 
| `get_OVERRIDE_PROJ_DATUM_WITH_TOWGS84` |  |
| `getPROJ4libPath` |  | 
| `getPROJ4VersionInfo` |  | 
| `llgridlines` | `st_graticule` | 
| `make_EPSG` |  |   
| `ogrDrivers` | `st_drivers` |            
| `ogrFIDs` |  |                           
| `ogrInfo` | `print` |                    
| `ogrListLayers` | `st_layers` |
| `OGRSpatialRef` | `st_crs` |
| `project` | `st_transform` |
| `projInfo` |  |
| `projNAD` |  |     
| `rawTransform` |  |   
| `readOGR` | `st_read` |
| `RGB2PCT` |  | 
| `setCPLConfigOption` | see argument `options` of `st_read` |
| `set_OVERRIDE_PROJ_DATUM_WITH_TOWGS84` |  |
| `showEPSG` |  | 
| `showP4` |  |    
| `showWKT` | `st_as_text(crs)` |
| `writeOGR` | `st_write` |
