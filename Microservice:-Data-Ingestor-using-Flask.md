This microservice is made using the Flask framework. It is responsible for interacting with the NEXRAD AWS S3 server and plotting the fetched data.
This service will be running on port: 5678

We used boto, Pyart, cartopy, metpy, and matplotlib.animation for analysing and plotting the NEXRAD data.

In our analysis, we only used the reflectivity metric from the data as it is the most reliable metric for understanding weather in an area.

The microservice has 2 endpoints, both are POST:

# 1) /get-plot

This endpoint fetches data for the given parameters and then plots a static graph, showing the reflectivity on that area at a specific time.
We return the base64 string for the given plot.

### Request

```
{
    "station": "KIND",
    "year": "2009",
    "month": "01",
    "date": "01",
    "hour": 15
}
```

### Response
```
{
    "resp": "Base64 String!",
    "status": "Success"
}
```

# 2) /getvideo

This endpoint fetches the reflectivity data for a specific time range and converts it into a video for better visualization. We return the video tag for the HTML5 video with the source as a base64 string.

### Request
```
{
    "station": "KIND",
    "year": "2020",
    "month": "01",
    "date": "01",
    "hour": 15
}
```

### Response
```
{
    "resp": "Video tag with Base64 String as source",
    "status": "Success"
}
```