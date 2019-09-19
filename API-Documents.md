#### Contents

- [사용자](#1-사용자)
  - [회원가입](#11-회원가입)
  - [로그인](#12-로그인)

## 1. 사용자
사용자 관리 기능

### 1.1. 회원가입
사용자 정보 생성

### 요청

```
POST /user
```
With the following parameters:

| Parameter       | Type     | Required?  | Description                                     |
| -------------   |----------|------------|-------------------------------------------------|
| `email`     | string   | required   | 이메일 |
| `password`         | string   | required   | 비밀번호 |
| `token`         | string   | required   | 토큰 |

### 응답

### 1.2. 로그인
사용자 인증

### 요청

```
GET /users/:id
```

### 응답


