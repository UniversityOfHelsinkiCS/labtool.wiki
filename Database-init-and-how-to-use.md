In order to use the database, you must have postgres installed on your system, configure the server/config/config.json file and give your own postgres username and password as follows: 

`{
  "development": {
    "username": "myUsername",
    "password": "myPassword",
    ...
  },
...
}`

In your terminal give the following commands at the root folder, in order to initiate the database:

`$ sequelize db:create`

`$ sequelize db:migrate`


Start the server in your terminal with following command at the project root folder:

`$ npm run start:dev`
