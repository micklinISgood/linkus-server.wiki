Welcome to the linkus-server wiki!
after upgrade
```java
sudo ln -s /usr/local/bin/pip /usr/bin/pip
sudo yum install python27-psycopg2.x86_64 
```

### table schema
```java
create table linkusUser (
    fbid bigint,
    lat decimal(10,5),
    lng decimal(10,5),
    PRIMARY KEY (fbid),
    UNIQUE (lat,lng)
);
```
