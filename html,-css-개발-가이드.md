# 목차
1. [UI 디자인](#1-ui-디자인)
2. [네이밍 규칙](#2-네이밍-규칙)
  1) 기본 규칙
  2) 클래스명
  3) 파일, 폴더
3. [html](#3-html)
  - 기본 규칙
  - 레이아웃
4. [css](#4-css)
  - 기본 규칙
  - 폰트
  - z-index

> 참고자료
>- [bem 방식](https://nykim.work/15)
>- [NHN 코딩 컨벤션](https://nuli.navercorp.com/data/convention/NHN_Coding_Conventions_for_Markup_Languages.pdf)
>- [html 레이아웃](http://www.tcpschool.com/html/html_space_layouts)

---
# 1. UI 디자인
# 2. 네이밍 규칙
## 1) 기본 규칙
- 레이아웃, 폼을 제외하고는 가급적 id를 사용하지 않는다.
## 2) 클래스명
BEM(Block, Element, Modifier)을 사용한다. 
```css
.header__navigation--navi-text {
  color: red;
}
```
위 코드에서 header는 Block, naviagtion은 Element, navi-text는 Modifier가 된다. 자세한 내용은 [bem 방식](https://nykim.work/15)을 참고한다.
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
**reset.css**
```css
html,
body,
div,
span,
applet,
object,
iframe,
h1,
h2,
h3,
h4,
h5,
h6,
p,
blockquote,
pre,
a,
abbr,
acronym,
address,
big,
cite,
code,
del,
dfn,
em,
img,
ins,
kbd,
q,
s,
samp,
small,
strike,
strong,
sub,
sup,
tt,
var,
b,
u,
i,
center,
dl,
dt,
dd,
ol,
ul,
li,
fieldset,
form,
label,
legend,
table,
caption,
tbody,
tfoot,
thead,
tr,
th,
td,
article,
aside,
canvas,
details,
embed,
figure,
figcaption,
footer,
header,
hgroup,
menu,
nav,
output,
ruby,
section,
summary,
time,
mark,
audio,
video {
  margin: 0;
  padding: 0;
  border: 0;
  font-size: 100%;
  font: inherit;
  vertical-align: baseline;
}
/* HTML5 display-role reset for older browsers */
article,
aside,
details,
figcaption,
figure,
footer,
header,
hgroup,
menu,
nav,
section {
  display: block;
}
body {
  line-height: 1;
}
ol,
ul {
  list-style: none;
}
blockquote,
q {
  quotes: none;
}
blockquote:before,
blockquote:after,
q:before,
q:after {
  content: "";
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
- ui frame : [TimeMarket-frame](https://drive.google.com/file/d/1SDEVh8UDkwTAsSQoPOFeiLbqXet5VbZO/view?usp=sharing)
- ui design : [TimeMarket-ui-design](https://drive.google.com/file/d/10uA1pgd4lElKB9F8y0HR8r6TBowb_F6Q/view?usp=sharing)

- logo font : https://noonnu.cc/font_page/115 (여기어때 잘난체)  _How to apply fonts : https://ssimplay.tistory.com/241_
- body font : Noto Sans KR `<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@100;300;400;500;700;900&display=swap" rel="stylesheet">`
- font color : main color(#4751FD)
- font size, color : [TimeMarket-guide.pdf](https://drive.google.com/file/d/1baEH1OqgDvDcyAWvjBSgvMCXXTpBw_pv/view?usp=sharing)
# 3) z-index
z-index 속성의 속성 값의 범위는 최소 10, 최고 1000이며, 10 단위로 증감한다. 단, 10 단위 사이의 예외
변수가 발생하면 1 단위 값을 지정할 수 있다.
다음은 기본 가이드로, 각 서비스의 z-index값은 상황에 맞게 선택적으로 선언한다.
![image](https://user-images.githubusercontent.com/87891581/163697113-0eed370c-f561-4cbc-919d-178e97886dcb.png)
