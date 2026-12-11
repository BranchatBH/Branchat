# Branchat

AI 대화 중간에 새로 생긴 질문을 다른 갈래에서 이어갈 수 있는 Chrome 확장입니다. 확장 화면에서 채팅과 폴더를 트리로 정리하고, 대화 화면에 분기 버튼을 표시합니다.

## 로컬에서 불러오기

Node.js 22.12 이상과 Chrome이 필요합니다.

```sh
cd package
npm ci
npx vite build
```

Chrome에서 `chrome://extensions`를 열고 개발자 모드를 켠 뒤, **압축해제된 확장 프로그램을 로드합니다**를 선택해 `package/dist`를 불러옵니다. `npm run build`는 번들 생성 전 TypeScript 검사도 실행하며, 현재 `develop`의 미사용 선언에서 검사가 실패합니다.

로그인과 대화 트리 기능을 사용하려면 [Branchat Server](https://github.com/BranchatBH/Branchat-SERVER)와 Google OAuth 설정이 필요합니다. `package/.env.local`에 API 주소(`VITE_API_ORIGIN`)와 인증 설정(`VITE_AUTH_ENDPOINT`, `VITE_GOOGLE_CLIENT_ID`, `VITE_REDIRECT_URI`)을 지정한 뒤 다시 빌드합니다.

## 코드 구성

| 경로 | 역할 |
| --- | --- |
| [`package/src/content`](package/src/content) | 대화 화면에 버튼을 표시하고 웹 페이지와 연동 |
| [`package/src/sidepanel`](package/src/sidepanel) | 확장 사이드 패널과 대화 트리 |
| [`package/src/background`](package/src/background) | 탭 이벤트와 확장 메시지 처리 |
| [`package/manifest.config.ts`](package/manifest.config.ts) | Chrome Manifest V3 설정 |

**스택** · React · TypeScript · Vite · CRXJS
