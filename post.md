## POST /post/list
### 글 목록 불러오기
무한 스크롤  

홈 첫화면 게시글 수 20개 - 스크롤 할때마다 20개씩 추가  

limit은 페이징 요청될 때마다 JSON으로 넘겨주자  

카테고리도 JSON으로!  

* Request Headers
```yml
```
* Request Body
```yml
{
   "category": "dev", "design", "plan", "marketing"
   "limit": 20 (+20)
}
```
* Response Body
```yml
```
* Response Code  
`200`, `500`


## GET /post/write
### 글 작성 페이지

* Request Headers
```yml
{
   "access_token": "..."
}
```
* Request Body
```yml
```
* Response Body
```yml
```
* Response Code  
`200`, `500`

## POST /post/write
### 글 작성 데이터 전송
* Request Headers

```yml
{
   "access_token": "..."
}
```
* Request Body
```yml
{
   "category": "..."
   "title": "..."
   "content": "..."
   "template_name": "..."
}
```
* Response Body
```yml
```
* Response Code  
`200`, `500`

## GET /post/update
### 작성 글 수정 페이지
* **QueryString**

| Parameter | Available value |  
|--|--|
| postIdx | Number(0, 1, 2 ...) |
| postNum | Number(0, 1, 2 ...) |

* Request Headers
```yml
{
   "access_token": "..."
}
```
* Request Body
```yml
```
* Response Body
```yml
{
   "category": "..."
   "title": "..."
   "content": "..."
   "template_name": "..."
}
```
* Response Code  
`200`, `500`

## POST /post/update/
### 작성 글 수정 데이터 전송
* **QueryString**

| Parameter | Available value |  
|--|--|
| postIdx | Number(0, 1, 2 ...) |
| postNum | Number(0, 1, 2 ...) |

* Request Headers
```yml
{
   "access_token": "..."
}
```
* Request Body
```yml
{
   "category": "..."
   "title": "..."
   "content": "..."
   "template_name": "..."
}
```
* Response Body
```yml
```
* Response Code  
`200`, `500`
