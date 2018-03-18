## npm 명령어
npm install <module> : 이 모듈을 부품으로 사용
npm install <module> -g : 이 모듈을 독립적으로 사용
npm install <module> --save : 이 프로젝트의 의존성을 명시하여 이 프로젝트의 패키지를 쉽게 가져올 수 있다.

npm init -> npm상에서 현재의 디렉토리를 패키지로 지정, 초기화 (다른 사람도 npm으로 이것을 쉽게 다운받을 수 있다)

## callback function
callback function : 사용자에 의해 호출되는 것이 아닌 특정 함수에서 호출돼 필요시 코드 내에서 사용되는 함수
 -> 일회성 함수의 경우 콜백 함수를 익명함수로 지정하여 사용 시 코드를 간결하게 할 수 있음

## 순서
동기 실행은 순서대로 실행, 비동기 실행은 중간에 비동기함수가 있으면 그 다음것이 먼저 실행될 수 있다.

javascript, npm, router(중개자) <= node.js, module, controller(연결을 도와줌)
