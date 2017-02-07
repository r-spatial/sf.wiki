| sp command       |  sf command |
|------------------|-------------|
| `disaggregate`   | `st_cast`   |
| `plot(x)`        | `plot(st_geometry(x))` |
| `coordinates(x)=~x+y` | `st_as_sf(x, coords = c("x","y"))` |