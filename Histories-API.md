## Histories API
### 도서 관리 내역 조회
메소드 | 경로 
|----- | ----------- | 
| GET  |  /api/books/histories/{id}| 

### response
~~~
HTTP/1.1 200 
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 19 Sep 2018 11:58:59 GMT

{
  "userId": 1,
  "bookId": 1,
  "historyType": "등록",
  "createDate": "2018.09.19"
}
~~~


### 도서 관리 내역 검색
메소드 | 경로 
|----- | ----------- | 
| GET  |  /api/books/histories/{queryString}| 

| queryString|  searchType=user&id=1
|---|---|
### response
~~~
HTTP/1.1 200 
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 19 Sep 2018 12:00:07 GMT

{
  "histories": [
    {
      "userId": 1,
      "bookId": 1,
      "historyType": "등록",
      "createDate": "2018.09.19"
    },
    {
      "userId": 1,
      "bookId": 1,
      "historyType": "수정",
      "createDate": "2018.09.19"
    },
    {
      "userId": 1,
      "bookId": 1,
      "historyType": "수정",
      "createDate": "2018.09.19"
    },
    {
      "userId": 1,
      "bookId": 1,
      "historyType": "삭제",
      "createDate": "2018.09.19"
    },
    {
      "userId": 1,
      "bookId": 2,
      "historyType": "등록",
      "createDate": "2018.09.19"
    },
    {
      "userId": 1,
      "bookId": 2,
      "historyType": "대여",
      "createDate": "2018.09.19"
    },
    {
      "userId": 1,
      "bookId": 2,
      "historyType": "반납",
      "createDate": "2018.09.19"
    },
    {
      "userId": 1,
      "bookId": 2,
      "historyType": "대여",
      "createDate": "2018.09.19"
    },
    {
      "userId": 1,
      "bookId": 3,
      "historyType": "등록",
      "createDate": "2018.09.19"
    },
    {
      "userId": 1,
      "bookId": 3,
      "historyType": "대여",
      "createDate": "2018.09.19"
    }
  ],
  "size": 10
}
~~~

---