## Users API
### 회원 등록
메소드 | 경로 |
|----- | ----------- | 
| POST |  /api/users | 

|BODY|  {"userId": "durinId", "password" : "1234", "name":"lee"} |
|--|---|

### response
~~~
HTTP/1.1 201 
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 19 Sep 2018 11:24:04 GMT

{
    "userId": "durinId",
    "name": "lee",
    "links": [
        {
            "rel": "self",
            "href": "http://localhost:8080/api/users/4"
        }
    ]
}
~~~

### 회원 로그인
메소드 | 경로 |
|----- | ----------- | 
| POST |  /api/users/authentication | 

|BODY|  {"userId": "durin93", "password" : "1234"} |
|--|---|

### response
~~~
HTTP/1.1 200 
Authorization: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJkdWJvb2suY29tIiwiZXhwIjoxNTM3MzY2OTkyLCJ1c2VySWQiOiJkdXJpbjkzIn0.TwEd9uRXBgUetCA3fDGa5N5_r2O7vyrEEq0Urlx4tYc
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 19 Sep 2018 11:23:12 GMT

{
  "userId": "durin93",
  "name": "이승철",
  "links": [
    {
      "rel": "self",
      "href": "http://localhost:8080/api/users/1"
    }
  ]
}
~~~


### 회원 조회
메소드 | 경로 |
|----- | ----------- | 
| GET |  /api/users/{id}|

### response
~~~
HTTP/1.1 200 
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 19 Sep 2018 16:11:52 GMT

{
  "userId": "durin93",
  "name": "이승철",
  "links": [
    {
      "rel": "self",
      "href": "http://localhost:8080/api/users/1"
    }
  ]
}
~~~
---
