# json 데이터를 반환할 때
## 안좋은 설계
- 요구사항 - 회원 목록만 조회해줘
```json
[
  {
    "memberId": 0,
    "name": "준영",
    "nickname": "junjun",
    "imagePath": "/image/a01.png"
  },
  {
    "memberId": 0,
    "name": "준영",
    "nickname": "junjun",
    "imagePath": "/image/a01.png"
  },
  {
    "memberId": 0,
    "name": "준영",
    "nickname": "junjun",
    "imagePath": "/image/a01.png"
  }
]
```
## 안좋은 설계인 이유
- 추가 요구사항 발생시 객체 리터럴로 감싸주는 작업이 추가로 발생한다. (변경에 유연하지 않다.)
```json
{
  "members": [
    {
      "memberId": 0,
      "name": "준영",
      "nickname": "junjun",
      "imagePath": "/image/a01.png"
    },
    {
      "memberId": 0,
      "name": "준영",
      "nickname": "junjun",
      "imagePath": "/image/a01.png"
    },
    {
      "memberId": 0,
      "name": "준영",
      "nickname": "junjun",
      "imagePath": "/image/a01.png"
    }
  ],
  "count": 3
}
```
## 좋은 설계
- 처음부터 객체 리터럴로 감싸서 반환한다. (변경이 발생해도 유연하다.)
```json
{
  "members": [
    {
      "memberId": 0,
      "name": "준영",
      "nickname": "junjun",
      "imagePath": "/image/a01.png"
    },
    {
      "memberId": 0,
      "name": "준영",
      "nickname": "junjun",
      "imagePath": "/image/a01.png"
    },
    {
      "memberId": 0,
      "name": "준영",
      "nickname": "junjun",
      "imagePath": "/image/a01.png"
    }
  ],
}
```