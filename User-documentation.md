The REST server can be tested via Swagger, a popular API framework. You can run local Swagger UI together with SemanticEHR on your workstation (see the [Configuration Management](https://github.com/ghessova/SemanticEHR/wiki/Configuration-management#swagger-ui) page). 

To use Swagger UI on your local machine go to http://localhost:8080 in your web browser. Then enter "http://localhost:8080/webapi/swagger.json" into the search field.

You should see the following sections:

* users
* archetypes
* login
* documents

Most methods require **authentication token**. To get one you must first "[log in](https://github.com/ghessova/SemanticEHR/wiki/User-documentation#logging-in)".

## Creating a new account

Currently only admin can create new user account. Admin must be added manually into database  

## Logging in

Go to section **login**, choose method **POST** for **/auth/login**. For filling the request body, click into the field **Example Value** on the right, and the example value will be copied into the body field. Then change values of username and password to valid authentication credentials. 

There are two **sample users** in the database:

common user:
* username: user
* password: user

system administrator:
* username: admin
* password: admin

After a successful logging in, an authentication token is returned in HTTP response. The token is valid for one session. **Save this token and use it when testing other REST services.**

## Uploading an archetype

As a system administrator, when you want to add a new archetype, you must first download an _adl_ file from global archetype repository - http://www.openehr.org/ckm/.

Then go to Swagger UI, section **archetypes**, choose method **POST** for **/archetypes**. Upload the adl file using the displayed form.

Don't forget to enter the authentication token.

