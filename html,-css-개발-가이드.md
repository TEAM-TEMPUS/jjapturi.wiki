# 목차
1. [UI 디자인](#1-ui-디자인)
2. [네이밍 규칙](#2-네이밍-규칙)
3. [html](#3-html)
4. [css](#4-css)

> 참고자료
>- [bem 방식](https://nykim.work/15)
>- [NHN 코딩 컨벤션](https://nuli.navercorp.com/data/convention/NHN_Coding_Conventions_for_Markup_Languages.pdf)
>- [html 레이아웃](http://www.tcpschool.com/html/html_space_layouts)

---
# 1. UI 디자인
- ui frame : [TimeMarket-frame](https://drive.google.com/file/d/1SDEVh8UDkwTAsSQoPOFeiLbqXet5VbZO/view?usp=sharing)
- ui design : [TimeMarket-ui-design](https://drive.google.com/file/d/10uA1pgd4lElKB9F8y0HR8r6TBowb_F6Q/view?usp=sharing)
## 상대 프로필(모달)
![상대프로필정보(모달)](https://user-images.githubusercontent.com/101657055/163337723-0d32c89e-d3f3-495a-9ed0-a655872a1bca.jpg)
## 예약 확인(모달)
![예약확인(모달)](https://user-images.githubusercontent.com/101657055/163337727-cc5f0c27-8967-4bf1-9175-b4ccea88bfd1.jpg)
## 별점 등록(모달)
![image](https://user-images.githubusercontent.com/87891581/165258163-816139e5-aaa8-4efd-9535-4f8c0c52a376.png)

## 마이 페이지
![마이페이지](https://user-images.githubusercontent.com/101657055/163337702-eb03c613-a74e-4938-b836-b2b2bfa6babe.jpg)
## 회원 가입
![회원가입](https://user-images.githubusercontent.com/101657055/163337730-99a2f179-e457-4378-a881-af3f6a62c155.jpg)
## 회원 정보 변경
![회원정보수정](https://user-images.githubusercontent.com/101657055/163337722-0a7e655c-409f-4d79-8602-ec6c980316da.jpg)
## 로그인
![로그인](https://user-images.githubusercontent.com/101657055/163337735-e6670d04-b6b2-4311-ab84-8ce128faeabb.jpg)
## 메인 페이지
![메인페이지-final](https://user-images.githubusercontent.com/101657055/163669272-1db0061b-082f-44d3-8d82-f9f38ad440b0.jpg)
## 상품 등록하기
![상품등록페이지](https://user-images.githubusercontent.com/101657055/163337703-945e002b-f4bd-4448-8620-aff53782d376.jpg)
## 상세 페이지
![상품상세페이지(판매)](https://user-images.githubusercontent.com/101657055/163337706-001e0a7a-00a8-4dd3-8dc9-bc0e7db002b9.jpg)
![상품상세페이지(구매)](https://user-images.githubusercontent.com/101657055/163337708-9e0fc4eb-cf0c-42cd-82df-ab98c75c1fe2.jpg)
## 상품 목록
![카테고리-상품목록(판매)](https://user-images.githubusercontent.com/101657055/163337710-92ee0867-f881-4e1b-9919-d09204cc5794.jpg)
![카테고리-상품목록(구매)](https://user-images.githubusercontent.com/101657055/163337711-088a2d1d-93ba-45d0-89d1-3122b184b60e.jpg)
##  판매/구매 내역
![구매내역](https://user-images.githubusercontent.com/101657055/163337686-a9197ae8-63bb-419c-afdf-6c327f6442a9.jpg)
![판매내역](https://user-images.githubusercontent.com/101657055/163337698-7faed7f6-b6ef-4a55-a870-153b50836a06.jpg)
## 네비게이션
![네비게이션](https://user-images.githubusercontent.com/101657055/163337712-8f6cf5aa-75f5-4432-aca0-598cf884b3c2.jpg)
## 상품 수정페이지
![상품수정페이지](https://user-images.githubusercontent.com/101657055/163337694-468cdfe2-fcef-43cc-95cc-1625d3143ca7.jpg)
## 기타(회원등급/버튼상태)
![기타](https://user-images.githubusercontent.com/101657055/163337716-0c3e832b-6c08-4ffa-963f-80c7b4c08688.jpg)
# 2. 네이밍 규칙
## 1) 기본 규칙
- 레이아웃, 폼을 제외하고는 가급적 id를 사용하지 않는다.
## 2) 클래스명
- BEM(Block, Element, Modifier)을 사용한다. 
```css
.header__navigation--navi-text {
  color: red;
}
```
- 위 코드에서 header는 Block, naviagtion은 Element, navi-text는 Modifier가 된다. 자세한 내용은 [해당 페이지](https://nykim.work/15)을 참고한다.
## 3) 파일, 폴더
|분류|예제|설명|
|:--|:--|:--|
|HTML|news.html|'camelCase.html' 로 사용|
|HTML|inc_camelCase.html|Include 파일|
|CSS|news.css|'camelCase.css'로 사용한다.|
|Folder|myproject|'영문소문자.css'로 사용한다.|
|Folder|img, css, js|image, css, javascript 폴더 사용|
# 3. html
## 1) 기본 규칙
- 테이블은 수정이 어려우므로 사용하지 않는다.
## 2) 레이아웃
![image](https://user-images.githubusercontent.com/87891581/163696726-c4a70c25-138b-4b56-8293-0ce233eaa796.png)
``` html
<!DOCTYPE html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>메뉴 : 브랜드명 서비스</title>
    <link rel="stylesheet" type="text/css" href="sevice_name.css" />
  </head>
  <body>
    <div id="wrap">
      <header>
      </header>
      <!-- container -->
      <div id="container">
        <main>
          <article></article>
        </main>

        <section>
          <article></article>
        </section>

        <aside></aside>
      </div>
      <!-- //container -->
      <!-- footer -->
      <footer></footer>
      <!-- //footer -->
    </div>
  </body>
</html>
```
|의미 요소|설명|
|:--:|:--|
|`<header>`|HTML 문서나 섹션(section) 부분에 대한 헤더(header)를 정의함.|
|`<nav>`|HTML 문서의 탐색 링크를 정의함.|
|`<section>`|HTML 문서에서 섹션(section) 부분을 정의함.|
|`<article>`|HTML 문서에서 독립적인 하나의 글(article) 부분을 정의함.|
|`<aside>`|HTML 문서에서 페이지 부분 이외의 콘텐츠(content)를 정의함.|
|`<footer>`|HTML 문서나 섹션(section) 부분에 대한 푸터(footer)를 정의함.|
# 4. css
## 1) 기본 규칙
- 초기 지정된 마진, 글씨 굵기 등을 모두 초기화 한 상태에서 진행한다.
- reset.css
```css
html, body, div, span, applet, object, iframe,
h1, h2, h3, h4, h5, h6, p, blockquote, pre,
a, abbr, acronym, address, big, cite, code,
del, dfn, em, img, ins, kbd, q, s, samp,
small, strike, strong, sub, sup, tt, var,
b, u, i, center,
dl, dt, dd, ol, ul, li,
fieldset, form, label, legend,
table, caption, tbody, tfoot, thead, tr, th, td,
article, aside, canvas, details, embed, 
figure, figcaption, footer, header, hgroup, 
menu, nav, output, ruby, section, summary,
time, mark, audio, video {
  margin: 0;
  padding: 0;
  border: 0;
  font-size: 100%;
  font: inherit;
  vertical-align: baseline;
}
article, aside, details, figcaption, figure, 
footer, header, hgroup, menu, nav, section {
  display: block;
}
body {
  line-height: 1;
}
ol, ul {
  list-style: none;
}
blockquote, q {
  quotes: none;
}
blockquote:before, blockquote:after,
q:before, q:after {
  content: '';
  content: none;
}
table {
  border-collapse: collapse;
  border-spacing: 0;
}
a {
  text-decoration: none;
}

```
## 2) 폰트
- logo font : https://noonnu.cc/font_page/115 (여기어때 잘난체)  _How to apply fonts : https://ssimplay.tistory.com/241_
- body font : Noto Sans KR `<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@100;300;400;500;700;900&display=swap" rel="stylesheet">`
- font color : main color(#4751FD)
- font size, color : [TimeMarket-guide.pdf](https://drive.google.com/file/d/1baEH1OqgDvDcyAWvjBSgvMCXXTpBw_pv/view?usp=sharing)
## 3) z-index
- z-index 속성의 속성 값의 범위는 최소 10, 최고 1000이며, 10 단위로 증감한다. 단, 10 단위 사이의 예외
- 변수가 발생하면 1 단위 값을 지정할 수 있다.
- 다음은 기본 가이드로, 각 서비스의 z-index값은 상황에 맞게 선택적으로 선언한다.
![image](https://user-images.githubusercontent.com/87891581/163697113-0eed370c-f561-4cbc-919d-178e97886dcb.png)
