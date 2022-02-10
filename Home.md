## Welcome to the DSDummies wiki!

For this weather application we are using the following technology stack:
1. ReactJS (Frontend)
2. NodeJS (Backend - AuthService)
3. Java Springboot (Backend - CacheService)
4. Python (Backend - Data Ingestor)
5. MongoDB (Database)

## **Data Flow Diagram :**

![System Architecture](https://github.com/airavata-courses/DSDummies/blob/main/Documentation/Napkin%20Diag/Napkin_diagram:Wireframe_diagram.png)

### Napkin Diagram:

![Napkin Diagram](https://github.com/airavata-courses/DSDummies/blob/main/Documentation/Napkin%20Diag/initial%20napkin%20diagram.jpeg)

### User Napkin Diagram:

![User-Napkin_Diagram](https://github.com/airavata-courses/DSDummies/blob/Project-Mileston1/Documentation/Napkin%20Diag/User-Napkin_Diagram.jpeg)

## Steps to install : 

## Locally

* Take the clone for https://github.com/airavata-courses/DSDummies.git
* cd DSDummies/Client
  RUN (make sure using NVM 16)
  1. npm install
  2. npm start
This shall install the ReactJS app and will be running on localhost://3000

* Secondly, we shall start the authentication service
     *   RUN (make sure using NVM 16)
       1. npm install
       2. npm start

This microservice is responsible for authenticating the user. For building this microservice we used expressJS from NodeJS and MongoDB as our database.

* Thirdly, we need to run the Flask -app : 
     * >  cd Data\Ingestor/ 
     * >  conda env create -f environment.yml (setting up virtual env)
     * >  conda activate nexrad-env (activating env)
     * > pip install -r requirements.txt
     * >  conda run -n nexrad-env --no-capture-output python3 main.py (starting flask server)
     * The app will run on : http://127.0.0.1:5678

     * Run this URL to test : http://127.0.0.1:5678/isworking

* Next, we have to start cache service:
    * Make sure JDK 17.0.3 and Maven 3.8.3 have been installed and set in environment variables (PATH).
    * If using Eclipse: go to the src/java/main -> com.distsystems.main package -> right-click the file WeatherDataCache Application. 
    * Run as Java Application.
    * If another IDE like VSC is being used, install Spring Intializr Extension. Application can be run using man spring-boot:run
    * The app will run on : http://localhost:8080

    * Run this URL to test : http://127.0.0.1:8080/isworking


## Docker

We just need to run the following script to run the entire application : 

**> bash start.sh**

If not using script, the following commands would work for deploying the application on docker as well:

* > cd Client
   * make build
* > cd ../Auth
   * make build
* > cd ../cache
   * make build
* > cd ../Data\Ingestor/ 
   * make build
* > cd ..
* > make run-dev

1. This shall spawn all the containers and then you would be able to open localhost://3000
2. This shall open up a login page, if you're a first time user , then click on register.
3. Once you register, go to login and put in your credentials.
4. It shall open a US map with drop down boxes for data and time as well as specifying video option.  
5. Put in the radar station name, date and time, choose if you want to select a video or not, then click on getplot.
6. This will fetch you the result from the aws and show a plotted graph of the received data.

## **Note :** Step 6 doesn't works yet on Docker, but the complete functionality works end to end perfectly on local, we're in the process of fixing it, but until that time, for grading , please refer to the local setup.

## UPDATE: Complete dockerization of the application works and the above mentioned steps should be able to deploy our code on the docker and run in it. This is fixed by Issue #50 commit

