## Java project

## Database

Database configuration can be found in configs/config.properties.

MongoDB can be downloaded from https://www.mongodb.com/download-center#community.

## Swagger UI

Download from https://github.com/swagger-api/swagger-ui. Unpack and copy content of dist directory to web server root.

To show Swagger UI start server and enter URL of server root into web browser. Enter URI of swagger.json into the search field - "{swagger.api.basepath}/swagger.json". 

"swagger.api.basepath" is defined by init parameter in web.xml.

To load this file by default change url in swagger-ui index file - dist/index.html.

