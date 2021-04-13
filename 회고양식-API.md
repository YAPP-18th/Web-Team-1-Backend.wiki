## Base URL
`/template`

## 템플릿 리스트 불러오기
### Request
* URL   
  `/list`

* Method  
  `GET`

* Headers
```yml
{
   "access_token": "..."
}
```

* **Query Params**

|Param|Type|Description|Example|Required|
| ----- | ---- | ----------- | ------- | -------- |
|  |  |  |  | O |

### Response

* Success Body
```yml
{
  "result": {
    "type": "template",
    "status": 200,
    "message": "회고 양식 리스트 조회 성공",
    "data": [
      {
        "idx": 1,
        "name": "4F"
      },
      {
        "idx": 2,
        "name": "DAKI"
      },
        ...
    ]
  },
  "error": null
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| result.type | String | 데이터 타입 | "template" | O |
| result.status | Integer | HTTP status code | 200 | O |
| result.message | String | 결과 메시지 | "회고 양식 리스트 조회 성공" |  |
| result.data.idx | Long | 회고 양식 인덱스 | 1 | O |
| result.data.name | String | 회고 양식 이름 | "4F" | O |


* Fail Body
```yml
{
  "result": null,
  "error": {
    "type": "template",
    "status": 500,
    "message": "서버 내부 에러"
  }
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| error.type | String | 데이터 타입 | "template" | O |
| error.status | Integer | HTTP status code | 500 | O |
| error.message | String | 결과 메시지 | "서버 내부 에러" |  |

## 개별 템플릿 불러오기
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
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| access_token | String | 액세스 토큰 | ... | O |
* Body
```yml
{
  "template_idx": "1"
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| template_idx | Long | 회고 양식 인덱스 | 1 | O |

### Response

* Success Body
```yml
{
  "result": {
    "type": "template",
    "status": 200,
    "message": "회고 양식 조회 성공",
    "data":
    {
      "idx": 1,
      "name": "4F"
      "content": "..."
    }
  },
  "error": null
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| result.type | String | 데이터 타입 | "template" | O |
| result.status | Integer | HTTP status code | 200 | O |
| result.message | String | 결과 메시지 | "회고 양식 조회 성공" |  |
| result.data.idx | Long | 회고 양식 인덱스 | 1 | O |
| result.data.name | String | 회고 양식 이름 | "4F" | O |
| result.data.name | String | 회고 양식 컨텐츠 | "..." | O |


* Fail Body
```yml
{
  "result": null,
  "error": {
    "type": "template",
    "status": 404,
    "message": "존재하지 않는 회고 양식입니다."
  }
}
```
| Field | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| error.type | String | 데이터 타입 | "template" | O |
| error.status | Integer | HTTP status code | 404 | O |
| error.message | String | 결과 메시지 | "존재하지 않는 회고 양식입니다." |  |
| error.status | Integer | HTTP status code | 500 | O |
| error.message | String | 결과 메시지 | "서버 내부 에러" |  |

