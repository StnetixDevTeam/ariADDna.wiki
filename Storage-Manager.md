# Storage Manager

It is component for working with the system database. On client device system database it is H2. On the server it is PostgreSQL. In this database saving all persistence data (users, hashed passwords, limits, user setting, vufs metainfo and etc). Exchange with Storage Manager component use serializable DTO classes.

## Architecture overview

Storage Manager have next stack architecture:

[[img/storage_manager/Storage_Stack.png]]

On this image you can view next layers from area Storage Manager:
* Storage Interface Layer - contain data service and repository interfaces for each persistence entity type.
* Transformation Layer - contain utils for convert DTO to entity classes and  vice versa.
* Entity Layer - contain entity classes use Spring JPA annotation.

This architecture helping have clear business objects in other services without persistent API dependencies.
Also as DTO object is serializable, we can run some services on different servers use communication bus for transport objects.

## Sequences diagram

[[images/storage_manager/Save_User_in_system_DB.png]]

[[images/storage_manager/Find_User_by_username.png]]