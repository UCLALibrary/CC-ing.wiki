After setting up, it is important to run these three commands **in order on separate Terminal tabs inside the /scribeAPI directory**.

1. mongod 
    * This is for running the MongoDB
2. rake project:load['PROJECT_NAME']
    * 'PROJECT_NAME' is "emigrant" for example. These are stored under the /scribeAPI/project directory.
3. rails s
    * Runs rails

After running these steps, you can go to http://0.0.0.0:3000 and see the project you loaded in. Repeat these steps if you want to run a new project under the /project directory.

Note: If you want to switch to a different project after something has been loaded, run the following command:

* rake project:activate['PROJECT_NAME']
    * 'PROJECT_NAME' is "anzac" or "emigrant" for example. These are stored under the /scribeAPI/project 