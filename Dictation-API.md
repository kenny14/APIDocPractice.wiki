#### Contents

- [관리자](#1-관리자)
  - [회원가입](#11-회원가입)
  - [로그인](#12-로그인)
- [이미지 처리](#2-이미지-처리)
  - [텍스트 감지](#21-텍스트-감지)
- [카테고리](#3-카테고리)
- [문제](#4-문제)

## 1. 사용자
사용자 관리 기능

### 1.1. 회원가입
사용자 정보 생성

### 요청

```
POST /user/signup
```
With the following parameters:

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `email`     | string   | required   | 이메일 |
| `password`         | string   | required   | 비밀번호 |
| `token`         | string   | required   | 토큰 |

### 응답
If successful response:

```
HTTP/1.1 201 OK
Content-Type: application/json; charset=utf-8

{
  "code": "00",
  "message": "회원가입이 성공했습니다."
}
```
### 1.2. 로그인
사용자 인증

### 요청

```
GET /user/signin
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
### 1.3. 로그인 토큰
사용자 토큰 인증

### 요청

```
GET /user/signin/:token
```
With the following parameters:

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `token`     | string   | required   | 토큰 |
### 응답
If successful response:

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "code": "00",
  "message": "로그인이 성공했습니다.",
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