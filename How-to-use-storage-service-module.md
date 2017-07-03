# Persist enity via storage service
Any module on server side can have entity which need to be stored. Module communication as DTO object. See more [here](https://github.com/StnetixDevTeam/ariADDna/wiki/Storage-Manager#sequences-diagram). To implement this idea you need to edit several modules:
* common-utils
* storage-service

## Creating DTO objects
Module common-utils has package **com.stnetix.ariaddna.commonutils.DTO**. This package contains data transfer objects.

## Creating Entity objects
In module storage-service in package **com.stnetix.ariaddna.persistence.entities** you need to create entity classes with JPA annotation

## Creating Repository
To persist entity in database used Spring Data CrudRepository interface. For one Entity you need to create one Repository in module storage-service in package **com.stnetix.ariaddna.persistence.repositories**.
Repository will be an interface which extends CrudRepository interface. 
For example KeyStorePasswordRepository:
```java
@Transactional
public interface KeyStorePasswordRepository extends CrudRepository<KeyStorePassword, Long> {
}
```
By default this interface has many methods, which need to persist, get or delete entity from database. 
If you need custom methods, write it with @Query annotation. For example CertificateRepository:
```java
@Transactional
public interface CertificateRepository extends CrudRepository<Certificate, Long> {

    @Query(value = "select c from Certificate c where c.isActive = true")
    List<Certificate> getActiveCertificates();

    @Query(value = "select c from Certificate c where c.isActive = false")
    List<Certificate> getDisableCertificates();

}
```
Implementation to this interfases Spring Boot generate, when @Bean creating.

## Creating Service
Bussines layout do not use repository directly. For this task you need to create <YourEntity>Service interface and class.

## Creating Transformers
Transformers interface needs to transform EntityDTO object to Entity. Implementation of this interface was create in runtime via mapstruct framework. Example of CertificateTransformer:
```java
@Mapper
public interface CertificateTransformer {
    CertificateDTO certificateEntityToDTO(Certificate certificate);
    Certificate certificateDTOToEntity(CertificateDTO certificateDTO);
}
```
See [more](http://www.baeldung.com/mapstruct).

## Adding bean definition
Last step is adding to AppConfiguretion.class in package com.stnetix.ariaddna.persistence.utils your <YourEntity>Service class and Repository. 
To tall Spring which entities create.
