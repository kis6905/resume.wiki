## Overview
Vue3 + Typescript + Vite 로 개발하면서 발생한 문제들과 해결 방법을 기록한다.

## Vite + Typescript 환경에서 .env 읽는 방법
front 부터 작업하면서 api 가 아직 없다보니 mock api 가 필요했고, axios-mock-adapter 를 사용해 테스트까지 완료한 상태였다.  
이제 환경변수(.env)를 통해 --mode mock 인경우 mock setup을 하도록 작업하면 되는 상황이었는데,  
기존에 알고있던 방법인 process.env 으로 접근이 실패했고, 해결하는데 시간이 조금 소요됐다.  
  
- project root path에 .env 생성 후 process.env.MY_VAL 로 접근했으나 실패 
  ```javascript
  console.log(process.env.MY_VAL); // undefined
  ```

[공식 문서](https://vitejs.dev/guide/env-and-mode.html#env-variables)를 보니 vite 에선 import.meta.env 로 접근해야 한다고 한다. 그러나 실패했다.
- process.env.MY_VAL 로 접근했으나 실패 
  ```javascript
  console.log(import.meta.MY_VAL); // undefined
  ```
  > import.meta 는 컨텍스트별 메타데이터를 노출한다고 한다.  
  > 여기에는 URL과 같은 모듈에 대한 정보가 포함된다.  
  > https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import.meta


  