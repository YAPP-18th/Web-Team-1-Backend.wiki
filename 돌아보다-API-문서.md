# /home

## GET /
### 홈페이지
* Request Headers
```yml
{
   "this-json": "looks awesome...",
   "some": "json",
   "test": "test"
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

# /auth

## POST /google/login or /google/signin
### 로그인  
* Request Headers
```yml
```
* Request Body
```yml
```
* Response Body
```yml
```
* Response Code  
`200`, `500`


## GET /google/register or /google/signup
### 회원가입 페이지  
* Request Headers
```yml
```
* Request Body
```yml
```
* Response Body
```yml
```
* Response Code  
`200`, `500`

## POST /google/register or /google/signup
### 회원가입 데이터 전송  
* Request Headers
```yml
```
* Request Body
```yml
```
* Response Body
```yml
```
* Response Code  
`200`, `500`


# /post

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
```
* Request Body
```yml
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
```
* Request Body
```yml
```
* Response Body
```yml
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
```
* Request Body
```yml
```
* Response Body
```yml
```
* Response Code  
`200`, `500`


# /mypage
## GET /
### 마이페이지
* Request Headers
```yml
```
* Request Body
```yml
```
* Response Body
```yml
```
* Response Code  
`200`, `500`


## POST /mypage/changeProfile
### 마이페이지 수정 데이터 전송
* Request Headers
```yml
```
* Request Body
```yml
```
* Response Body
```yml
```
* Response Code  
`200`, `500`


## POST /mypage/withdraw
### 회원 탈퇴
* Request Headers
```yml
```
* Request Body
```yml
```
* Response Body
```yml
```
* Response Code  
`200`, `500`

## If use AJAX..
## POST /mypage/changeName
### 마이페이지 이름 수정 데이터 전송
* Request Headers
```yml
```
* Request Body
```yml
```
* Response Body
```yml
```
* Response Code  
`200`, `500`

## POST /mypage/changeAboutMe
### 마이페이지 자기소개 수정 데이터 전송
* Request Headers
```yml
```
* Request Body
```yml
```
* Response Body
```yml
```
* Response Code  
`200`, `500`

## POST /mypage/changeImage
### 마이페이지 이미지 수정 데이터 전송
* Request Headers
```yml
```
* Request Body
```yml
```
* Response Body
```yml
```
* Response Code  
`200`, `500`

## POST /mypage/changeJob
### 마이페이지 직업 수정 데이터 전송
* Request Headers
```yml
```
* Request Body
```yml
```
* Response Body
```yml
```
* Response Code  
`200`, `500`
