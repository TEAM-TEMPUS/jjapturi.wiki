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
|Method|URI|Description|type|
|:--|:--|:--|:--|
|GET|/members|[회원 목록 검색](#회원-목록-검색)|api|

---
# Description

## 회원 목록 검색
- `GET /members`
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


