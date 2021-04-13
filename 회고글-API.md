## Base URL
`/post`

## 게시글 목록 불러오기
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

## 회고 글 작성 페이지
### Request
* URL   
  `/write`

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


## 회고 글 작성
### Request
* URL   
  `/write`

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
  "this-json": "looks awesome...",
  "some": "json",
  "test": "test"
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

## 회고 글 수정 페이지
### Request
* URL   
  `/update`

* Method  
  `GET`

* Headers
```yml
{
   "access_token": "..."
}
```

* **Query Params**

| Param | Type | Description | Example | Required |
| ----- | ---- | ----------- | ------- | -------- |
| postIdx | Long | 회고 글 인덱스 | 1 | O |
| postNum | Long | 회고 글 인덱스 | 1 | O |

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


## 회고 글 수정
### Request
* URL   
  `/update`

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
  "this-json": "looks awesome...",
  "some": "json",
  "test": "test"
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
