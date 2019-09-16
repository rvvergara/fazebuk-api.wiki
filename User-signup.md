**Using httpie**

```bash
$ http POST :3000/v1/users user:='{"email": "example@gmail.com", "username":"some_user", 
"first_name":"John", "last_name": "Doe"}'
```

**Using curl**

```bash
$ curl --include --request POST http://localhost:3000/v1/users --form "user[username]=some_user" 
--form "user[email]=example@gmail.com"
--form "user[first_name]=John"
--form "user[last_name]=Doe"
```