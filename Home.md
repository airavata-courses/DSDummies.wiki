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

### Locally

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
     * cd Data\Ingestor/ 
     * conda env create -f environment.yml (setting up virtual env)
     * conda activate nexrad-env (activating env)
     * pip install -r requirements.txt
     * conda run -n nexrad-env --no-capture-output python3 main.py (starting flask server)
     * The app will run on : http://127.0.0.1:5678

     * Run this URL to test : http://127.0.0.1:5678/isworking
