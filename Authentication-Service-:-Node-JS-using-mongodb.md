This microservice is responsible for authenticating the user. For building this microservice we used expressJS from NodeJS and MongoDB as our database. 

The Authentication service has 4 routes:

# 1)  /api/login

### Request

```
{
    "email" : "pkapil@iu.edu",
    "password" : "123456"
}
```

### Response

```
{
    "_id": "61f9a2bb6b148fbd9f29e2c2",
    "name": "Parth Kapil",
    "email": "pkapil@iu.edu",
    "picture": "/avatar.png",
    "role": [
        "Admin"
    ],
    "createdAt": "2022-02-01T21:14:35.243Z",
    "updatedAt": "2022-02-01T21:14:35.243Z",
    "__v": 0
}
```

# 2) /api/register

### Request

```
{
    "name" : "Parth Kapil",
    "email" : "pkapil@iu.edu",
    "password" : "123456",
    "role" : "Admin"
}
```

### Response
```
{
    "ok": true
}
```

# 3) /api/forgotpassword

# 4) /api/updatepassword