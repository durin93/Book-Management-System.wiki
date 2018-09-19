## Books API
### 도서 등록
메소드 | 경로 
|----- | ----------- | 
| POST |  /api/books| 

| BODY |  {"title": "스페인 너는 자유다", "author" : "손미나", "pageNumber" : 10, "releaseDate" : "2006-07-28", "weight" : 15} |
|---|---|

### response
~~~
HTTP/1.1 201 
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 19 Sep 2018 11:31:36 GMT

{
  "id": 1,
  "title": "스페인 너는 자유다",
  "author": "손미나",
  "rentable": true,
  "links": [
    {
      "rel": "self",
      "href": "http://localhost:8080/api/books/1"
    }
  ],
  "releaseDate": "2006-07-28",
  "pageNumber": 10,
  "weight": 15,
  "deleted": false
}
~~~


### 도서 수정
메소드 | 경로 
|----- | ----------- | 
| POST |  /api/books/{id}| 

| BODY |  {"title": "여행의 기술", "author" : "알랭 드 보통", "pageNumber" : 328, "releaseDate" : "2011-12-10", "weight" : 470}|
|---|---|

### response
~~~
HTTP/1.1 200 
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 19 Sep 2018 11:35:06 GMT

{
  "id": 1,
  "title": "여행의 기술",
  "author": "알랭 드 보통",
  "rentable": true,
  "links": [
    {
      "rel": "self",
      "href": "http://localhost:8080/api/books/1"
    }
  ],
  "releaseDate": "2011-12-10",
  "pageNumber": 328,
  "weight": 470,
  "deleted": false
}
~~~


### 도서 삭제
메소드 | 경로 
|----- | ----------- | 
| DELETE |  /api/books/{id}| 

### response
~~~
HTTP/1.1 204 
Date: Wed, 19 Sep 2018 11:42:45 GMT

<Response body is empty>
~~~


### 도서 대여
메소드 | 경로 
|----- | ----------- | 
| PUT |  /api/books/{id}/rent| 

### response
~~~
HTTP/1.1 200 
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 19 Sep 2018 11:43:56 GMT

{
  "id": 2,
  "title": "스페인 너는 자유다",
  "author": "손미나",
  "rentable": false,
  "links": [
    {
      "rel": "self",
      "href": "http://localhost:8080/api/books/2"
    },
    {
      "rel": "render",
      "href": "http://localhost:8080/api/users/1"
    }
  ],
  "releaseDate": "2006-07-28",
  "pageNumber": 10,
  "weight": 15,
  "deleted": false
}
~~~


### 도서 반납
메소드 | 경로 
|----- | ----------- | 
| PUT |  /api/books/{id}/giveBack| 

### response
~~~
HTTP/1.1 200 
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 19 Sep 2018 11:45:12 GMT

{
  "id": 2,
  "title": "스페인 너는 자유다",
  "author": "손미나",
  "rentable": true,
  "links": [
    {
      "rel": "self",
      "href": "http://localhost:8080/api/books/2"
    }
  ],
  "releaseDate": "2006-07-28",
  "pageNumber": 10,
  "weight": 15,
  "deleted": false
}
~~~


### 도서 조회
메소드 | 경로 
|----- | ----------- | 
| GET|  /api/books/{id}| 

### response
~~~
HTTP/1.1 200 
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 19 Sep 2018 11:45:12 GMT

{
  "id": 2,
  "title": "스페인 너는 자유다",
  "author": "손미나",
  "rentable": true,
  "links": [
    {
      "rel": "self",
      "href": "http://localhost:8080/api/books/2"
    }
  ],
  "releaseDate": "2006-07-28",
  "pageNumber": 10,
  "weight": 15,
  "deleted": false
}
~~~


### 도서 검색
메소드 | 경로 
|----- | ----------- | 
| GET|  /api/books?{queryString}| 

| queryString|  searchType=title&content=스페인|
|---|---|

### response
~~~
HTTP/1.1 200 
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 19 Sep 2018 11:47:35 GMT

{
  "books": [
    {
      "id": 2,
      "title": "스페인 너는 자유다",
      "author": "손미나",
      "rentable": true,
      "links": [
        {
          "rel": "self",
          "href": "http://localhost:8080/api/books/2"
        }
      ],
      "releaseDate": "2006-07-28",
      "pageNumber": 10,
      "weight": 15,
      "deleted": false
    }
  ]
}
~~~


### 대여 도서 조회
메소드 | 경로 
|----- | ----------- | 
| GET|  /api/books/users/{id}| 

### response
~~~
HTTP/1.1 200 
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 19 Sep 2018 11:51:21 GMT

{
  "books": [
    {
      "id": 2,
      "title": "스페인 너는 자유다",
      "author": "손미나",
      "rentable": false,
      "links": [
        {
          "rel": "self",
          "href": "http://localhost:8080/api/books/2"
        },
        {
          "rel": "render",
          "href": "http://localhost:8080/api/users/1"
        }
      ],
      "releaseDate": "2006-07-28",
      "pageNumber": 10,
      "weight": 15,
      "deleted": false
    },
    {
      "id": 3,
      "title": "여행의 기술",
      "author": "알랭 드 보통",
      "rentable": false,
      "links": [
        {
          "rel": "self",
          "href": "http://localhost:8080/api/books/3"
        },
        {
          "rel": "render",
          "href": "http://localhost:8080/api/users/1"
        }
      ],
      "releaseDate": "2011-12-10",
      "pageNumber": 328,
      "weight": 470,
      "deleted": false
    }
  ]
}
~~~

---