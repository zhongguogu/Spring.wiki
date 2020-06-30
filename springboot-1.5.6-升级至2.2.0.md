springboot 1.5.6 升级至2.2.0
MainApp
Connected to the target VM, address: '127.0.0.1:60007', transport: 'socket'

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::        (v2.3.1.RELEASE)

2020-06-30 16:45:51,678 [main] [INFO] MainApp Line:655 - The following profiles are active: stg 
2020-06-30 16:45:53,254 [main] [INFO] RepositoryConfigurationDelegate Line:127 - Bootstrapping Spring Data JPA repositories in DEFAULT mode. 
2020-06-30 16:45:53,352 [main] [INFO] RepositoryConfigurationDelegate Line:187 - Finished Spring Data repository scanning in 80ms. Found 1 JPA repository interfaces. 
2020-06-30 16:45:54,490 [main] [INFO] TomcatWebServer Line:108 - Tomcat initialized with port(s): 9007 (http) 
2020-06-30 16:45:54,504 [main] [INFO] Http11NioProtocol Line:173 - Initializing ProtocolHandler ["http-nio-9007"] 
2020-06-30 16:45:54,505 [main] [INFO] StandardService Line:173 - Starting service [Tomcat] 
2020-06-30 16:45:54,506 [main] [INFO] StandardEngine Line:173 - Starting Servlet engine: [Apache Tomcat/9.0.36] 
2020-06-30 16:45:54,780 [main] [INFO] [/] Line:173 - Initializing Spring embedded WebApplicationContext 
2020-06-30 16:45:54,780 [main] [INFO] ServletWebServerApplicationContext Line:285 - Root WebApplicationContext: initialization completed in 2778 ms 
Loading class `com.mysql.jdbc.Driver'. This is deprecated. The new driver class is `com.mysql.cj.jdbc.Driver'. The driver is automatically registered via the SPI and manual loading of the driver class is generally unnecessary.
2020-06-30 16:45:55,023 [main] [INFO] LogHelper Line:31 - HHH000204: Processing PersistenceUnitInfo [name: persistenceUnit] 
2020-06-30 16:45:55,113 [main] [INFO] Version Line:44 - HHH000412: Hibernate ORM core version 5.4.17.Final 
2020-06-30 16:45:55,344 [main] [INFO] Version Line:49 - HCANN000001: Hibernate Commons Annotations {5.1.0.Final} 
2020-06-30 16:45:55,546 [main] [INFO] HikariDataSource Line:110 - HikariPool-1 - Starting... 
2020-06-30 16:45:55,549 [main] [WARN] DriverDataSource Line:70 - Registered driver with driverClassName=com.mysql.jdbc.Driver was not found, trying direct instantiation. 
2020-06-30 16:45:55,889 [main] [INFO] HikariDataSource Line:123 - HikariPool-1 - Start completed. 
2020-06-30 16:45:55,936 [main] [INFO] Dialect Line:172 - HHH000400: Using dialect: org.hibernate.dialect.MySQL57Dialect 
2020-06-30 16:45:56,379 [main] [INFO] PojoInstantiator Line:47 - HHH000182: No default (no-argument) constructor for class: com.industry.forecast.mgt.entity.IndustryTableEntity (class must be instantiated by Interceptor) 
2020-06-30 16:45:56,809 [main] [INFO] JtaPlatformInitiator Line:52 - HHH000490: Using JtaPlatform implementation: [org.hibernate.engine.transaction.jta.platform.internal.NoJtaPlatform] 
2020-06-30 16:45:56,821 [main] [INFO] LocalContainerEntityManagerFactoryBean Line:416 - Initialized JPA EntityManagerFactory for persistence unit 'persistenceUnit' 
2020-06-30 16:45:57,822 [main] [WARN] JpaBaseConfiguration$JpaWebConfiguration Line:220 - spring.jpa.open-in-view is enabled by default. Therefore, database queries may be performed during view rendering. Explicitly configure spring.jpa.open-in-view to disable this warning 
2020-06-30 16:45:58,471 [main] [INFO] ThreadPoolTaskExecutor Line:181 - Initializing ExecutorService 'applicationTaskExecutor' 
2020-06-30 16:45:58,976 [main] [WARN] AnnotationConfigServletWebServerApplicationContext Line:559 - Exception encountered during context initialization - cancelling refresh attempt: org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'linkDiscoverers' defined in class path resource [org/springframework/hateoas/config/HateoasConfiguration.class]: Unsatisfied dependency expressed through method 'linkDiscoverers' parameter 0; nested exception is org.springframework.beans.factory.NoUniqueBeanDefinitionException: No qualifying bean of type 'org.springframework.plugin.core.PluginRegistry<org.springframework.hateoas.client.LinkDiscoverer, org.springframework.http.MediaType>' available: expected single matching bean but found 15: modelBuilderPluginRegistry,modelPropertyBuilderPluginRegistry,typeNameProviderPluginRegistry,documentationPluginRegistry,apiListingBuilderPluginRegistry,operationBuilderPluginRegistry,parameterBuilderPluginRegistry,expandedParameterBuilderPluginRegistry,resourceGroupingStrategyRegistry,operationModelsProviderPluginRegistry,defaultsProviderPluginRegistry,pathDecoratorRegistry,relProviderPluginRegistry,linkDiscovererRegistry,entityLinksPluginRegistry 
2020-06-30 16:45:58,981 [main] [INFO] ThreadPoolTaskExecutor Line:218 - Shutting down ExecutorService 'applicationTaskExecutor' 
2020-06-30 16:45:58,983 [main] [INFO] LocalContainerEntityManagerFactoryBean Line:598 - Closing JPA EntityManagerFactory for persistence unit 'persistenceUnit' 
2020-06-30 16:45:58,984 [main] [INFO] HikariDataSource Line:350 - HikariPool-1 - Shutdown initiated... 
2020-06-30 16:45:58,996 [main] [INFO] HikariDataSource Line:352 - HikariPool-1 - Shutdown completed. 
2020-06-30 16:45:58,998 [main] [INFO] StandardService Line:173 - Stopping service [Tomcat] 
2020-06-30 16:45:59,012 [main] [INFO] ConditionEvaluationReportLoggingListener Line:136 - 

Error starting ApplicationContext. To display the conditions report re-run your application with 'debug' enabled. 
2020-06-30 16:45:59,020 [main] [ERROR] LoggingFailureAnalysisReporter Line:40 - 

***************************
APPLICATION FAILED TO START
***************************

Description:

Parameter 0 of method linkDiscoverers in org.springframework.hateoas.config.HateoasConfiguration required a single bean, but 15 were found:
	- modelBuilderPluginRegistry: defined in null
	- modelPropertyBuilderPluginRegistry: defined in null
	- typeNameProviderPluginRegistry: defined in null
	- documentationPluginRegistry: defined in null
	- apiListingBuilderPluginRegistry: defined in null
	- operationBuilderPluginRegistry: defined in null
	- parameterBuilderPluginRegistry: defined in null
	- expandedParameterBuilderPluginRegistry: defined in null
	- resourceGroupingStrategyRegistry: defined in null
	- operationModelsProviderPluginRegistry: defined in null
	- defaultsProviderPluginRegistry: defined in null
	- pathDecoratorRegistry: defined in null
	- relProviderPluginRegistry: defined by method 'relProviderPluginRegistry' in class path resource [org/springframework/hateoas/config/HateoasConfiguration.class]
	- linkDiscovererRegistry: defined in null
	- entityLinksPluginRegistry: defined by method 'entityLinksPluginRegistry' in class path resource [org/springframework/hateoas/config/WebMvcEntityLinksConfiguration.class]


Action:

Consider marking one of the beans as @Primary, updating the consumer to accept multiple beans, or using @Qualifier to identify the bean that should be consumed
 
Disconnected from the target VM, address: '127.0.0.1:60007', transport: 'socket'

Process finished with exit code 1


试试这个版本2.6.1，我已经用这种方式解决了

    <dependency>
        <groupId>io.springfox</groupId>
        <artifactId>springfox-swagger2</artifactId>
        <version>2.6.1</version>
    </dependency>
    <dependency>
        <groupId>io.springfox</groupId>
        <artifactId>springfox-swagger-ui</artifactId>
        <version>2.6.1</version>
    </dependency>


