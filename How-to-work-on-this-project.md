**If you make changes in the backend,**

run `mvn clean install` in the root directory of the project. 

This will create a fresh build with all your changes.

Then, run `mvn --projects backend spring-boot:run`

This will run the jar file in localhost:8080 so you can see and test your changes.

***

If you're working **ONLY on frontend** (which means, you're **not making any changes inside the backend folder**),

run `mvn clean install` in the root directory of the project. 

This will create a fresh build with the current code.

Then, run `mvn --projects backend spring-boot:run`

This will run the backend jar file (which will remain unchanged, since you're not working on backend).
Now, the backend server can run in the background.

Go into the frontend directory, and run `npm run dev` (MKAE SURE THE `Allow-Control-Allow-Origin` PLUGIN IS RUNNING, SEE [HERE](https://github.com/calstatelaacm/SocialMediaApp/wiki/Frontend-Setup-Guide) FOR HOW TO SETUP THE PLUGIN). Go to the url that the frontend is running on (as shows in the console)

This will start the frontend in a **hot-reload** mode. **This means you will be able to see your changes right away without having to build over and over again.**