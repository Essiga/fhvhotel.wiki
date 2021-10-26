All configurations are made in the ***application.properties*** file in the resouce folder. Spring Boot will configure the Data Source, Transaction and the Entity manager. In three files the configuartion must be made:


* Testing for testing purposes (e.g. using a H2 in-memory DB) which goes into application.properties in the ```src/test/resources ``` folder.
* Dev for production purposes (connecting to the production DB), which places the application.properties into the ```src/main/resources``` folder.
* Production for development purposes (connecting to the local / H2 in-memory DB), which places the application.properties into the ```src/main/resources``` folder.




## 1. Datasource
```
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.url=jdbc:h2:mem:SCHEMANAME'
spring.datasource.username=root
spring.datasource.password=root 
```

```
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```




## 2. Hibernate
```
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect
spring.jpa.properties.hibernate.show_sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.hbm2ddl.auto=create-drop
```




## 3. Entity Mapping
Now it is needed to map all Enties from our different classes to our database.
All configurations should be written in the following file:

```
spring.jpa.mapping-resources=Note.hbm.xml,NoteItem.hbm.xml
```
The file should be placed in the ressources folder of our project.

```
spring.jpa.properties.hibernate.hbm2ddl.auto=create-drop
```
By using this line, Spring will create our schema based on our Mapping file.




## 4. Load DB SQL Script
When you like to use a SQL Script to create the database schema, simple adjustments are needed:

```
spring.datasource.driver-class-name=org.h2.Driver 
spring.datasource.url=jdbc:h2:mem:  
spring.jpa.properties.hibernate.default_schema=SCHEMANAME 
spring.datasource.username=root
spring.datasource.password=root 
```

```
spring.h2.console.enabled=true 
spring.h2.console.path=/h2-console
```

```
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect 
spring.jpa.properties.hibernate.show_sql=true
spring.jpa.properties.hibernate.format_sql=true 
spring.jpa.properties.hibernate.hbm2ddl.auto=create-drop
```

### 4.1 Create a DB Script | DB Data
Now a SQL Script should be created, named schema.sql and placed in the resources folder.
At the beginning of this project we will write dummy data into the database. Therefore we will now create a data script.


For production use you do not want any create-drop behaviour,
therefore you need to disable it by setting spring.jpa.properties.hibernate.hbm2ddl.auto to none.




## 5. Mapping Configurations
We will use XML based mapping files and save them as ```*.hdm.xml``` files. By the configuration of Hibernate in the ```application.properties``` files we tell Hibernate which mappings should be laoded by stetting hte spring.jpa.mappringressources with a comma sperate list of all Entites.

Below you can see the current status of our mapping files:

```XML
<?xml version="1.0" encoding="UTF-8">
<!DOCTYPE hibernate-mapping PUBLIC "-//Hibernate/HIbernate Mapping DTD 3.0//EN" "http://hibernate.sourceforge.net/hibenrate-mapping-3.0.dtd">

<hibernate-mapping package="at.fhv.tku8427.hibernate">   @sequenceGenerator(name="bookingId" sequenceName="bookingId_seq", allocation size=1)


    <class name="customer" table="tCustomer">
        <id name="id" type="integer">
            <column name="id" />
            <generator class="sequence"></generator>
        </id>

        <property name="firstName" column="firstName" type="java.lang.String" />
        <property name="lastName" column="lastName" type="java.lang.String" />
        <property name="birthdate" column="birthdate" type="date" />
        <property name="street" column="street" type="java.lang.String" />
        <property name="zipcode" column="zipcode" type="integer" />
        <property name="city" column="city" type="java.lang.String" />
        <property name="country" column="country" type="java.lang.String" />


        <one-to-many name="customerBooking" class="booking"/>
    </class>

    <class name="booking" table="tBooking">
        <id name="id" type="integer">
            <column name="id" />
            <generator class="sequence"></generator>
        </id>

        <property name="fromDate" column="firstName" type="date" />
        <property name="toDate" column="firstName" type="date" />
        <property name="bookedCategory" column="firstName" type="java.lang.String" />
        <property name="status" column="firstName" type="java.lang.String" />
    </class>

</hibernate-mapping>
```





## 6. Injecting the EntityManager
After having defined the three Hibernate configuration files, we can now let Spring inject the EntityManager into our Repository implementations.
Important:
```@Component```: This annotation is needed for instancing and to be injected into other components.
```@PersistenceContext```: This annotation is needed for injection with  with thread-awareness. It allows multiple threads by the repository (e.g. parallel incoming requests, eventual consistency processing).

Below you can see the current status of our EntityManager:




## 7. Connection Pool
For better performance we will use a connection pool. Such a pool kepps a number of open connections to the Database.
Therefore is not needed to drate a new connection for each request, which could be cost intensive.

We will keep our pool simple and use the integrated Hikari connection pool. In case of timeouts the following configuration should be adjust:
```
spring.datasource.hikari.connectionTimeout=30000 
spring.datasource.hikari.idleTimeout=600000 
spring.datasource.hikari.maxLifetime=1800000
```




## 8. Caching
At the beginning we wont use caching.