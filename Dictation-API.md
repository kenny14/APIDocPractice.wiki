#### Contents

- [관리자](#1-관리자)
  - [생성](#11-생성)
  - [로그인](#12-로그인)
- [이미지 처리](#2-이미지-처리)
  - [텍스트 감지](#21-텍스트-감지)
- [카테고리](#3-카테고리)
- [문제](#4-문제)

## 1. 관리자

### 1.1. 생성
관리자 생성

### 요청

```
POST /api/admins
```
With the following parameters:

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `email`     | string   | required   | 이메일 |
| `password`         | string   | required   | 비밀번호 |
| `name`         | string   | required   | 이름 |
| `phone`         | string   | required   | 폰번호 |
| `group`         | string   | required   | 소속 |
| `level`         | string   | required   | 권한(Super:90, Admin:60, None:0) |

### 응답
If successful response:

```
HTTP/1.1 201 OK
Content-Type: application/json; charset=utf-8

{
  "code": "00",
  "message": "관리자 생성에 성공했습니다."
}
```
### 1.2. 로그인
관리자 인증

### 요청

```
GET /api/auth/login
```
With the following parameters:

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `email`     | string   | required   | 이메일 |
| `password`         | string   | required   | 비밀번호 |

### 응답
If successful, you will receive back an access token response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "code": "00",
  "message": "로그인이 성공했습니다.",
  "token" : {{token}}
}
```

## 2. 이미지 처리
이미지 처리

### 2.1. 텍스트 감지
이미지 업로드 후 텍스트 감지

### 요청

```
POST /images:annotate
```
With the following parameters:

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `content`     | string   | required   | Base64 이미지 |

### 응답
If successful response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "responses":
    {
      "code": "00",
      "message": "텍스트 감지에 성공했습니다.",
      "text": {{text}}
    }
}
```

## 3. 카테고리

### 3.1. 카테고리 만들기

```
POST /api/categorys
```

Header:
```
x-access-token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1OThkZGI2MzIyYWMxMDExZTA3MDJjYjAiLCJ1c2VybmFtZSI6InRlc3QxIiwibmFtZSI6InRlc3QxIiwiZW1haWwiOiIiLCJpYXQiOjE1MDQ3MzI2NzcsImV4cCI6MTUwNDgxOTA3N30.4eG2zGpSeY2XezKB4Djf6usy7DdygIybR1VKUBj-ScE
```

With the following parameters:

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `adminId`     | string   | required   | 관리자 고유번호 |
| `name`         | string   | required   | 카테고리 명 |

### 응답
If successful response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "code": "00",
  "message": "카테고리 만들기에 성공했습니다."
}
```
### 3.2. 카테고리 수정

```
PUT /api/categorys/:categoryId
```

Header:
```
x-access-token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1OThkZGI2MzIyYWMxMDExZTA3MDJjYjAiLCJ1c2VybmFtZSI6InRlc3QxIiwibmFtZSI6InRlc3QxIiwiZW1haWwiOiIiLCJpYXQiOjE1MDQ3MzI2NzcsImV4cCI6MTUwNDgxOTA3N30.4eG2zGpSeY2XezKB4Djf6usy7DdygIybR1VKUBj-ScE
```

With the following parameters:

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `adminId`     | string   | required   | 관리자 고유번호 |
| `name`         | string   | required   | 카테고리 명 |

### 응답
If successful response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "code": "00",
  "message": "카테고리 수정에 성공했습니다."
}
```

### 3.3. 카테고리 삭제

```
DELETE /api/categorys/:categoryId
```

Header:
```
x-access-token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1OThkZGI2MzIyYWMxMDExZTA3MDJjYjAiLCJ1c2VybmFtZSI6InRlc3QxIiwibmFtZSI6InRlc3QxIiwiZW1haWwiOiIiLCJpYXQiOjE1MDQ3MzI2NzcsImV4cCI6MTUwNDgxOTA3N30.4eG2zGpSeY2XezKB4Djf6usy7DdygIybR1VKUBj-ScE
```

### 응답
If successful response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "code": "00",
  "message": "카테고리 삭제에 성공했습니다."
}
```

### 3.4. 카테고리 목록

```
GET /api/categorys
```

### 응답
If successful response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "code": "00",
  "message": "카테고리 조회에 성공했습니다.",
  "categorys": []
}
```

## 4. 문제

### 4.1. 문제 만들기

```
POST /api/category/:categoryId/questions
```

Header:
```
x-access-token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1OThkZGI2MzIyYWMxMDExZTA3MDJjYjAiLCJ1c2VybmFtZSI6InRlc3QxIiwibmFtZSI6InRlc3QxIiwiZW1haWwiOiIiLCJpYXQiOjE1MDQ3MzI2NzcsImV4cCI6MTUwNDgxOTA3N30.4eG2zGpSeY2XezKB4Djf6usy7DdygIybR1VKUBj-ScE
```

With the following parameters:

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `adminId`     | string   | required   | 관리자 고유번호 |
| `name`         | string   | required   | 문제 명 |

### 응답
If successful response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "code": "00",
  "message": "문제 만들기에 성공했습니다."
}
```

### 4.2. 문제 수정

```
PUT /api/category/:categoryId/questions/:questionId
```

Header:
```
x-access-token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1OThkZGI2MzIyYWMxMDExZTA3MDJjYjAiLCJ1c2VybmFtZSI6InRlc3QxIiwibmFtZSI6InRlc3QxIiwiZW1haWwiOiIiLCJpYXQiOjE1MDQ3MzI2NzcsImV4cCI6MTUwNDgxOTA3N30.4eG2zGpSeY2XezKB4Djf6usy7DdygIybR1VKUBj-ScE
```

With the following parameters:

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `adminId`     | string   | required   | 관리자 고유번호 |
| `name`         | string   | required   | 문제 명 |

### 응답
If successful response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "code": "00",
  "message": "문제 수정에 성공했습니다."
}
```

### 4.3. 문제 삭제

```
DELETE /api/categorys/:categoryId/questions/:questionId
```

Header:
```
x-access-token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1OThkZGI2MzIyYWMxMDExZTA3MDJjYjAiLCJ1c2VybmFtZSI6InRlc3QxIiwibmFtZSI6InRlc3QxIiwiZW1haWwiOiIiLCJpYXQiOjE1MDQ3MzI2NzcsImV4cCI6MTUwNDgxOTA3N30.4eG2zGpSeY2XezKB4Djf6usy7DdygIybR1VKUBj-ScE
```

### 응답
If successful response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "code": "00",
  "message": "문제 삭제에 성공했습니다."
}
```

### 4.4. 문제 목록

```
GET /api/category/:categoryId/questions
```

### 응답
If successful response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "code": "00",
  "message": "문제 목록 조회에 성공했습니다.",
  "questions": []
}
```