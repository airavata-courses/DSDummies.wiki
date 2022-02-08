This microservice lies in between the frontend and the flask API.

## Language Used:
Java

## Framework Used:
Springboot

## Project management tool:
Maven

## Requirements:
*  Java JDK 17.0.1 2021-10-19 LTS
*  Maven 3.8.3
*  Text editor - Eclipse, Springboot suite, VScode etc.
*  Mongo
*  Terminal or application such as Compass.

## Setup: 
* Open an editor (assumed to be eclipse)
* Import project -> Existing Maven Project -> Cache
* Right click on project and click on "Maven" -> update project
* Right click on project and click on "run as" -> maven build.. -> type "clean install" in goals
* Go to src/main/java -> com.distsystems.main -> WeatherDataCacheAppilcation.java
* Right click and select "run as" -> Java Application
* Java application should have started along with tomcat server.

## MongoDB setup:
* If Compass is being used, click "connect".
* In java logs it will show mongodb as connected.
* After execution entire application, data will be inserted into the database.



