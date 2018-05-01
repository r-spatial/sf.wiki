# SF Installation on Centos7
## Dependency list

1. gdal >= 2.1 # for data structure
2. geos >= 3.5 # for data manipulation
3. pro4j # for projection
4. udunits # for units
5. postgresql[optional]
6. lwgeom[optional] # for geohash

Centos7 default repo gives you gdal1.1, geos 2.x. However, sf::st_voronoi need geos >=3.5 and sf need gdal >= 2.1.

### gdal installation

go to http://trac.osgeo.org/gdal/wiki/DownloadSource to fetch latest gdal version.

```{bash}
wget http://download.osgeo.org/gdal/2.2.4/gdal-2.2.4.zip
```
unzip and compile to install

```{bash}
unzip gdal-2.2.4.zip
cd gdal-2.2.4
./configure
make
make install
```

checkout you replaced the default gdal:

```
echo "/usr/local/lib" > /etc/ld.so.conf.d/libgdal-x86_64.conf
sudo ldconfig # relink to new gdal # need to relogin R
```
### geos installation

install geos-devel for lwgeom

```
sudo yum install -y geos-devel
```

go to https://trac.osgeo.org/geos to get latest geos version.

```
wget http://download.osgeo.org/geos/geos-3.6.2.tar.bz2
```

unzip 

```
tar -xjf geos-3.6.2.tar.bz2
```
and do the rest things like previous gdal process.

### udunits2

install system dependency

```{bash}
sudo yum install  udunits2-devel
```

```{r}
install.packages("udunits2",configure.args='--with-udunits2-include=/usr/include/udunits2/')
```

### postgresql

install postgresql-devel

```
sudo yum install postgresql-devel
```

install RPostgreSQL

```
install.packages("RPostgreSQL",dependencies=TRUE)
```

### lwgeom

```{bash}
sudo yum install -y liblwgeom
```

```{r}
install.packages("lwgeom")
```



### References

* http://blog.csdn.net/sam92/article/details/50779666
* https://stackoverflow.com/questions/32806621/error-while-loading-shared-libraries-libgdal-so-1-in-archlinux
* https://stackoverflow.com/questions/46181614/install-r-sf-package-on-centos-gdal-shared-libary-error