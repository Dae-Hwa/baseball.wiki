# Firebase와 구글 로그인 연결
이전에 만들었던 Firebase 프로젝트 페이지로 가보면, Authentication 이라는 탭이 있습니다. <br/>
클릭하면 Firebase와 연동하여 로그인 기능을 제공하는 플랫폼 목록이 뜹니다.<br/>
구글을 먼저 클릭해 봅시다.<br/>
![014](https://user-images.githubusercontent.com/71166372/117243714-b7e9f500-ae72-11eb-8d3e-8c5d0c30ac2b.jpg)

<br/>

팝업 상단의 사용설정을 켜주고, 유저에게 보여주고 싶은 공개용 이름과, 본인의 이메일을 적고 저장을 누릅니다.<br/>
![015](https://user-images.githubusercontent.com/71166372/117243553-6ccfe200-ae72-11eb-8d69-be31515bbaed.JPG)

<br/>
다시 우리의 홈페이지로 가서 구글 로그인 버튼을 클릭하면, <br/>
구글 계정으로 로그인을 하는 팝업 창이 뜹니다. <br/>

![016](https://user-images.githubusercontent.com/71166372/117244073-5b3b0a00-ae73-11eb-8b2f-9aa9407bf7c4.JPG)

<br/>


# Firebase 와 깃허브 로그인 연결
이번엔 깃허브로 로그인 하는 기능을 추가해 보겠습니다.<br/>
구글 로그인 설정했을 때와 똑같이, Firebase 프로젝트의 Authentication 탭 페이지에서
Github 를 찾아 클릭합니다.<br/>
빨간펜으로 표시된 링크를 클립보드에 복사해둡니다. <br/>

![017](https://user-images.githubusercontent.com/71166372/117245171-5b3c0980-ae75-11eb-8268-1bcf8a168402.JPG)


<br/>
본인의 깃허브 페이지로 접속해서, 프로필 사진을 클릭합니다. <br/>

![018](https://user-images.githubusercontent.com/71166372/117245175-5c6d3680-ae75-11eb-8754-6d76fa752b83.JPG)

<br/>
계정 설정 페이지에서, Developer Settings 탭으로 들어갑니다. <br/>

![019](https://user-images.githubusercontent.com/71166372/117245182-5f682700-ae75-11eb-9eb2-33682254b55a.JPG)

<br/>
New OAuth App 버튼을 클릭해 새로운 OAuth 앱을 등록합니다.

![020](https://user-images.githubusercontent.com/71166372/117245190-61ca8100-ae75-11eb-855b-7a0704e552db.JPG)

<br/>


Application Name : 자신이 운영하는 앱의 이름 <br/>
Homepage URL : 앱의 URL 주소 (아직 배포한 URL이 없다면 http://localhost:3000/)<br/>
Application description : 앱 설명 (Optional)<br/>
Authorization callback URL : 이전에 Firebase 의 Authentication 페이지에서 복사했던 주소를 붙여넣습니다. <br/>
![021](https://user-images.githubusercontent.com/71166372/117245193-62fbae00-ae75-11eb-8ac3-a6440db784e6.JPG) <br/>

<br/>
앱 등록이 완료되면, Client ID와 Client secrets(Generate a new client secret 클릭해서 생성) 를 따로 복사해둡니다. <br/>

**client secret 코드는 절대 외부에 유출되어선 안됩니다** <br/>

![022](https://user-images.githubusercontent.com/71166372/117245197-642cdb00-ae75-11eb-9ea0-4ad68e0ff5b6.JPG)

<br/>

Firebase의 Authentication 의 github 항목으로 돌아와서, <br/>
방금 복사한 Cliend ID와 Client secret을 각각 붙여넣어 줍니다. <br/>

![023](https://user-images.githubusercontent.com/71166372/117245201-65f69e80-ae75-11eb-81d9-bd699774d9c0.JPG)

<br/>


자신의 웹사이트로 돌아와서 github 로그인 버튼을 누르면, 깃허브로 로그인 여부를 묻는 팝업 창이 뜹니다. <br/>
(저는 이전에 이미 로그인을 해서 팝업이 바로 닫힙니다)<br/>

![024](https://user-images.githubusercontent.com/71166372/117245208-6858f880-ae75-11eb-93f0-3a911e8c1071.JPG)





 
