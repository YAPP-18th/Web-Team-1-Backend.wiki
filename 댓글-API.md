## Base URL
`/comments`

## 댓글 등록 및 수정

### Request
* URL   
  `/`

* Method  
  `POST`

* Headers
```yml
{
   "access_token": "..."
}
```

* Body
```yml
{
  "idx": 123,
  "content": "...",
  "post": {
    "idx": 321
  }
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| idx | Long | 댓글 인덱스 | 123 | O(수정시에만) |
| content | String | 댓글 내용 | "..." | O |
| post.idx | Long | 댓글 달 회고 글 인덱스 | "..." | O |

### Response

* Success Body
```yml
{
  "result": {
    "type": "comment",
    "idx": 123,
    "status": 200,
    "success": true,
    "message": "댓글 등록/수정 성공",
  },
  "error": null
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| result.type | String | 데이터 타입 | "comment | O |
| result.idx | Long | 댓글 인덱스 | 123 | O |
| result.status | Integer | HTTP status code | 200 | O |
| result.success | Boolean | 요청 성공 여부 | false | O |
| result.message | String | 응답 메시지 | "회고 글 조회 성공" | |




* Fail Body
```yml
{
  "result": null,
  "error": {
    "type": "post",
    "status": 500,
    "message": "서버 내부 에러"
  }
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| error.type | String | 데이터 타입 | "post" | O |
| error.status | Integer | HTTP status code | 500 | O |
| error.message | String | 결과 메시지 | "서버 내부 에러" |  |

## 댓글 리스트 불러오기
무한 스크롤?

한번에 불러오는게 나을까요

limit을 주면 나눠서 불러오는게 나을까요

### Request
* URL   
  `/list`

* Method  
  `GET`

* **Query Params**

| Param | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| postIdx | Long | 회고 글 인덱스 | 409 | O |

* Headers
```yml
{
   "access_token": "..."
}
```

### Response

* Success Body
```yml
{
  "result": {
    "type": "comment",
    "status": 200,
    "message": "댓글 리스트 조회 성공",
    "data": [ {
      "idx": 10000,
      "content": "많은 도움이 되는 글이네요.",
      "user": {
        "idx": 1234,
        "nickname": "라이언",
        "picture": "..."
      }
    }, {
      "idx": 10005,
      "content": "좋은 교훈 얻어갑니다!",
      "user": {
        "idx": 1234,
        "nickname": "무지",
        "picture": "..."
      }
    },
        ...
    ]
  },
  "error": null
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| result.type | String | 데이터 타입 | "comment | O |
| result.status | Integer | HTTP status code | 200 | O |
| result.message | String | 응답 메시지 | "회고 글 조회 성공" | |
| data.idx | Long | 댓글 인덱스 | 10000 | O |
| data.content | String | 댓글 내용 | "많은 도움이 되는 글이네요." | O |
| data.user.idx | Long | 댓글 작성자 인덱스 | 1234 | O |
| data.user.nickname | String | 댓글 작성자 닉네임 | "라이언" | O |
| data.user.picture | String | 댓글 작성자 프로필 이미지 URL | "..." | O |


* Fail Body
```yml
{
  "result": null,
  "error": {
    "type": "post",
    "status": 500,
    "message": "서버 내부 에러"
  }
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| error.type | String | 데이터 타입 | "post" | O |
| error.status | Integer | HTTP status code | 500 | O |
| error.message | String | 결과 메시지 | "서버 내부 에러" |  |

## 댓글 불러오기

### Request
* URL   
  `/:idx`

* Method  
  `GET`

* Headers
```yml
{
   "access_token": "..."
}
```

### Response

* Success Body
```yml
{
  "result": {
    "type": "comment",
    "status": 200,
    "message": "댓글 리스트 조회 성공",
    "data": {
      "idx": 10000,
      "content": "많은 도움이 되는 글이네요.",
      "user": {
        "idx": 1234,
        "nickname": "라이언",
        "picture": "..."
      }
    }
  },
  "error": null
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| result.type | String | 데이터 타입 | "comment | O |
| result.status | Integer | HTTP status code | 200 | O |
| result.message | String | 응답 메시지 | "회고 글 조회 성공" | |
| data.idx | Long | 댓글 인덱스 | 10000 | O |
| data.content | String | 댓글 내용 | "많은 도움이 되는 글이네요." | O |
| data.user.idx | Long | 댓글 작성자 인덱스 | 1234 | O |
| data.user.nickname | String | 댓글 작성자 닉네임 | "라이언" | O |
| data.user.picture | String | 댓글 작성자 프로필 이미지 URL | "..." | O |


* Fail Body
```yml
{
  "result": null,
  "error": {
    "type": "post",
    "status": 500,
    "message": "서버 내부 에러"
  }
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| error.type | String | 데이터 타입 | "post" | O |
| error.status | Integer | HTTP status code | 500 | O |
| error.message | String | 결과 메시지 | "서버 내부 에러" |  |