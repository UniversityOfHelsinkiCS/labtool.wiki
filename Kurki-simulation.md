**Kurki simulation** or **Fake Kurki** is an app for simulating KurkiAPI. It is very usefull for development purposes and let's one log in using fake accounts. It also has fake information about courses that it can give to backend, when backend makes requests to KurkiAPI.

Using Kurki simulation and existing **[[test data|Test data]]** (seeders) together is recommended: start the backend by running script ```restart-test.sh``` which is found in the backend repository.

### HOW TO CONFIGURE

In your /backend, edit your .env file and add the following line(s):

```
KURKI_URL=http://localhost:3002 
 
KURKI_URL=https://opetushallinto.cs.helsinki.fi
```

The first one is the fake kurki and the latter the real one

Tip: You can add both and comment the one you don't use with #

### HOW TO RUN
If you're running fake kurki for the first time, remember to run npm install in the Kurki_Simulation directory. Otherwise it's not required.

```sh
cd /labtool/Kurki_Simulation
npm install (if using for the first time)
npm start
```
After this, you should get a notification in the terminal, saying:

``` Fake Kurki listening on port 3002. ```

You can now start your front- and backend normally and your project will use the fake kurki instead of the real one.

Remember to log in with one of the test users from users.js. The password for all of them is ```password```.

### NOTES

Please note that backend admin page shows a duplicate for each course when using fake-Kurki.

This is a feature, not a bug, caused by the backend making two requests: first for the current term and then for the next. The date functionality of the real thing is not implemented in this version, so we get all the courses twice.

If you experience unusual behaviour of the app while using fake-Kurki, try clearing the local storage.