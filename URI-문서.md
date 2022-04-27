> 버전 : [스프린트 1](https://github.com/TEAM-TEMPUS/tempus/milestone/1)

- HTTP form과 HTTP api를 혼용하여 사용하였다.
- 참고 자료
  - [REST API 제대로 알고 사용하기](https://meetup.toast.com/posts/92)
  - [What is REST](https://restfulapi.net/)
  - [REST API Reference](https://github.com/BoB10-SEDR/Server/wiki/REST-API-Reference)
  - [Boost-course Full-Stack Web Developer public Api](http://49.236.147.192:9090/swagger-ui.html#/%EC%98%88%EC%95%BD_API)
  - [인프런 HTTP 강의](https://www.inflearn.com/course/http-%EC%9B%B9-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC)
  - [URI 문서 ver.2](https://github.com/JunYoung-C/myproject1/wiki/URI-%EB%AC%B8%EC%84%9C-ver.2)
# 목차
## 회원
|Method|URI|Description|
|:--|:--|:--|
|POST|/crud/members/registration.jsp|[회원 등록](#회원-등록)|
|POST|/crud/members/edit.jsp|[회원 수정](#회원-수정)|
|GET|/crud/members/inquery.jsp|[회원 조회](#회원-조회)|
## 상품
|Method|URI|Description|
|:--|:--|:--|
|POST|/crud/products/registration.jsp|[상품 등록](#상품-등록)|
|POST|/crud/products/edit.jsp|[상품 수정](#상품-수정)|
|POST|/crud/products/deletion.jsp|[상품 삭제](#상품-삭제)|
|POST|/crud/products/stateChange.jsp|[상픔 상태 변경](#상품-상태-변경)|
## 댓글
|Method|URI|Description
|:--|:--|:--|
|POST|/crud/comments/registraion.jsp|[댓글 등록](#댓글-등록)|		
|POST|/crud/comments/edit.jsp|[댓글 수정](#댓글-수정)|
|POST|/crud/comments/deletion.jsp|[댓글 삭제](#댓글-삭제)|	
---
# Description
## 회원 등록
- `POST /crud/members/registration.jsp`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|nickname|String|form|-|
|id|String|form|로그인 아이디|
|password|String|form|-|
|address|String|form|-|
|email|String|form|-|
|phoneNumber|String|form|-|

### Responses
#### 200 OK

## 회원 수정
- `POST /crud/members/edit.jsp`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|nickname|String|form|-|
|id|String|form|로그인 아이디. 로그인한 회원이 맞는지 확인하는 용도.|
|password|String|form|-|
|address|String|form|-|
|email|String|form|-|
|phoneNumber|String|form|-|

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
|nickname|String|body|-|
|id|String|body|로그인 아이디|
|password|String|body|-|
|address|String|body|-|
|email|String|body|-|
|phoneNumber|String|body|-|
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
## 상품 등록
- `POST /crud/products/registration.jsp`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|storeImgName|String|form|이미지 업로드|
|title|String|form|-|
|category|String|form|-|
|tradingPlace|String|form|-|
|startDate|Date|form|-|
|endDate|Date|form|-|
|price|Int|form|-|
|description|String|form|-|

### Responses
#### 200 OK

## 상품 수정
- `POST /crud/products/edit.jsp`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|storeImgName|String|form|이미지 수정|
|title|String|form|-|
|category|String|form|-|
|tradingPlace|String|form|-|
|startDate|Date|form|-|
|endDate|Date|form|-|
|price|Int|form|-|
|description|String|form|-|

### Responses
#### 200 OK

## 상품 삭제
- `POST /crud/products/deletion.jsp`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|productId|Long|form|상품 고유 번호|

### Responses
#### 200 OK

## 상품 상태 변경
- `POST /crud/products/stateChange.jsp`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|productId|Long|form|상품 고유 번호|
|tradingStatus|String|form|거래 상태 변경 가능|

### Responses
#### 200 OK
	
## 댓글 등록	
- `POST	/crud/comments/registration.jsp`	
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|memberId |Long|form|회원 고유 번호|
|commentId|Long|form|댓글 고유 번호|
|productId|Long|form|상품 고유 번호|
|text|String|form|상품 문의 내용|

### Responses
#### 200 OK

## 댓글 수정
- `POST	/crud/comments/edit.jsp`	
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|memberId |Long|form|회원 고유 번호|
|commentId|Long|form|댓글 고유 번호|
|productId|Long|form|상품 고유 번호|
|text|String|form|상품 문의 내용|

### Responses
#### 200 OK

## 댓글 삭제
- `POST	 /crud/comments/deletion.jsp`	
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|commentId|Long|form|댓글 고유 번호|

### Responses
#### 200 OK