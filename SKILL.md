---
name: marp
description: |
  Marp 마크다운 슬라이드 생성 + animated SVG 삽입 + PDF/PPTX 출력.
  Use when: "marp", "/marp", "마크다운 슬라이드", "markdown slide", "슬라이드 만들어",
  "빠른 프레젠테이션", "quick deck", "slide from markdown"
  NOT for: 이미지 디자인 슬라이드 → /ppt-gen. HTML 인터랙티브 → /slide.
argument-hint: "[주제 또는 내용] [--theme dark|light|cream] [--export pdf|pptx|html]"
---

# /marp — Markdown Slide Deck + SVG Infographics

> **Write → Preview → Export**
> 마크다운으로 슬라이드를 쓰고, animated SVG를 정확한 사이즈로 삽입하고, PDF/PPTX로 출력.

## Environment

- **Marp CLI**: `~/.local/bin/marp` (v4.2.3)
- **Slide dimensions**: 16:9 = **1280 x 720px** (Marp 기본)
- **Chromium**: Puppeteer 내장 (PDF/PPTX 렌더링)

---

## Theme Presets

사용자가 `--theme`을 지정하지 않으면 내용에 맞게 자동 선택.

### dark (기술 발표, 개발자 대상)

SVG 인포그래픽이 가장 잘 보이는 테마. animated SVG가 투명 배경이므로 다크 배경에서 glow가 살아남.

```yaml
backgroundColor: '#0F172A'
color: '#E0E0E0'
```

```css
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700;900&family=Inter:wght@400;600;700;900&family=Fira+Code:wght@400;500&display=swap');
:root {
  --bg: #0F172A;
  --bg-surface: #1E293B;
  --text: #E0E0E0;
  --text-muted: #9CA3AF;
  --accent: #6366F1;
  --accent-light: #A5B4FC;
  --emerald: #10B981;
  --amber: #F59E0B;
  --cyan: #06B6D4;
  --purple: #8B5CF6;
}
section {
  font-family: 'Noto Sans KR', 'Inter', system-ui, sans-serif;
  font-size: 28px;
  padding: 50px 65px;
  justify-content: flex-start !important;
  background: var(--bg);
}
h1 { color: var(--accent-light); font-size: 1.8em; border-bottom: 3px solid var(--accent); padding-bottom: 8px; }
h2 { color: var(--accent-light); font-size: 1.3em; }
h3 { color: var(--emerald); font-size: 1.1em; }
strong { color: var(--amber); }
em { color: var(--cyan); font-style: normal; }
a { color: var(--accent-light); }
code { font-family: 'Fira Code', monospace; background: var(--bg-surface); color: var(--emerald); padding: 2px 6px; border-radius: 4px; font-size: 0.85em; }
blockquote {
  border-left: 4px solid var(--accent);
  background: rgba(99,102,241,0.08);
  padding: 0.4em 1em; border-radius: 0 8px 8px 0;
}
table { font-size: 0.78em; border-collapse: separate; border-spacing: 0; border-radius: 8px; overflow: hidden; }
th { background: var(--bg-surface); color: var(--accent-light); padding: 8px 16px; font-weight: 600; }
td { padding: 7px 16px; border-bottom: 1px solid rgba(255,255,255,0.06); }
/* Cover */
section.cover {
  display: flex; flex-direction: column;
  justify-content: center !important; align-items: center; text-align: center;
  background: linear-gradient(150deg, #060a14 0%, var(--bg) 40%, #1a1040 100%);
}
section.cover h1 {
  font-size: 2.6em; border: none; font-weight: 900;
  background: linear-gradient(135deg, var(--accent-light), var(--cyan));
  -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
}
section.cover h3 { color: var(--text-muted); font-weight: 400; font-size: 1.1em; }
/* Divider */
section.divider {
  display: flex; flex-direction: column;
  justify-content: center !important; align-items: center; text-align: center;
}
section.divider::before {
  content: ''; position: absolute; bottom: 0; left: 0; right: 0; height: 4px;
  background: linear-gradient(90deg, var(--accent), var(--purple), var(--cyan));
}
section.divider h1 { font-size: 2.4em; border: none; }
/* SVG showcase — 제목은 일반 슬라이드처럼, SVG는 나머지 꽉 채움 */
section.svg-showcase {
  display: flex; flex-direction: column;
  justify-content: flex-start !important;
  padding: 40px 40px 20px 40px;
}
section.svg-showcase h1 { font-size: 1.8em; margin-bottom: 8px; flex-shrink: 0; }
section.svg-showcase .svg-container {
  flex: 1; display: flex; align-items: center; justify-content: center;
  width: 100%; min-height: 0;
}
section.svg-showcase .svg-container img,
section.svg-showcase .svg-container svg { max-width: 100%; max-height: 100%; object-fit: contain; }
/* End slide */
section.end {
  display: flex; flex-direction: column;
  justify-content: center !important; align-items: center; text-align: center;
  background: linear-gradient(180deg, var(--bg) 0%, #1a1040 100%);
}
section.end h1 { font-size: 2.4em; border: none; }
```

### light (비즈니스, 일반 청중)

```yaml
backgroundColor: '#FFFFFF'
color: '#1a1a2e'
```

```css
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700;900&family=Inter:wght@400;600;700;900&family=Fira+Code:wght@400;500&display=swap');
:root {
  --bg: #FFFFFF;
  --bg-surface: #F8FAFC;
  --text: #1a1a2e;
  --text-muted: #64748B;
  --accent: #4F46E5;
  --accent-light: #6366F1;
  --emerald: #059669;
  --amber: #D97706;
}
section { font-family: 'Inter', system-ui, sans-serif; font-size: 28px; padding: 50px 65px; }
h1 { color: var(--accent); border-bottom: 3px solid var(--accent-light); }
strong { color: var(--accent); }
/* SVG showcase on light — 다크 패딩 박스로 SVG 감싸기 */
section.svg-showcase .svg-container {
  background: #0F172A; border-radius: 12px; padding: 20px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.15);
}
```

### cream (격식, 제안서 — eugene-rfp 스타일)

기존 `slide_plan_marp_v5.md`에서 사용한 cream+copper+navy 테마. 비즈니스 제안서에 적합.

---

## SVG Embedding

### 핵심 원칙

Marp 슬라이드는 **1280 x 720px**. SVG를 삽입할 때 이 비율 안에서 정확히 맞춰야 한다.

### 방법 1: 인라인 SVG (애니메이션 유지, 권장)

```html
<div style="width:640px; height:480px; margin:0 auto;">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 600" width="100%" height="100%">
  <!-- SVG 전체 내용 -->
</svg>
</div>
```

- **애니메이션 완전 동작** (HTML export 시)
- `width="100%" height="100%"`로 컨테이너에 맞춤
- 컨테이너 사이즈로 SVG 크기 제어

### 방법 2: img 태그 (PDF/PPTX용, 정적)

```html
<img src="./agentic-stack.svg" style="width:640px; height:480px; display:block; margin:0 auto;" />
```

- PDF/PPTX에서 안정적
- **애니메이션 정지** (첫 프레임만 렌더)
- 상대 경로 사용 (슬라이드 .md와 같은 폴더)

### 방법 3: Marp 이미지 문법

```markdown
![w:640 h:480 center](./agentic-stack.svg)
```

- 가장 간단하지만 사이즈 제어가 제한적
- `w:` `h:` 디렉티브로 크기 지정

### SVG 사이즈 가이드

| 용도 | 컨테이너 크기 | 설명 |
|------|-------------|------|
| **풀 슬라이드** | `1150 x 600` | 슬라이드 거의 전체 (패딩 제외) |
| **타이틀 + SVG** | `1000 x 480` | 상단 제목 + 하단 SVG |
| **좌우 분할** | `550 x 500` | 텍스트 옆에 SVG |
| **소형 삽입** | `400 x 300` | 본문 사이 삽입 |

### Dark theme에서 SVG

animated SVG는 투명 배경 + 밝은 텍스트이므로 **dark 테마에서 그대로 삽입하면 완벽**. 추가 처리 불필요.

### Light theme에서 SVG

투명 배경 SVG는 밝은 배경에서 안 보임. 반드시 다크 컨테이너로 감싸야 한다:

```html
<div style="background:#0F172A; border-radius:12px; padding:20px; width:680px; margin:0 auto;">
  <img src="./agentic-stack.svg" style="width:100%;" />
</div>
```

---

## Slide Types

### Cover (표지)

```markdown
<!-- _class: cover -->

# 프레젠테이션 제목

### 부제목 — 한 줄 설명

날짜 · 발표자
```

### Divider (섹션 구분)

```markdown
<!-- _class: divider -->

# 섹션 제목

### 이 섹션에서 다루는 내용
```

### SVG Showcase (SVG 전용 슬라이드)

제목은 일반 슬라이드와 **동일한 h1 스타일** (좌상단, border-bottom). SVG가 나머지 공간을 꽉 채움.

```markdown
<!-- _class: svg-showcase -->

# The Agentic Stack

<div class="svg-container">
<img src="./agentic-stack.svg" />
</div>
```

- `h1` 사용 (h2 아님) — 다른 슬라이드와 제목 스타일 통일
- `.svg-container`가 나머지 세로 공간을 flexbox로 채움
- SVG는 `object-fit: contain`으로 비율 유지하며 최대 크기로

### Content (일반 컨텐츠)

```markdown
# 제목

본문 텍스트. **강조**는 accent 색상.

- 목록 항목 1
- 목록 항목 2

> 인용문은 왼쪽 accent 바와 함께
```

### Two Column (좌우 분할)

```markdown
# 제목

<div style="display:flex; gap:40px;">
<div style="flex:1;">

**왼쪽 컨텐츠**

설명 텍스트

</div>
<div style="flex:1;">

<img src="./diagram.svg" style="width:100%;" />

</div>
</div>
```

### End (마지막)

```markdown
<!-- _class: end -->

# Thank You

### 질문 & 논의
```

---

## Export

### PDF (인쇄, 공유)

```bash
~/.local/bin/marp --pdf --allow-local-files slides.md -o slides.pdf
```

### PPTX (PowerPoint 편집 가능)

```bash
~/.local/bin/marp --pptx --allow-local-files slides.md -o slides.pptx
```

### HTML (애니메이션 유지, 브라우저 발표)

```bash
~/.local/bin/marp --html --allow-local-files slides.md -o slides.html
```

- **HTML export만 SVG 애니메이션이 동작**
- PDF/PPTX는 정적 렌더링 (첫 프레임)
- `--allow-local-files` 필수 (로컬 SVG 참조 시)

---

## Generation Process

### Step 1: 내용 분석
- 주제와 핵심 메시지 파악
- 청중에 따라 테마 선택 (dark/light/cream)
- 슬라이드 수 추정 (5-15장 권장)

### Step 2: SVG 필요성 판단
- 아키텍처, 프로세스, 비교 → `/svg-animation`으로 animated SVG 먼저 생성
- 단순 도표 → Mermaid 코드블록 (Marp에서 직접 렌더 안 됨, 이미지로 변환 필요)
- 차트 → 텍스트 기반 표현 또는 이미지

### Step 3: 슬라이드 작성
- frontmatter에 테마 CSS 전체 포함
- `---`로 슬라이드 구분
- SVG는 인라인 또는 img로 삽입 (사이즈 가이드 참고)
- `<!-- _class: -->` 디렉티브로 슬라이드 타입 지정
- `<!-- _paginate: false -->` — 표지/마지막 슬라이드에서 페이지 번호 숨김

### Step 4: Export (사용자에게 확인 후)
- **기본 동작: `.md` 파일만 생성**. Export는 사용자가 요청할 때만.
- 사용자에게 "PDF/PPTX/HTML 중 어떤 형식으로 출력할까요?" 확인
- animated SVG가 포함된 경우 **반드시 정적 SVG 변환 후** PDF/PPTX export

### Animated SVG → 정적 SVG 변환 (PDF/PPTX용)

animated SVG는 `opacity="0"` + `begin` 딜레이로 시작하므로, PDF 렌더러가 시간 0s 스냅샷만 찍으면 **아무것도 안 보인다**. Export 전에 정적 버전을 만들어야 한다.

변환 방법:
1. animated SVG를 복사하여 `*-static.svg`로 저장
2. 모든 `opacity="0"` → `opacity="1"` 변경 (entrance animation이 적용된 `<g>` 태그)
3. `<animate>`, `<animateTransform>` 태그 전부 제거
4. `stroke-dashoffset` 값을 `0`으로 변경 (stroke draw-in 제거)
5. 슬라이드에서 `<img src="./concept-static.svg" />` 로 참조

또는 sed 원라이너:
```bash
sed -e 's/opacity="0"/opacity="1"/g' \
    -e '/<animate/d' -e '/<animateTransform/d' \
    -e 's/stroke-dashoffset="[0-9]*"/stroke-dashoffset="0"/g' \
    concept.svg > concept-static.svg
```

### 파일 구성

```
project/
├── slides.md              # Marp 소스
├── concept.svg            # animated (HTML용)
├── concept-static.svg     # 정적 (PDF/PPTX용)
├── slides.html            # HTML export (optional)
└── slides.pdf             # PDF export (optional)
```

---

## SVG + Marp 워크플로우 (통합)

animated SVG와 Marp를 함께 쓸 때 권장 흐름:

1. **`/svg-animation`**으로 컨셉 SVG 생성 → `concept.svg`
2. **`/marp`**로 슬라이드 작성, SVG를 `svg-showcase` 슬라이드에 삽입
3. 사용자가 **md 수정 반복** (이 단계가 주 작업)
4. 확정 후 사용자에게 export 형식 확인
5. PDF 요청 시 → 정적 SVG 변환 → export
6. HTML 요청 시 → animated SVG 그대로 → export

---

## Content Budget (Overflow 방지)

Marp 슬라이드는 **1280 x 720px 고정 캔버스**. 내용이 넘치면 잘림 (스크롤 없음).
**반드시** 아래 제한을 지켜야 한다. 의심되면 슬라이드를 쪼개라.

### 슬라이드 타입별 컨텐츠 한도

| 슬라이드 타입 | 최대 텍스트 행 | 구성 제한 | 비고 |
|-------------|-------------|----------|------|
| **Cover** | 3행 | 제목 + 부제 + 날짜 | 여백이 생명 |
| **Divider** | 2행 | 제목 + 부제 | 중앙 정렬, 미니멀 |
| **Content (제목+본문)** | **8행** | 제목 1 + 본문 7행 이내 | 리스트 항목 5개 이하 |
| **Content (제목+테이블)** | 행 **6줄** 이하 | 제목 + 테이블 | 컬럼 4개 이하 권장 |
| **Two Column** | **각 컬럼 6행** | 제목 + 좌우 분할 | 한쪽에 테이블 넣으면 4행 이하 |
| **SVG Showcase** | 제목 1행만 | 제목 + SVG | SVG가 주인공 |
| **End** | 2행 | 제목 + 부제 | Cover와 동일 |

### 핵심 규칙

1. **한 슬라이드 = 한 메시지**. 두 가지 이야기를 하려면 두 슬라이드로 나눠라.
2. **font-size 28px 기준** 본문 8행이 안전 한계. 테이블/코드 포함 시 5-6행으로 줄여라.
3. **테이블 + 리스트 + 인용문을 한 슬라이드에 섞지 마라**. 택 1.
4. **코드블록은 5줄 이하**. 긴 코드는 핵심만 발췌.
5. **Two Column에 테이블 넣을 때** — 테이블 행 4줄 + 간단한 설명 1-2행이 한계.
6. **내용이 넘칠 것 같으면** → 과감히 슬라이드 분할. "Part 1 / Part 2" 보다는 관점을 나눠서 각각 독립 슬라이드로.
7. **여백은 의도적**. 빈 공간이 있어야 청중이 숨 쉰다. 빽빽한 슬라이드 = 실패한 슬라이드.

### Overflow 해결 전략 (내용이 넘칠 때)

넘치는 걸 발견했을 때, 우선순위 순서로 적용:

**전략 1: 문장 압축** (가장 먼저 시도)
- "X는 Y를 통해 Z를 수행합니다" → "X → Y → Z"
- 서술형 → 명사형/키워드형으로 전환
- 수식어 제거: "매우 효율적인 자동화 시스템" → "자동화 시스템"
- 불릿 항목을 bold 키워드 + 짧은 설명으로: `**배포** — one-click staging`

**전략 2: Two Column으로 분할**
- 세로로 길게 나열된 내용을 좌우로 펼침
- 특히 "비교", "특성 나열", "before/after"에 효과적
```html
<div style="display:flex; gap:40px;">
<div style="flex:1;">왼쪽 내용</div>
<div style="flex:1;">오른쪽 내용</div>
</div>
```

**전략 3: 테이블로 압축**
- 리스트 3개 이상이 각각 설명을 가지면 → 테이블 1개로 전환
- 행 6줄 이내 유지

**전략 4: 슬라이드 분할**
- 위 전략으로도 안 되면 과감히 나눔
- "왜 필요한가" / "어떻게 동작하는가" 로 관점 분리
- "개요" / "상세" 로 깊이 분리
- 절대 "Part 1, Part 2" 식으로 번호 붙이지 말고, 각각 독립적인 제목 부여

**전략 5: font-size 축소 (최후 수단)**
- 특정 영역만 `<span style="font-size:0.8em;">` 로 감싸기
- 테이블이나 코드블록에 한정. 본문 전체를 줄이면 안 됨
- 0.75em 이하로는 절대 내리지 마라 (가독성 한계)

### Overflow 자가 진단

슬라이드를 쓴 뒤 이 체크리스트로 검증:
- [ ] 제목 포함 총 행수가 타입별 한도 이내?
- [ ] 테이블이 있으면 6행 이하?
- [ ] Two Column에서 양쪽 모두 6행 이하?
- [ ] 한 슬라이드에 테이블 + 리스트가 동시에 있지 않은지?
- [ ] 코드블록이 5줄 이하?

---

## Quality Checklist

- [ ] frontmatter에 `marp: true` 있음
- [ ] 테마 CSS가 frontmatter `style:` 안에 완전 포함
- [ ] 표지에 `<!-- _class: cover -->` + `<!-- _paginate: false -->`
- [ ] SVG 사이즈가 슬라이드 영역 내 (1280x720 기준)
- [ ] Light 테마에서 SVG는 다크 컨테이너로 감쌈
- [ ] 슬라이드 수 5-15장 (너무 많으면 분할)
- [ ] export 전 `--allow-local-files` 플래그 포함
- [ ] 한글 폰트 지정됨 (Pretendard, Noto Sans KR 등)
