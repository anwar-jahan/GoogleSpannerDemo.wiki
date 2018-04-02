Jackson vs GSON issuse:

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
    <exclusions>
        <exclusion>
            <groupId>com.jayway.jsonpath</groupId>
            <artifactId>json-path</artifactId>
        </exclusion>
    </exclusions>
</dependency>

### spring.data.rest.base-path=/api

### spring.jpa.open-in-view=true
### logging.level.org.hibernate.SQL=debug

### spring.datasource.driver-class-name=nl.topicus.jdbc.CloudSpannerDriver
### spring.datasource.url=jdbc:cloudspanner://localhost;Project=numeric-wind-190510;Instance=test-instance;Database=test;PvtKeyPath=/home/loite/CloudSpannerKeys/cloudspanner-key.json

### spring.jpa.show-sql=true
### spring.jpa.hibernate.ddl-auto=create
### spring.jpa.properties.hibernate.dialect = nl.topicus.hibernate.dialect.CloudSpannerDialect
### spring.jpa.properties.hibernate.schema_management_tool = nl.topicus.hibernate.dialect.CloudSpannerSchemaManagementTool