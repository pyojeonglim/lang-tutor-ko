# lang-tutor — 코딩하면서 영어(어떤 언어든) 배우기 (Claude Code 플러그인 · 한국어판)

한국어 · [English](README.en.md)

> **원본 출처 (Original Repository)**: [hamsamilton/lang-tutor](https://github.com/hamsamilton/lang-tutor) (License: MIT, Copyright (c) 2026 samhamilton) — 원본 커밋 `614a291` (2026-08-22, v1.2.0). 본 저장소는 인기 AI 스킬을 한국어 환경에서 바로 쓰기 쉽게 번역·현지화한 버전입니다.

**Claude Code 세션 하나하나를 언어 수업으로 바꿉니다.**

lang-tutor는 코딩하면서 영어를 배우도록 도와주는 무료 오픈소스 Claude Code 플러그인/스킬입니다 — 중국어, 일본어, 스페인어, 프랑스어, 독일어, 한국어 등도요. 매일 Claude Code로 코딩하면서 영어를 제2언어로 배우는 전 세계 수많은 개발자를 위해 만들었습니다: 별도 앱이나 수업 없이, 코딩 흐름을 끊지 않고 모든 메시지마다 실시간 영어 문법 교정, 관용 표현 제안, 어휘 분해를 제공합니다.

---

## 3초 훅 (빠른 요약)

- **무엇인가요?** Claude Code에서 작업 중에 친 메시지를 보고 **문법 교정·관용 표현·어휘 해설**을 응답 맨 앞에 짧은 블록으로 붙여 주는 튜터 모드입니다. 목표 언어로 쓰면 `Language Feedback`, 모국어로 쓰면 `Translation & Breakdown`. 실제 요청 처리는 그대로 이어집니다.
- **3초 사용법:** `/lang-tutor`로 활성화. 처음 한 번 `/lang-tutor English Korean Beginner`처럼 **목표 언어·모국어·수준**을 주면 자동 메모리에 저장돼 다음부터는 `/lang-tutor`만 치면 됩니다. 수준은 `beginner` / `intermediate` / `advanced`.
- **3초 설치**

  ```bash
  # Claude Code 플러그인으로 설치 (한국어판)
  /plugin marketplace add pyojeonglim/lang-tutor-ko
  /plugin install lang-tutor@lang-tutor-marketplace
  ```

  ```bash
  # 직접 클론해 스킬로 연결
  git clone https://github.com/pyojeonglim/lang-tutor-ko ~/lang-tutor
  ln -s ~/lang-tutor/skills/lang-tutor ~/.claude/skills/lang-tutor
  ```

- **한국인 개발자 예시:** `/lang-tutor English Korean Intermediate` → 영어로 커밋 메시지·질문·설명을 쓰면 한국어 화자에게 잦은 **관사(a/an/the), 전치사, 현재완료 vs 과거형, 주어-동사 수 일치, 형용사+명사 어순**을 CEFR 기준으로 잡아 주고, 모국어인 한국어가 원인이 되는 실수 패턴을 짚습니다. 반대로 한국어를 배우는 사람은 `/lang-tutor Korean English Beginner`로 TOPIK 기준 가이드를 받습니다.
- **한국어판 안내:** `README.md`, `skills/lang-tutor/SKILL.md`, 공용 골격 `languages/_common.md`, 그리고 한국인 학습자에게 바로 필요한 전용 가이드 `languages/english.md`·`languages/korean.md`·`languages/generic.md`를 한국어로 번역했습니다. 원문은 각 파일 옆의 `README.en.md`, `SKILL.en.md`, `*.en.md`에 그대로 보존했습니다. 나머지 20개 언어 전용 가이드(`chinese.md`, `japanese.md` 등)·`hooks/`·`test/`·플러그인 매니페스트는 원본 그대로(영문)입니다. 스킬 이름·명령어·파일 이름·피드백 블록 머리말(`🗣️ Language Feedback`, `🗣️ Translation & Breakdown`)과 `Language Tutor Mode`·`Language Tutor Preferences` 표기는 훅과 테스트가 인식하므로 원문 그대로 유지했습니다.

---

이런 걸 찾고 있었다면: 개발자를 위한 영어 연습 방법, 별도 앱이 필요 없는 영어 학습 도구, 일하면서 영어(또는 다른 언어)를 배우는 Claude Code 스킬/플러그인 — 바로 이겁니다.

## 무엇을 하나요

영어를 제2언어로 배우나요? 영어로 쓰면 즉시 원어민 수준 교정을 받습니다:

```
You: "I want to make a commit of the changes"

> 🗣️ Language Feedback
> 💡 A native speaker might say: "I want to commit the changes"
> Close! "commit" already implies the changes — no need for "a commit of"
```

목표 언어(이 예에서는 포르투갈어)로 쓰면 즉시 피드백을 받습니다:

```
You: "Eu quero fazer um commit das mudancas"

> 🗣️ Language Feedback
> 💡 A native speaker might say: "Eu quero commitar as alteracoes"
> Natural and idiomatic — keep it up!
```

모국어로 쓰면 번역과 어휘 분해를 받습니다:

```
You: "Show me the git log"

> 🗣️ Translation & Breakdown
> Translation: Mostra o historico do git.
>
> Key Vocabulary:
> - mostrar — to show · command form: "mostra"
> - historico — history/log · used for any kind of record
```

그다음 Claude Code가 평소처럼 실제 요청을 처리합니다. 언어 피드백은 대체가 아니라 덧붙임입니다.

## 기능

- **자동 언어 감지** — 모드 전환 없음. 두 언어 중 어느 쪽으로 써도 알맞은 피드백
- **세 가지 수준** — 초급·중급·고급, 수준마다 맞춘 피드백 깊이
- **실제 숙달 기준에 정렬** — 수준이 그 언어가 실제로 쓰는 표준(TOPIK, HSK, JLPT, CEFR/DELE/DELF/Goethe, ТРКИ, ulpan 등)에 대응하고, 실제 교수 순서에서 뽑은 문법 실러버스가 있습니다
- **불규칙형을 그냥 지나치지 않음** — 모든 가이드가 불규칙형을 세 등급(계열 불규칙, 부분 불규칙, 완전 불규칙)으로 나눠, 불규칙 표시 없이 만난 학습자가 잘못된 패턴을 일반화하지 않게 합니다
- **선호 저장** — 언어, 수준, 모국어가 세션을 넘어 유지됩니다
- **어떤 언어든** — 인기 언어 전용 가이드 + 나머지용 범용 가이드. Claude가 할 수 있는 언어면 배울 수 있습니다
- **비침입적** — 피드백은 평소 응답 앞에 짧은 블록으로 나옵니다. 코딩 흐름은 그대로

## 왜 Claude Code로 영어(어떤 언어든)를 배우나?

대부분의 언어 학습 앱은 따로 시간을 떼어 내라고 요구합니다 — Duolingo 연속 기록, 플래시카드 덱, 열어야 한다는 걸 기억해야 하는 앱. 매일 영어 커밋 메시지, 코드 주석, 프롬프트를 쓰는 개발자에게는 특히 어렵죠. lang-tutor는 다르게 동작합니다: 이미 Claude Code에 쓰고 있는 시간에 얹혀갑니다. 모든 커밋 메시지, 모든 질문, 모든 계획이 영어나 배우는 언어를 연습할 기회가 됩니다 — 추가 시간 비용 제로.

그래서 기술 분야의 비영어권 사용자에게 특히 유용합니다. 영어가 이미 코드·문서·대부분의 Claude Code 세션의 작업 언어이기 때문입니다. 실제로 일터에서 쓰는 바로 그 영어로 교정과 코칭을 받습니다.

## 지원 언어

영어는 전용 목표 언어로 완전 지원됩니다 — 목표로 지정하면 모든 모국어 배경의 ESL 학습자에게 맞춘 실시간 영어 교정, 관용구·구동사 제안, 관사·전치사 코칭을 제공합니다. 전용 튜터 가이드가 있는 25개 언어 중 하나이며, 각 가이드에는 언어별 오류 범주, 심층 학습, 함정이 담겨 있습니다:

각 가이드는 학습자가 실제로 만나는 숙달 프레임워크에 맞춰져 있어 "초급"과 "고급"이 모호한 라벨이 아니라 공개된 구체적 이정표에 대응합니다:

| 언어 | 프레임워크 | 가이드 하이라이트 |
|---|---|---|
| English | CEFR A1–C2 | 관사, 전치사, 현재완료 vs 단순과거, 구동사, ESL 오류 패턴 |
| Chinese (Mandarin) | HSK 1–6 | 부수/부품 분해, 합성어, 병음, 양사, 了 용법, 변성, 다음자 |
| Japanese | JLPT N5–N1 | 한자 분해, 경어 체계, 조사, 조수사, 5단/1단 동사, 경어 불규칙 |
| Korean | TOPIK 1–6 | 한자어 어근 가족, 말투 수준, 조사, 두 수 체계, ㅂ/ㄷ/ㅅ/르 불규칙 |
| Spanish | CEFR / DELE | ser/estar, 과거 vs 미완료, 접속법 유발, 거짓 친구, 어간 변화 |
| French | CEFR / DELF–DALF | 성 일치, passé composé vs imparfait, tu/vous, 어간 교체, 동음 어미 |
| Italian | CEFR / CILS–CELI | essere/avere 조동사, 전치사 축약, congiuntivo, -isc-류, ci와 ne |
| Portuguese | CAPLE / CELPE-Bras | 브라질/유럽 변이, 축약, ser/estar/ficar, 미래 접속법, 인칭 부정사 |
| German | CEFR / Goethe | 격 체계, 어순, 분리 동사, 복합 명사, 어간 교체, 복수형 |
| Dutch | CEFR / NT2 | de/het, 동사-2위 vs 동사-끝, 분리 동사, 거짓 친구, 't kofschip |
| Russian | ТРКИ / TORFL | 격 체계, 상 쌍, 어근 가족, 이동 강세, 속격 복수 |
| Arabic | ACTFL / CEFR\* | 어근-패턴 표, iḍāfa, 비인간 복수, MSA vs 방언, 약어근, 파격 복수 |
| Hindi | CEFR / ACTFL\* | 능격 ने, 성 일치, 후치사, 산스크리트/페르시아 어휘층, 불규칙 완료 |
| Turkish | CEFR / TÖMER | 모음 조화, 접미사 분해, var/yok, 증거법 -miş, 자음 연화 |
| Vietnamese | Bậc 1–6 (MOET) | 성조, 분류사, 친족 대명사, 합성어, 한자어 이중어 |
| Polish | CEFR | 7격 체계, 상 쌍, 남성 인칭 복수, 구개음화, 수사 일치 |
| Thai | CU-TFL / CEFR | 성조와 성조 *규칙*, 분류사, 화제-논평 구조, 레지스터 단계 |
| Indonesian | BIPA 1–7 | 접사 가족(me-/di-/ber-/-kan), 비음 동화, 중복, 태 선택 |
| Hebrew | Ulpan א–ו | 비냔 동사 패턴, 어근-패턴 표, 구성 상태, 약어근 가족 |
| Greek | CEFR / Ελληνομάθεια | 4격 변화, 3성, 동사 상 어간, 아오리스트 형성, 그리스-영어 동족어 |
| Ukrainian | CEFR / УМІ | 7격 체계(호격 포함), 상 쌍, о/е → і 교체 |
| Swedish | CEFR / SFI, Tisus | en/ett 성, 정관사 접미사, 엄격한 V2, 네 동사 클래스, 복수 변화 |
| Persian (Farsi) | AZFA / CEFR | 에자페 연결, 복합/경동사, SOV, را 목적어 표지, 예측 불가 현재 어간 |
| Filipino (Tagalog) | CEFR / ACTFL\* | 행위자/대상 초점 체계, ang/ng/sa 조사, 삽입·중복 상, Taglish |
| Bengali | CEFR / ACTFL\* | 3단 경어(তুই/তুমি/আপনি), 분류사, 문법적 성 없음, 어간 모음 클래스 |

\* 아랍어·힌디어·필리핀어·벵골어는 외국인 학습자를 위한 단일 지배적 숙달 프레임워크가 없습니다. 각 가이드가 이를 명시하고 경쟁 표준을 나열합니다.

그 밖의 언어(스와힐리어, 핀란드어, 줄루어…)는 범용 가이드로 동작하며, 언어별 맞춤 없이 같은 피드백 모드를 제공합니다.

## 작동 방식

스킬은 토큰 효율을 위해 나뉘어 있습니다. 얇은 `SKILL.md`가 언어 상태(목표 언어, 모국어, 수준)와 라우팅을 맡고, `skills/lang-tutor/languages/`에서 필요할 때 두 파일을 로드합니다:

- **`_common.md`** — 공용 골격: 두 피드백 모드와 블록 형식, 보편적 심층 학습 유형, 기본 수준 표, 매 응답마다 도는 불규칙성 감시
- **`<your-language>.md`** — 언어 가이드: 문자 관례, 숙달 프레임워크 정렬, 순서 있는 문법 실러버스, 우선순위 불규칙형, 언어별 심층 학습, 함정

`_common.md`가 구조를 정의하고, 언어 가이드가 내용을 공급하며, 둘이 같은 걸 말할 때는 언어 가이드가 이깁니다. 이렇게 나누면 각 언어 파일이 같은 상용문을 25번 반복하지 않고 그 언어에 실제로 특유한 것에 집중할 수 있습니다.

상태는 Claude의 자동 메모리에 저장돼 세션과 플러그인 업데이트를 넘어 유지됩니다. 선택적 `UserPromptSubmit` 훅이 매 메시지에 한 줄 리마인더를 다시 주입해 긴 세션에서 튜터 모드가 주의에서 벗어나지 않게 합니다. 활성일 때 메시지당 약 60토큰이 들고, lang-tutor가 한 번도 활성화되지 않은 세션에서는 아무것도 내보내지 않습니다.

## 설치

### 플러그인 마켓플레이스로 설치 (한국어판)

```bash
/plugin marketplace add pyojeonglim/lang-tutor-ko
/plugin install lang-tutor@lang-tutor-marketplace
```

> 원본 저장소에서 설치하려면 `/plugin marketplace add hamsamilton/lang-tutor` 후 설치 명령을 쓰세요. 저장소의 마켓플레이스 이름(`marketplace.json`의 `name`)이 설치 명령의 `@` 뒤에 붙습니다 — 이 저장소에서는 `lang-tutor-marketplace`입니다.

### GitHub에서 직접 설치

저장소를 아무 곳에나 클론한 뒤 스킬 디렉터리를 심링크하세요(`skills/lang-tutor` 하위 디렉터리여야 `languages/` 가이드가 함께 따라옵니다):

```bash
git clone https://github.com/pyojeonglim/lang-tutor-ko ~/lang-tutor
ln -s ~/lang-tutor/skills/lang-tutor ~/.claude/skills/lang-tutor
```

그다음 아무 Claude Code 세션에서 활성화:

```bash
/lang-tutor
```

## 사용법

```bash
# 영어를 배우는 한국인 (모국어 한국어, 초급)
/lang-tutor English Korean Beginner

# 처음에 명시적으로 설정
/lang-tutor Portuguese English Advanced

# 언어만 주기 (모국어 기본값은 english, 수준은 자동 감지)
/lang-tutor Japanese

# 첫 사용 후에는 그냥 활성화만 — 저장된 선호를 기억합니다
/lang-tutor
```

## 숙달 수준

| | 초급 (Beginner) | 중급 (Intermediate) | 고급 (Advanced) |
|---|---|---|---|
| 교정 | 모든 오류, 전체 설명 | 문법 정밀도 중심 | 미묘한 뉘앙스만 |
| 번역 | 아낌없이 제공 | 드문 단어만 | 거의 안 함, 전문 용어만 |
| 피드백 언어 | 목표 언어 + 모국어 혼합 | 주로 목표 언어 | 전부 목표 언어 |
| 초점 | 핵심 문법, 어휘 쌓기 | 관용구, 흔한 패턴 | 레지스터, 격식, 문체 |
| 프레임워크 구간 | 예: HSK 1–2, JLPT N5–N4, CEFR A1–A2 | HSK 3–4, JLPT N3–N2, CEFR B1–B2 | HSK 5–6, JLPT N1, CEFR C1–C2 |

각 가이드는 이 표 위에 문법 초점 행을 하나 더 붙여, 각 구간에 속하는 구체적 구조를 나열합니다 — 예를 들어 HSK 1–2에서는 是/有/在와 양사를, HSK 3–4에서는 了 vs 过와 把 구문을 다룹니다.

## 예시

### Translation & Breakdown (중국어, 초급)
영어로 쓰면 수준에 맞춘 전체 번역과 어휘·문법 개념을 받습니다.

![Chinese beginner — Translation & Breakdown mode](LangTutorScreenshots/chinese-beginner-translation.png)

### Language Feedback (포르투갈어, 초급)
목표 언어로 쓰면 설명이 붙은 상세 문법 교정을 받습니다.

![Portuguese beginner — Language Feedback mode](LangTutorScreenshots/portuguese-beginner-feedback.png)

### 코딩 흐름 통합 (중국어, 고급)
언어 피드백이 평소 코딩 작업과 함께 나옵니다 — 방해하지 않습니다.

![Chinese advanced — feedback alongside coding](LangTutorScreenshots/chinese-advanced-coding.png)

### 고급 뉘앙스 (이탈리아어, 고급)
높은 수준에서는 레지스터, 단어 선택, 미묘한 차이에 피드백이 집중됩니다.

![Italian advanced — nuanced concept spotlight](LangTutorScreenshots/italian-advanced-nuance.png)

## 자주 묻는 질문

**Claude Code만 써서 정말 언어를 배울 수 있나요?**
lang-tutor는 집중 학습을 대체하지 않지만 세션마다 꾸준하고 적은 노력의 노출 — 문맥 속 교정과 어휘 — 을 더해 줍니다. 열어야 할 앱이 없죠. 다른 공부와 함께 쓸 때 가장 좋고, 완전한 대체는 아닙니다.

**코딩 흐름을 느리게 하거나 끊나요?**
아니요. 언어 피드백은 Claude의 평소 응답 앞에 짧은 블록으로 나옵니다. Claude Code는 실제 요청을 그대로 처리합니다.

**영어를 제2언어로 배우는 데 쓸 수 있나요?**
네 — 목표 언어를 English로 두면(`/lang-tutor English Korean`) 커밋 메시지를 쓰고, 질문하고, 작업을 설명할 때마다 설정한 수준으로 실시간 영어를 교정해 줍니다.

**어떤 언어를 지원하나요?**
전용 튜터 가이드가 있는 25개 언어: English, Chinese, Japanese, Korean, Spanish, French, Italian, Portuguese, German, Dutch, Russian, Arabic, Hindi, Turkish, Vietnamese, Polish, Thai, Indonesian, Hebrew, Greek, Ukrainian, Swedish, Persian (Farsi), Filipino (Tagalog), Bengali — 그리고 Claude가 말하는 다른 어떤 언어에든 동작하는 범용 가이드.

**무료인가요?**
네, MIT 라이선스의 무료 오픈소스입니다. Claude Code 플러그인으로 설치하거나 GitHub에서 직접 클론하세요.

**언어를 이미 알아야 하나요?**
아니요. 초급·중급·고급 수준을 지원하고 각각 피드백 깊이를 맞춥니다.

## 라이선스·출처

- 원본: [hamsamilton/lang-tutor](https://github.com/hamsamilton/lang-tutor) — MIT License, Copyright (c) 2026 samhamilton
- 원본 커밋: `614a2918bd3c9ff16990c8c9ea7b9d2c2a5d39a6` (2026-08-22, v1.2.0)
- 원작자: samhamilton ([@hamsamilton](https://github.com/hamsamilton))
- `LICENSE` 파일은 원본 그대로 보존했습니다.
- 이 저장소는 원본을 한국어 환경에 맞게 번역·현지화한 버전이며, 원본의 저작권·라이선스 표기를 그대로 유지합니다.
- 원문 문서는 각 파일에 `.en.md` 확장자로 함께 보존했습니다.

## 라이선스

MIT
