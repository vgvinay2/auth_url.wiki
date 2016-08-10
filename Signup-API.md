#### Definition
`POST` https://localhost:3000/api/users

#### user singnup


#### Request Parameters
```json
{
  "email":"example@gmail.com", 
  "password":"GFHKdkjfjdf", 
  "name":"user"
}
```
#### Response

`status-code:` `200 Ok`
```json
{
  "user": {
    "name": "user",
    "email": "user@gmail.com",
    "password": "*********",
    "api_token": "1zExg3ZxaxCJJVZykNzv",
     },
  "message": "Signup Successful"
}
```

---
`Error status-code:` `422 Unprocessable Entity`
```json
{
  "error": "Email and password cant blank!"
}
```