## Base URL
`/posts`

## 회고 글 등록 및 수정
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
  "idx": 321,
  "category": "개발",
  "template":{
    "idx" : 1,
    "template_name": "4F"
  },
  "title": "1일 1알고리즘 실천 일기",
  "content": "..."
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| idx | Long | 회고 글 인덱스 | 321 | O(수정시에만) |
| category | String | 회고 글 카테고리 | "개발" | O |
| template.idx | Long | 템플릿 인덱스 | 1 | O |
| template.template_name | String | 템플릿 이름 | "4F" | O |
| title | String | 회고 글 제목 | "1일 1알고리즘 실천 일기" | O |
| content | String | 회고 글 내용 | "..." | O |

### Response

* Success Body
```yml
{
  "result": {
    "type": "post",
    "idx": 169,
    "status": 200,
    "success": true,
    "message": "회고 글 등록/수정 성공",
  },
  "error": null
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| result.type | String | 데이터 타입 | "post" | O |
| result.idx | Long | 회고 글 인덱스 | 169 | O |
| result.status | Integer | HTTP status code | 200 | O |
| result.success | Boolean | 요청 성공 여부 | false | O |
| result.message | String | 응답 메시지 | "회고 글 등록/수정 성공" | |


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

## 회고 글 목록 불러오기
무한 스크롤

홈 첫화면 게시글 수 20개 - 스크롤 할때마다 20개씩 추가

### Request
* URL   
  `/list`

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
  "category": "dev", "design", "plan", "marketing"
  "limit": 20 (+20)
}
```

### Response

* Success Body
```yml
{
  "result": {
    "type": "post",
    "status": 200,
    "success": true,
    "message": "회고 글 조회 성공",
    "data": [ {
      "idx": 1,
      "category": "개발",
      "template":{
        "idx" : 1,
        "template_name": "4F"
      },
      "title": "1일 1알고리즘 실천 일기",
      "content": "...",
      "view": 326,
      "user": {
        "idx": 40,
        "nickname": "프로도",
        "picture": "...",
        "job": "..."
      }
    }, {
      "idx": 2,
      "category": "개발",
      "template":{
        "idx" : 2,
        "template_name": "PSI"
      },
      "title": "테스트 주도 개발을 도입하고 나서...",
      "content": "...",
      "view": 326,
      "user": {
        "idx": 56,
        "nickname": "라이언",
        "picture": "...",
        "job": "..."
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
| result.type | String | 데이터 타입 | "post" | O |
| result.status | Integer | HTTP status code | 200 | O |
| result.success | Boolean | 요청 성공 여부 | false | O |
| result.message | String | 응답 메시지 | "회고 글 조회 성공" | |
| data.idx | Long | 회고 글 인덱스 | 1 | O |
| data.category | String | 회고 글 카테고리 | "개발" | O |
| data.template.idx | Long | 템플릿 인덱스 | 1 | O |
| data.template.template_name | String | 템플릿 이름 | "4F" | O |
| data.title | String | 회고 글 제목 | "1일 1알고리즘 실천 일기" | O |
| data.content | String | 회고 글 내용 | "..." | O |
| data.view | Integer | 회고 글 조회수 | 326 | O |
| data.user.idx | Long | 회고 글 작성자 인덱스 | 40 | O |
| data.user.nickname | String | 회고 글 작성자 닉네임 | "프로도" | O |
| data.user.picture | String | 회고 글 작성자 프로필 이미지 URL | "..." |  |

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

## 회고 글 불러오기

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
    "type": "post",
    "status": 200,
    "success": true,
    "message": "회고 글 조회 성공",
    "data": {
      "idx": 1,
      "category": "디자인",
      "template":{
        "idx" : 3,
        "template_name": "DAKI"
      },
      "title": "이번 주 디자인을 하며 느낀 것들",
      "content": "...",
      "view": 326
      "user": {
          "idx": 55,
          "nickname": "어피치",
          "picture": "...",
          "job": "..."
        }
    }
    "error": null
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| result.type | String | 데이터 타입 | "post" | O |
| result.status | Integer | HTTP status code | 200 | O |
| result.success | Boolean | 요청 성공 여부 | false | O |
| result.message | String | 응답 메시지 | "회고 글 조회 성공" | |
| data.idx | Long | 회고 글 인덱스 | 1 | O |
| data.category | String | 회고 글 카테고리 | "디자인" | O |
| data.template.idx | Long | 템플릿 인덱스 | 1 | O |
| data.template.template_name | String | 템플릿 이름 | "DAKI" | O |
| data.title | String | 회고 글 제목 | "이번 주 디자인을 하며 느낀 것들" | O |
| data.content | String | 회고 글 내용 | "..." | O |
| data.view | Integer | 회고 글 조회수 | 326 | O |
| data.user.idx | Long | 회고 글 작성자 인덱스 | 55 | O |
| data.user.nickname | String | 회고 글 작성자 닉네임 | "어피치" | O |
| data.user.picture | String | 회고 글 작성자 프로필 이미지 URL | "..." |  |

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

## 회고 글 작성 페이지
### Request
* URL   
  `/write`

* Method  
  `GET`

* **Query Params**

| Param | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| template | String | 회고 글 양식 | "4F" |  |

* Headers
```yml
{
   "access_token": "..."
}
```

### Response

template API를 분리해야 할까요?

* Success Body
```yml
{
  "result": {
    "type": "post",
    "status": 200,
    "success": true,
    "message": "회고 글 작성 페이지 요청 성공",
    "data": {
      "template":[{
        "idx" : 1,
        "template_name": "4F",
      },{
        "idx" : 2,
        "template_name": "PSI",
      },{
        "idx" : 3,
        "template_name": "내 양식",
      },
         ...
      ]
    }
    "error": null
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| result.type | String | 데이터 타입 | "post" | O |
| result.status | Integer | HTTP status code | 200 | O |
| result.success | Boolean | 요청 성공 여부 | false | O |
| result.message | String | 응답 메시지 | "회고 글 조회 성공" | |
| data.idx | Long | 회고 글 인덱스 | 1 | O |
| data.category | String | 회고 글 카테고리 | "디자인" | O |
| data.title | String | 회고 글 제목 | "이번 주 디자인을 하며 느낀 것들" | O |
| data.content | String | 회고 글 내용 | "..." | O |
| data.view | Integer | 회고 글 조회수 | 326 | O |
| data.user.idx | Long | 회고 글 작성자 인덱스 | 55 | O |
| data.user.nickname | String | 회고 글 작성자 닉네임 | "어피치" | O |
| data.user.picture | String | 회고 글 작성자 프로필 이미지 URL | "..." |  |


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
| error.message | String | 결과 메시지 | "서버 내부 에러" |  | |

## 회고 글 수정 페이지

회고 글 데이터는 GET /posts/:idx 해서 가져오면 될 듯합니다.

### Request
* URL   
  `/:idx/update`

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
   "this-json": "looks awesome...",
   "some": "json",
   "test": "test"
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| result.status | Integer | HTTP status code | 200 | O |


* Fail Body
```yml
{
   "this-json": "looks awesome...",
   "some": "json",
   "test": "test"
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| error.status | Integer | HTTP status code | 500 | O |