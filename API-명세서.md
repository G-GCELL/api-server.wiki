> **개발 진행하며 Postman으로 문서화 예정**

# v0.1

#### 공통 Response Body

| Field | Type | Description |
|-------|------|-------------|
| success | Boolean | 요청 성공 여부 |
| response | Object | 응답 데이터 |
| error | Object | 요청 실패 시 에러 메시지 및 에러 코드 |

## 엑셀 파일 생성

#### Request URI

```
POST HOST/excels
```

#### Request Header

```
Authorization : Bearer <token>
```

#### Request Body

| Field | Type | Description |
|-------|------|-------------|
| fileName | String | 파일 이름 |
| inAccountId | String[ ] | 사용자 계정 ID |
| notAccountId | String[ ] | 사용자 계정 ID |
| inProductCode | String[ ] | 상품 코드 |
| notProductCode | String[ ] | 상품 코드 |
| startDate | Datetime | 시작 일자 |
| endDate | Datetime | 종료 일자 |
| costMin | String | 비용 |
| costMax | String | 비용 |

#### Example Response

```
{
  "success" : true,
  "response" : "HOST/excels/:id",
  "error" : null
}
```

## 엑셀 파일 다운로드

#### Request URI

```
GET HOST/excels/{id}
```

#### Request Header

```
Authorization : Bearer <token>
```

#### Path Variable

| Variable | Type | Description |
|----------|------|-------------|
| id | Long | 사용자-파일 ID |

#### Example Response

```
Byte[](엑셀 파일)
```

## 엑셀 파일 목록 조회

#### Request URI

```
GET HOST/excels
```

#### Request Header

```
Authorization : Bearer <token>
```

#### Query Parameter

| Parameter | Description |
|-----------|-------------|
| inId | 파일 ID(in) |
| notId | 파일 ID(not-in) |
| equalName | 파일 이름(equal) |
| likeName | 파일 이름(like) |
| minCreatedAt | 파일 생성 일자(min) |
| maxCreatedAt | 파일 생성 일자(max) |
| isDeleted | 파일 삭제 여부 |
| page | 페이지 오프셋 |
| size | 페이지 당 데이터 개수 |
| sort | 정렬 기준 컬럼 |
| direction | 정렬 방향 |

#### Example Response

```
{
  "success" : true,
  "response" : [
            {
               "id" : Long,
               "fileName" : String,
               "is_deleted" : Boolean,
               "created_at" : Datetime
            }
               ],
  "error" : null
}
```

## 엑셀 파일 이름 변경

#### Request URI

```
PATCH HOST/excels/{id}
```

#### Request Header

```
Authorization : Bearer <token>
```

#### Path Variable

| Variable | Type | Description |
|----------|------|-------------|
| id | Long | 사용자-파일 ID |

#### Request Body

| Field | Type | Description |
|-------|------|-------------|
| fileName | String | 변경하려는 파일 이름 |

#### Example Response

```
{
  "success" : true,
  "response" : {
           "id" : Long,
           "fileName" : String,
           "is_deleted" : Boolean,
           "created_at" : Datetime
  },
  "error" : null
}
```

## 엑셀 파일 삭제

#### Request URI

```
DELETE HOST/excels/{id}
```

#### Request Header

```
Authorization : Bearer <token>
```

#### Path Variable

| Variable | Type | Description |
|----------|------|-------------|
| id | Long | 사용자-파일 ID |

#### Example Response

```
{
  "success" : true,
  "response" : null,
  "error" : null
}
```

## 회원가입

#### Request URI

```
POST HOST/users
```

#### Request Body

| Field | Type | Description |
|-------|------|-------------|
| email | String | 사용자 이메일 |
| password | String | 사용자 비밀번호 |
| name | String | 사용자 이름 |

#### Example Response

```
{
  "success" : true,
  "response" : null,
  "error" : null
}
```

## 로그인

#### Request URI

```
POST HOST/users/auth
```

#### Request Body

| Field | Type | Description |
|-------|------|-------------|
| email | String | 사용자 이메일 |
| password | String | 사용자 비밀번호 |

#### Example Response

```
{
  "success" : true,
  "response" : {
           "token" : String
  },
  "error" : null
}
```