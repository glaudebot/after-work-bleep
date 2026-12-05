# 퇴근 후 삐-처리 (After-Work Bleep)

앱인토스 미니앱. 2026-11-23 출시, 광고 없음 (2026-11-28 토스 정책 변경으로 뺌).

```
src/
├─ App.jsx                  # 상태 허브: 설정·보상·첫 단어 선물·화면 전환, 표정·배경 계산
├─ data/
│  ├─ oaths.json            # 순화 비속어 102개 (등급·분류 type)
│  └─ templates.json        # 짤 템플릿 16개 (감탄사·명사·사람·공용)
├─ assets/                  # 복어 표정(character/), 시간대 어항 배경(bg/), 버튼 그림
├─ hooks/
│  ├─ useCountdown.js       # 초 경계 정렬 타이머 (드리프트·백그라운드 대응)
│  └─ useLocalStorage.js    # 안전한 LocalStorage 동기화
├─ lib/
│  ├─ time.js               # 근무 상태(before/working/off), 표정, 시간대. 야간근무 지원
│  ├─ captureAndSave.js     # html2canvas → 토스 SDK 저장 → Web Share → download 폴백
│  └─ toss.js               # 토스 웹뷰 여부, 토스 뒤로가기(backEvent) 화면 스택
└─ components/
   ├─ Countdown.jsx         # memo, 매초 리렌더를 여기로 격리
   ├─ Character.jsx         # 복어 (표정, 누르면 말풍선)
   ├─ Burst.jsx             # 퇴근 순간 펑 연출
   ├─ SettingsSheet.jsx     # 출퇴근 시간 설정
   ├─ Tour.jsx              # 첫 실행 안내 (말풍선)
   ├─ RewardModal.jsx       # 퇴근 보상·첫 단어 선물
   ├─ Collection.jsx        # 도감 (전체·국가별·등급별)
   ├─ MemeMaker.jsx         # 짤 편집 (템플릿·직접 쓰기·단어)
   ├─ MemeCard.jsx          # 짤 카드 (캡처 영역)
   ├─ PickerSheet.jsx       # 템플릿·단어 고르는 시트
   ├─ Modal.jsx             # 네이티브 dialog 오버레이
   └─ Icon.jsx
```

앱인토스 설정은 `apps-in-toss.config.ts`, `npm run build`가 `afterworkbleep.ait`를 만든다.

실행 방법과 문서는 [CLAUDE.md](CLAUDE.md) 참고.
