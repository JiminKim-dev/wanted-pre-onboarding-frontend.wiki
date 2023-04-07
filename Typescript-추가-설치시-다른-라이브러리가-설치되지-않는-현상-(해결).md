## 문제
이미 구성된 CRA 프로젝트에 타입스크립트를 추가적으로 설치 한 뒤 다른 패키지를 인스톨 하는데 ERR가 생김

`npm install --save typescript @types/node @types/react @types/react-dom @types/jest`

<img width="743" alt="스크린샷 2023-04-07 오후 8 01 03" src="https://user-images.githubusercontent.com/85747667/230597989-43058a0d-03ba-47aa-9991-3edb172b6539.png">

## 원인
https://github.com/facebook/create-react-app/issues/13080

TypeScript 5.x 버전으로 업데이트 되면서 생긴 문제로 추정

## 해결

https://github.com/facebook/create-react-app/issues/13080#issuecomment-1495014468

```
"overrides": {
  "@typescript-eslint/typescript-estree": "^5.57.1",
  "fork-ts-checker-webpack-plugin": "^6.5.3",
  "typescript": "^5.0.3",
},
```
package.json에 해당 옵션 추가

<img width="728" alt="스크린샷 2023-04-07 오후 8 03 34" src="https://user-images.githubusercontent.com/85747667/230598296-cbe4b7fa-870f-445c-8a78-ec7dd607a19c.png">

install 성공
