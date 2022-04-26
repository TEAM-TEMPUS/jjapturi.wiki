# 목차
## 회원
|Method|URI|Description|
|:--|:--|:--|
|POST|/crud/members/registration.jsp|[회원 등록](#회원-등록)|
|POST|/crud/members/edit.jsp|[회원 수정](#회원-수정)|
|GET|/crud/members/inquery.jsp|[회원 조회](#회원-조회)|
---
# Description

## 회원 등록
- `POST /crud/members/registration.jsp`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|nickname|String|query|-|
|id|String|query|로그인 아이디|
|password|String|query|-|
|address|String|query|-|
|email|String|query|-|
|phoneNumber|String|query|-|
### Responses
#### 200 OK

## 회원 수정
- `POST /crud/members/edit.jsp`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|nickname|String|query|-|
|id|String|query|로그인 아이디. 로그인한 회원이 맞는지 확인하는 용도.|
|password|String|query|-|
|address|String|query|-|
|email|String|query|-|
|phoneNumber|String|query|-|

### Responses
#### 200 OK

## 회원 조회
- `GET /crud/members/inquery.jsp`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|memberId|Long|query|회원 고유 번호|
### Responses
#### 200 OK
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|nickname|String|query|-|
|id|String|query|로그인 아이디|
|password|String|query|-|
|address|String|query|-|
|email|String|query|-|
|phoneNumber|String|query|-|
```json
{
  "nickname": "JunYoungC",
  "id": "chlwnsdud111",
  "password": "qwer1234",
  "address": "서울특별시 강남구 테헤란로",
  "email": "wnsdud121@naver.com",
  "phoneNumber": "010-1111-2222"
}
```