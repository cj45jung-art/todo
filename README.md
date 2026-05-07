# 📝 Todo List App

> 바닐라 자바스크립트(Vanilla JS)와 Tailwind CSS를 활용한 정적 → 동적 반응형 Todo 앱

---

## 🛠 기술 스택

| 기술 | 설명 |
|------|------|
| HTML5 | 마크업 구조 |
| Tailwind CSS (CDN) | 유틸리티 기반 스타일링 |
| Vanilla JavaScript | 동적 기능 구현 (프레임워크 없음) |
| LocalStorage | 브라우저 데이터 영구 저장 |

---

## ✅ 주요 기능

### 필수 기능
- **Todo 추가**: 텍스트 입력 후 버튼 클릭 또는 Enter 키로 추가 (빈 값 방지)
- **Todo 목록 표시**: 상태 기반 렌더링으로 데이터 변경 시 즉각 화면 갱신
- **완료/미완료 토글**: 체크박스 클릭으로 상태 전환 (취소선 스타일 적용)
- **개별 삭제**: 🗑️ 버튼으로 항목 삭제
- **즉각 화면 갱신**: 모든 CRUD 동작 후 `renderTodos()` 호출로 실시간 반영

### 추가 기능
- **내용 수정**: ✏️ 버튼 클릭 또는 텍스트 더블클릭으로 인라인 편집 (Enter/blur 완료, Escape 취소)
- **LocalStorage 영구 저장**: 새로고침 후에도 데이터 유지
- **상태별 필터링**: 전체 / 진행 / 완료 버튼으로 목록 필터링
- **남은 할 일 갯수 실시간 표시**: 필터와 무관하게 미완료 항목 수 표시
- **입력 날짜·시간 표시**: 각 Todo 아이템에 등록 날짜·시간 표시 (`YYYY.MM.DD HH:mm`)

---

## 📁 프로젝트 구조

```
todo/
├── index.html    # 단일 파일 (HTML + Tailwind + JavaScript)
├── README.md     # 프로젝트 설명
└── PROMPT.md     # 개발 요청 프롬프트 기록
```

---

## 🚀 실행 방법

별도 빌드 없이 `index.html` 파일을 브라우저에서 바로 열면 됩니다.

```bash
# 파일 탐색기에서 더블클릭 또는
start index.html   # Windows
open index.html    # macOS
```

---

## 📋 개발 단계별 진행 내역

### 1단계: 기본 UI 구조 (HTML + Tailwind)
- Tailwind CDN 적용
- 중앙 정렬 카드 컨테이너 구성
- 헤더 / 입력부(input + 추가 버튼) / 목록부(ul) / 하단부(갯수 + 필터 버튼) 레이아웃 완성
- 나중에 JS를 붙이기 쉽도록 `id`, `data-*` 속성 미리 설정

### 2단계: 데이터 구조 설계 및 초기 렌더링
- `todos` 배열 정의: `{ id, text, completed }` 구조
- `renderTodos()` 함수 구현: `todos` 배열 순회 → `li` 동적 생성 → `ul` 삽입
- 완료 여부에 따른 스타일 분기 (`line-through` / 일반)
- 남은 할 일 갯수 실시간 업데이트
- 페이지 로드 시 `renderTodos()` 최초 호출

### 3단계: 필수 기능 구현 (CRUD)
- **추가**: `addTodo()` 함수, 빈 값 방지, `Date.now()` id 생성, 버튼 클릭 & Enter 이벤트
- **완료 토글 & 삭제**: 이벤트 위임(Event Delegation) 패턴 적용
  - `ul`에 단일 클릭 이벤트 등록
  - `e.target.closest('li')`로 `data-id` 추출
  - `todo-checkbox` 클래스: `todos.map()`으로 `completed` 반전
  - `todo-delete` 클래스: `todos.filter()`로 해당 항목 제거

### 4단계: LocalStorage 연동
- `saveToStorage()`: `JSON.stringify(todos)` → localStorage 저장
- `loadFromStorage()`: 앱 시작 시 localStorage에서 불러오기 (없으면 빈 배열)
- 추가 / 완료 토글 / 삭제 / 수정 시 자동 저장

### 5단계: 필터링 + 남은 갯수
- `currentFilter` 상태 변수 (`'all'` / `'active'` / `'completed'`)
- 필터 버튼 이벤트 위임으로 `currentFilter` 변경 → `renderTodos()` 호출
- `renderTodos()` 내부에서 `filter()`로 해당 상태만 표시
- 활성 필터 버튼 스타일 자동 토글

### 6단계: 내용 수정 (인라인 편집)
- ✏️ 수정 버튼 클릭 또는 텍스트 더블클릭으로 수정 모드 진입
- 기존 `span` → `input` 교체, 자동 포커스 & 텍스트 선택
- Enter / blur: 수정 완료 (저장 + 렌더링)
- Escape / 빈 값: 수정 취소 (원래 텍스트 복원)

### UI 개선 작업
- **색상 대비 강화**: body 배경 `bg-slate-300`, 미완료 아이템 `bg-white + shadow-sm`, 완료 아이템 `bg-gray-100`
- **리스트 내부 스크롤**: `max-h-[504px] overflow-y-auto` (7개 기준)
- **날짜·시간 표시**: `createdAt` 필드 추가, `formatDate()` 함수로 `YYYY.MM.DD HH:mm` 포맷
- **입력부 세로 배치**: 입력창 + 추가 버튼 전체 너비(`w-full`), 구분선(`border-b`) 추가

---

## 💡 핵심 개념

### 상태 기반 렌더링 (State-based Rendering)
데이터(`todos` 배열)가 변경될 때마다 `renderTodos()`를 호출하여 화면 전체를 다시 그리는 방식.
React 등 프레임워크의 동작 원리와 동일한 패턴을 바닐라 JS로 구현.

### 이벤트 위임 (Event Delegation)
동적으로 생성된 `li` 요소마다 이벤트를 붙이는 대신, 부모 `ul`에 단일 이벤트를 등록하고
`e.target`으로 클릭된 요소를 구분하는 패턴. 메모리 효율적이고 동적 요소에 안전하게 동작.
