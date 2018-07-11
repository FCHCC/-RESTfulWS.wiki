El proyecto RestFulWS es una api Rest que permite el manejo de archivos, directorio,usuarios y notificaciones.

El ambiente de desarrollo: 

 Eclipse IDE OXYGEN
 Maven
 Java JDK 8
 Web Container TomCat 
 Git

El proyecto cuenta con las siguientes propiedades:

 Java-version 1.8
 org.springframework-version 4.2.5 RELEASE
 org.aspectj-version 1.6.10
 jackson.version 2.4.2
 log4j.version 2.0.2

El proyecto cuenta con las siguientes dependencias:

 aspectjrt
 commons-lang3
 log4j-api
 log4j-core
 log4j-jcl
 log4j-slf4j-impl
 javax.inject
 validation-api
 jackson-core
 jackson-annotations
 jackson-databind
 jackson-datatype-jsr310
 javax.servlet-api
 javax.servlet.jsp-api
 javax.el-api
 javax.servlet.jsp.jstl-api
 javax.annotation-api
 junit
 javax.servlet.jsp.jstl
 spring-context
 spring-webmvc
 spring-oxm
 spring-context-support

El proyecto cuenta con los siguientes plugins:

 maven-eclipse-plugin
 exec-maven-plugin
 maven-war-plugin
 maven-compiler-plugin

Las clases principales incluidas con métodos: 
FileRest.class
 showOptions
 downloadFile
 deleteFile
 uploadFile

DirectoryRest.class
 showOptions
 getFilesJSON
 getFilesXML
 
NotifyRest.class
 showOPtions
 getNotificationsJSON
 getNotificationsXML
 Notify

UserRest.class
 getUsersJSON
 getUsersXML
 getUserJSON
 getUserXML
 delete
 create
 update
 userIndex
 userOptions

IndexRest.class
 showOptions
 indexJSON
 indexXML


