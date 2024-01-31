Our backend is built on NestJS with a Postgres database. The interaction between the server and database is accomplished with TypeORM.

## NestJS Modules
### Auth Module
The Auth Module handles user logins and authentication as well as reset password functionality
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


