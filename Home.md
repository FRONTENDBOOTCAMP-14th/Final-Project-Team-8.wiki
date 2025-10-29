# 🐾 PAW BUDDY — 반려동물 관리 웹 앱

> 반려동물의 **건강·식단·일정**을 한 번에 관리할 수 있는 올인원 서비스  
> 체계적이고 감성적인 반려생활을 위한 웹 애플리케이션

---

## 📑 목차

1️⃣ [프로젝트 개요](#1️⃣-프로젝트-개요)  
2️⃣ [핵심 기능](#2️⃣-핵심-기능)  
3️⃣ [기술 스택](#3️⃣-기술-스택)  
4️⃣ [컨벤션 정의](#4️⃣-컨벤션-정의)  
5️⃣ [아키텍처--페이지-구조](#5️⃣-아키텍처--페이지-구조)  
6️⃣ [참고 문서--링크](#6️⃣-참고-문서--링크)

---

## 📋 팀 요약

| 이름 | 역할 | GitHub | 이메일 |
|:--:|:--:|:--:|:--:|
| 김동규 | Frontend / 조장 | [🔗 GitHub](https://github.com/cit1566) | cit1566@gmail.com |
| 장효정 | Frontend | [🔗 GitHub](https://github.com/wjjhhj0914) | wjjhhj0914@gmail.com |
| 정지은 | Frontend | [🔗 GitHub](https://github.com/b1ackitty) | jieunj0301@gmail.com |
| 우혜리 | Frontend | [🔗 GitHub](https://github.com/WUHYERI) | woohree0125@gmail.com |

---

## 1️⃣ 프로젝트 개요

**프로젝트명:** PAW BUDDY  
**주제:** 반려동물 관리 서비스 웹 앱

> 반려동물의 건강, 식단, 일정 등을 **한 곳에서 체계적으로 관리할 수 있는 웹 서비스**입니다.

### 🎯 프로젝트 목적 & 목표
- 1인 가구 증가와 함께 반려동물 양육 가구가 꾸준히 증가하고 있습니다.  
- 이에 따라 반려동물의 **일정·건강·식단 관리의 통합 서비스**가 필요하다고 판단하였고,  
  체계적인 관리가 가능한 웹 애플리케이션을 목표로 개발했습니다.

---

## 2️⃣ 핵심 기능

### 🧩 All-in-One 관리
- 일정 + 건강 + 식단 + 활동을 하나의 플랫폼에서 통합 관리

### 💡 사용자 편의성
- 직관적인 UI/UX 제공  
- 일정·식단 등 주요 이벤트 알림 기능

### 📊 데이터 기반 기록
- 반려동물의 건강·생활 데이터를 시각적으로 확인 가능

### 🐶 서비스 주요 기능
- **반려동물 관리:** 등록, 프로필 관리, 건강 카드 (예방접종, 구충제, 의료 기록 등)  
- **일정 관리:** 캘린더 기반 일정 등록 및 다가오는 일정 확인  
- **활동 & 식단 관리:** 산책, 식단, 플랜트랙 등 기록 및 알림

---

## 3️⃣ 기술 스택

| 구분 | 기술 / 도구 | 설명 |
|:--:|:--|:--|
| **Frontend** | Next.js, TypeScript, TailwindCSS | SSR/SSG 지원, 타입 안정성, 유틸리티 기반 스타일링 |
| **상태 관리** | Zustand | 전역 상태 및 UI 상태 간결하게 관리 |
| **폼 관리** | React Hook Form | 폼 상태, 유효성 검사 효율적으로 처리 |
| **데이터 패칭** | React Query | 서버 상태 관리 및 비동기 데이터 최적화 |
| **Backend** | Next.js API Routes, Supabase | 서버리스 API, 인증 및 실시간 DB 관리 |
| **Database** | Supabase (PostgreSQL) | 관계형 DB, 실시간 구독 가능 |
| **Deployment** | Netlify | CI/CD 및 Next.js 프로젝트 호스팅 |

---

## 📂 **폴더 구조**

```
/src
  /app              # Next.js 13+ App Router 구조
  /components       # 공통 UI 컴포넌트
  /utils            # 기능 단위 모듈 (health, life, schedule 등)
  /hooks            # 커스텀 훅
  /lib              # API, 유틸 함수
  /styles           # 전역 스타일, 테마
  /types            # 공용 타입 정의 (ex. Pet, Schedule)
  /assets           # 이미지, 아이콘 등 정적 파일
```

- **폴더명:** kebab-case → `health-record`, `life-log`  
- **컴포넌트 파일명:** PascalCase → `PetCard.tsx`, `CalendarView.tsx`  
- **유틸 함수 / 훅 파일명:** camelCase → `usePetRecord.ts`, `fetchData.ts`

---

## 🌱 **Git 컨벤션**

### 🔸 브랜치 네이밍

```
feature/기능명 → feature/health-record-ui/KDK
fix/버그설명 → fix/date-picker-bug
refactor/대상 → refactor/schedule-component
```

### 🔸 커밋 메시지

```
[type] 설명
```

- **type:** feat, fix, refactor, docs, style, test, chore, perf  
- **예시:**
  - `[feat] 건강 기록 추가 API 연동`
  - `[refactor] ScheduleList 컴포넌트 구조 개선`

### 🔸 Issue 규칙

**Title 예시**
```bash
[feat] 건강 기록 UI 컴포넌트 추가
[fix] DatePicker 선택 오류 수정
[refactor] ScheduleList 상태 관리 개선
```

**Description 예시**
```bash
## 📌 목적
이슈의 목적을 간단히 설명

## 🛠️ 작업 내용
- [ ] 할 일 1
- [ ] 할 일 2
- [ ] 할 일 3

## ✅ 참고 사항
관련된 문서, 디자인 링크, 추가 맥락 등
```

---

## 📝 **HTML / JSX 컨벤션**

- **Next.js App Router 구조** (`page.tsx`, `layout.tsx`) 준수  
- **JSX 규칙**
  - 컴포넌트명: PascalCase  
  - props: camelCase (`petName`, `onSubmit`)  
  - self-closing 가능 시 `<Image />` 형태로 작성  
- **TSX 규칙**
  - 컴포넌트 props 타입 명시 (interface 또는 type)  
  - 공용 타입은 `/types` 디렉토리에 관리  
  - `useState`, 이벤트 등에 타입 지정  
- **Next 컴포넌트 적극 활용**
  - 이미지: `<Image />`  
  - 링크: `<Link />`  
  - 헤더: `<Head />`

---

## 🎨 **CSS / 스타일링 컨벤션**

- **스타일링 방식**
  - Tailwind CSS 기본 → 유틸 클래스 우선  
  - 필요 시 `module.css` 또는 `styled-components` 보조  
- **클래스 네이밍:** kebab-case (`.schedule-card`)  
- **Theme 관리:**  
  `tailwind.config.js` 또는  
  ```css
  :root {
    --primary: #...;
  }
  ```

**CSS 작성 순서**

1. **Layout**
   - display, position, flex, grid, z-index  
2. **Box Model**
   - width, height, padding, border, margin  
3. **Typography**
   - font-family, font-size, font-weight, line-height, text-align  
4. **Visual**
   - color, background, box-shadow, border-radius, transition 등  

---

## ⚡ **TypeScript / React 컨벤션**

### 🔹 타입 정의

```tsx
interface Pet {
  id: string
  name: string
  weight: number
}

type PetType = {
  id: string
  name: string
  weight: number
}
```

### 🔹 컴포넌트 타입 명시

```tsx
interface PetCardProps {
  pet: Pet
}

export default function PetCard({ pet }: PetCardProps) {
  return <div>{pet.name}</div>
}
```

### 🔹 상태 관리

- 기본: `React Hooks (useState, useReducer, useContext)`  
- 전역 상태: **Zustand** 사용  
  (Redux 필요 시 팀 합의 후 사용)

### 🔹 비동기 처리

- `async/await` 우선 사용  
- API 호출은 `/lib/api` 모듈화  
- **React Query**로 서버 상태 캐싱  

### 🔹 커스텀 훅 네이밍

- `use` 접두어 필수 (`useHealthRecord`, `useSchedule`)  
- 불변성 유지: 스프레드 연산자(`...`) 적극 활용

---

## ✔️ **코딩 스타일**

```json
{
  "semi": false,
  "singleQuote": true,
  "trailingComma": "all"
}
```

- 문자열: `'작은따옴표'`  
- 들여쓰기: 스페이스 2칸  
- 코드 포매터: **ESLint + Prettier**  
- **import 순서:**
  1. React / Next 기본 모듈  
  2. 외부 라이브러리  
  3. 내부 경로 (`features`, `components`, `lib` 등)

---

### 🧾 참고 및 수정 가이드
이 문서는 프로젝트의 **기술 스택**과 **기본 컨벤션**을 기록한 문서입니다.  
추가 규칙이나 변경 사항은 팀 합의 후 자유롭게 수정해주세요.  
최종 업데이트: 2025-10-29

---

### 🔗 참고 자료
| 항목 | 링크 |
|------|------|
| 🧭 프로젝트 Notion | [프로젝트 노션 링크](https://www.notion.so/pALL-27873873401a8015a67cc3c56c3e8321) |
| 🎨 디자인 시안 (Figma) | [Figma 디자인 링크](https://www.notion.so/pALL-27873873401a8015a67cc3c56c3e8321) |
| 🚀 배포 사이트 (Netlify) | [배포된 웹사이트 링크](https://pawbuddybypall.netlify.app/) |

---

🐾 함께 만들어가는 PAW BUDDY  
우리 반려동물의 행복한 삶을 위해!

Made by PAW BUDDY Team

- 작성: [장효정]  
- 최종 수정일: 2025-10-29