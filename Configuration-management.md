## Java project

SemanticEHR is Java Maven project. 

### OpenEHR libraries

The OpenEHR libraries used for archetype parsing (**adl-parser** and **openehr-aom**) cannot be found in official Maven repository and have to be manually installed into local Maven repository. The libraries are packaged with SemanticEHR project in **lib** directory.

### Tomcat

The application container, Tomcat, is downloaded and installed automatically via Maven Tomcat plugin. To start the application run the Maven target "**tomcat7:run-war**". Part of build script is startup of this embedded Tomcat and deployment of the application.

## Database

Database configuration can be found in **configs/config.properties**.

MongoDB can be downloaded from https://www.mongodb.com/download-center#community.

## Swagger UI

Download from https://github.com/swagger-api/swagger-ui. Unpack and copy content of **dist** directory to web server root (SemanticEHR/target/SemanticEHR).

To show Swagger UI start server and enter URL of server root into web browser. Enter URI of swagger.json into the search field - "**{swagger.api.basepath}/swagger.json**". 

"swagger.api.basepath" is defined by init parameter in **web.xml**. For displaying the API publically make sure you have public IP address in "swagger.api.basepath".

To load this file by default change url in swagger-ui index file - **dist/index.html**.

