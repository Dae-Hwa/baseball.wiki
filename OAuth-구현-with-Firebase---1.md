# 들어가며
프론트 단에서 OAuth 구현 방법을 설명한 글입니다.<br>
Github와 Google 두 플랫폼을 통한 OAuth 로그인을 구현해보겠습니다.<br>
참고한 학습자료 링크는 본문 맨 밑에 있습니다.


# 시작하기
OAuth 구현 방법을 순서대로 배워봅시다.

# 모듈 설치
콘솔에 다음과 같이 입력합니다.
```
npm i firebase
```


# Firebase 프로젝트 생성
[Firebase](https://firebase.google.com/?hl=ko) 에 접속하고, 시작하기 버튼을 누릅니다.

![001](https://user-images.githubusercontent.com/71166372/117234644-5a4cad00-ae60-11eb-9275-feff5355845d.JPG)

<br>

프로젝트 추가 버튼을 누릅니다.
![002](https://user-images.githubusercontent.com/71166372/117234757-8d8f3c00-ae60-11eb-8b69-e2582702aab5.JPG)

<br>

원하는 프로젝트 명을 입력하고, 계속을 누릅니다.<br>
![003](https://user-images.githubusercontent.com/71166372/117234849-b9122680-ae60-11eb-8fc4-b916603e7177.JPG)

<br>

프로젝트에 대한 여러 데이터 인사이트를 제공하는 구글 애널리틱스 기능을 사용할 것이냐고 묻는 창이 뜨는데,<br>
어디까지나 옵션이기 때문에, 체크 하든 말든 상관 없을 것 같습니다.<br>
![004](https://user-images.githubusercontent.com/71166372/117234958-e8c12e80-ae60-11eb-8e15-2399053ff1fe.JPG)

<br>

프로젝트가 생성되었습니다.
![005](https://user-images.githubusercontent.com/71166372/117234963-e9f25b80-ae60-11eb-95ad-cccbf22b9eb4.JPG)


<br>

프로젝트 생성을 마쳤으니 2편에서는 웹 앱을 생성해 보겠습니다.

<br>

# 참고한 학습자료
https://www.youtube.com/watch?v=MG3ZTfdxODA&list=WL&index=1&t=614s