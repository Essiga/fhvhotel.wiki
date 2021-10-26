# Configurations

All configurations are made in the ***application.properties*** file in the resouce folder. Spring Boot will configure the Data Source, Transaction and the Entity manager.

1. Datasource

`spring.datasource.driver-class-name=org.h2.Driver`
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.url=jdbc:h2:mem:SCHEMANAME'
spring.datasource.username=root
spring.datasource.password=root

spring.h2.console.enabled=true
spring.h2.console.path=/h2-console``