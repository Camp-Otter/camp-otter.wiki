The Camp Otter Project is building off of the experience from a number of prior prototype development efforts. The packages listed here are the starting point to guide early development. As the project requirements mature, the technology stack may evolve.

### Project Packages

* [Django](https://www.djangoproject.com/) - python web framework
  * [GeoDjango](https://docs.djangoproject.com/en/2.0/ref/contrib/gis/) - the built-in geospatial database interface for mapping applications
* [django-leaflet](https://github.com/makinacorpus/django-leaflet) - a djgango integration of the [leaflet](https://leafletjs.com/) javascript mapping library

#### Planned or removed packages


* [django-allauth](https://github.com/pennersr/django-allauth) - authentication system with social integration
* [django-guardian](https://github.com/django-guardian/django-guardian) - object-level permissions system
* ~~[cookiecutter-django](https://github.com/pydanny/cookiecutter-django) - project template~~ (used for guidance)
* ~~[geopy](https://github.com/geopy/geopy) - geocoder~~ (using the postgis tiger geocoder now)

### Deployment

* [Docker Compose](https://docs.docker.com/compose/) - containerized deployment

### Databases

Camp Otter uses a [PostGIS](https://postgis.net) database server.  The primary database contains all the application data, and the tiger database stores [PostGIS Tiger geospatial data](https://postgis.net/docs/manual-2.4/Extras.html#Tiger_Geocoder) for geocoding, address lookup, and address processing.  [Here's a description](http://opendesignarch.blogspot.com/2015/09/installing-tiger-geocoder-on-postgis-21.html) of how to set up the tiger database manually.

A docker container image is available to set up the required databases.  The usage is:

```shell
docker run --name django-postgis -e POSTGRES_PASSWORD=<asecurepassword> -p:8080:5432 -d paulopperman/docker-postgis-tiger
docker exec -it django-postgis ./init-db.sh
```