# Firebase Functions v2 + Google Gemini API 연동 가이드

이 문서는 Firebase Functions v2에서 Google Gemini API를 사용하는 방법에 대한 안내입니다.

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

`functions/index.js` 파일을 다음과 같이 작성합니다:

```javascript
// The Cloud Functions for Firebase SDK to create Cloud Functions and triggers.
const {logger} = require("firebase-functions/logger");
const {onRequest} = require("firebase-functions/v2/https");

// The Firebase Admin SDK to access Firestore.
const {initializeApp} = require("firebase-admin/app");

// Google Generative AI SDK for Gemini
const genai = require("@google/genai");

// Initialize Firebase Admin
initializeApp();

// 메모 분석 함수
exports.analyzeMemo = onRequest({
  cors: true,
  // 환경 변수 접근 설정
  secrets: ["GEMINI_API_KEY"],
}, async (request, response) => {
  try {
    // POST 요청으로부터 데이터 추출
    const {memoText, categories} = request.body || {};

    if (!memoText) {
      response.status(400).json({error: "메모 내용이 필요합니다."});
      return;
    }

    // 카테고리가 없으면 기본값 설정
    const memoCategories = categories || ["할 일", "공부", "아이디어"];

    // 환경 변수에서 API 키 가져오기
    const apiKey = process.env.GEMINI_API_KEY;
    
    if (!apiKey) {
      logger.error("Gemini API 키가 설정되지 않았습니다.");
      response.status(500).json({
        error: "서버 구성 오류: API 키가 없습니다.",
        category: memoCategories[0],
        title: "처리 실패한 메모",
        content: memoText,
        tags: [],
      });
      return;
    }

    // Gemini 클라이언트 초기화
    const ai = new genai.GoogleGenAI({apiKey});

    // 프롬프트 구성
    const prompt = `
      아래의 메모를 분류해줘
      ${memoText}
      분류할 수 있는 카테고리는 다음과 같아
      ${memoCategories} 중 하나로 분류해야 해.
      그리고 10자 이내의 적절한 제목도 붙여줘야 해.
      또한 메모 원문을 그대로 복사해서 붙여넣어야 해.
      마지막으로 1개에서 3개의 태그를 붙여야 해.
      특히 조심해. 아래의 JSON 형식은 말 그대로 예시일 뿐이고
      네가 적절히 판단해서 최적의 태그 갯수를 산정한 다음에 태그를 붙이도록 해.
      그리고 마지막으로 메모 원문을 보고 카테고리가 공부라고 판단했을 경우
      이 내용을 가지고 복습이 가능하도록 질문을 하나 만들어줘.
      아래와 같이 JSON 형식으로 답변할 수 있도록 해
      {
        "category": "카테고리",
        "title": "제목",
        "content": "메모 원문",
        "tags": ["태그1", "태그2", ...],
        "question": "content 내용으로 만든 질문"
      }
    `;

    try {
      // Gemini API 호출
      const response_ai = await ai.models.generateContent({
        model: "gemini-2.0-flash",
        contents: prompt,
      });
      
      let responseText = response_ai.text || "";

      // JSON 형식 정제
      responseText = responseText.replaceAll("```json", "").replaceAll("```", "");

      // JSON 파싱 및 유효성 검사
      let parsedResponse;
      try {
        // 유효한 JSON인지 확인
        if (!responseText.trim().startsWith("{") ||
          !responseText.trim().endsWith("}")) {
          throw new Error("유효하지 않은 JSON 형식");
        }

        parsedResponse = JSON.parse(responseText);

        // 필수 필드 검증
        if (!parsedResponse.category || !parsedResponse.title ||
          !parsedResponse.content) {
          throw new Error("필수 필드 누락");
        }
      } catch (error) {
        logger.error("JSON 파싱 오류", error);
        // 기본값으로 대체
        parsedResponse = {
          category: memoCategories[0],
          title: "기본 제목",
          content: memoText,
          tags: [],
          question: "",
        };
      }

      // 응답 전송
      logger.info("메모 분석 완료", {structuredData: true});
      response.json(parsedResponse);
    } catch (apiError) {
      logger.error("Gemini API 호출 오류", apiError);
      response.status(500).json({
        error: "AI 서비스 호출 중 오류가 발생했습니다: " + apiError.message,
        category: memoCategories[0],
        title: "처리 실패한 메모",
        content: memoText,
        tags: [],
      });
    }
  } catch (error) {
    logger.error("메모 분석 중 오류 발생", error);
    
    const categories = request.body && request.body.categories;
    const defaultCategory = "할 일";
    const category = categories && categories.length > 0 ? categories[0] : defaultCategory;
    
    const memoText = request.body && request.body.memoText ? request.body.memoText : "";
    
    response.status(500).json({
      error: error.message,
      category: category,
      title: "처리 실패한 메모",
      content: memoText,
      tags: [],
    });
  }
});

// 테스트용 기본 함수
exports.helloWorld = onRequest((request, response) => {
  logger.info("Hello logs!", {structuredData: true});
  response.send("Hello from Firebase!");
});
```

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
