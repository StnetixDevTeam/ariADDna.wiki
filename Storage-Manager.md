# Storage Manager

It is component for working with the system database. On client device system database it is H2. On the server it is PostgreSQL. In this database saving all persistence data (users, hashed passwords, limits, user setting, vufs metainfo and etc). Exchange with Storage Manager component use serializable DTO classes.

## Architecture overview

Storage Manager have next stack architecture:

[[img/storage_manager/Storage_Stack.png]]

On this image you can view next layers from area Storage Manager:
* Storage Interface Layer - contain data service and repository interfaces for each persistence entity type.
* Transformation Layer - contain utils for convert DTO to entity classes and  vice versa (use library MapStruck).
* Entity Layer - contain entity classes use Spring JPA annotation.

This architecture helping have clear business objects in other services without persistent API dependencies.
Also as DTO object is serializable, we can run some services on different servers use communication bus for transport objects.

## Sequences diagram

[[img/storage_manager/Save_User_in_system_DB.png]]

[[img/storage_manager/Find_User_by_username.png]]

## DTO class

DTO classes it is serializable POJO class with builder.

```java

```

## Entity class

Entity class is standard POJO class.

See simple example for UserEntity.class:

```java
package com.stnetix.arriadna.persistence.entity;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;

@Entity
public class UserEntity {

    @Id
    @GeneratedValue(strategy=GenerationType.AUTO)
    private long id;
    private String firstName;
    private String lastName;

    protected UserEntity() {}

    public UserEntity(String firstName, String lastName) {
        this.firstName = firstName;
        this.lastName = lastName;
    }

    @Override
    public String toString() {
        return String.format(
                "UserEntity[id=%d, firstName='%s', lastName='%s']",
                id, firstName, lastName);
    }

}
```

See simple example [Spring JPA](http://spring-projects.ru/guides/accessing-data-jpa/) (in this example Application implementing service functionality)

See MapStruct [documentation](http://mapstruct.org/documentation/dev/reference/html/) and [quick guide](http://www.baeldung.com/mapstruct)