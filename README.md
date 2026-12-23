# 🏸 갈곶클럽 배드민턴 · 운영 안내

갈곶클럽 배드민턴 회원을 위한 **운영 안내 · 회칙 모음** 웹페이지입니다.

- 페이지 주소: <https://nuipo2.github.io/galgot/>
- 저장소: <https://github.com/nuipo2/galgot>

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 화면 뼈대 · 디자인(스타일) · 아코디언/목차/복사 기능 스크립트 |
| `items.js` | **안내 문구와 섹션 데이터** — 내용 수정은 이 파일만 고치면 됩니다. |

## 내용 수정 · 섹션 추가 방법

1. `items.js`를 엽니다.
2. `sections` 배열 안의 문구를 고치거나, 새 섹션 객체를 추가합니다.
3. `main` 브랜치에 커밋·푸시하면 1~2분 뒤 페이지에 반영됩니다.

### 새 섹션 추가 예시

```js
{
  id: "rules",                 // 주소 끝에 붙는 고유 영문 ID (#rules)
  chip: "회칙 · 정관",          // 상단 빠른 이동 칩 이름
  icon: "📜",
  title: "2. 클럽 회칙 · 정관",
  subtitle: "클럽 운영 규정",
  badge: "준비 중",            // 생략 가능
  badgeTone: "gray",           // "green" | "gray"
  open: false,                 // true면 처음부터 펼쳐짐
  blocks: [
    { type: "placeholder", heading: "추후 업데이트 예정", text: "내용이 준비되는 대로 추가됩니다." }
  ]
}
```

### 사용할 수 있는 블록 타입

- `lead` — 맨 위 큰 안내 문장 (`{ type: "lead", text }`)
- `card` — 제목/설명/값 타일/항목 목록/체크리스트/안내 상자 (`stats`, `rows`, `steps`, `checks`, `note`, `account`)
- `account` — 입금 계좌 표시 + 계좌번호 복사 버튼 (`bank`, `number`, `holder`)
- `quote` — 강조 약속 상자 (`heading`, `lines`)
- `sign` — 서명 (`text`)
- `placeholder` — "추후 업데이트 예정" 자리 표시

자세한 설명은 `items.js` 맨 위 주석을 참고하세요.
