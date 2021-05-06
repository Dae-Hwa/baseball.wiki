# 앱 생성

프로젝트 창에서 웹 앱 생성 버튼을 누릅니다.<br>
![006](https://user-images.githubusercontent.com/71166372/117235560-ead7bd00-ae61-11eb-9838-f4f178b9e965.jpg)

<br>

원하는 앱 이름을 입력하고, 등록합니다.<br>
![007](https://user-images.githubusercontent.com/71166372/117237139-3e97d580-ae65-11eb-9dd7-d9aa1134403b.JPG)


<br>

앱 등록을 마치면, 스크립트가 나오는데, 제가 선택한 부분만큼만 `Ctrl+C` 로 복사해 둡니다.<br>
![008](https://user-images.githubusercontent.com/71166372/117237146-422b5c80-ae65-11eb-85e6-116acdd7158c.JPG)

<br>

혹시나 스크립트를 다시 보고 싶으시다면, 프로젝트 메인 화면-프로젝트 설정 으로 들어가면 됩니다.<br>
![009](https://user-images.githubusercontent.com/71166372/117237151-43f52000-ae65-11eb-8d53-d715a31f6e74.JPG)

<br>

CRA로 만든 리액트 프로젝트를 켜고, `src/config/firebase-config.js` 를 생성합니다.<br>
![010](https://user-images.githubusercontent.com/71166372/117237154-45bee380-ae65-11eb-8aed-920ba7ef04a0.JPG)

<br />

# 환경설정
firebase-config.js 파일에 아까 복사해둔 스크립트를 붙여넣고, <br/>
아래와 같이 `import` 구문과 `export` 구문을 추가해 모듈화 해줍니다.

```javascript
// src/config/firbase-config.js

import firebase from 'firebase';

const firebaseConfig = {
  apiKey: '복사한내용',
  authDomain: '복사한내용',
  projectId: '복사한내용',
  storageBucket: '복사한내용',
  messagingSenderId: '복사한내용',
  appId: '복사한내용',
  measurementId: '복사한내용',
};
// Initialize Firebase
firebase.initializeApp(firebaseConfig);
firebase.analytics();

export default firebase;

```

<br/>
`src/config` 경로에 플랫폼(구글, 깃허브) 별로 Provider를 정의해 놓을 파일을 생성합니다.<br/>

![012](https://user-images.githubusercontent.com/71166372/117241566-6fc8d380-ae6e-11eb-83e5-e25552f46147.JPG) 

<br/>

```javascript
// src/config/authMethods.js

import firebase from 'firebase';

export const facebookProvider = new firebase.auth.FacebookAuthProvider();
export const googleProvider = new firebase.auth.GoogleAuthProvider();
export const githubProvider = new firebase.auth.GithubAuthProvider();

```
<br/>

OAuth 를 실행할 서비스 파일도 하나 만들어 둡니다.<br/>
![011](https://user-images.githubusercontent.com/71166372/117241489-3f813500-ae6e-11eb-93a3-c7394cb065f9.JPG)<br/>

```javascript
// /src/service/auth.js

// firebase 는 node_modules 에서 불러오는게 아니라, config에서 셋업을 마친 firebase를 불러와야 합니다!
import firebase from '../config/firebase-config';

const socialMediaAuth = (provider) => {
  firebase
    .auth()
    .signInWithPopup(provider)
    .then((res) => res.user)
    .catch((er) => er);
};

export default socialMediaAuth;

```

<br/>

이제 App.js 에 로그인 버튼을 넣어 봅시다.
```javascript

// src/App.js

import { githubProvider, googleProvider } from './config/authMethods';
import socialMediaAuth from './service/auth';

function App() {
  const handleOnClick = async (provider) => {
    const res = await socialMediaAuth(provider);
    console.log(res);
  };
  return (
    <div className="App">
      <header className="App-header">
        <button onClick={() => handleOnClick(googleProvider)}>
          구글 로그인
        </button>
        <button onClick={() => handleOnClick(githubProvider)}>
          깃허브 로그인
        </button>
      </header>
    </div>
  );
}

export default App;

```

<br/>

이제 앱을 실행해보면 버튼은 잘 뜨지만, 아직 로그인은 되지 않습니다. <br/>
아직 우리의 firebase 가 google 이나 github 플랫폼과 연결되지 않았기 때문입니다.
![013](https://user-images.githubusercontent.com/71166372/117243124-8d4b6c80-ae71-11eb-915d-41881263e5f4.JPG)


<br/>
마지막 3편에서는 구글, 깃허브와 우리의 웹앱을 연결해보겠습니다.

