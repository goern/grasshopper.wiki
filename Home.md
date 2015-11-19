Welcome to the Grasshopper wiki!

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