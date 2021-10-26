# Configurations

All configurations are made in the ***application.properties*** file in the resouce folder. Spring Boot will configure the Data Source, Transaction and the Entity manager.

1. Datasource

> spring.datasource.driver-class-name=org.h2.Driver <br /> 
> spring.datasource.url=jdbc:h2:mem:SCHEMANAME' <br /> 
> spring.datasource.username=root <br /> 
> spring.datasource.password=root <br /> <br /> 

> spring.h2.console.enabled=true <br /> 
> spring.h2.console.path=/h2-console<br />
<br />
<br />
<br />

2. Hibernate
> spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect <br /> 
> spring.jpa.properties.hibernate.show_sql=true <br /> 
> spring.jpa.properties.hibernate.format_sql=true <br /> 
> spring.jpa.properties.hibernate.hbm2ddl.auto=create-drop <br /> <br /> 

> spring.jpa.mapping-resources=Note.hbm.xml,NoteItem.hbm.xml<br /> 