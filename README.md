# Branchat

AI 대화의 일부를 선택해 별도 대화에서 후속 질문을 보낼 수 있는 Chrome 확장 프로토타입입니다. 대화 화면의 선택 영역을 확장 사이드 패널로 보내 새 질문에 붙일 수 있습니다.

## 사용 흐름

1. ChatGPT에서 후속 질문에 필요한 텍스트를 선택합니다.
2. 분기 버튼으로 선택한 텍스트를 확장의 사이드 패널에 보냅니다.
3. 후속 질문을 입력하면 선택한 텍스트와 질문을 새 대화에 전달합니다.

서버에는 채팅·폴더 트리 및 부모 맥락 요약 API가 있습니다. 현재 확장의 분기 후 서버 저장은 구현 중입니다.

## 로컬에서 불러오기

Node.js 22.12 이상과 Chrome이 필요합니다.

```sh
cd package
npm ci
npx vite build
```

Chrome에서 `chrome://extensions`를 열고 개발자 모드를 켠 뒤, **압축해제된 확장 프로그램을 로드합니다**를 선택해 `package/dist`를 불러옵니다. `npm run build`는 번들 생성 전 TypeScript 검사도 실행하며, 현재 `develop`의 미사용 선언에서 검사가 실패합니다.

로그인 흐름을 연결하려면 [Branchat Server](https://github.com/BranchatBH/Branchat-SERVER)와 Google OAuth 설정이 필요합니다. `package/.env.local`에 API 주소(`VITE_API_ORIGIN`)와 인증 설정(`VITE_AUTH_ENDPOINT`, `VITE_GOOGLE_CLIENT_ID`, `VITE_REDIRECT_URI`)을 지정한 뒤 다시 빌드합니다.

## 코드 구성

| 경로 | 역할 |
| --- | --- |
| [`package/src/content`](package/src/content) | 대화 화면에 버튼을 표시하고 웹 페이지와 연동 |
| [`package/src/sidepanel`](package/src/sidepanel) | 선택한 텍스트 확인과 후속 질문 작성 |
| [`package/src/background`](package/src/background) | 탭 이벤트와 확장 메시지 처리 |
| [`package/manifest.config.ts`](package/manifest.config.ts) | Chrome Manifest V3 설정 |

**스택** · React · TypeScript · Vite · CRXJS
