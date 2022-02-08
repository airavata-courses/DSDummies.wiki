This microservice lies in between the frontend and the flask API.

# Basic Setup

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


# Functionalities

Functionality to check if data is present in db or fetch from aws s3 bucket.

## APIs
### IsWorking
1. Basic testing of cache service server.

### getPlot and getVideo (post api - hit from frontend)
1) Receive request.
2) Create a slug from the request params using station. year, month, date and time.
3) Check if slug is in db
4) If weather data is present, return it to frontend.
5) If not, then hit flask python api to fetch data from AWS S3.
6) Receive response from Flask, save it to cache mongo database and send data to frontend to plot as image or video.

* getPlot :  
**REQUEST**

```
{
    "station": "KIND",
    "year": "2009",
    "month": "01",
    "date": "01",
    "hour": 15
}
```

**Response**

```
{
    "resp": "Base64 String"
}
```

* getVideo : 

**REQUEST**
```
{
    "station": "KIND",
    "year": "2009",
    "month": "01",
    "date": "01",
    "hour": 15
}
```

**Response**

```
{
    "resp": "Base64 String"
}
```