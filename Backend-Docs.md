Our backend is built on NestJS with a Postgres database. The interaction between the server and database is accomplished with TypeORM.

## NestJS Modules
### Auth Module
The Auth Module handles user logins and authentication as well as reset password functionality
![image](https://github.com/Mason19Kelley/Surge/assets/71235579/dc19ab7d-f1a4-4915-ad17-d68b3d9fd04f)

Authentication is done through [Passport](https://docs.nestjs.com/recipes/passport), an express library for authentication. All of the logic for authentication is through passport, we just have to take the login information and compare to the database information.

Reset password also uses this module to compare user info to the db and see if it's a valid request. The email with the reset password link is created in the reset password function and the actual email is sent by the postmark module.

### CreateOrg Module
The CreateOrg Module handles creation of Organizations and the Systems Admin.


![image](https://github.com/Mason19Kelley/Surge/assets/71235579/e79adf5e-404f-4f82-8e30-f950ff241f5a)

The CreateOrg service uses the user and org service listed below to perform the database operations of creating an organization.

### LoginLogs Module
The LoginLogs Module logs users' login attempts.

![image](https://github.com/Mason19Kelley/Surge/assets/71235579/d9528577-452b-417f-9d7c-d1d8658313f6)

This is a service that is used in auth login endpoint to insert login attempt logs.

### Organization Module
The Organization Module handle the Org Entity as well as changing Org settings.

![image](https://github.com/Mason19Kelley/Surge/assets/71235579/7a91ef4b-a0e6-4ea2-9b7b-4b62865513a1)

The service here as well as a few endpoints do basic CRUD on Organizations

### Postmark Module
The Postmark Module connects to Postmark to allow password reset emails to be sent.

The smallest of our modules, the postmark service has a single function that interacts with the postmark api to send emails.

![image](https://github.com/Mason19Kelley/Surge/assets/71235579/425b7b1c-efe7-420a-a97a-73c88c0bae21)

### Roles Module
The Roles Module handles the Role entity as well as grabbing roles for users.

![image](https://github.com/Mason19Kelley/Surge/assets/71235579/3ba24035-2433-4527-bffd-df967cef28b3)

The service here mostly is used for returning the role assigned to a user.

### Seed Module
The Seed Module puts data into the database when empty, this helps with development because we don't have to create that data ourselves.

![image](https://github.com/Mason19Kelley/Surge/assets/71235579/bf6b7c6d-52b7-4e7f-a2b7-0f501f928987)

The Seed service has a single function that calls user, org, and role services to insert sample data into the db on server launch.

### User Module
The User Module handles the User entity, as well as grabbing users and updating them from the admin page.

![image](https://github.com/Mason19Kelley/Surge/assets/71235579/6dfd0494-6f71-40d1-9943-b6cc7bc57388)

The service here does a lot of CRUD as well as being able to search for users.

### Storage Module
The Storage module handles interactions with GCP storage buckets such as creating and pulling files.
![image](https://github.com/Mason19Kelley/Surge/assets/71235579/1ea929c8-d5d1-4ad3-890d-2ea5c47928cb)
It uses credentials stored in the .env file to make the connection.


### File Module
The file module doesn't contain any business logic right now. It is used for endpoints to handle file uploads and downloads. It uses the storage module do this.
![image](https://github.com/Mason19Kelley/Surge/assets/71235579/2ea0381d-5bd8-4127-afc1-6acbcb461554)
 
### Courses Module
The courses module handles everything that has something to do with handling courses. Some things require the Users module.

![image](https://github.com/Mason19Kelley/Surge/assets/99522880/bec9ac5d-9fba-4047-8c23-010ecd463f4b)

### Quiz Module
The quiz module handles the creation and pulling of quiz questions for our modules. We have a quiz table that stores the question with metadata.
![image](https://github.com/Mason19Kelley/Surge/assets/71235579/b1364cdb-aafb-474b-ba16-0c01c87202e8)


## App Config
Our app config is done through the app.module.ts file and main.ts file.
Most of the stuff here is standard for NestJS, just customized to our server.

![image](https://github.com/Mason19Kelley/Surge/assets/71235579/eb63e961-3268-4010-95e2-9f5170adf5b4)

The main part of this is the TypeORM connection with our credentials.

![image](https://github.com/Mason19Kelley/Surge/assets/71235579/522a30df-8c1c-4309-b114-339132262743)

Here, we set up Cors, Swagger, and cookies.


## Deployment

Our deployment is done through Docker Compose on a Google Cloud VM.

In our root directory, we have a docker compose file which sets up the proxy, server, and db docker images.


As of now, we have to manually remote into the VM to build and run the docker containers.

HTTPS and DNS has been setup for our site. We used Google Cloud Load Balancer with a Google SSL certificate to redirect HTTPS traffic to our vm. DNS has been applied to the IP address of the load balancer. Our domain is electron-surge.com
