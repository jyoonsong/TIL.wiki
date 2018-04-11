## 학습목표

> 개발자가 디자인 툴킷/라이브러리를 **잘** 가져다 쓰기 위해 필요한 최소한의 것들



![the perfect UX workflow](https://qph.ec.quoracdn.net/main-qimg-3c0d07dc2f5274d4d0c13617a24e3cc8)

위와 같은 풀 workflow에서는 frontend engineer와 web designer가 분리되어 있다. (그 사이에 publisher가 끼기도 하지만 요새는 거의 안 낌.) 하지만 현재 우리에게는 시안을 던져줄 디자이너가 없다. 물론 낙담할 필요도 없다. 이러한 디자이너의 부재는 절대 우리만의 상황이 아니기 때문이다. 실제로 굉장히 많은 스타트업 특히 B2B 사업이 디자이너 없이 웹 서비스를 시작하지만, **그럼에도 불구하고 여전히 봐줄 만한 서비스를 만들어낸다.** 

이는 이미 깔끔하게 만들어진 UI 툴킷이 오픈소스로 굉장히 많이 주어져 있기에 가능한 일이다. 가장 유명한 Bootstrap부터 해서 Materialize, Pure CSS, UI Kit 등 나열하자면 끝도 없다. 그러나 이러한 툴들도 '잘' 써야 예쁘기 마련인데, 오늘은 **더도 말고 덜도 말고 얘네를 '잘' 쓰기 위해 필요한 것만** 알아보도록 하자.

- **[디자인 찔끔](#user-content-디자인-찔끔)**
  - [일관성](#user-content-일관성)
  - [Material Design - MDL](#user-content-material-design---mdl)


- **[CSS 및 SASS/SCSS](#user-content-css-및-sassscss)**

  - [Cascading](#user-content-cascading)
  - [Preprocessor - SASS](#user-content-preprocessor---sass)
  - [Organizing](#user-content-organizing)
  - 나머지는 그때그때 구글링하자

- **[실습](#user-content-실습)**
- **[브라우저호환성](#user-content-브라우저호환성)**

---

<br>

## 디자인 찔끔

### 일관성

디자인을 예쁘고 휘황찬란 아름답게 하는 건 어렵더라도, **깔끔하게 하는 건 쉬운 편**이다. 주관적 의견이지만 깔끔해보이는 핵심은 **일관성**이라고 생각한다. 브랜딩, 브랜드 컬러, 무드 보드 등등 모두 일관성을 위해 만들어진 개념이다. 예컨대 어떤 컴포넌트를 추가할 때마다 무슨 색인지 그때그때 정해서는 난잡해질 테니, 브랜드 컬러를 정해놓고 일관성 있게 적용하는 식으로 말이다.

![Google Grid System](https://storage.googleapis.com/material-design/publish/material_v_12/assets/0B8olV15J7abPSGFxemFiQVRtb1k/layout-adaptive-breakpoints-01.png)

또다른 예시로 **그리드 시스템**은 각 요소를 *배치할 때의 일관성*을 보장해준다. 전체 화면의 가로 길이를 n등분한 안내선이 있어, 이를 기준으로 요소를 배치한다고 보면 된다. 구글은 위와 같은 그리드 가이드라인을 설정하여 모든 디바이스에서 일관성 있는 디자인을 보여주고 있다.

<br>

### Material Design - MDL

그렇다면 무엇에 대하여 일관성을 지킨단 말인가? 이제 이 일관성의 대상이 될 일종의 디자인 철학이 필요하다. 오늘 우리가 채택할 디자인 철학은 바로 구글의 **Material Design**이다. 그 이유는 두 가지이다. 첫째, 웹/모바일 디자인 철학 중 가장 인기가 높은 것 중 하나로, 많은 사람이 공감하고 친숙해 하는 디자인이기 때문이다. 둘째, [공식 웹사이트](https://material.io/guidelines)에 가면 자세한 가이드라인과 함께 여러 도구가 제공되어 디자인을 1도 모르던 사람도 감을 쉽게 잡을 수 있다. 또한 인지도가 워낙 높다보니 공식 사이트 외에도 오픈소스로 풍부한 리소스가 제공되고 있기에, 직접 안하려는 지금 상황에 안성맞춤이다.

> Material is the metaphor

여기서 Material Design이란, 말 그대로 물리적인 세계에서의 법칙들을 존중하며 실제 물질과 같은 모습을 형상화하는 것이다. 예컨대 구글을 이용하다보면 종이 조각들을 쌓아올린 듯한 느낌을 받을 수 있다. 이는 의도된 것이며, 요소마다 적절한 그림자를 주어 층위를 나타내고자 했다.

![Shadows and Elevation](https://storage.googleapis.com/material-design/publish/material_v_12/assets/0B8v7jImPsDi-cUtqZzE0REdJdnc/whatismaterial-3d-elevation3.png)

우리가 오늘 *가져다 쓸* 툴킷은 Material Design 철학이 적용된 [Material Design Lite(MDL)](https://getmdl.io/components/index.html)이다. 상위버전으로 [Material Components Web(MDC)](https://github.com/material-components/material-components-web)가 있는데, 클래스명과 스타일은 유사하나 MDC의 경우 프론트엔드 라이브러리/프레임워크와 병용하지 않으면 불편하므로 MDL을 선택했다. 

또다른 이유는 **dependency 이슈가 적기 때문**이다. Bootstrap이나 Materialize의 경우 jQuery에 의존하고 있다. 그러나 나중에 React, Vue, Angular 등과 같은 프론트엔드 라이브러리/프레임워크를 사용하게 된다면 jQuery는 지양하는 것이 좋다. MDL/MDC는 각종 라이브러리/프레임워크와 함께 사용하는 데 매우 용이하기 때문에 익숙해져서 나쁠 게 없다.

---

<br>

## CSS 및 SASS/SCSS

### Cascading

CSS는 기본적으로 부모요소의 속성이 자식 요소에게 **상속**된다. (단, border, position, background, margin, padding 등은 제외이다.) 이때 상속 특성상 하나의 요소는 자신을 둘러싼 모든 요소로부터 잠재적으로 영향을 받기 때문에, 결과적으로는 스타일 간 충돌이 생길 수 있다. CSS는 이러한 충돌이 발생할 경우에 어느 스타일이 우선권을 줄지 정하는 체계를 만들었고, 이를 캐스케이드(Cascade)라고 부른다. 

캐스케이드의 원리에 따라 CSS에서는 [1] 가장 **인접**한 피상속자가 우선하고, [2] **직접 적용**된 스타일이 우선하며, [3] **최후**의 스타일이 우선한다. 또한 [4] **선택자 종류에 따라 다른 점수를 매기는 특정도 공식**을 가지고 있는데, 주요한 원칙은 다음과 같다.

> `!important` >>넘사벽>> **inline style**(1000점) > **id**(100점) > **class**(10점) > **element**(1점) > `*` (0점)

```scss
ul li {} // 2점
nav ul > li {} // 3점
ul.list > li {} // 12점
#nav li {} // 101점
```


<br>


### Preprocessor - SASS

CSS의 C가 Cascading이라면, 두 S는 StyleSheet를 말한다. 즉 CSS는 Programming Language가 아닌 Stylesheet Language인 것이다. 따라서 CSS로는 변수 선언, 함수 정의, 반복문, 조건문 등을 사용하는 것이 불가능하다. 이를 가능하게 만들기 위해 탄생한 것이 CSS Preprocessor이다. CSS Preprocessor에는 Less, Stylue, PostCSS 등 여러 종류가 있지만 가장 인지도가 높은 것은 **SASS/SCSS**이다.

정확히 말하면 SASS가 프리프로세서이고, SASS는 SASS와 SCSS라는 두 가지 Syntax로 나타내어진다. 이중 더 보편적이며 우리가 사용할 녀석은 SCSS이다. SCSS는 기본적으로 다음과 같이 사용한다.

- **$variables**= 변수

  ```scss
  $font-stack: Helvetica, sans-serif;
  body { 
    font: 100% $font-stack; // font: 100% Helvetica, sans-serif;
  }
  ```


- **@mixin** = 함수

- **@include** = 상속

- **nesting** &를 사용하면 바로 옆에 붙는다는 의미

- **operators** + - * / % 사용 가능 (예: 300px / 960px * 100% = 31.25%)

  ```scss
  @mixin border-radius($radius) {
    -webkit-border-radius: $radius;
       -moz-border-radius: $radius;
        -ms-border-radius: $radius;
            border-radius: $radius;
  }
  .parent {
    .child { // .parent .child
      @include border-radius(60px / 3); // -모든-border-radius: 20px;
    }
  }
  ```

- **@for, @each, @while** - 반복문

- **@if** - 조건문

> **단, 브라우저는 SASS를 모른다!**

**브라우저가 알아듣는 언어는 CSS 뿐**이라는 점을 기억하자. (가끔 개발자도구가 SCSS 파일의 존재는 인식하는데 이는 Sourcemaps라는 디버깅용 기능일 뿐이다.) SCSS의 제어문들은 CSS 작성을 편리하게 하기 위한 것이지, DOM을 조작하는 능력은 없다. 

예컨대 조건문으로 `.box`의 `width`가 100px 이상일 때 `background: red` , 미만일 때 `background: blue` 값을 줬다고 치자. 실제 홈페이지에서 `.box`의 `width`를 30px에서 120px로늘렸을 때 배경 색이 빨강으로 바뀔까? 절대 그렇지 않다. SCSS가 CSS로 컴파일 될 당시 `.box`의 `width`가 100px 미만이었다면 배경 색은 blue로 처리되고 거기서 끝이다.

<br>

---

## 실습

> 여태까지 만든 Feed에 스타일을 입혀보자. 각 단계는 하나의 커밋 단위에 대응된다.

### 0단계 - SASS/SCSS 개발환경 세팅하기

- Rails에는 SASS 젬이 자동으로 포함되어 있다. 따라서 따로 설치해줄 필요는 없으나, 배포 시에는 코드가 자동 압축되도록 `production.rb`에서는 아래와 같은 설정을 해주도록 하자.

  ```ruby
  # production.rb
  config.assets.css_compressor = :sass
  ```

- SASS를 사용하는 이유 중 하나는 모듈화된 **partial sass 파일을 import**할 수 있기 때문이다. 아래와 같은 디렉토리 구조를 따르면 이러한 SASS의 장점을 Rails가 디폴트로 제공하는 **Asset Pipeline과 조화**시킬 수 있다. 

  ```
  # directory structure
  +--- assets/
  |   +--- stylesheets/
  |       +--- /application.css
  |       +--- /main.scss
  |           +--- test/
  |               +--- /_test.scss
  ```

  `application.css`에서는 `require_tree .` 를 삭제해주는 대신 `main.scss` 파일을 포함시켜준다.

  ```scss
  # app/assets/stylesheets/application.css
  /*
   *= require_self
   *= require main
   */
  ```

  `main.scss`에서는 각 컴포넌트 단위 스타일 시트를 임포트 해준다.

  ```ruby
  # app/assets/stylesheets/main.scss
  @import 'test/test';
  ```

  `assets/stylesheets/test` 디렉토리를 만든 후 안에 `_test.scss`파일을 생성해준다.

  ```ruby
  # app/assets/stylesheets/test/_test.scss
  body {
    background: black;
  }
  ```

- `rails s`를 했을 때 뜨는 화면 배경색이 까맣다면 개발 환경이 성공적으로 세팅된 것이다.

<br>

### 1단계 - MDL(Material Design Lite) 붙이기

- **[MDL 다운로드 받기](https://drive.google.com/file/d/1BkKgld3gwMF3QkvKVlOMZQLbAz8If57q/view?usp=sharing)** - `bower` 또는 `npm`으로 다운로드 받을 수도 있지만, 오늘 사용할 녀석은 학습을 위해 scss파일 상태로 바꾸어놓았기 때문에 반드시 이 링크에서 다운받도록 하자. 오늘 SASS를 익힌 이후로는 선호하는 package manager를 사용해서 간편하게 붙이면 된다.

- **SCSS** - 테스트용이었던 `test` 디렉토리와 를 지워주고 다운 받은 base, layout, components, forms 폴더를 `app/assets/stylesheets` 로 옮겨준다. `main.scss`도 다운로드 받은 것으로 바꿔준다.

- **JS** - `material.min.js` 를 `vendor/assets/javascript` 폴더 안으로 옮겨준 후,  `config/initializers/assets.rb` 에 vendor를 추가해주고, `application.js`에서 불러온다.

  ```ruby
  Rails.application.config.assets.paths << Rails.root.join('node_modules', 'vendor')
  ```

  ```js
  //= require material.min
  ```

<br>

### 2단계 - head 정리하기

- **SEO(Search Engine Optimization)** : meta tags
- **Favicons** : [Favicon Generator](https://realfavicongenerator.net)
- **Icons** : `<link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">`

<br>

### 3단계 - 웹 폰트

- https://github.com/spoqa/spoqa-han-sans 에서 다운받기
- `sylesheets/fonts` 만들고 폰트 파일 넣기 
- `stylesheets/_fonts` 만들기 (main.css에서의 경로 생각할 것)
- `base/_variables` 에서 family, weight 바꾸기

<br>

### 4단계 - MDC 사용해서 스타일 입히기

![목표](https://image.ibb.co/jybAFn/download.jpg)

[MDL 다큐멘테이션](https://getmdl.io/components/index.html) - 이제 다큐멘테이션을 보고 만들면 된다.

**4.1. Layout - Header, Drawer, Menu, List** @ `application.erb`

**4.2. Content -Grid, Card** @ `feeds/index.erb`

**4.3~4. Forms** @ `sessions` & `feeds/new.erb`

​<br>

### 5단계 - Theme Customization

`base/_variables.scss` 와 `_custom.scss` 에서 취향껏 커스터마이즈해준다. 6-style-optional 브랜치에 주관적 취향이 듬뿍 담긴 예시가 담겨 있다.

<br>

### 6단계 - Homework

`events` 의 페이지들을 꾸며보자. 6-style-class 브랜치를 풀하고 시작하면 된다. (혹은 6. Set up for homework 커밋의 수정사항 참고)

<br>

------

### 추천 리소스

- **HTML5**
  - [Frontend Checklist](https://frontendchecklist.io/) - 체크리스트. 특히 head 부분 들어갈 거 쫙 정리됨.
  - [H5BP](https://github.com/h5bp/html5-boilerplate) - HTML5 Boilerplate(표준 템플릿)
  - [The truth about multiple h1 tags](https://webdesign.tutsplus.com/articles/the-truth-about-multiple-h1-tags-in-the-html5-era--webdesign-16824) - h1는 페이지 당 하나만
  - [Metatags.org](https://www.metatags.org/meta_http_equiv_imagetoolbar) - 메타태그 상세 설명.
  - [Markup Validator](http://validator.w3.org/) - 웹 표준 체크
- **Design**
  - [Material Design](https://material.io/guidelines) - 공식 가이드라인.
  - [Material Color Tool](https://www.materialui.co/colors) - Material Color Palette
  - [Behance](https://www.behance.net)와 [Dribbble](https://dribbble.com) - 대표적인 디자이너 포트폴리오 사이트. Behance가 커뮤니티 자체는 더 크지만, Dribbble이 초대받아야 한다는 진입장벽이 존재해서 그런지 더 매니악하다.
  - [Grabient](https://uigradients.com) - 개인적으로 그라디언트 사이트들 중 가장 예쁨
  - [Spoqa Han Sans](https://spoqa.github.io/spoqa-han-sans/en-US/) - 한글 웹 폰트 추천
  - [Unsplash](https://unsplash.com) - hero에 쓰기 좋은 무료 고화질 이미지
  - [Awwwards](https://awwwards.com) - FWA와 함께 웹디자인 대회의 양대산맥
- **CSS3 & SASS/SCSS**
  - [Preprocessors](http://csspre.com/) - 프리프로세서 비교 및 컴파일
  - [Sass Functions](http://sass-lang.com/documentation/Sass/Script/Functions.html) - Sass에서 기본 제공하는 메소드들
  - [A Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - CSS3 Flex 설명
  - [Emmet](https://emmet.io/download/) - emmet없인 못살아
  - [Unused CSS check](https://github.com/purifycss/purifycss) - 안 쓰인 CSS 청소하기.
  - [Image Sprite](http://nuli.navercorp.com/sharing/fe/nmet) - 아이콘 처리에는 여러 가지 방법이 있는데, 그 중 Sprite 사용을 편하게 해주는 툴
  - [CSS to Matrix](https://github.com/bcherny/css-to-matrix) - CSS 3d transform 가지고 놀 때 유용
  - [5기 세미나 자료](https://drive.google.com/file/d/0B2vnd1HZ_rSWaHBmWDUxTno4eFU/view?usp=sharing)
- **Cross-browser Compatibility**
  - [CanIUse](https://caniuse.com) - CSS 뿐만 아니라 HTML, ES6+ 등등 브라우저 호환성 관련된 모든 것을 가져다 놓음. 
  - [Modernizr](https://modernizr.com)
- **Accessibility**
  - [Lezhin Guideline](https://github.com/lezhin/accessibility) - 레진코믹스에서 따르고 있는 웹 접근성 가이드라인.
- **기타**
  - [GSAP](https://greensock.com/) - 가장 핫한 animation plugin. 그러나 일부 유료임 [예시](http://fff.cmiscm.com/)
  - [Kute.js](http://thednp.github.io/kute.js/) - 유료인 GSAP의 SVGMorph 대체재
  - [D3.js](https://github.com/d3/d3/wiki/Gallery) - data visualization 라이브러리
  - [Three.js](https://threejs.org/) - 3D 그래픽 라이브러리 (webGL)
  - [Codevember](http://codevember.xyz/) - 재밌는 코드 모음. 11월 한 달간 매일 주제가 주어짐. 
  - [MDC for React](https://github.com/kradio3/react-mdc-web) - React와 쓸 수 있는 디자인 라이브러리 중 추천
  - [Brackets](http://brackets.io/) - Adobe에서 내놓은 에디터. 느리고 무거운 것이 Adobe 답지만 웹디자인 작업할 때는 편리한 구석이 많다.

