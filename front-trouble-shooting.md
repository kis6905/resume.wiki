## Overview
Vue3 + Typescript + Vite 로 개발하면서 발생한 문제들과 해결 방법을 기록한다.
<br/><br/>

## Vite + Typescript 환경에서 .env 읽는 방법
front 부터 작업하면서 api 가 아직 없다보니 mock api 가 필요했고, axios-mock-adapter 를 사용해 테스트까지 완료한 상태였다.  
이제 환경변수(.env)를 통해 --mode mock 인경우 mock setup을 하도록 작업하면 되는 상황이었는데,  
기존에 알고있던 방법인 process.env 으로 접근이 실패했고, 해결하는데 시간이 조금 소요됐다.  
  
- project root path에 .env 생성 후 process.env.MOCK_MODE 로 접근했으나 실패 
  ```ts
  console.log(process.env.MOCK_MODE); // undefined
  ```
<br/>

[공식 문서](https://vitejs.dev/guide/env-and-mode.html#env-variables)를 보니 vite 에선 ```import.meta.env``` 로 접근해야 한다고 한다. 그러나 실패했다.
- ```import.meta``` 를 찍어보면 env 가 없다.
  ```ts
  console.log(import.meta);
  ```
  ![](https://user-images.githubusercontent.com/20917534/161265342-f388126c-9052-48ac-97a7-a10cd99050d9.png)
  > import.meta 는 컨텍스트별 메타데이터를 노출한다고 한다.  
  > 여기에는 URL과 같은 모듈에 대한 정보가 포함된다.  
  > https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import.meta
<br/>

문서를 좀 더 내려보니 Typescript 를 위한 설명이 있었고, src 디렉토리에 env.d.ts 파일을 만들어 env 를 정의해줘야 한다.
- ```env.d.ts``` 생성
  ```ts
  interface ImportMetaEnv {
    readonly VITE_MOCK_MODE: boolean
  }

  interface ImportMeta {
    readonly env: ImportMetaEnv
  }
  ```
- 다시 확인
  ```ts
  console.log('VITE_MOCK_MODE', import.meta.env.VITE_MOCK_MODE); // VITE_MOCK_MODE true
  ```  
  ![image](https://user-images.githubusercontent.com/20917534/161267417-4384e375-54e4-4845-b4b9-401dd7fcee39.png)






