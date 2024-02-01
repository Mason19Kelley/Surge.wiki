## File Stucture
### APIs
The axios config is our api class that is an instance of the axios api.
![image](https://github.com/Mason19Kelley/Surge/assets/71235579/867ab110-6291-484d-afa9-7dd4f7455818)

The other API.ts files contain api call functions using this class for their respective domains

### Assets
Our assets folder contains static images we use across the site.

### Components
Our components folder is for components that are not full pages.

![image](https://github.com/Mason19Kelley/Surge/assets/71235579/74390298-8b33-431c-ba4d-78b8756f641b)

Most of these are just view components or have a single API call that populates data on the page. The modals folder has modals used for editing and deleting.

### Context
![image](https://github.com/Mason19Kelley/Surge/assets/71235579/fd6431fb-8315-47f5-b532-a38e7af5a21a)

The Auth Context class stores global state used across multiple components in our front end. Currently it keep tracks of if the user is logged in and who is logged in.

### models
![image](https://github.com/Mason19Kelley/Surge/assets/71235579/3091ce2a-93cc-4b99-b29a-9aec15d713e8)

This folder contains view models used for storing data with typescript.

### Pages
This folder contains components that act as full pages in our application. The Home page is the main page in our application the user will interact with. The other pages are used for signing up and logging in.

### Routes
![image](https://github.com/Mason19Kelley/Surge/assets/71235579/b5aaa7a3-8e5a-4abf-8b41-9560d70510d6)

The routes file contains all of the routes and their accompanying components in our app. Most notably, ProtectedRoute is a custom wrapper that allows us to prevent a user to go to that route if they are not logged in
