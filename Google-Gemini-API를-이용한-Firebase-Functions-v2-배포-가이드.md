이 문서는 Google Gemini API를 사용한 Firebase Functions v2를 배포하는 방법에 대한 안내입니다.

## 초기 설정

Firebase 프로젝트 초기화는 [Firebase 공식 문서](https://firebase.google.com/docs/functions/get-started?gen=2nd#node.js_1)에서 안내하는 1~3단계를 따라 진행합니다.


## Google Gemini API 설정

[Google AI 공식 문서](https://ai.google.dev/api?hl=ko&lang=node)를 참고하여 Google Gemini API를 설정합니다.

```bash
# functions 디렉토리로 이동
cd functions

# Google Gemini API 패키지 설치
npm install @google/genai
```

`functions` 디렉토리로 이동해야 하는 이유:
1. 이 디렉토리가 별도의 Node.js 프로젝트로 취급됨
2. 자체 `package.json`과 `node_modules`를 가지고 있어서 여기에 패키지를 설치해야 함
3. 이 디렉토리의 코드만 Cloud Functions에 배포됨


AI 호출하는 코드 작성 시에는 아래의 코드를 참고하기 바랍니다.
``` javascript
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({ apiKey: "YOUR_API_KEY" });

async function main() {
  const response = await ai.models.generateContent({
    model: "gemini-2.0-flash",
    contents: "Explain how AI works in a few words",
  });
  console.log(response.text);
}

main();
```





## API 키 환경 변수 설정

Firebase Functions v2에서는 `functions.config()`가 더 이상 사용되지 않고, Secret Manager를 사용해야 합니다.

```bash
# Gemini API 키를 시크릿으로 설정
firebase functions:secrets:set GEMINI_API_KEY
```

명령어를 실행하면 API 키를 입력하라는 프롬프트가 표시됩니다. 발급받은 API 키를 복사하여 붙여넣으세요.

> 참고: 처음 시크릿을 설정할 때는 Google Cloud Secret Manager를 초기화하기 때문에 몇 분 정도 시간이 걸릴 수 있습니다.

## 코드 작성

`functions/index.js` 파일에 원하는 코드를 작성합니다.

## 알아두면 좋은 점

1. **Firebase Functions v2의 환경변수 변경사항**:
   - Firebase Functions v2에서는 `functions.config()`가 더 이상 사용되지 않음
   - 기존: `firebase functions:config:set gemini.apikey="YOUR_API_KEY"`
   - 새 방식: `firebase functions:secrets:set GEMINI_API_KEY`

2. **옵셔널 체이닝 주의사항**:
   - 코드에서 옵셔널 체이닝 문법(`?.`)을 사용할 경우 ESLint 설정에 따라 오류가 발생할 수 있음
   - 다음과 같은 코드는 문제가 될 수 있음:
     ```javascript
     category: request.body?.categories?.[0] || "할 일"
     ```
   - 대신 다음과 같이 작성:
     ```javascript
     const categories = request.body && request.body.categories;
     const category = categories && categories.length > 0 ? categories[0] : defaultCategory;
     ```

3. **Google Gemini API 모델 변경**:
   - 코드에서 모델명을 올바르게 사용해야 함
   - 예시: `"gemini-2.0-flash"` 또는 문서에 명시된 최신 모델명

4. **배포 오류 디버깅**:
   - "Container Healthcheck failed" 오류가 발생하면 로그를 확인하고, 오류 메시지를 분석해야 함
   - Cloud Run 로그에서 자세한 오류 정보를 확인할 수 있음

## 배포

마지막으로 함수를 배포합니다:

```bash
firebase deploy --only functions
```

배포가 완료되면 Firebase 콘솔에서 함수가 성공적으로 등록되었는지 확인할 수 있습니다.

## 문제 해결

만약 배포 중 오류가 발생한다면:

1. **API 키가 올바르게 설정되었는지 확인**:
   ```bash
   firebase functions:secrets:list
   ```

2. **옵셔널 체이닝 문법을 사용하지 않았는지 확인**

3. **로그 확인**:
   ```bash
   firebase functions:log
   ```

4. **패키지가 올바르게 설치되었는지 확인**:
   ```bash
   cd functions
   npm list @google/genai
   ```
