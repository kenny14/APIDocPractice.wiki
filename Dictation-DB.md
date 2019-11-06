#### Contents

- [관리자](#1-관리자)
- [관리자 세션](#2-세션)
- [카테고리](#3-카테고리)
  - [문제](#3.1-문제)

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
| `createAt`         | Date   | 생성시간 |

example:

```
{
	"_id": "5dc0d7e30c3870403d74183b",
	"email": "test@gmail.com",
	"password": "test",
	"name": "테스터",
	"phone": "010-9999-9999",
	"group": "테스트학원",
	"level": 90,
	"createAt": "2019-11-04T15:00:00.000Z"
}
```
## 2. 관리자 세션
### Session

| Name       | Type     | Description                                     |
| -------------   |----------|-------------------------------------------------|
| `_id`     | ObjectId   | 고유번호 |
| `admin`         | ObjectId   | 관리자 고유번호 |
| `token`         | String   | 토큰 |
| `createAt`         | Date   | 생성시간 |

example:

```
{
	"_id": "5dc0e1520c3870403d741841",
	"admin": "5dc0d7e30c3870403d74183b",
	"token": "A5",
	"createdAt": "2019-11-04T15:00:00.000Z"
}
```

## 3. 카테고리
### Category

| Name       | Type     | Description                                     |
| -------------   |----------|-------------------------------------------------|
| `_id`     | ObjectId   | 고유번호 |
| `name`         | String   | 카테고리 |
| `admin`         | ObjectId   | 등록관리자 고유번호 |
| `createAt`         | Date   | 생성시간 |

example:

```
{
	"_id": "5dc0dd010c3870403d74183e",
	"name": "시를 즐겨요",
	"admin": "5dc0d7e30c3870403d74183b",
	"createAt": "2019-11-04T15:00:00.000Z"
}
```

### 3.1. 문제
### Question

| Name       | Type     | Description                                     |
| -------------   |----------|-------------------------------------------------|
| `_id`     | ObjectId   | 고유번호 |
| `name`         | String   | 문제 |
| `category`         | ObjectId   | 카테고리 고유번호 |
| `admin`         | ObjectId   | 등록관리자 고유번호 |
| `createAt`         | Date   | 생성시간 |

example:

```
{
	"_id": "5dc0e4860c3870403d741843",
	"name": "연탄재 함부로 차지 마라",
	"category": "5dc0dd010c3870403d74183e",
	"admin": "5dc0d7e30c3870403d74183b",
	"createAt": "2019-11-04T15:00:00.000Z"
}
```