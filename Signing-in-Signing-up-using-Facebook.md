**Using httpie**

```bash
$ http :3000/v1/auth/facebook?access_token=<add your app's facebook acccess token here>
```

**Using curl**

```bash
$ curl --include --request GET http://localhost:3000/v1/auth/facebook?access_token=<add your app's access token here>
```

**Sample response**
```json
{
    "data": {
            "bio": "I am a cool guy",
            "birthday": "1990-06-20",
            "cover_pic": null,
            "created_at": "2019-09-16T09:14:44.181Z",
            "email": "example@gmail.com",
            "first_name": "John",
            "gender": "male",
            "id": "9d121959-67a4-430b-9e36-ac4f9e21cb70",
            "last_name": "Doe",
            "middle_name": "McDonald",
            "profile_pic": null,
            "updated_at": "2019-09-16T09:14:44.181Z",
            "username": "10219882145508288"
        },
        "token": "eyJhbGciOiJIUzI1NiJ9.eyJpZCI6IjlkMTIxOTU5LTY3YTQtNDMwYi05ZTM2LWFjNGY5ZTIxY2I3MCIsInVzZXJuYW1lIjoiMTAyMTk4ODIxNDU1MDgyODgiLCJlbWFpbCI6InJ2dmVyZ2FyYUBnbWFpbC5jb20iLCJmaXJzdF9uYW1lIjoiUnlhbiIsIm1pZGRsZV9uYW1lIjoiVmlsbGFyIiwibGFzdF9uYW1lIjoiVmVyZ2FyYSIsImJpbyI6IiIsImJpcnRoZGF5IjpudWxsLCJnZW5kZXIiOiIiLCJleHAiOjE1Njg3MTE4NTR9.LwUsJRL8mxQ4UVirNTqiT1GM2Ck9V75Q1PCNNPAG2HA"}
```
