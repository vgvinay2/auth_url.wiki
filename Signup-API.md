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
{"user": {"email":"brijesh@carmatec.com","api_token":"fbf70b26ddb304f9d42e6aa98dcbe7ae"},
'short_urls: [ {"original_url" : "http://localhost:3000/short_urls/new","short_url":"http://rock.com",
"user_id":5,"visits_count":1},{"original_url":"http://localhost:3000/short_urls/update","short_url":"","user_id":4,"visits_count":2},{"original_url":"http://localhost.com:300","short_url":"testings.com","user_id":3,"visits_count":null},{"original_url":"https://www.google.co.in/#q=url shortener rails\u0026rct=j","short_url":"http://bit.ly/2b4PoPM","user_id":3,"visits_count":0},{"original_url":"https://richonrails.com/articles/shortening-urls-with-bit-ly","short_url":"http://bit.ly/2b5LPW0","user_id":3,"visits_count":0}],"status":"Sucess!!"}
```

---
`Error status-code:` `422 Unprocessable Entity`
```json
{
 "message":"please enter correct email and password","head":401
}
```