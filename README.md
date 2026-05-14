# marp-skill

Claude Code 용 **Marp 마크다운 슬라이드 생성 스킬**.
마크다운으로 슬라이드를 쓰면 16:9 PDF/PPTX/HTML 로 출력. 다크/라이트/크림 3가지 프리셋 테마 + 한글 폰트 (Noto Sans KR) + animated SVG 정확한 사이즈 삽입까지.

```
주제 → 마크다운 슬라이드 → PDF / PPTX / HTML
```

이 스킬은 [Marp CLI](https://marp.app/) 를 한 단계 위에서 감싸는 Claude Code 스킬입니다 — Marp 자체는 [marp-team/marp-cli](https://github.com/marp-team/marp-cli) 에서 만든 별도 오픈소스이고, 그 위에 한국어 발표 컨벤션 (다크 테마 디폴트, 폰트, 색상 토큰, SVG 삽입 패턴) 을 얹은 것입니다.

## 설치 — 학생용 30초 안내

### 1단계 — Marp CLI 깔기 (한 번만)

이 스킬은 marp CLI 를 호출하므로 먼저 깔아야 합니다.

```bash
# Node.js 가 깔려 있다면 (가장 간단)
npm install -g @marp-team/marp-cli

# 또는 Homebrew (macOS)
brew install marp-cli
```

설치 확인:

```bash
marp --version
```

### 2단계 — 스킬 깔기

Claude Code 새 세션에서 아래 한 줄을 그대로 붙여넣으면 됩니다.

```
이 GitHub repo 를 ~/.claude/skills/marp/ 로 clone 해줘:
https://github.com/juliuschun/marp-skill
```

수동 설치:

```bash
git clone https://github.com/juliuschun/marp-skill ~/.claude/skills/marp
```

> ⚠️ 폴더 이름은 `marp-skill` 이 아니라 `marp` 로 하세요 (스킬 자체 이름이 `marp` 라서 Claude 가 그 이름으로 인식).

설치 후 Claude Code 를 재시작 (또는 새 세션) 하면 `/marp` 로 호출 가능합니다.

## 사용 방법

```
/marp AI 에이전트 입문 — 5장짜리 슬라이드로
```

또는 자연어로:

```
"이 글을 마크다운 슬라이드로 만들어줘 — 다크 테마"
"멀티 에이전트 아키텍처 발표자료 PDF 로 뽑아줘"
```

옵션:

```
--theme dark|light|cream    (자동 선택, 기술 발표는 dark / 비즈니스는 light / 따뜻한 톤은 cream)
--export pdf|pptx|html      (디폴트는 PDF)
```

스킬 발동 시 흐름:

1. **테마 자동 선택** — 청중 (개발자 / 임원 / 일반) 과 톤 (기술 / 비즈니스 / 캐주얼) 보고 dark/light/cream 결정
2. **마크다운 작성** — `---` 으로 슬라이드 구분, Marp directives 박기
3. **렌더링** — `marp` CLI 로 1280×720 PDF/PPTX/HTML 출력
4. **저장** — 결과 파일 경로 안내

## 테마 프리셋 미리보기

| 테마 | 배경 | 액센트 | 추천 청중 |
|---|---|---|---|
| **dark** | `#0F172A` | 인디고 + 글로우 | 개발자, 기술 발표 |
| **light** | `#FFFFFF` | 네이비 + 오렌지 | 임원, 비즈니스 |
| **cream** | `#FAF7F2` | 따뜻한 갈색 | 강의, 워크숍 |

각 테마는 한글·영문 혼용 폰트 (Noto Sans KR + Inter + Fira Code) 자동 임포트, 코드 블록 신택스 하이라이트, h1/h2/h3 색상 위계, 표 스타일까지 미리 박혀 있습니다.

## 스킬 구성

| 파일 | 역할 |
|---|---|
| `SKILL.md` | 스킬 본문 — 테마 프리셋, 슬라이드 구조 패턴, SVG 삽입 규칙, marp CLI 실행 명령 |

`SKILL.md` 한 파일이지만 481줄로 알차게 — 다크/라이트/크림 3개 테마의 CSS 토큰까지 통째로 들어 있습니다.

## NOT for

- **이미지 디자인 슬라이드** (사진·일러스트 위주) → 별도 PPT 생성 도구 사용
- **HTML 인터랙티브 슬라이드** (reveal.js, Slidev 등) → 그쪽 도구 사용
- **이미 존재하는 .pptx 편집** → python-pptx 같은 라이브러리

## 관련 스킬

같은 분 (Julius Chun) 이 공개한 Claude Code 스킬:

- [svg-animation](https://github.com/juliuschun/svg-animation) — Marp 슬라이드에 삽입할 애니메이션 SVG 생성. 다크 테마와 궁합 최고.

## 만든 사람

[Julius Chun](https://github.com/juliuschun) · moat ai · 2026.

이 스킬은 [doomoolmori/internal-skills](https://github.com/juliuschun) 사내 라이브러리에서 추출한 공개판입니다. 자유롭게 가져다 쓰시고, 개선하면 PR 환영합니다.

## 라이선스

MIT — `LICENSE` 참조. (Marp CLI 자체는 별도 라이선스 — [marp-team/marp-cli](https://github.com/marp-team/marp-cli) 참조.)
