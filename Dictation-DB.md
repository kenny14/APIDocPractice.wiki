#### Contents

- [관리자](#1-관리자)
  - [관리자 세션](#11-세션)
- [카테고리](#2-카테고리)
- [문제](#3-문제)

## 1. 관리자
### Admin

| Name       | Type     | Description                                     |
| -------------   |----------|-------------------------------------------------|
| `_id`     | ObjectId   | 고유번호 |
| `email`         | String   | 이메일 |
| `password`         | String   | 비밀번호 |
| `name`         | String   | 관리자 이름 |
| `phone`         | String   | 관리자 폰번호 |
| `group`         | String   | 관리자 소속 |
| `level`         | Int32   | 관리자 권한 (Super:90, Admin:60, None:0) |
| `createAt`         | String   | 생성시간 |

example:

```
{
	"_id": "5dc0d7e30c3870403d74183b",
	"email": "haesun14@gmail",
	"password": "test",
	"name": "허경환",
	"phone": "010-7164-9947",
	"group": "토브학원",
	"level": 90,
	"createAt": "2019-11-04T15:00:00.000Z"
}
```
## 1.1. 관리자 세션

## 2. 카테고리
### Category

| Name       | Type     | Description                                     |
| -------------   |----------|-------------------------------------------------|
| `_id`     | ObjectId   | 고유번호 |
| `name`         | String   | 카테고리명 |
| `admin`         | ObjectId   | 등록 관리자 |
| `createAt`         | String   | 생성시간 |

example:

```
{
	"_id": "5dc0dd010c3870403d74183e",
	"name": "시를 즐겨요",
	"admin": "5dc0d7e30c3870403d74183b",
	"createAt": "2019-11-04T15:00:00.000Z"
}
```