All configurations are made in the ***application.properties*** file in the resouce folder. Spring Boot will configure the Data Source, Transaction and the Entity manager.

## 1. Datasource

> spring.datasource.driver-class-name=org.h2.Driver <br /> 
> spring.datasource.url=jdbc:h2:mem:SCHEMANAME' <br /> 
> spring.datasource.username=root <br /> 
> spring.datasource.password=root <br /> <br /> 

> spring.h2.console.enabled=true <br /> 
> spring.h2.console.path=/h2-console<br />


## 2. Hibernate
> spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect <br /> 
> spring.jpa.properties.hibernate.show_sql=true <br /> 
> spring.jpa.properties.hibernate.format_sql=true <br /> 
> spring.jpa.properties.hibernate.hbm2ddl.auto=create-drop <br /> <br /> 




## 3. Entity Mapping
Now it is needed to map all Enties from our different classes to our database.
All configurations should be written in the following file:

> spring.jpa.mapping-resources=Note.hbm.xml,NoteItem.hbm.xml<br /> 
The file should be placed in the ressources folder of our project.

> spring.jpa.properties.hibernate.hbm2ddl.auto=create-drop
By using this line, Spring will create our schema based on our Mapping file.


## 4. Load DB SQL Script
When you like to use a SQL Script to create the database schema, simple adjustments are needed:

> spring.datasource.driver-class-name=org.h2.Driver <br /> 
> spring.datasource.url=jdbc:h2:mem: <br /> 
> spring.jpa.properties.hibernate.default_schema=SCHEMANAME <br />
> spring.datasource.username=root <br /> 
> spring.datasource.password=root <br /> <br /> 

> spring.h2.console.enabled=true <br /> 
> spring.h2.console.path=/h2-console<br />

> spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect <br /> 
> spring.jpa.properties.hibernate.show_sql=true <br /> 
> spring.jpa.properties.hibernate.format_sql=true <br /> 
> spring.jpa.properties.hibernate.hbm2ddl.auto=create-drop <br /> <br /> 

### 4.1 Create a DB Script | DB Data
Now a SQL Script should be created, named schema.sql and placed in the resources folder.
At the beginning of this project we will write dummy data into the database. Therefore we will now create a data script.


For production use you do not want any create-drop behaviour,
therefore you need to disable it by setting spring.jpa.properties.hibernate.hbm2ddl.auto to none.


