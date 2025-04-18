
## 필요한 도구 설치
```bash
# Firebase CLI 설치
npm install -g firebase-tools

# 프로젝트 디렉토리에서 초기화
firebase init functions
```

## 에뮬레이터 실행
```bash
# 에뮬레이터 시작
firebase emulators:start

# 또는 Functions만 시작
firebase emulators:start --only functions
```

에뮬레이터가 시작되면 터미널에서 Firebase Emulator Suite UI에 접근할 수 있는 링크를 알려줍니다.

## 함수 타입에 따른 테스트 방법

### `onRequest` 함수 테스트
HTTP 엔드포인트로 작동하는 `onRequest` 함수는 curl이나 브라우저로 직접 테스트할 수 있습니다.

```bash
# curl로 테스트
curl http://localhost:5001/[프로젝트ID]/us-central1/[함수이름]

# POST 요청 보내기
curl -X POST http://localhost:5001/[프로젝트ID]/us-central1/[함수이름] \
  -H "Content-Type: application/json" \
  -d '{"key": "value"}'
```

### `onCall` 함수 테스트
`onCall` 함수는 Firebase SDK를 통해 호출해야 합니다. 다음은 Node.js 테스트 스크립트 예시입니다:

```javascript
// test-function.js
const { initializeApp } = require("firebase/app");
const { getFunctions, connectFunctionsEmulator, httpsCallable } = require("firebase/functions");

// Firebase 초기화
const app = initializeApp({ projectId: "[프로젝트ID]" });
const functions = getFunctions(app);

// 로컬 에뮬레이터에 연결
connectFunctionsEmulator(functions, "127.0.0.1", 5001);

// 함수 호출
const myFunction = httpsCallable(functions, '[함수이름]');
myFunction({ key: "value" })
  .then(result => {
    console.log("성공:", result.data);
  })
  .catch(error => {
    console.error("오류:", error);
  });
```


실행 방법:  
프로젝트 폴더 내 functions 폴더 안에서 이뤄져야 합니다.

```bash
# 필요한 패키지 설치
npm install firebase

# 테스트 스크립트 실행
node test-function.js
```

테스트 스크립트 실행 후에는 Firebase Emulator Suite UI에서 정확한 로그를 확인하세요.  
실행 후에 index.js 파일 내용을 변경하면 잠시 후 자동으로 Emulator가 변경 내용을 반영하니 참고 바랍니다.  

## Firebase Functions v2에서 주의할 점
Firebase Functions v2에서는 `onCall` 함수의 매개변수 구조가 변경되었습니다:

```javascript
// Functions v2에서 올바른 사용법
exports.myFunction = onCall({
  // 옵션
}, async (request, context) => {
  // 데이터는 request.data에서 접근
  const data = request.data || {};
  
  // 이후 처리...
});
```

## 디버깅 팁
1. **로깅 활용**: 실행 중인 함수의 상태와 데이터를 확인하기 위해 `console.log`를 적극 활용하세요.

```javascript
console.log("데이터 수신:", JSON.stringify(request.data, null, 2));
```

2. **Emulator UI 확인**: Firebase Emulator Suite UI에서 함수 실행 로그를 확인할 수 있습니다.
3. **방어적 코딩**: 데이터 존재 여부를 항상 체크하고 기본값을 설정하세요.

```javascript
const data = request.data || {};
const someValue = data.someKey || "기본값";
```

4. **Node.js 버전 확인**: Firebase Functions의 target Node.js 버전과 로컬 환경의 버전이 일치하는지 확인하세요. 불일치할 경우 `package.json`의 `engines` 필드를 수정하거나 NVM을 사용하여 버전을 전환할 수 있습니다.

로컬 테스트 환경에서 발생하는 문제가 프로덕션 환경과 다를 수 있다는 점을 기억하세요. 항상 최종 테스트는 실제 환경에서 수행하는 것이 좋습니다.