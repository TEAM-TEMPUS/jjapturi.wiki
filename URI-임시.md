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
|nickname|String|query|별명에 nickname을 포함하는 회원 검색|
|id|String|query|별명에 nickname을 포함하는 회원 검색|
|password|String|query|별명에 nickname을 포함하는 회원 검색|
|address|String|query|별명에 nickname을 포함하는 회원 검색|
|email|String|query|별명에 nickname을 포함하는 회원 검색|
|phoneNumber|String|query|별명에 nickname을 포함하는 회원 검색|
### Responses
#### 200 OK


## 회원 수정
- `POST /crud/members/edit.jsp`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|nickname|String|query|별명에 nickname을 포함하는 회원 검색|
### Responses
#### 200 OK
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|member.memberId|Long|body|회원 고유 번호|
|member.name|String|body|회원 이름|
|member.nickname|String|body|회원 별명|
|member.imagePath|String|body|프로필 사진 경로|
|count|Long|body|회원 인원 수. 최대 50명|
```json
{
  "members": [
    {
      "memberId": 0,
      "name": "준영",
      "nickname": "junjun",
      "imagePath": "/image/a01.png"
    }
  ],
  "count": 50
}
```

## 회원 조회
- `POST /crud/members/inquery.jsp`
### Request Parameters
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|nickname|String|query|별명에 nickname을 포함하는 회원 검색|
### Responses
#### 200 OK
|Name|Type|Param Type|Description|
|:--|:--|:--|:--|
|member.memberId|Long|body|회원 고유 번호|
|member.name|String|body|회원 이름|
|member.nickname|String|body|회원 별명|
|member.imagePath|String|body|프로필 사진 경로|
|count|Long|body|회원 인원 수. 최대 50명|
```json
{
  "members": [
    {
      "memberId": 0,
      "name": "준영",
      "nickname": "junjun",
      "imagePath": "/image/a01.png"
    }
  ],
  "count": 50
}
```