## Base URL
`/main`

## 메인 페이지
### Request
* URL   
  `/`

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
