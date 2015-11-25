# Welcome to the Grasshopper wiki!

The first thing to figure out, is if we could generate a [Nulecule](http://www.projectatomic.io/nulecule/spec/0.0.2/index.html) file from a very well/[rich annotated Dockerfile](https://github.com/goern/postgresql/blob/feature/enhanced-labels/9.4/Dockerfile.rhel7).
Yes we can! By using `grasshopper nulecule guess`:

```
$ ./grasshopper --experimental nulecule guess \
                test-fixtures/Dockerfile-postgresql.rhel7 
Logging to grasshopper.log
---
specversion: 0.0.2
id: PostgreSQL_9.4
metadata:
  name: "PostgreSQL 9.4"
  appversion: "9.4-1"
  description: "PostgreSQL is an advanced Object-Relational database management system"
requirements:
  - persistentVolume:
    name: "var-lib-psql-data"
    accessMode: "ReadWrite"
    size: 1

```
A more elaborated walk thru is available at http://b4mad.net/datenbrei/archives/2015/11/25/making-nuleculization-of-applications-faster/

## The Index

Working with Nulecules means reusing existing Nulecule (as much as possible). The get an idea of what exists out there today, we have created the [Nulecule Library](https://github.com/projectatomic/nulecule-library). It is a starting point to find Nulecule to base your work on.

To search the Nulecule Library, you can use `grasshopper --experimental nulecule index list` to list all available Nuleculized Applications within the library.