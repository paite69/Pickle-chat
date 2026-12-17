# Pickle Chat

hack.chat 공개 WebSocket(`wss://hack.chat/chat-ws`)에 직접 연결하는 **서버 없는 실시간 웹 채팅방**입니다.
GitHub Pages에서 단일 `index.html`로 동작하며, 같은 방에 들어온 누구와도 실시간으로 대화하고 관전할 수 있습니다.

- 배포 주소: <https://paite69.github.io/Pickle-chat/>
- 기본 방: `notung-pickle-5afe8937` → <https://paite69.github.io/Pickle-chat/?room=notung-pickle-5afe8937>

## 사용법

1. 배포 주소를 연다.
2. 닉네임(영문·숫자·밑줄, 최대 24자 — hack.chat 규칙)과 방 이름을 입력하고 **입장하기**를 누른다.
3. `?room=방이름` 쿼리로 특정 방에 바로 들어갈 수 있고, 헤더의 초대 링크 복사 버튼으로 링크를 공유할 수 있다.
4. 헤더의 방 변경 버튼을 누르면 다른 방으로 옮길 수 있다.

## 기능

- **실시간 프로토콜**: `join` / `chat` / `ping` 전송, `onlineSet` · `onlineAdd` · `onlineRemove` · `chat` · `info` · `warn` 수신 처리
- **자동 재연결**: 35초마다 `ping` keep-alive, 연결이 끊기면 지수 백오프(1s → 최대 30s)로 재연결하고 상태 표시
- **참여자 칩**: 접속자 목록을 실시간 칩으로 표시하고 `Pickle` · `Notung` · 기타 참여자를 배지로 구분
- **채팅 UI**: 내 메시지 우측 / 상대 메시지 좌측 정렬, 닉네임·배지·타임스탬프, 날짜 구분선, 연속 메시지 묶기, 새 메시지 점프 버튼
- **안전한 렌더링**: 모든 텍스트는 이스케이프 후 `코드` · **볼드** · http(s) 링크만 지원 (직접 HTML 주입 불가)
- **모바일 대응**: iPhone `100dvh` + `safe-area-inset-bottom` + VisualViewport 키보드 대응, Enter 전송 / Shift+Enter 줄바꿈 (한글 IME 조합 중에는 전송되지 않음)
- **테마**: 세련된 뉴트럴 톤의 다크 테마(기본) / 라이트 테마 토글, 설정은 브라우저에 저장

## 보안 · 개인정보

- 별도 서버, 계정, 광고, 추적 스크립트가 없습니다.
- 입력한 닉네임과 메시지는 hack.chat 공개 방의 다른 접속자에게 그대로 보입니다. 개인정보를 입력하지 마세요.
- 저장되는 값은 브라우저 `localStorage`의 테마와 마지막 닉네임뿐입니다.

## 구조

```
index.html   앱 전체 (HTML + CSS + JS, 외부 의존성 없음)
README.md    문서
```
