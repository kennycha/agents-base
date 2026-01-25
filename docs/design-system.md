# Design System

> **관리 에이전트**: Planner (컴포넌트 디자인 추가 시 업데이트)
>
> **참조 에이전트**: Frontend Architect (구현 시)
>
> **Reference**: [shadcn/ui](https://ui.shadcn.com) 기본 테마를 참고하여 직접 구현

## Design Principles

### 1. Simplicity

- 불필요한 장식 요소 배제
- 콘텐츠 중심의 인터페이스
- 명확한 시각적 위계

### 2. Consistency

- 동일한 패턴의 반복 사용
- 예측 가능한 인터랙션
- 통일된 컴포넌트 스타일

### 3. Accessibility

- WCAG 2.1 AA 준수
- 키보드 네비게이션 지원
- 충분한 색상 대비 (4.5:1 이상)

### 4. Responsiveness

- Mobile-first 접근
- 유연한 레이아웃
- 터치 친화적 타겟 사이즈 (최소 44px)

---

## Color System

> shadcn/ui 기본 테마 기반 (CSS Variables)

### Semantic Colors

#### Light Mode

| Token                      | HSL                 | Usage            |
| -------------------------- | ------------------- | ---------------- |
| `--background`             | `0 0% 100%`         | 페이지 배경      |
| `--foreground`             | `222.2 84% 4.9%`    | 기본 텍스트      |
| `--card`                   | `0 0% 100%`         | 카드 배경        |
| `--card-foreground`        | `222.2 84% 4.9%`    | 카드 텍스트      |
| `--popover`                | `0 0% 100%`         | 팝오버 배경      |
| `--popover-foreground`     | `222.2 84% 4.9%`    | 팝오버 텍스트    |
| `--primary`                | `222.2 47.4% 11.2%` | 주요 액션        |
| `--primary-foreground`     | `210 40% 98%`       | 주요 액션 텍스트 |
| `--secondary`              | `210 40% 96.1%`     | 보조 액션        |
| `--secondary-foreground`   | `222.2 47.4% 11.2%` | 보조 액션 텍스트 |
| `--muted`                  | `210 40% 96.1%`     | 비활성 배경      |
| `--muted-foreground`       | `215.4 16.3% 46.9%` | 비활성 텍스트    |
| `--accent`                 | `210 40% 96.1%`     | 강조 배경        |
| `--accent-foreground`      | `222.2 47.4% 11.2%` | 강조 텍스트      |
| `--destructive`            | `0 84.2% 60.2%`     | 위험/삭제 액션   |
| `--destructive-foreground` | `210 40% 98%`       | 위험 액션 텍스트 |
| `--border`                 | `214.3 31.8% 91.4%` | 테두리           |
| `--input`                  | `214.3 31.8% 91.4%` | 입력 필드 테두리 |
| `--ring`                   | `222.2 84% 4.9%`    | 포커스 링        |

#### Dark Mode

| Token                      | HSL                 | Usage            |
| -------------------------- | ------------------- | ---------------- |
| `--background`             | `222.2 84% 4.9%`    | 페이지 배경      |
| `--foreground`             | `210 40% 98%`       | 기본 텍스트      |
| `--card`                   | `222.2 84% 4.9%`    | 카드 배경        |
| `--card-foreground`        | `210 40% 98%`       | 카드 텍스트      |
| `--popover`                | `222.2 84% 4.9%`    | 팝오버 배경      |
| `--popover-foreground`     | `210 40% 98%`       | 팝오버 텍스트    |
| `--primary`                | `210 40% 98%`       | 주요 액션        |
| `--primary-foreground`     | `222.2 47.4% 11.2%` | 주요 액션 텍스트 |
| `--secondary`              | `217.2 32.6% 17.5%` | 보조 액션        |
| `--secondary-foreground`   | `210 40% 98%`       | 보조 액션 텍스트 |
| `--muted`                  | `217.2 32.6% 17.5%` | 비활성 배경      |
| `--muted-foreground`       | `215 20.2% 65.1%`   | 비활성 텍스트    |
| `--accent`                 | `217.2 32.6% 17.5%` | 강조 배경        |
| `--accent-foreground`      | `210 40% 98%`       | 강조 텍스트      |
| `--destructive`            | `0 62.8% 30.6%`     | 위험/삭제 액션   |
| `--destructive-foreground` | `210 40% 98%`       | 위험 액션 텍스트 |
| `--border`                 | `217.2 32.6% 17.5%` | 테두리           |
| `--input`                  | `217.2 32.6% 17.5%` | 입력 필드 테두리 |
| `--ring`                   | `212.7 26.8% 83.9%` | 포커스 링        |

### Status Colors

| Status  | Color                    | Usage                  |
| ------- | ------------------------ | ---------------------- |
| Success | `hsl(142.1 76.2% 36.3%)` | 성공 메시지, 완료 상태 |
| Warning | `hsl(38 92% 50%)`        | 경고, 주의 필요        |
| Error   | `var(--destructive)`     | 에러, 실패 상태        |
| Info    | `hsl(221.2 83.2% 53.3%)` | 정보성 메시지          |

### Integration Source Colors

| Source | Color              | Usage                      |
| ------ | ------------------ | -------------------------- |
| Slack  | `hsl(340 82% 52%)` | `#E01E5A` - Slack 관련 UI  |
| Notion | `hsl(0 0% 0%)`     | `#000000` - Notion 관련 UI |
| GitHub | `hsl(0 0% 9%)`     | `#171515` - GitHub 관련 UI |

---

## Typography

> Font: Inter (Variable) / Geist Sans

### Font Family

```css
--font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
--font-mono: "Geist Mono", ui-monospace, monospace;
```

### Type Scale

| Name    | Size            | Line Height    | Weight | Usage         |
| ------- | --------------- | -------------- | ------ | ------------- |
| `h1`    | 36px (2.25rem)  | 40px (2.5rem)  | 700    | 페이지 제목   |
| `h2`    | 30px (1.875rem) | 36px (2.25rem) | 600    | 섹션 제목     |
| `h3`    | 24px (1.5rem)   | 32px (2rem)    | 600    | 서브섹션 제목 |
| `h4`    | 20px (1.25rem)  | 28px (1.75rem) | 600    | 카드 제목     |
| `large` | 18px (1.125rem) | 28px (1.75rem) | 400    | 강조 본문     |
| `base`  | 16px (1rem)     | 24px (1.5rem)  | 400    | 기본 본문     |
| `small` | 14px (0.875rem) | 20px (1.25rem) | 400    | 보조 텍스트   |
| `xs`    | 12px (0.75rem)  | 16px (1rem)    | 400    | 캡션, 라벨    |

### Font Weights

| Name     | Value | Usage       |
| -------- | ----- | ----------- |
| Regular  | 400   | 본문 텍스트 |
| Medium   | 500   | 강조, 라벨  |
| Semibold | 600   | 제목, 버튼  |
| Bold     | 700   | 주요 제목   |

---

## Spacing System

> 4px 기반 스케일

| Token         | Value | Usage            |
| ------------- | ----- | ---------------- |
| `--space-0`   | 0px   | -                |
| `--space-0.5` | 2px   | 미세 조정        |
| `--space-1`   | 4px   | 인라인 요소 간격 |
| `--space-1.5` | 6px   | 작은 패딩        |
| `--space-2`   | 8px   | 컴팩트 간격      |
| `--space-2.5` | 10px  | -                |
| `--space-3`   | 12px  | 기본 내부 패딩   |
| `--space-3.5` | 14px  | -                |
| `--space-4`   | 16px  | 기본 간격        |
| `--space-5`   | 20px  | 중간 간격        |
| `--space-6`   | 24px  | 섹션 내 간격     |
| `--space-7`   | 28px  | -                |
| `--space-8`   | 32px  | 섹션 간 간격     |
| `--space-9`   | 36px  | -                |
| `--space-10`  | 40px  | 큰 간격          |
| `--space-12`  | 48px  | 레이아웃 간격    |
| `--space-16`  | 64px  | 페이지 섹션      |
| `--space-20`  | 80px  | 대형 여백        |
| `--space-24`  | 96px  | 페이지 여백      |

---

## Sizing System

### Border Radius

| Token           | Value  | Usage                  |
| --------------- | ------ | ---------------------- |
| `--radius-none` | 0px    | 직각                   |
| `--radius-sm`   | 4px    | 작은 요소 (태그, 뱃지) |
| `--radius-md`   | 6px    | 기본 (버튼, 입력)      |
| `--radius-lg`   | 8px    | 카드, 모달             |
| `--radius-xl`   | 12px   | 대형 카드              |
| `--radius-2xl`  | 16px   | -                      |
| `--radius-full` | 9999px | 원형 (아바타, 칩)      |

### Shadows

| Token         | Value                               | Usage          |
| ------------- | ----------------------------------- | -------------- |
| `--shadow-sm` | `0 1px 2px 0 rgb(0 0 0 / 0.05)`     | 미세한 입체감  |
| `--shadow-md` | `0 4px 6px -1px rgb(0 0 0 / 0.1)`   | 카드, 드롭다운 |
| `--shadow-lg` | `0 10px 15px -3px rgb(0 0 0 / 0.1)` | 모달, 팝오버   |
| `--shadow-xl` | `0 20px 25px -5px rgb(0 0 0 / 0.1)` | 플로팅 요소    |

### Z-Index Scale

| Token          | Value | Usage         |
| -------------- | ----- | ------------- |
| `--z-dropdown` | 50    | 드롭다운 메뉴 |
| `--z-sticky`   | 100   | 고정 헤더     |
| `--z-modal`    | 200   | 모달 배경     |
| `--z-popover`  | 300   | 팝오버, 툴팁  |
| `--z-toast`    | 400   | 토스트 알림   |

---

## Breakpoints

| Name  | Min Width | Usage               |
| ----- | --------- | ------------------- |
| `sm`  | 640px     | 모바일 랜드스케이프 |
| `md`  | 768px     | 태블릿              |
| `lg`  | 1024px    | 작은 데스크탑       |
| `xl`  | 1280px    | 데스크탑            |
| `2xl` | 1536px    | 대형 데스크탑       |

---

## Animation

### Duration

| Token               | Value | Usage        |
| ------------------- | ----- | ------------ |
| `--duration-fast`   | 150ms | 호버, 포커스 |
| `--duration-normal` | 200ms | 기본 전환    |
| `--duration-slow`   | 300ms | 모달, 드로어 |
| `--duration-slower` | 500ms | 페이지 전환  |

### Easing

| Token            | Value                          | Usage  |
| ---------------- | ------------------------------ | ------ |
| `--ease-default` | `cubic-bezier(0.4, 0, 0.2, 1)` | 기본   |
| `--ease-in`      | `cubic-bezier(0.4, 0, 1, 1)`   | 진입   |
| `--ease-out`     | `cubic-bezier(0, 0, 0.2, 1)`   | 퇴장   |
| `--ease-in-out`  | `cubic-bezier(0.4, 0, 0.2, 1)` | 양방향 |

---

## Icons

- **Library**: [Lucide Icons](https://lucide.dev)
- **Default Size**: 16px (small), 20px (default), 24px (large)
- **Stroke Width**: 2px

---

## Components

> 컴포넌트별 디자인은 Planner가 기능 설계 시 shadcn/ui 기본 테마를 참고하여 추가합니다.
>
> 참고: https://ui.shadcn.com/docs/components

### Component Catalog

| Category         | Components | Status |
| ---------------- | ---------- | ------ |
| **Layout**       |            |        |
| **Forms**        |            |        |
| **Data Display** |            |        |
| **Feedback**     |            |        |
| **Navigation**   |            |        |
| **Overlay**      |            |        |

### Component Template

> 새 컴포넌트 추가 시 아래 형식을 따릅니다.

```markdown
### ComponentName

**Base**: `shadcn/ui` - [ComponentName](https://ui.shadcn.com/docs/components/component-name)

**Variants**
| Variant | Usage |
|---------|-------|
| | |

**Sizes**
| Size | Usage |
|------|-------|
| | |

**States**

- Default
- Hover
- Focus
- Disabled

**Customization**

- 프로젝트 특화 스타일링 (있는 경우)

**Usage Example**
\`\`\`tsx
<Component variant="default" size="md">
Content
</Component>
\`\`\`
```
