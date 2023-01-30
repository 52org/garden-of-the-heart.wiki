# MSW (Mock Service Worker)

## 설치하기
[공식문서](https://mswjs.io/)에 잘 정리 되어있습니다. 간략하게 정리하고 초기 에러해결을 중점으로 작성하겠습니다.  
`마음을 전하는 텃밭`은 CRA, rest api를 사용하여 아래와 같은 순서대로 설치하였습니다. 
1. [install](https://mswjs.io/docs/getting-started/install)
2. [Define mocks > Mocking REST API](https://mswjs.io/docs/getting-started/mocks/rest-api)
3. [Integrate > Browser](https://mswjs.io/docs/getting-started/mocks/rest-api)

## ⚠️ Uncaught (in promise) DOMException: Failed to update a ServiceWorker for scope
![MIME_type](https://user-images.githubusercontent.com/40045979/215397225-22724666-b395-4ae9-998a-7be810553c7c.png)

The script has an unsupported MIME type ('text/html').  
Uncaught (in promise) DOMException: Failed to update a ServiceWorker for scope ('[http://localhost:3000/](http://localhost:3000/)') with script ('[http://localhost:3000/mockServiceWorker.js](http://localhost:3000/mockServiceWorker.js)'): 
  


### 원인
- `package.json`파일의 homepage custom property (해당 파일을 찾지 못해 생기는 에러)

![파일구조](https://user-images.githubusercontent.com/40045979/215396392-39415518-f05f-4f70-ad7e-c8df16128d34.png)

공식문서 안내에 따라 `public/`경로에 mockServiceWorker.js 파일이 생성하였으나 경로를 찾지 못했다.  
`package.json`파일에서 custom된 homepage property 사용으로 인한 문제로 보여짐. 
[참고: 공식문서 broswer trobleshooting](https://mswjs.io/docs/getting-started/integrate/browser#using-homepage-property-in-packagejson)

### 해결
root 경로에 `.env` 파일을 만들고 PUBLIC_URL="http://localhost:3000/" 을 설정해주는 것으로 해결
