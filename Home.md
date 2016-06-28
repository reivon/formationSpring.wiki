

http://docs.spring.io/spring/docs/current/spring-framework-reference/html/overview.html


# 1. Spring c'est quoi ?

Ensemble de framework basé sur un core commun, permettant d'embbedder du code écrit constamment.
Met en place une architecture logicielle permettant de se focaliser sur le métier :

Gestion des transactions BDD automatique (commit / rollback)
Gestion des procédures remote de manière automatique (RMI / JMX / ...)
Gestion de l'internationalisation
Gestion des couches MVC
Gestion de batch
...

Spring est basé sur des POJO's (plain old java objects)

Attention : cette présentation va s'accès sur la gestion par fichier xml (encore très répandu). Mais il existe des solutions full java annotated (spring boot, @enableConfiguration).

Utilisez l'image : http://docs.spring.io/spring/docs/current/spring-framework-reference/html/images/spring-overview.png

# 2. Le core spring 

Injection de dépendance (Inversion Of Control)

Mécanisme permettant de gérer les dépendances entre application / POJO (bean) / ...

Petit exercice / exemple de surcharge de bean ?

@autowired
@resources

...

spring-core / spring-beans : IoC + bean factory
spring-context : 
spring-context-support : extention du context pour fournir un support à l'intégration de modules tierces (ehcache, guava, javamail, quartz, velocity, ...)
spring-expression : Extention au langage EL de la norme JSP 2.1 permettant de récupérer / setter des valeurs de bean, invoquer des méthodes, etc.

# 3. AOP et instrumentation

spring-aop : fourni des outils pour gérer par aspect notre code (interceptor
spring-aspects : extention aop pour fournir un support aspectj
spring-instrument : fourni des outils pour gérer l'instrumentation et les class loader.
spring-instrumentation-tomcat : instrumentation agent pour tomcat.

# 4. data access

spring-jdbc : module fournissant une abstraction jdbc de la gestion BDD (exemple gestion des erreurs).
spring-tx : module gérant les transactions
spring-orm : module fournissant des api gérant les ORM les plus populaires (hibernate, hibatis, jpa, ...)
spring-oxm : module fournissant des api gérant les api de mapping XML (jaxb, castor, ...)
spring-jms : module fournissant des outils pour générer et lire des messages JMS.

# 5. Web

spring-web : module fournissant tout le basic pour gérer un projet web comme l'upload de fichier, la gestion d'un container IoC gérant un listener de servlet. Contient également un client HTTP and la partie web du remoting support
spring-webmvc : module contenant la gestion MVC






