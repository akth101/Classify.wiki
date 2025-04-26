## 목차
- [함수 배포하기](##함수-배포하기)
- [[함수 삭제하기](https://claude.ai/chat/cb4b5a79-2de7-40e6-8e73-aa032f16b3a4#%ED%95%A8%EC%88%98-%EC%82%AD%EC%A0%9C%ED%95%98%EA%B8%B0)](#함수-삭제하기)
- [[함수의 이름, 지역 또는 트리거 수정하기](https://claude.ai/chat/cb4b5a79-2de7-40e6-8e73-aa032f16b3a4#%ED%95%A8%EC%88%98%EC%9D%98-%EC%9D%B4%EB%A6%84-%EC%A7%80%EC%97%AD-%EB%98%90%EB%8A%94-%ED%8A%B8%EB%A6%AC%EA%B1%B0-%EC%88%98%EC%A0%95%ED%95%98%EA%B8%B0)](#함수의-이름-지역-또는-트리거-수정하기)
  - [[함수 이름 바꾸기](https://claude.ai/chat/cb4b5a79-2de7-40e6-8e73-aa032f16b3a4#%ED%95%A8%EC%88%98-%EC%9D%B4%EB%A6%84-%EB%B0%94%EA%BE%B8%EA%B8%B0)](#함수-이름-바꾸기)
  - [[함수의 지역 또는 지역 변경하기](https://claude.ai/chat/cb4b5a79-2de7-40e6-8e73-aa032f16b3a4#%ED%95%A8%EC%88%98%EC%9D%98-%EC%A7%80%EC%97%AD-%EB%98%90%EB%8A%94-%EC%A7%80%EC%97%AD-%EB%B3%80%EA%B2%BD%ED%95%98%EA%B8%B0)](#함수의-지역-또는-지역-변경하기)

Firebase CLI 명령어나 함수 소스 코드에서 런타임 옵션을 설정하여 함수를 배포, 삭제 및 수정할 수 있습니다.

## 함수 배포하기

함수를 배포하려면 다음 Firebase CLI 명령어를 실행하세요:

```bash
firebase deploy --only functions
```

기본적으로 Firebase CLI는 모든 함수를 동시에 배포합니다. 프로젝트에 5개 이상의 함수가 포함된 경우, `--only` 플래그와 특정 함수 이름을 사용하여 편집한 함수만 배포하는 것이 좋습니다. 이런 방식으로 특정 함수를 배포하면 배포 프로세스 속도가 빨라지고 배포 할당량에 도달하는 것을 방지할 수 있습니다. 예를 들면:

```bash
firebase deploy --only functions:addMessage,functions:makeUppercase
```

대량의 함수를 배포할 때 표준 할당량을 초과하여 HTTP 429 또는 500 오류 메시지가 발생할 수 있습니다. 이 문제를 해결하려면 10개 이하의 그룹으로 함수를 배포하세요.

사용 가능한 명령어의 전체 목록은 Firebase CLI 참조를 확인하세요.

기본적으로 Firebase CLI는 소스 코드를 위해 `functions/` 폴더를 확인합니다. 원하는 경우 코드베이스나 여러 파일 세트로 함수를 구성할 수 있습니다.

## 함수 삭제하기

이전에 배포된 함수는 다음과 같은 방법으로 삭제할 수 있습니다:

- Firebase CLI에서 `functions:delete`를 사용하여 명시적으로 삭제
- Google Cloud 콘솔에서 명시적으로 삭제
- 배포 전 소스에서 함수를 제거하여 암시적으로 삭제

모든 삭제 작업은 프로덕션에서 함수를 제거하기 전에 확인을 요청합니다.

Firebase CLI에서의 명시적 함수 삭제는 여러 인수와 함수 그룹을 지원하며, 특정 지역에서 실행 중인 함수를 지정할 수 있습니다. 또한 확인 프롬프트를 무시할 수 있습니다.

```bash
# 지정된 이름과 일치하는 모든 함수를 모든 지역에서 삭제합니다.
firebase functions:delete myFunction

# 특정 지역에서 실행 중인 지정된 함수를 삭제합니다.
firebase functions:delete myFunction --region us-east-1

# 둘 이상의 함수 삭제
firebase functions:delete myFunction myOtherFunction

# 지정된 함수 그룹 삭제
firebase functions:delete groupA

# 확인 프롬프트 무시
firebase functions:delete myFunction --force
```

암시적 함수 삭제의 경우, `firebase deploy`는 소스를 분석하고 파일에서 제거된 모든 함수를 프로덕션에서 제거합니다.

## 함수의 이름, 지역 또는 트리거 수정하기

프로덕션 트래픽을 처리하는 함수의 이름을 바꾸거나 지역 또는 트리거를 변경하는 경우, 수정 중 이벤트 손실을 방지하려면 이 섹션의 단계를 따르세요. 이 단계를 따르기 전에 먼저 함수가 멱등성을 갖도록 해야 합니다. 변경 중에 함수의 새 버전과 이전 버전이 동시에 실행되기 때문입니다.

### 함수 이름 바꾸기

함수의 이름을 바꾸려면 소스에서 새로 이름이 바뀐 함수 버전을 만든 다음 두 개의 별도 배포 명령을 실행하세요. 첫 번째 명령은 새로 이름이 지정된 함수를 배포하고, 두 번째 명령은 이전에 배포된 버전을 제거합니다. 예를 들어 이름을 바꾸고 싶은 HTTP 트리거 웹훅이 있는 경우 다음과 같이 코드를 수정하세요:

#### Node.js

```javascript
// 이전
const {onRequest} = require('firebase-functions/v2/https');

exports.webhook = onRequest((req, res) => {
    res.send("Hello");
});

// 이후
const {onRequest} = require('firebase-functions/v2/https');

exports.webhookNew = onRequest((req, res) => {
    res.send("Hello");
});
```

그런 다음 다음 명령을 실행하여 새 함수를 배포하세요:

```bash
# 새 함수 배포
firebase deploy --only functions:webhookNew

# 배포가 완료될 때까지 기다립니다. 이제 두 함수가 모두 실행 중입니다.

# webhook 삭제
firebase functions:delete webhook
```

### 함수의 지역 또는 지역 변경하기

프로덕션 트래픽을 처리하는 함수의 지정된 지역을 변경하는 경우, 다음 단계를 순서대로 수행하여 이벤트 손실을 방지할 수 있습니다:

1. 함수의 이름을 바꾸고 원하는 대로 지역을 변경합니다.
2. 이름이 바뀐 함수를 배포하여 일시적으로 두 세트의 지역에서 동일한 코드를 실행합니다.
3. 이전 함수를 삭제합니다.

예를 들어, 현재 기본 함수 지역인 us-central1에 있는 Cloud Firestore 트리거 함수가 있고 이를 asia-northeast1로 마이그레이션하려면, 먼저 소스 코드를 수정하여 함수 이름을 바꾸고 지역을 수정해야 합니다.

#### Node.js

```javascript
// 이전
exports.firestoreTrigger = onDocumentCreated(
  "my-collection/{docId}",
  (event) => {},
);

// 이후
exports.firestoreTriggerAsia = onDocumentCreated(
  {
    document: "my-collection/{docId}",
    region: "asia-northeast1",
  },
  (event) => {},
);
```

업데이트된 코드는 지역과 함께 올바른 이벤트 필터(이 경우 document)를 지정해야 합니다. 자세한 내용은 Cloud Functions 위치를 참조하세요.

그런 다음 다음을 실행하여 배포하세요:

```bash
firebase deploy --only functions:firestoreTriggerAsia
```

이제 두 개의 동일한 함수가 실행 중입니다: firestoreTrigger는 us-central1에서 실행 중이고, firestoreTriggerAsia는 asia-northeast1에서 실행 중입니다.

그런 다음 firestoreTrigger를 삭제하세요:

```bash
firebase functions:delete firestoreTrigger
```

이제 asia-northeast1에서 실행 중인 firestoreTriggerAsia라는 하나의 함수만 있습니다.