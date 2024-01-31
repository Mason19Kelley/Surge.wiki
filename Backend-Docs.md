Our backend is built on NestJS with a Postgres database. The interaction between the server and database is accomplished with TypeORM.

## NestJS Modules
### Auth Module
The Auth Module handles user logins and authentication as well as reset password functionality
![image](https://github.com/Mason19Kelley/Surge/assets/71235579/dc19ab7d-f1a4-4915-ad17-d68b3d9fd04f)

Authentication is done through [Passport](https://docs.nestjs.com/recipes/passport), an express library for authentication. All of the logic for authentication is through passport, we just have to take the login information and compare to the database information.

Reset password also uses this module to compare user info to the db and see if it's a valid request. The email with the reset password link is created in the reset password function and the actual email is sent by the postmark module.

### CreateOrg Module
The CreateOrg Module handles creation of Organizations and the Systems Admin.
### LoginLogs Module
The LoginLogs Module logs users' login attempts.
### Organization Module
The Organization Module handle the Org Entity as well as changing Org settings.
### Postmark Module
The Postmark Module connects to Postmark to allow password reset emails to be sent.
### Roles Module
The Roles Module handles the Role entity as well as grabbing roles for users.
### Seed Module
The Seed Module puts data into the database when empty, this helps with development because we don't have to create that data ourselves.
### User Module
The User Module handles the User entity, as well as grabbing users and updating them from the admin page.


## App Config
Our app config is done through the app.module.ts file and main.ts file.
Most of the stuff here is standard for NestJS, just customized to our server.

## Deployment


