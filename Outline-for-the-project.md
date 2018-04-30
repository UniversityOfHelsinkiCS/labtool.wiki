# Project outline

Our course project work consists of separate frontend and backend NodeJS applications. 

Files associated with the frontend are found in the path /labtool2.0 and the Dockerfile from the repository root. All files associated with the backend are found under /backend path. 

## Frontend 

* react-scripts are used for something
* redux-thunk?

## Backend

 1. Is a NodeJS implementation
    * asd
 2. Uses Express for application routing into Ruby on Rails alike controllers
    * asd
 3. Sequelize ORM is being used as the database backend with its models. 
    * asd
 4. Somewhat Ruby on Rails alike application helpers implemented but differentiating 
    * /backend/server/helpers/application_helper.js intended to store application wide commonly used functions
    * each controller has its own helper which imports functions from application_helpers and exports them along with the functions associated only to the controller.
    * perhaps not the best way 
 5. Middlewares located in /backend/app.js and are run before any request is processed
    * 
 4. /admin path
    *