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
| `client_id`     | string   | required   | The clientId we will supply you that identifies your integration. |
| `scope`         | string   | required   | The access that your integration is requesting, comma separated. Currently, there are three valid scope values, which are listed below. Most integrations should request `basicProfile` and `publishPost` |
| `state`         | string   | required   | Arbitrary text of your choosing, which we will repeat back to you to help you prevent request forgery. |
| `response_type` | string   | required   | The field currently has only one valid value, and should be `code`.  |
| `redirect_uri`  | string   | required   | The URL where we will send the user after they have completed the login dialog. This must exactly match one of the callback URLs you provided when creating your app. This field should be URL encoded. |

### 응답

### 1.2. 로그인
사용자 인증

### 요청

```
GET /users/:id
```

### 응답


