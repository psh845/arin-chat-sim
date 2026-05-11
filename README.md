# Arin Chat Sim

서아린 캐릭터와 대화하는 단일 HTML 기반 AI 연애 시뮬레이션 채팅 UI입니다. Google Gemini와 OpenAI ChatGPT API를 선택해서 테스트할 수 있고, 대화 흐름에 따라 호감도와 캐릭터 이미지가 바뀝니다.

## 실행 방법

1. `index.html`을 브라우저에서 엽니다.
2. 처음 실행 시 뜨는 `API 설정` 창에서 엔진, 모델, API 키를 입력합니다.
3. 하단 입력창에 메시지를 입력하고 `전송` 또는 Enter를 누릅니다.

GitHub Pages 배포 URL:

```text
https://psh845.github.io/arin-chat-sim/
```

## 파일 구조

```text
.
├─ index.html
├─ README.md
└─ Resource/
   ├─ arin_level0.png
   ├─ arin_level1.png
   ├─ arin_level2.png
   └─ arin_level3.png
```

## 현재 구현된 기능

- [x] 단일 HTML 파일 구성
- [x] 파스텔 핑크/화이트 톤 반응형 UI
- [x] PC/모바일 대응 레이아웃
- [x] 카카오톡 스타일 좌우 말풍선
- [x] 채팅 길어질 때 자동 하단 스크롤
- [x] Enter 키 전송
- [x] 캐릭터 이미지 중앙 표시
- [x] 캐릭터 이미지 16:9 비율에 맞춘 배치
- [x] `Resource` 폴더 이미지 사용
- [x] 상단 상태 표시
- [x] `호감도: XX/100`
- [x] `기분: 삐짐/무심함/괜찮음/설렘`
- [x] 현재 사용 엔진/모델 표시
- [x] API 설정 모달
- [x] 엔진 선택: Gemini / OpenAI
- [x] 모델 선택 기능
- [x] Gemini 모델: `gemini-2.5-flash-lite`, `gemini-2.5-flash`, 직접 입력
- [x] OpenAI 모델: `gpt-4o-mini`, 직접 입력
- [x] API 키 localStorage 저장
- [x] 현재 엔진 API 키 삭제
- [x] 전체 API 설정 초기화
- [x] 게임 진행 상태 초기화
- [x] API 키 발급 Help 섹션
- [x] Gemini API 요청 연동
- [x] OpenAI Chat Completions API 요청 연동
- [x] 엔진별 요청 JSON 구조 분기
- [x] 서아린 통합 페르소나 주입
- [x] AI 응답에서 `[호감도: 숫자]` 태그 추출
- [x] 태그는 화면에 표시하지 않음
- [x] 호감도 변화에 따라 기분 텍스트 자동 변경
- [x] 호감도 변화에 따라 캐릭터 이미지 자동 변경
- [x] Gemini 일시 오류 시 다른 Gemini 후보 모델로 자동 재시도
- [x] API 오류 시 캐릭터 말투로 에러 표시
- [x] 오류 말풍선 옆 `재시도` 버튼
- [x] 불완전하게 끊긴 응답 보정 로직

## 호감도/이미지 단계

| 호감도 | 기분 | 이미지 |
| --- | --- | --- |
| 0-19 | 삐짐 | `Resource/arin_level0.png` |
| 20-39 | 무심함 | `Resource/arin_level1.png` |
| 40-79 | 괜찮음 | `Resource/arin_level2.png` |
| 80-100 | 설렘 | `Resource/arin_level3.png` |

## 테스트 체크리스트

### 기본 UI

- [ ] 페이지가 정상 로드된다.
- [ ] 상단에 `서아린`, 호감도, 기분, Mode가 보인다.
- [ ] 캐릭터 이미지가 깨지지 않고 중앙에 표시된다.
- [ ] 채팅창이 입력창과 겹치지 않는다.
- [ ] 모바일 폭에서도 요소가 깨지지 않는다.

### API 설정

- [ ] 설정 버튼을 누르면 API 설정 모달이 열린다.
- [ ] 엔진을 Gemini로 바꾸면 Gemini 모델 목록이 보인다.
- [ ] 엔진을 OpenAI로 바꾸면 OpenAI 모델 목록이 보인다.
- [ ] 직접 입력 모델 선택 시 입력칸이 나타난다.
- [ ] API 키 저장 후 모달이 닫힌다.
- [ ] 현재 키 지우기가 선택한 엔진의 키만 삭제한다.
- [ ] 전체 초기화가 키, 엔진, 모델, 게임 상태를 초기화한다.

### 채팅

- [ ] 메시지를 보내면 유저 말풍선이 오른쪽에 추가된다.
- [ ] AI 응답 대기 중 `생각 중...` 말풍선이 보인다.
- [ ] AI 응답이 왼쪽 말풍선으로 표시된다.
- [ ] 긴 대화 후 스크롤이 자동으로 맨 아래로 이동한다.
- [ ] API 실패 시 오류 말풍선과 `재시도` 버튼이 보인다.
- [ ] `재시도` 버튼을 누르면 같은 메시지로 다시 요청한다.

### 게임 시스템

- [ ] AI 응답 후 호감도가 바뀐다.
- [ ] 호감도 변화에 따라 기분 텍스트가 바뀐다.
- [ ] 호감도 변화에 따라 이미지가 바뀐다.
- [ ] 게임 초기화 시 호감도 15, 기분 삐짐으로 돌아간다.
- [ ] 게임 초기화 시 API 키는 유지된다.

### 모델 선택

- [ ] Gemini Lite 선택 시 `Mode: Gemini 2.5 Flash Lite` 또는 Lite 계열 표시가 나온다.
- [ ] Gemini Flash 선택 시 해당 모델로 요청된다.
- [ ] Gemini 선택 모델이 일시 실패하면 후보 모델로 재시도된다.
- [ ] OpenAI 선택 시 `gpt-4o-mini`로 요청된다.
- [ ] 직접 입력 모델명이 틀리면 API 에러가 표시된다.

## API 키 발급 링크

- OpenAI: https://platform.openai.com/api-keys
- Google Gemini: https://aistudio.google.com/app/apikey

## 보안 메모

현재 구현은 로컬 테스트와 GitHub Pages 데모용입니다. API 키는 브라우저 `localStorage`에 저장되며, 실제 서비스에서는 이 방식으로 배포하면 안 됩니다.

실제 서비스에서는 다음 구조를 사용해야 합니다.

```text
브라우저 -> 내 서버 -> OpenAI/Gemini API
```

이렇게 해야 API 키가 사용자 브라우저에 직접 노출되지 않습니다.

## 알려진 한계

- 무료 API 티어에서는 모델 사용량 제한이나 서버 혼잡으로 실패할 수 있습니다.
- GitHub Pages는 정적 호스팅이라 서버 프록시를 제공하지 않습니다.
- 대화 기록은 새로고침하면 초기화됩니다.
- API 키와 선택 모델은 같은 브라우저의 localStorage에만 남습니다.

## 배포 전 확인

- [ ] `index.html`이 저장소 루트에 있다.
- [ ] `Resource` 폴더와 이미지 파일 4개가 함께 올라가 있다.
- [ ] GitHub Pages 설정이 `main` 브랜치, `/root`로 되어 있다.
- [ ] 배포 후 브라우저에서 강력 새로고침한다.
- [ ] API 키가 코드에 하드코딩되어 있지 않다.
