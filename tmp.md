### 1단계 - mdl 붙이기

```javascript
//= require material.min

document.addEventListener("turbolinks:load", function() { 
	// init MDL
	componentHandler.upgradeDom();
});
```

<br>



### 2단계 - head 정리하기

```erb
<!-- application.html.erb -->
<%= csrf_meta_tags %>
<meta charset="utf-8">
<meta http-equiv="x-ua-compatible" content="ie=edge">
<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
<!-- SEO -->
<title>Likenew</title>
<meta name="description" content="설명을 적으세요 (160자 이내)">
<meta property="og:type" content="website">
<meta property="og:url" content="https://example.com/page.html">
<meta property="og:title" content="Content Title">
<meta property="og:image" content="https://example.com/image.jpg">
<meta property="og:description" content="Description Here">
<meta property="og:site_name" content="Site Name">
<meta property="og:locale" content="en_US">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta name="twitter:card" content="summary">
<meta name="twitter:site" content="@site_account">
<meta name="twitter:creator" content="@individual_account">
<meta name="twitter:url" content="https://example.com/page.html">
<meta name="twitter:title" content="Content Title">
<meta name="twitter:description" content="Content description less than 200 characters">
<meta name="twitter:image" content="https://example.com/image.jpg">
<!-- Favicons -->
<link rel="icon" type="image/png" href="https://example.com/favicon.png">
<link rel="apple-touch-icon" href="/custom-icon.png">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black">
<meta name="msapplication-config" content="browserconfig.xml" />
<!-- Avoid Duplicate Content -->
<link rel="canonical" href="http://example.com/2017/09/a-new-article-to-read.html">
<!-- Icons -->
<link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
<!-- Stylesheets & Javascripts -->
<%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track': 'reload' %>
<%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>
```

<br>



### 3단계 - 웹 폰트

```scss
/* _fonts.scss */
@font-face {
    font-family: 'Spoqa Han Sans';
    font-weight: 700;
    src: local('Spoqa Han Sans Bold'),
    url('fonts/SpoqaHanSansBold.woff2') format('woff2'),
    url('fonts/SpoqaHanSansBold.woff') format('woff'), // for IE6~8
    url('fonts/SpoqaHanSansBold.ttf') format('truetype');
}
@font-face {
    font-family: 'Spoqa Han Sans';
    font-weight: 400;
    src: local('Spoqa Han Sans Regular'),
    url('fonts/SpoqaHanSansRegular.woff2') format('woff2'),
    url('fonts/SpoqaHanSansRegular.woff') format('woff'), // for IE6~8
    url('fonts/SpoqaHanSansRegular.ttf') format('truetype');
}
```

- `font-family` - 폰트명 정의. 아무거나 써도 되긴 되지만 유지보수를 위해 제대로 써주자.
- `local()` - 사용자의 PC에 로컬 파일이 있으면 그걸 불러오도록 제일 위에 써준다.
- `url()` - CDN 주소 또는 경로를 적어준다. 직접 서비스를 하는 경우 CDN을 직접 만들기도 함.
- `format()` - 해당 글꼴 확장자명을 지원하는 경우에만 불러오도록 하는 명령어. 

<br>



### 4단계 - MDL 사용해서 스타일 입히기

#### 4.1. `appication.erb`

- **비회원 Header**
  1. 복붙 https://getmdl.io/components/index.html#layout-section
  2. 색상 추가 `mdl-color--grey-50`
  3. 로그인 회원가입 링크 헬퍼 `mdl-navigation` - `mdl-layout--large-screen-only` 빼주기
  4. `yield` 추가

```diff
+ <!-- 1. 색상 추가 -->
<div class="mdl-layout mdl-js-layout mdl-layout--fixed-header">
  <header class="mdl-layout__header">
    <div class="mdl-layout__header-row">
      <span class="mdl-layout-title">Title</span>
      <div class="mdl-layout-spacer"></div>
+     <nav class="mdl-navigation mdl-layout--large-screen-only"> <!-- 2. 숨김 해제 -->
        <a class="mdl-navigation__link" href="">Link</a>
        <a class="mdl-navigation__link" href="">Link</a>
        <a class="mdl-navigation__link" href="">Link</a>
        <a class="mdl-navigation__link" href="">Link</a>
      </nav>
    </div>
  </header>
  ...
  <main class="mdl-layout__content">
    <div class="page-content"><!-- Your content goes here --></div>
  </main>
</div>
```

- **회원 Header**
  1. if/else문 이동 후, 복붙 https://getmdl.io/components/index.html#layout-section
  2. Waterfall 효과 추가 `mdl-layout__header—waterfall`
  3. 검색 아이콘 부분 지우고, 타이틀 추가 `mdl-layout-title` 
  4. 사용자 드롭다운 메뉴 추가 https://getmdl.io/components/index.html#menus-section (아이콘, id=for)
  5. `yield` 추가

```diff
<% if !user_signed_in? %>
<div class="mdl-layout mdl-js-layout mdl-layout--fixed-header">... <!-- 닫지 말 것 -->
<% else %>
<div class="mdl-layout mdl-js-layout mdl-layout--fixed-drawer mdl-layout--fixed-header">
+ <header class="mdl-layout__header"> <!-- 1. waterfall 추가 -->
    <div class="mdl-layout__header-row">
+     <!-- 2. 타이틀 추가 -->
      <div class="mdl-layout-spacer"></div>
+     <!-- 2. 지운다 -->
      <div class="mdl-textfield mdl-js-textfield mdl-textfield--expandable
                  mdl-textfield--floating-label mdl-textfield--align-right">
        <label class="mdl-button mdl-js-button mdl-button--icon"
               for="fixed-header-drawer-exp">
          <i class="material-icons">search</i>
        </label>
        <div class="mdl-textfield__expandable-holder">
          <input class="mdl-textfield__input" type="text" name="sample"
                 id="fixed-header-drawer-exp">
        </div>
      </div>
+     <!-- 2. 지운다 end -->
+     <!-- 3. 사용자 드롭다운 메뉴 추가 -->
    </div>
  </header>...
```

- **회원 Drawer**
  1. title 고치기
  2. 링크 헬퍼 적용 및 active 표시
  3. hr 구분선 추가 후 `mdl-navigation` 하나 더 추가
  4. 제목 달고 유저 수 출력

```ruby
# application_helper.rb 
def current_class?(test_path)
    'mdl-navigation__link--current' if request.path == test_path
end
```

```diff
<div class="mdl-layout__drawer">
+ <span class="mdl-layout-title">Title</span> <!-- 0. title 고치기 -->
  <nav class="mdl-navigation">
+   <a class="mdl-navigation__link" href="">Link</a> <!-- 1. 링크 헬퍼 적용 -->
    <a class="mdl-navigation__link" href="">Link</a>
    <a class="mdl-navigation__link" href="">Link</a>
    <a class="mdl-navigation__link" href="">Link</a>
  </nav>
+ <!-- 2. mdl-navigation 하나 더 추가 -->
+ <!-- 3. 제목 달고 유저 수 출력 -->
</div>
```

- **유저 List**
  1. 복붙 https://getmdl.io/components/index.html#lists-section (avatars and action)
  2. 반복문 옮겨 이름 출력
  3. follow 출력 (나중엔 partial view로) : if/else문 이동 => `mdl-color-text--grey-500` 추가
  4. 자기 자신일 경우 : if/else문 추가 => 복붙(two line) => 팔로잉 팔로워 수 표시 => 팔로우는 없애기
  5. (선택) overflow 이용해서 첫번째 mdl-navigation은 fixed로 만들기

```diff
+ <div class="demo-list-action mdl-list"> <!-- demo 클래스는 지워주자 -->
+ <!-- 1. User.all.each do |u| -->
+ <!-- 3. if u == current_user -->
+  <div class="mdl-list__item"> <!-- 3. mdl-list__item--two-line -->
    <span class="mdl-list__item-primary-content"> 
      <i class="material-icons mdl-list__item-avatar">person</i>
+     <span>Bryan Cranston</span> <!-- 1. u.name -->
+     <span class="mdl-list__item-sub-title">62 Episodes</span> <!-- 3. 팔로잉 팔로워 수 -->
    </span>
  </div>
+ <!-- 3. else -->
  <div class="mdl-list__item">
    <span class="mdl-list__item-primary-content">
      <i class="material-icons mdl-list__item-avatar">person</i>
+     <span>Aaron Paul</span> <!-- 1. u.name -->
    </span>
+   <!-- 2. if current_user.followings.include? u / else colorless version -->
    <a class="mdl-list__item-secondary-action" href="#"><i class="material-icons">star</i></a>
  </div>
</div>
```

- **완성본**

```erb
  <body class="mdl-color--grey-50">
    <% if !user_signed_in? %>
    <!-- Layout : 비회원 -->
    <div class="mdl-layout mdl-js-layout mdl-layout--fixed-header">
      <!-- Header -->
      <header class="mdl-layout__header">
        <div class="mdl-layout__header-row signed-out">
          <span class="mdl-layout-title">Likenew</span>
          <div class="mdl-layout-spacer"></div>
          <nav class="mdl-navigation">
            <a class="mdl-navigation__link" href="/users/sign_in">로그인</a>
            <a class="mdl-navigation__link" href="/users/sign_up">회원가입</a>
          </nav>
        </div>
      </header> 
        
    <% else %>
    <!-- Layout : 회원 -->
    <div class="mdl-layout mdl-js-layout mdl-layout--fixed-drawer mdl-layout--fixed-header">
      <!-- Header -->
      <header class="mdl-layout__header mdl-layout__header--waterfall">
        <div class="mdl-layout__header-row">
          <span class="mdl-layout-title"><%= controller_name %></span>
          <div class="mdl-layout-spacer"></div>
          <button id="account-menu" class="mdl-button mdl-js-button mdl-button--icon">
            <i class="material-icons">account_circle</i>
          </button>
          <ul class="mdl-menu mdl-menu--bottom-right mdl-js-menu mdl-js-ripple-effect " for="account-menu">
            <li disabled class="mdl-menu__item"><%= current_user.name %>님</li>
            <%= link_to '내 계정', '/users/edit', :class => 'mdl-menu__item' %>
            <%= link_to '로그아웃', '/users/sign_out', method: :delete, :class => 'mdl-menu__item' %>
          </ul>
        </div>
      </header>
      <!-- Drawer -->
      <div class="mdl-layout__drawer mdl-color--white">
        <span class="mdl-layout-title">Likenew</span>
        <!-- Navigation -->
        <nav class="mdl-navigation">
          <%= link_to "피드", feeds_path, :class => ["mdl-navigation__link", current_class?(feeds_path)].join(" ") %>
          <%= link_to "이벤트", events_path, :class => ["mdl-navigation__link", current_class?(events_path)].join(" ") %>
          <hr>
        </nav>
        <!-- User List -->
        <nav class="mdl-navigation">
          <a class="mdl-navigation__link mdl-navigation__link--disabled pt-0 pb-0">유저 (<%= User.count %>명)</a>
          <div class="mdl-list">
            <% User.all.each do |u| %>
              <% if u == current_user %>
                <!-- 본인 -->
                <div class="mdl-list__item mdl-list__item--two-line">
                  <span class="mdl-list__item-primary-content">
                    <i class="material-icons mdl-list__item-avatar">person</i>
                    <strong><%= u.name %></strong>
                    <span class="mdl-list__item-sub-title">팔로잉 <%= current_user.followings.size %> 팔로워 <%= current_user.followers.size %></span>
                  </span>
                </div>
              
              <% else %>
                <!-- 타인 -->
                <div class="mdl-list__item">
                  <span class="mdl-list__item-primary-content">
                    <i class="material-icons mdl-list__item-avatar">person</i>
                    <span><%= u.name %></span>
                  </span>
                  <% if current_user.followings.include? u %>
                    <a class="mdl-list__item-secondary-action">
                      <i class="material-icons">person_add</i>
                    </a>
                  <% else %>
                    <%=link_to "/follows/#{u.id}", method: :get, :class => "mdl-list__item-secondary-action mdl-color-text--grey-500" do %>
                      <i class="material-icons">person_add</i>
                    <% end %>
                  <% end %>
                </div>
              <% end %>
            <% end %>
          </div>
        </nav>
      </div>
      <% end %>

      <!-- Content -->
      <main class="mdl-layout__content">
        <div class="page-content">
          <%= yield %>
        </div>
      </main>

    </div>
  </body>
```

<br>



#### 4.2. `feeds/index.erb`

- comment로 윤곽 잡으며 정리

- **Card** - 복붙 및 정리 https://getmdl.io/components/index.html#cards-section

- **글내용 및 정보**

  - application.erb로부터 **User List 부분 복붙**
  - **user/created_at 정리** - 이때 `f.created_at.strftime("%Y-%m-%d")` 으로 예쁘게 포맷.
  - **margin, padding 조정** - helper classes(h5bp.scss)를 이용
  - **title/content 정리** - Typography 참고해서 title에 클래스 적용.

- **댓글**

  - **더보기버튼** - 원래 있던 버튼에서 글자만 바꿔주기
  - **목록** 
    - **List**로 작성
    - current_user가 쓴 댓글이면 **delete** 표시
    - **margin, padding 조정** - custom.scss에서도
  - **작성**
    - **form** 복붙 https://getmdl.io/components/index.html#textfields-section 후 name, id, for 맞춰주기
    - **grid** 복붙 https://getmdl.io/components/index.html#layout-section/grid 후 정리. 안쪽 그리드는 spacing 안생기도록 조정.
    - **button** 복붙 https://getmdl.io/components/index.html#buttons-section (색상 primary로 변경하고 custom css로 위치 이동. 이때 ~ 선택자 설명하기)
    - **margin, padding 조정**

- **도구모음**

  - if/else문 추가 - 내 글일 때와 타인 글일 때
  - 내 글일 때
    - 수정, 삭제 - 클래스 그대로 입히기, 아이콘 찾기
  - 타인 글일 때
    - 팔로우, 좋아요 - 클래스 그대로 입히기, 아이콘 찾기
    - `mdl-color-text--grey-500` 와 `mdl-color-text—accent`로 색상 바꿔주기

- **글쓰기** 

  - fab button 복붙 https://getmdl.io/components/index.html#buttons-section
  - Custom css로 fix해주기

- **정렬** 

  - 묻지도 따지지도 말고 `appication.js`에 JS 추가

  ```js
  // init Masonry
  if (document.querySelector(".js-grid")) {
    let msnry = new Masonry( '.js-grid', {
      itemSelector: '.mdl-card',
      columnWidth: '.js-grid-sizer',
      gutter: '.js-gutter-sizer',
      percentPosition: true,
      horizontalOrder: true,
      stagger: 30,
      // nicer reveal transition
      visibleStyle: { transform: 'translateY(0)', opacity: 1 },
      hiddenStyle: { transform: 'translateY(100px)', opacity: 0 },
    });
    setTimeout( function() {
      msnry.layout();
    }, 100 );
  };
  ```

  - 묻지도 따지지도 말고 `index.erb`에 아래 네 줄 추가

  ```erb
  <div class="js-grid">
    <div class="js-grid-sizer"></div>
    <div class="js-gutter-sizer"></div>
    ...
  </div> <!-- create 전에 -->
  ```

<br>

#### 4.3. `feeds/new.erb`

- card 복붙
  - `mdl-card—title`하나만 사용
- form 복붙
- submit button 복붙
- grid 적용
  - card : `mdl-cell mdl-cell--12-col-phone mdl-cell--8-col-tablet mdl-cell--6-col-desktop mdl-cell--3-offset-desktop`
  - form : `mdl-cell mdl-cell--12-col`
  - 제목/내용, 서브밋 : `mdl-cell mdl-cell--8-col-desktop mdl-cell--2-offset-desktop mdl-cell--6-col-tablet mdl-cell--1-offset-tablet`
- margin 및 padding 조정




<br>

#### 4.4. `sessions`

4.3.과 유사

  ​