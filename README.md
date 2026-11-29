**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 현금흐름표 연구실 — 직접법·간접법에서 생성AI 검산까지

**회계·재무분석 연구실 10-1** · 글 · 안상선 ((주)M-Robo 대표) · 2026-11-06

▶ 페이지 보기: https://adminmrobo.github.io/cashflow-lab/

박사·조수 하루·초파리 연구원·주판봇이 진행하는 한 페이지 해설입니다. 계정과목을 한글 그대로 쓰면서 현금흐름표를 **직접법과 간접법** 두 길로 계산하고, 실제 공시 사례로 "손실 회사의 현금"을 읽은 뒤, 작성 원칙을 **프롬프트**로 바꿔 생성AI가 쓴 **파이썬 코드**를 공시 숫자로 **검산**합니다.

> 핵심 질문: 손실이 581억 원인데, 현금은 왜 186억 원 늘었을까?

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 무엇을 다루나

| 부 | 칸 | 내용 | 자료 |
|---|---|---|---|
| 1부 | ① 등식 | 기말 − 기초 = 영업 + 투자 + 재무 | (주)SG화학 2014 (10주차 예제) |
| | ② 직접법 | 항목별 실제 현금 — 잔액을 움직여 보는 조절기 | SG화학 |
| | ③ 간접법 | 당기순이익 170 → 영업현금 270, 다섯 계단 | 서울(주) 2014 |
| | ④ 사례 | 순손실 581.2억, 영업현금 −511.6억, 재무 +786.2억 | (주)뤼튼테크놀로지스 2025 감사보고서 (DART, 2026-04-14) |
| | ⑤ 비교 | 순손실 중 현금 손실의 비율 — 공정가치 평가손실의 효과 | 오픈AI·Anthropic (보도·제3자 분석) |
| 2부 | ⑥ 원칙 | 현금흐름표 작성 원칙 여덟 가지 | K-IFRS 제1007호, 일반기업회계기준 |
| | ⑦ 프롬프트 | 원칙 + 검산 A~E + 출력 형식 | `code/prompt_cashflow.md` |
| | ⑧ AI 코드 | 생성AI가 쓴 pandas 코드를 사람 말로 읽기 | `code/wrtn_cashflow.py` |
| | ⑨ 검산 | 흔한 실수 네 가지를 켜고 검산이 잡는지 보기 | 공시 숫자 |
| | 대결 | 재무상태표만 본 AI 초안(−507.5억) vs 공시 대조 검산(−511.6억) | |

맨 끝에 **지식 색인**(검색·관계 지도)과 **온톨로지·서지 꾸러미**(JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP)가 있습니다.

## 저장소 구조

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHub에 올리기

**웹에서 올릴 때:** 새 저장소를 만들고 *Add file → Upload files*로 이 폴더 안의 모든 파일·폴더를 끌어다 놓습니다. `index.html`과 `README.md`가 저장소 맨 위에 있어야 합니다. 숨김 파일 `.nojekyll`도 함께 올립니다.

**명령줄로 올릴 때:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pages로 열기

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1~2분 뒤 **https://adminmrobo.github.io/cashflow-lab/** 에서 열립니다.
3. 라이선스를 정하면 `tools/kg_data.py`의 `META`에 `license`를 채우고 `python tools/build.py`로 다시 만듭니다(꾸러미의 인용 정보에 들어갑니다).

페이지는 외부 스크립트 없이 동작합니다. 외부 요청은 글꼴(IBM Plex Sans KR) 하나이고, 브라우저 저장소·쿠키를 쓰지 않습니다.

## 코드 실행

Colab 새 셀에 `code/wrtn_cashflow.py` 전체를 붙여 넣고 실행합니다. 자료가 코드 안에 들어 있어 파일이 필요 없습니다.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

다른 회사로 해 보려면 `code/prompt_cashflow.md`의 프롬프트에 그 회사 감사보고서의 재무상태표·손익계산서·현금흐름표를 붙여 넣으세요. AI가 만든 코드는 **반드시 검산 A~E를 통과한 뒤** 씁니다.

## 페이지 다시 만들기

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 출처와 확인 상태

| 자료 | 상태 |
|---|---|
| (주)뤼튼테크놀로지스 제5기 감사보고서, 대주회계법인, DART 2026-04-14 | 원문 PDF에서 직접 옮김. 일반기업회계기준, 감사의견 적정. 전기(2024) 재무제표는 감사받지 않음 |
| 10주차 강의 교안 「현금흐름표와 재무분석」 | 원문에서 직접 옮김 |
| Anthropic 2025 숫자 | 2026-10-26 제출로 보도된 S-1을 인용한 제3자 분석(sec-api.io, Cestrian). SEC 원문 미확인 |
| OpenAI 2025 숫자 | 유출된 감사 재무제표를 FT가 검증했다는 보도(CleanTechnica, Yahoo Finance). 회사 공식 공시 아님. 영업현금흐름 미보도 |
| K-IFRS 제1007호, 일반기업회계기준, IFRS 18 | 문단 번호는 쓰지 않음. 현행 조문과 국내 적용 시점은 한국회계기준원에서 확인 |

## 알림

- 이 페이지는 교육용이며 세무·회계·투자 자문이 아닙니다.
- ② 슬라이더 값, ⑨ 실수 시뮬레이션, 대결의 초안 값, 현금 런웨이(7.7개월)는 설명용 계산입니다. ⑧ 직접법은 공시에 없는 강의용 재구성입니다(미수금을 고객 현금에 넣는 가정).
- 캐릭터(박사·조수 하루·초파리 연구원·주판봇)의 이름·설정·그림은 저작권자 안상선에게 있으며 허락 없이 쓸 수 없습니다. 주판봇은 연구실 캐릭터이며 극 중 대사는 비유일 뿐입니다.

© 2026 안상선 (Ahn Sangsun) · [소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Cash Flow Statement Lab — from direct and indirect methods to a generative AI check

**Accounting and financial analysis lab 10-1** · Article · Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-06

▶ View the page: https://adminmrobo.github.io/cashflow-lab/index.en.html

A single-page explainer hosted by Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot. It keeps account names in Korean while building the cash flow statement by the **direct method and the indirect method**, reads a real disclosure of a "loss-making company's cash," then turns the preparation principles into a **prompt**, and **checks** the **Python code** written by generative AI against the disclosed figures.

> Key question: the net loss is 58.1 billion won, so why did cash rise 18.6 billion won?

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if your browser language is supported, you are moved to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (and so on) at the end of the address to open that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## What it covers

| Parts | Sections | Content | Material |
|---|---|---|---|
| Part 1 | ① Identity | Ending − beginning = operating + investing + financing | SG Chemical (Inc.) 2014 (Week 10 example) |
| | ② Direct method | Actual cash by item — a control you adjust by moving the balances | SG Chemical |
| | ③ Indirect method | Net income 170 → operating cash 270, five steps | Seoul Inc. 2014 |
| | ④ Case study | Net loss 58.12 billion, operating cash −51.16 billion, financing +78.62 billion | Wrtn Technologies Inc. 2025 audit report (DART, 2026-04-14) |
| | ⑤ Comparison | Share of the net loss that is actual cash loss — the effect of fair value losses | OpenAI and Anthropic (reports and third-party analysis) |
| Part 2 | ⑥ Principles | Eight principles for preparing the cash flow statement | K-IFRS 1007, Korean GAAP |
| | ⑦ Prompt | Principles + checks A–E + output format | `code/prompt_cashflow.md` |
| | ⑧ AI code | Reading the pandas code written by generative AI in plain language | `code/wrtn_cashflow.py` |
| | ⑨ Checks | Turn on four common mistakes and see whether the checks catch them | Disclosed figures |
| | Showdown | AI draft based only on the balance sheet (−50.75 billion) vs cross-check against published figures (−51.16 billion) | |

At the end: a **knowledge index** (search and relation map) and an **ontology & bibliography package** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Repository layout

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Upload to GitHub

**Uploading in the browser:** create a new repository and drag all files and folders in this folder into *Add file → Upload files*. `index.html` and `README.md` must be at the top level. Also upload the hidden file `.nojekyll`.

**From the command line:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Open with GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. After 1–2 minutes it opens at **https://adminmrobo.github.io/cashflow-lab/**.
3. Once you decide on a license, fill in `license` in `META` in `tools/kg_data.py` and rebuild with `python tools/build.py` (it goes into the package citation).

The page runs without external scripts. The only external request is the font (IBM Plex Sans KR), and it does not use browser storage or cookies.

## Run the code

Paste all of `code/wrtn_cashflow.py` into a new Colab cell and run it. The data is inside the code, so no file is needed.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

To try another company, paste the balance sheet, income statement and cash flow statement from that company's audit report into the prompt in `code/prompt_cashflow.md`. Use AI-generated code **only after it passes checks A–E**.

## Rebuild the page

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Sources and verification status

| Material | Status |
|---|---|
| Wrtn Technologies Inc. 5th-year audit report, Daejoo Accounting, DART 2026-04-14 | Transcribed directly from the original PDF. Korean GAAP, unqualified audit opinion. The prior-year (2024) statements were not audited |
| Week 10 lecture notes "Cash flow statement and financial analysis" | Transcribed from the original |
| Anthropic 2025 figures | Third-party analysis (sec-api.io, Cestrian) citing an S-1 reported as filed 2026-10-26. SEC original not checked |
| OpenAI 2025 figures | Reported by FT as verifying leaked audited financials (CleanTechnica, Yahoo Finance). Not an official company filing. Operating cash flow not reported |
| K-IFRS 1007, Korean GAAP, IFRS 18 | Paragraph numbers not used. Check current text and Korean applicability dates with the Korea Accounting Standards Board |

## Notice

- This page is for education and is not tax, accounting or investment advice.
- The slider values in ②, the mistake simulation in ⑨, the draft values in the showdown, and the cash runway (7.7 months) are explanatory calculations. The direct method in ⑧ is a lecture reconstruction not in the disclosure (it assumes other receivables are part of customer cash).
- The names, settings and artwork of the characters (Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot) belong to the rights holder Ahn Sangsun and may not be used without permission. AbaBot is a lab character and its in-story lines are metaphors only.

© 2026 Ahn Sangsun · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 现金流量表实验室——从直接法、间接法到生成式 AI 检验

**会计·财务分析实验室 10-1** · 撰稿 · 安相善（M-Robo 公司 CEO） · 2026-11-06

▶ 打开页面：https://adminmrobo.github.io/cashflow-lab/index.zh.html

由博士、助手 Haru、果蝇研究员、算盘宝共同进行的单页讲解。以韩文会计科目名称为基础，用**直接法与间接法**两种路径计算现金流量表，用真实披露案例解读“亏损公司的现金”，再将编制原则转为**提示词**，用披露数据对生成式 AI 编写的 **Python 代码**进行**检验**。

> 核心问题：损失581亿韩元，现金为何增加了186亿韩元？

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会自动切换到对应语言版本。若直接通过译文地址访问，则保持该版本。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 本文内容

| 部分 | 栏目 | 内容 | 资料 |
|---|---|---|---|
| 第一部分 | ① 恒等式 | 期末 − 期初 = 经营 + 投资 + 筹资 | SG化学 (株) 2014（第 10 周示例） |
| | ② 直接法 | 按项目统计实际现金——调节余额的旋钮 | SG化学 |
| | ③ 间接法 | 净利润 170 → 经营现金 270，五个步骤 | 首尔 (株) 2014 |
| | ④ 案例 | 净亏损581.2亿，经营现金−511.6亿，筹资+786.2亿 | Wrtn Technologies (株) 2025 审计报告（DART，2026-04-14） |
| | ⑤ 比较 | 净损失中现金损失的比例——公允价值评估损失的影响 | OpenAI·Anthropic（报道·第三方分析） |
| 第二部分 | ⑥ 原则 | 现金流量表编制的八项原则 | K-IFRS 第 1007 号，企业会计准则 |
| | ⑦ 提示词 | 原则 + 检验 A~E + 输出格式 | `code/prompt_cashflow.md` |
| | ⑧ AI 代码 | 用通俗语言解读生成式 AI 编写的 pandas 代码 | `code/wrtn_cashflow.py` |
| | ⑨ 检验 | 开启四种常见错误，观察检验能否捕捉 | 披露数据 |
| | 对决 | 仅依据资产负债表的AI初稿（−507.5亿） vs 与公告对照的核验（−511.6亿） | |

最后是**知识索引**（搜索·关系图）和**本体·文献包**（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS，ZIP）。

## 仓库结构

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## 上传至 GitHub

**通过网页上传：** 新建仓库后，点击 *Add file → Upload files*，将本文件夹中的所有文件和文件夹拖入。`index.html` 与 `README.md` 必须位于仓库根目录。同时上传隐藏文件 `.nojekyll`。

**通过命令行上传：**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## 通过 GitHub Pages 打开

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1~2 分钟后即可在 **https://adminmrobo.github.io/cashflow-lab/** 访问。
3. 确定许可协议后，在 `tools/kg_data.py` 的 `META` 中填写 `license`，再运行 `python tools/build.py` 重新生成（会写入文献包的引用信息）。

页面无需外部脚本即可运行。唯一的外部请求是字体（IBM Plex Sans KR），不使用浏览器存储或 Cookie。

## 运行代码

在 Colab 新单元格中粘贴 `code/wrtn_cashflow.py` 全文并运行。数据已内置于代码中，无需额外文件。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

若要用其他公司尝试，请将该公司审计报告中的资产负债表、利润表和现金流量表粘贴到 `code/prompt_cashflow.md` 的提示词中。AI 生成的代码**必须先通过检验 A~E** 才能使用。

## 重新生成页面

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 来源与核实状态

| 资料 | 状态 |
|---|---|
| Wrtn Technologies (株) 第 5 期审计报告，大洲会计师事务所，DART 2026-04-14 | 直接取自原始 PDF。企业会计准则，审计意见为标准无保留意见。前期（2024）财务报表未经审计 |
| 第 10 周讲义《现金流量表与财务分析》 | 直接取自原文 |
| Anthropic 2025 年数据 | 据 2026-10-26 提交的 S-1 报道的第三方分析（sec-api.io，Cestrian）。SEC 原文未核实 |
| OpenAI 2025 年数据 | 据 FT 核实泄露审计财务报表的报道（CleanTechnica、Yahoo Finance）。非公司官方披露。未报道经营现金流 |
| K-IFRS 第 1007 号、企业会计准则、IFRS 18 | 不使用段落编号。现行条文及在韩国的适用时点请向韩国会计准则委员会确认 |

## 提示

- 本页面仅供教学，不构成税务、会计或投资建议。
- ② 滑块数值、⑨ 错误模拟、对决中的初稿数值、现金跑道（7.7 个月）均为说明性计算。⑧ 直接法为披露数据中没有的教学性重构（假设将应收款项计入客户现金）。
- 角色（博士、助手 Haru、果蝇研究员、算盘宝）的名称、设定和插画均归版权所有人安相善所有，未经许可不得使用。算盘宝为实验室角色，剧中台词仅为比喻。

© 2026 安相善 (Ahn Sangsun) · [自我介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# キャッシュフロー計算書の研究室 — 直接法・間接法から生成AIの検算まで

**会計・財務分析の研究室 10-1** · 執筆 · アン・サンソン（(株)M-Robo 代表） · 2026-11-06

▶ ページを見る: https://adminmrobo.github.io/cashflow-lab/index.ja.html

博士・助手のハル・ショウジョウバエ研究員・アバボットが進める一ページの解説です。勘定科目を韓国語のまま使い、キャッシュフロー計算書を**直接法と間接法**の二つの道で計算し、実際の開示事例で「損失の会社の現金」を読み、作成の原則を**プロンプト**にして、生成AIが書いた**Pythonコード**を開示の数字で**検算**します。

> Core question: the loss is 58.1 billion won, so why did cash rise by 18.6 billion won?

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方: 画面上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語ならその言語版へ移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開く。
- 言語版のファイルは `名前.言語コード.html` の形。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 何を扱うか

| 部 | 段 | 内容 | 資料 |
|---|---|---|---|
| 第1部 | ① 等式 | 期末 − 期首 = 営業 + 投資 + 財務 | (株)SG化学 2014（第10週の例題） |
| | ② 直接法 | 項目別の実際の現金 — 残高を動かして見る調整器 | SG化学 |
| | ③ 間接法 | 当期純利益170 → 営業現金270、五段階 | ソウル(株) 2014 |
| | ④ 事例 | Net loss 58.12 billion won, operating cash −51.16 billion won, financing +78.62 billion won | (株)ウィットンテクノロジーズ 2025 監査報告書（DART、2026-04-14） |
| | ⑤ 比較 | 純損失のうち現金の損失の割合 — 公正価値評価損の効果 | オープンAI・Anthropic（報道・第三者分析） |
| 第2部 | ⑥ 原則 | キャッシュフロー計算書の作成原則八つ | K-IFRS第1007号、一般企業会計基準 |
| | ⑦ プロンプト | 原則 + 検算A〜E + 出力形式 | `code/prompt_cashflow.md` |
| | ⑧ AIのコード | 生成AIが書いたpandasのコードを人の言葉で読む | `code/wrtn_cashflow.py` |
| | ⑨ 検算 | よくある誤り四つをオンにして、検算が捕まえるか見る | 開示の数字 |
| | 対決 | AI draft from balance sheet alone (−50.75 billion won) vs reported-figure cross-check (−51.16 billion won) | |

最後に**知識索引**（検索・関係マップ）と**オントロジー・書誌パッケージ**（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS、ZIP）があります。

## リポジトリの構成

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubにアップロードする

**Webからアップロードする場合:** 新しいリポジトリを作り、*Add file → Upload files*でこのフォルダ内のすべてのファイル・フォルダをドラッグ＆ドロップします。`index.html`と`README.md`がリポジトリの一番上にある必要があります。隠しファイル`.nojekyll`も一緒にアップロードします。

**コマンドラインでアップロードする場合:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pagesで開く

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1〜2分後に **https://adminmrobo.github.io/cashflow-lab/** で開けます。
3. ライセンスを決めたら、`tools/kg_data.py`の`META`に`license`を記入し、`python tools/build.py`で再生成します（パッケージの引用情報に入ります）。

ページは外部スクリプトなしで動作します。外部リクエストはフォント（IBM Plex Sans KR）一つだけで、ブラウザのストレージやCookieは使いません。

## コードの実行

Colabの新しいセルに`code/wrtn_cashflow.py`の全文を貼り付けて実行します。資料はコードに含まれているのでファイルは不要です。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

別の会社で試すには、`code/prompt_cashflow.md`のプロンプトに、その会社の監査報告書の財政状態計算書・損益計算書・キャッシュフロー計算書を貼り付けてください。AIが作ったコードは**必ず検算A〜Eを通してから**使います。

## ページを再生成する

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 出典と確認状況

| 資料 | 状態 |
|---|---|
| (株)ウィットンテクノロジーズ 第5期監査報告書、大朱会計法人、DART 2026-04-14 | 原文PDFから直接転記。一般企業会計基準、監査意見は適正。前期（2024）の財務諸表は監査を受けていない |
| 第10週の講義資料「キャッシュフロー計算書と財務分析」 | 原文から直接転記 |
| Anthropic 2025の数字 | 2026-10-26の提出として報道されたS-1を引用した第三者分析（sec-api.io、Cestrian）。SEC原文は未確認 |
| OpenAI 2025の数字 | 流出した監査財務諸表をFTが検証したという報道（CleanTechnica、Yahoo Finance）。会社の公式開示ではない。営業現金フローは報道されていない |
| K-IFRS第1007号、一般企業会計基準、IFRS 18 | 段落番号は書かない。現行条文と国内適用時点は韓国会計基準院で確認 |

## お知らせ

- このページは教育用であり、税務・会計・投資の助言ではありません。
- ②のスライダーの値、⑨の誤りシミュレーション、対決の初稿の値、キャッシュ・ランウェイ（7.7か月）は説明用の計算です。⑧の直接法は開示にない講義用の再構成です（未収金を顧客からの現金に入れる仮定）。
- キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット）の名前・設定・絵は著作権者アン・サンソンに帰属し、許可なく使用できません。アバボットは研究室のキャラクターで、劇中の台詞は比喩にすぎません。

© 2026 アン・サンソン (Ahn Sangsun) · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Pul oqimi hisoboti laboratoriyasi — toʻgʻridan-toʻgʻri va bilvosita usul, generativ AI tekshiruvigacha

**Moliya va hisobot tadqiqoti 10-1** · Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-06

▶ Sahifani koʻrish: https://adminmrobo.github.io/cashflow-lab/index.uz.html

Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot taqdim etgan bir sahifali tahlil. Hisob moddalari koreyscha nomlari bilan qolgan holda pul oqimi hisobotini **toʻgʻridan-toʻgʻri va bilvosita usul** bilan hisoblaymiz, haqiqiy oshkora misolda "zararli kompaniya pulini" oʻqiymiz, keyin tamoyillarni **prompt** ga aylantirib, generativ AI yozgan **Python kodini** oshkora raqamlar bilan **tekshiramiz**.

> 핵심 질문: 손실이 581억 원인데, 현금은 왜 186억 원 늘었을까?

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilida koʻriladi.

- Tanlash: sahifaning eng yuqoridagi menyudagi 🌐 til tanlash katakchasi yoki pastki oʻng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nima haqida

| qism | boʻlim | Mazmun | Ma'lumot |
|---|---|---|---|
| 1-qism | ① Ayniyat | Oxirgi − boshlangʻich = operatsion + investitsiya + moliyaviy | (Qisqa) SG kimyo 2014 (10-hafta misoli) |
| | ② Toʻgʻridan-toʻgʻri usul | Har bir modda boʻyicha haqiqiy pul — qoldiqlarni surib koʻring | SG kimyo |
| | ③ Bilvosita usul | Sof foyda 170 → operatsion pul 270, besh pogʻona | Seul (Qisqa) 2014 |
| | ④ Misol | 순손실 581.2억, 영업현금 −511.6억, 재무 +786.2억 | (Qisqa) Wrtn Technologies 2025 auditorlik hisobot (DART, 2026-04-14) |
| | ⑤ Solishtirish | Sof zarardagi haqiqiy pul zarari ulushi — adolatli qiymat baholash zararining taʼsiri | OpenAI·Anthropic (xabarlar·uchinchi tomon tahlili) |
| 2-qism | ⑥ Tamoyil | Pul oqimi hisobotini tuzish tamoyillari — sakkiz band | K-IFRS 1007, Umumiy buxgalteriya standarti |
| | ⑦ Prompt | Tamoyil + tekshiruv A~E + chiqish shakli | `code/prompt_cashflow.md` |
| | ⑧ AI kodi | Generativ AI yozgan pandas kodini odamcha oʻqish | `code/wrtn_cashflow.py` |
| | ⑨ Tekshiruv | Keng tarqalgan toʻrt xatoni yoqib, tekshiruv ushlashini koʻring | Oshkora raqamlar |
| | Bahs | 재무상태표만 본 AI 초안(−507.5억) vs 공시 대조 검산(−511.6억) | |

Oxirida **Bilimlar indeksi** (qidiruv va aloqa xaritasi) va **ontologiya va bibliografiya toʻplami** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP) bor.

## Repozitoriy tuzilishi

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubga joylash

**Veb orqali:** yangi repozitoriy yarating, *Add file → Upload files* orqali bu papkadagi barcha fayl va papkalarni torting. `index.html` va `README.md` repozitoriy yuqorisida boʻlishi kerak. Yashirin `.nojekyll` faylini ham qoʻshing.

**Buyruq satri orqali:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pages bilan ochish

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1–2 daqiqadan keyin **https://adminmrobo.github.io/cashflow-lab/** da ochiladi.
3. Litsenziya tanlangach, `tools/kg_data.py` dagi `META` ga `license` yozing va `python tools/build.py` bilan qayta yarating (toʻplamning iqtibos maʼlumotiga kiradi).

Sahifa tashqi skriptlarsiz ishlaydi. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun, brauzer xotirasi va cookie ishlatilmaydi.

## Kodni ishga tushirish

Colab yangi katakchasiga `code/wrtn_cashflow.py` ni toʻliq qoʻyib ishga tushiring. Maʼlumot kod ichida, fayl kerak emas.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Boshqa kompaniyada sinash uchun `code/prompt_cashflow.md` promptiga oʻsha kompaniyaning auditorlik hisobotidagi balans, foyda-zarar va pul oqimi hisobotini qoʻying. AI yozgan kod **avval A~E tekshiruvlaridan oʻtishi shart**.

## Sahifani qayta yaratish

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Manba va tekshirish holati

| Ma'lumot | Holat |
|---|---|
| Wrtn Technologies 5-yil auditorlik hisoboti, Daeju buxgalteriya firmasi, DART 2026-04-14 | Asl PDF dan toʻgʻridan-toʻgʻri koʻchirilgan. Umumiy buxgalteriya standarti, auditorlik xulosasi toʻgʻri. Oʻtgan yil (2024) hisoboti auditdan oʻtmagan |
| 10-hafta maʼruza materiali «Pul oqimi hisoboti va moliyaviy tahlil» | Asl matndan toʻgʻridan-toʻgʻri |
| Anthropic 2025 raqamlari | 2026-10-26 da topshirilgan S-1 ga asoslangan uchinchi tomon tahlili (sec-api.io, Cestrian). SEC asl matni tekshirilmagan |
| OpenAI 2025 raqamlari | Sizib chiqqan auditorlik moliyaviy hisobotni FT tekshirgani haqida xabar (CleanTechnica, Yahoo Finance). Kompaniyaning rasmiy hisoboti emas. Operatsion pul oqimi xabar qilinmagan |
| K-IFRS 1007, Umumiy buxgalteriya standarti, IFRS 18 | Band raqamlari yozilmagan. Joriy modda va Koreyada qoʻllanish sanasi Koreya buxgalteriya standartlari kengashida tekshiriladi |

## Ogohlantirish

- Bu sahifa taʼlim uchun, soliq, buxgalteriya yoki investitsiya maslahati emas.
- ② slayder qiymatlari, ⑨ xato simulyatsiyasi, bahsdagi AI qoralama qiymatlari va pul zaxirasi davri (7.7 oy) tushuntirish uchun hisob. ⑧ toʻgʻridan-toʻgʻri usul oshkorada yoʻq, dars uchun qayta qurilgan (debitorlik mijoz pulida deb faraz qilingan).
- Qahramonlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) nomi, sozlamasi va rasmlari muallif Ahn Sangsunga tegishli, ruxsatsiz ishlatib boʻlmaydi. AbaBot laboratoriya qahramoni, sahnadagi gaplar faqat taqqoslash.

© 2026 Ahn Sangsun · [Haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория отчёта о движении денег — от прямого и косвенного метода до проверки кода ИИ

**Лаборатория финансового анализа 10-1** · Автор: Ан Санъсун (генеральный директор M-Robo) · 2026-11-06

▶ Открыть страницу: https://adminmrobo.github.io/cashflow-lab/index.ru.html

Это одностраничный разбор, который ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Статьи называются по-корейски, и цифры считаются **прямым и косвенным методом**. Затем на реальном примере разбирается «компания с убытком и деньгами», а принципы составления превращаются в **промпт**, и код на **Python**, который написал ИИ, **проверяется** по данным отчётности.

> 핵심 질문: 손실이 581억 원인데, 현금은 왜 186억 원 늘었을까?

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню откройте список языков 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается сразу.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что здесь разбирается

| Часть | Раздел | Содержание | Материалы |
|---|---|---|---|
| Часть 1 | ① Тождество | Конец − начало = операционная + инвестиционная + финансовая | SG Chemical 2014 (пример 10-й недели) |
| | ② Прямой метод | Реальные деньги по статьям — регулятор, который двигает остатки | SG Chemical |
| | ③ Косвенный метод | Чистая прибыль 170 → денежный поток 270, пять ступеней | Seoul Co. 2014 |
| | ④ Пример | 순손실 581.2억, 영업현금 −511.6억, 재무 +786.2억 | Wrtn Technologies 2025, аудиторское заключение (DART, 2026-04-14) |
| | ⑤ Сравнение | Доля реального оттока денег от чистого убытка — эффект переоценки по справедливой стоимости | OpenAI и Anthropic (публикации и аналитика третьих сторон) |
| Часть 2 | ⑥ Принципы | Восемь принципов составления отчёта о движении денег | K-IFRS 1007, ОСБУ |
| | ⑦ Промпт | Принципы + проверки A–E + формат вывода | `code/prompt_cashflow.md` |
| | ⑧ Код ИИ | Разбор на понятном языке pandas-кода, который написал ИИ | `code/wrtn_cashflow.py` |
| | ⑨ Проверка | Включите четыре типичные ошибки и посмотрите, поймает ли их проверка | Цифры отчётности |
| | Дуэль | 재무상태표만 본 AI 초안(−507.5억) vs 공시 대조 검산(−511.6억) | |

В конце есть **индекс знаний** (поиск и карта связей) и **пакет онтологии и библиографии** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Структура репозитория

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Загрузка на GitHub

**Через веб-интерфейс:** создайте новый репозиторий и в *Add file → Upload files* перетащите все файлы и папки этой директории. `index.html` и `README.md` должны лежать в корне. Также загрузите скрытый файл `.nojekyll`.

**Через командную строку:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Открыть через GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Через 1–2 минуты страница откроется по адресу **https://adminmrobo.github.io/cashflow-lab/**.
3. Когда выберете лицензию, заполните `license` в `META` в `tools/kg_data.py` и пересоберите командой `python tools/build.py` (она попадёт в цитирование в пакете).

Страница работает без внешних скриптов. Единственный внешний запрос — шрифт (IBM Plex Sans KR); браузерное хранилище и cookie не используются.

## Запуск кода

Вставьте весь `code/wrtn_cashflow.py` в новую ячейку Colab и запустите. Данные уже внутри кода, файлы не нужны.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Чтобы попробовать другую компанию, вставьте в промпт из `code/prompt_cashflow.md` баланс, отчёт о прибылях и убытках и отчёт о движении денег из аудиторского заключения этой компании. Код, созданный ИИ, **используйте только после прохождения проверок A–E**.

## Пересборка страницы

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Источники и статус проверки

| Материалы | Статус |
|---|---|
| Wrtn Technologies, отчётность пятого года, аудит Daejoo, DART 2026-04-14 | Перенесено непосредственно из PDF. Общие стандарты бухгалтерского учёта, аудиторское мнение — безусловно положительное. Данные 2024 года не аудированы |
| Материалы 10-й недели «Отчёт о движении денег и финансовый анализ» | Перенесено непосредственно из первоисточника |
| Цифры Anthropic за 2025 | Аналитика третьей стороны (sec-api.io, Cestrian) со ссылкой на S-1, поданный 2026-10-26. Первоисточник SEC не проверен |
| Цифры OpenAI за 2025 | Сообщение о проверке FT утёкшей аудированной отчётности (CleanTechnica, Yahoo Finance). Не официальная публикация компании. Операционный денежный поток не опубликован |
| K-IFRS 1007, ОСБУ, IFRS 18 | Номера пунктов не указаны. Действующие редакции и даты применения уточнять у национального регулятора |

## Уведомление

- Эта страница предназначена для обучения и не является налоговой, бухгалтерской или инвестиционной консультацией.
- Значения ползунка ②, моделирование ошибки ⑨, начальные значения черновика в дуэли и запас денежного прочности (7,7 месяца) — учебные расчёты. Прямой метод ⑧ — учебная реконструкция, которой нет в отчётности (предполагается, что дебиторка входит в деньги от клиентов).
- Имена, сеттинг и изображения персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот) принадлежат автору Ан Санъсуну; без разрешения их использовать нельзя. АбаБот — персонаж лаборатории, реплики в сценах — метафоры.

© 2026 Ан Санъсун (Ahn Sangsun) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng nghiên cứu báo cáo lưu chuyển tiền tệ — từ phương pháp trực tiếp, gián tiếp đến kiểm tra mã AI sinh ra

**Phòng nghiên cứu Kế toán·Phân tích tài chính 10-1** · Bài viết · Ahn Sangsun (Giám đốc M-Robo) · 06/11/2026

▶ Xem trang: https://adminmrobo.github.io/cashflow-lab/index.vi.html

Bài giải thích một trang do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Tính báo cáo lưu chuyển tiền tệ theo **phương pháp trực tiếp và gián tiếp**, đọc "công ty lỗ mà tiền vẫn tăng" qua ví dụ thực tế, và chuyển nguyên tắc lập báo cáo thành **prompt** để **kiểm tra** mã **Python** AI sinh ra bằng số liệu công bố.

> Câu hỏi cốt lõi: lỗ 58.1 tỷ won, vậy vì sao tiền mặt lại tăng 18.6 tỷ won?

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản dịch đó. Khi mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung

| Phần | Mục | Nội dung | Tài liệu |
|---|---|---|---|
| Phần 1 | ① Đẳng thức | Cuối kỳ − Đầu kỳ = Kinh doanh + Đầu tư + Tài chính | SG Chemical 2014 (ví dụ tuần 10) |
| | ② Phương pháp trực tiếp | Tiền thực tế theo từng khoản — thanh điều chỉnh số dư | SG Chemical |
| | ③ Phương pháp gián tiếp | Lợi nhuận sau thuế 170 → tiền thuần HĐKD 270, năm bước | Seoul Co., Ltd. 2014 |
| | ④ Ví dụ | 순손실 581.2억, 영업현금 −511.6억, 재무 +786.2억 | RuttenTech Technologies Co., Ltd. báo cáo kiểm toán 2025 (DART, 14/04/2026) |
| | ⑤ So sánh | Tỷ lệ tiền thực sự mất trong lỗ ròng — tác động của lỗ đánh giá giá trị hợp lý | OpenAI·Anthropic (báo chí·phân tích bên thứ ba) |
| Phần 2 | ⑥ Nguyên tắc | Tám nguyên tắc lập báo cáo lưu chuyển tiền tệ | K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp |
| | ⑦ Prompt | Nguyên tắc + kiểm tra A~E + định dạng đầu ra | `code/prompt_cashflow.md` |
| | ⑧ Mã AI | Đọc mã pandas do AI sinh ra bằng ngôn ngữ thường | `code/wrtn_cashflow.py` |
| | ⑨ Kiểm tra | Bật bốn lỗi thường gặp để xem kiểm tra có phát hiện không | Số liệu công bố |
| | Đối đầu | Bản nháp của AI chỉ nhìn bảng cân đối kế toán (−507.5 trăm triệu won) so với kiểm tra đối chiếu số công bố (−511.6 trăm triệu won) | |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·bản đồ quan hệ) và **Gói bản thể học·thư mục** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP).

## Cấu trúc kho lưu trữ

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Đưa lên GitHub

**Tải lên qua web:** tạo kho mới và dùng *Add file → Upload files* để kéo thả toàn bộ tệp và thư mục trong thư mục này. `index.html` và `README.md` phải nằm ở đầu kho. Cũng tải lên tệp ẩn `.nojekyll`.

**Tải lên bằng dòng lệnh:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Mở bằng GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Sau 1–2 phút có thể mở tại **https://adminmrobo.github.io/cashflow-lab/**.
3. Khi quyết định giấy phép, điền `license` vào `META` trong `tools/kg_data.py` rồi chạy lại `python tools/build.py` (thông tin này sẽ vào phần trích dẫn của gói tài liệu).

Trang chạy không cần script bên ngoài. Chỉ có một yêu cầu bên ngoài là phông chữ (IBM Plex Sans KR), không dùng bộ nhớ trình duyệt hay cookie.

## Chạy mã

Dán toàn bộ `code/wrtn_cashflow.py` vào ô mới trong Colab rồi chạy. Dữ liệu đã nằm trong mã nên không cần tệp nào khác.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Muốn thử với công ty khác, dán báo cáo tình hình tài chính, kết quả kinh doanh và lưu chuyển tiền tệ từ báo cáo kiểm toán của công ty đó vào prompt trong `code/prompt_cashflow.md`. Mã AI tạo ra **phải vượt qua kiểm tra A~E** rồi mới dùng.

## Tạo lại trang

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Nguồn và trạng thái kiểm tra

| Tài liệu | Trạng thái |
|---|---|
| Báo cáo kiểm toán năm thứ 5 của RuttenTech Technologies Co., Ltd., Daejoo Accounting Corp., DART 14/04/2026 | Chép trực tiếp từ bản PDF gốc. Chuẩn mực kế toán doanh nghiệp, ý kiến kiểm toán chấp nhận. Báo cáo tài chính kỳ trước (2024) chưa được kiểm toán |
| Giáo trình tuần 10 "Báo cáo lưu chuyển tiền tệ và phân tích tài chính" | Chép từ bản gốc |
| Số liệu Anthropic 2025 | Phân tích bên thứ ba trích S-1 được báo cáo nộp ngày 26/10/2026 (sec-api.io, Cestrian). Chưa xác nhận bản gốc SEC |
| Số liệu OpenAI 2025 | Báo chí (CleanTechnica, Yahoo Finance) đưa tin FT đã xác minh báo cáo tài chính kiểm toán bị rò rỉ. Không phải công bố chính thức. Chưa có dòng tiền từ hoạt động kinh doanh |
| K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp, IFRS 18 | Không ghi số đoạn. Kiểm tra quy định hiện hành và thời điểm áp dụng tại Hàn Quốc với Ủy ban chuẩn mực kế toán |

## Thông báo

- Trang này chỉ phục vụ giáo dục, không phải tư vấn thuế, kế toán hay đầu tư.
- Giá trị thanh trượt ②, mô phỏng lỗi ⑨, giá trị bản nháp trong trận đối đầu và thời gian sống của tiền (7,7 tháng) chỉ là phép tính minh họa. Phương pháp trực tiếp ⑧ là tái cấu trúc phục vụ bài giảng, không có trong báo cáo công bố (giả định khoản phải thu khác được tính vào tiền thu từ khách hàng).
- Tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot) thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa được phép. AbaBot là nhân vật của phòng nghiên cứu, lời thoại trong truyện chỉ là ví von.

© 2026 Ahn Sangsun · [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Cash Flow Statement Lab — from direct and indirect methods to a generative AI check

**Accounting and financial analysis lab 10-1** · Article · Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-06

▶ View the page: https://adminmrobo.github.io/cashflow-lab/index.en.html

A single-page explainer hosted by Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot. It keeps account names in Korean while building the cash flow statement by the **direct method and the indirect method**, reads a real disclosure of a "loss-making company's cash," then turns the preparation principles into a **prompt**, and **checks** the **Python code** written by generative AI against the disclosed figures.

> Key question: the net loss is 58.1 billion won, so why did cash rise 18.6 billion won?

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if your browser language is supported, you are moved to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (and so on) at the end of the address to open that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## What it covers

| Parts | Sections | Content | Material |
|---|---|---|---|
| Part 1 | ① Identity | Ending − beginning = operating + investing + financing | SG Chemical (Inc.) 2014 (Week 10 example) |
| | ② Direct method | Actual cash by item — a control you adjust by moving the balances | SG Chemical |
| | ③ Indirect method | Net income 170 → operating cash 270, five steps | Seoul Inc. 2014 |
| | ④ Case study | Net loss 58.12 billion, operating cash −51.16 billion, financing +78.62 billion | Wrtn Technologies Inc. 2025 audit report (DART, 2026-04-14) |
| | ⑤ Comparison | Share of the net loss that is actual cash loss — the effect of fair value losses | OpenAI and Anthropic (reports and third-party analysis) |
| Part 2 | ⑥ Principles | Eight principles for preparing the cash flow statement | K-IFRS 1007, Korean GAAP |
| | ⑦ Prompt | Principles + checks A–E + output format | `code/prompt_cashflow.md` |
| | ⑧ AI code | Reading the pandas code written by generative AI in plain language | `code/wrtn_cashflow.py` |
| | ⑨ Checks | Turn on four common mistakes and see whether the checks catch them | Disclosed figures |
| | Showdown | AI draft based only on the balance sheet (−50.75 billion) vs cross-check against published figures (−51.16 billion) | |

At the end: a **knowledge index** (search and relation map) and an **ontology & bibliography package** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Repository layout

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Upload to GitHub

**Uploading in the browser:** create a new repository and drag all files and folders in this folder into *Add file → Upload files*. `index.html` and `README.md` must be at the top level. Also upload the hidden file `.nojekyll`.

**From the command line:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Open with GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. After 1–2 minutes it opens at **https://adminmrobo.github.io/cashflow-lab/**.
3. Once you decide on a license, fill in `license` in `META` in `tools/kg_data.py` and rebuild with `python tools/build.py` (it goes into the package citation).

The page runs without external scripts. The only external request is the font (IBM Plex Sans KR), and it does not use browser storage or cookies.

## Run the code

Paste all of `code/wrtn_cashflow.py` into a new Colab cell and run it. The data is inside the code, so no file is needed.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

To try another company, paste the balance sheet, income statement and cash flow statement from that company's audit report into the prompt in `code/prompt_cashflow.md`. Use AI-generated code **only after it passes checks A–E**.

## Rebuild the page

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Sources and verification status

| Material | Status |
|---|---|
| Wrtn Technologies Inc. 5th-year audit report, Daejoo Accounting, DART 2026-04-14 | Transcribed directly from the original PDF. Korean GAAP, unqualified audit opinion. The prior-year (2024) statements were not audited |
| Week 10 lecture notes "Cash flow statement and financial analysis" | Transcribed from the original |
| Anthropic 2025 figures | Third-party analysis (sec-api.io, Cestrian) citing an S-1 reported as filed 2026-10-26. SEC original not checked |
| OpenAI 2025 figures | Reported by FT as verifying leaked audited financials (CleanTechnica, Yahoo Finance). Not an official company filing. Operating cash flow not reported |
| K-IFRS 1007, Korean GAAP, IFRS 18 | Paragraph numbers not used. Check current text and Korean applicability dates with the Korea Accounting Standards Board |

## Notice

- This page is for education and is not tax, accounting or investment advice.
- The slider values in ②, the mistake simulation in ⑨, the draft values in the showdown, and the cash runway (7.7 months) are explanatory calculations. The direct method in ⑧ is a lecture reconstruction not in the disclosure (it assumes other receivables are part of customer cash).
- The names, settings and artwork of the characters (Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot) belong to the rights holder Ahn Sangsun and may not be used without permission. AbaBot is a lab character and its in-story lines are metaphors only.

© 2026 Ahn Sangsun · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Cash Flow Statement Lab — from direct and indirect methods to a generative AI check

**Accounting and financial analysis lab 10-1** · Article · Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-06

▶ View the page: https://adminmrobo.github.io/cashflow-lab/index.en.html

A single-page explainer hosted by Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot. It keeps account names in Korean while building the cash flow statement by the **direct method and the indirect method**, reads a real disclosure of a "loss-making company's cash," then turns the preparation principles into a **prompt**, and **checks** the **Python code** written by generative AI against the disclosed figures.

> Key question: the net loss is 58.1 billion won, so why did cash rise 18.6 billion won?

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if your browser language is supported, you are moved to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (and so on) at the end of the address to open that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## What it covers

| Parts | Sections | Content | Material |
|---|---|---|---|
| Part 1 | ① Identity | Ending − beginning = operating + investing + financing | SG Chemical (Inc.) 2014 (Week 10 example) |
| | ② Direct method | Actual cash by item — a control you adjust by moving the balances | SG Chemical |
| | ③ Indirect method | Net income 170 → operating cash 270, five steps | Seoul Inc. 2014 |
| | ④ Case study | Net loss 58.12 billion, operating cash −51.16 billion, financing +78.62 billion | Wrtn Technologies Inc. 2025 audit report (DART, 2026-04-14) |
| | ⑤ Comparison | Share of the net loss that is actual cash loss — the effect of fair value losses | OpenAI and Anthropic (reports and third-party analysis) |
| Part 2 | ⑥ Principles | Eight principles for preparing the cash flow statement | K-IFRS 1007, Korean GAAP |
| | ⑦ Prompt | Principles + checks A–E + output format | `code/prompt_cashflow.md` |
| | ⑧ AI code | Reading the pandas code written by generative AI in plain language | `code/wrtn_cashflow.py` |
| | ⑨ Checks | Turn on four common mistakes and see whether the checks catch them | Disclosed figures |
| | Showdown | AI draft based only on the balance sheet (−50.75 billion) vs cross-check against published figures (−51.16 billion) | |

At the end: a **knowledge index** (search and relation map) and an **ontology & bibliography package** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Repository layout

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Upload to GitHub

**Uploading in the browser:** create a new repository and drag all files and folders in this folder into *Add file → Upload files*. `index.html` and `README.md` must be at the top level. Also upload the hidden file `.nojekyll`.

**From the command line:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Open with GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. After 1–2 minutes it opens at **https://adminmrobo.github.io/cashflow-lab/**.
3. Once you decide on a license, fill in `license` in `META` in `tools/kg_data.py` and rebuild with `python tools/build.py` (it goes into the package citation).

The page runs without external scripts. The only external request is the font (IBM Plex Sans KR), and it does not use browser storage or cookies.

## Run the code

Paste all of `code/wrtn_cashflow.py` into a new Colab cell and run it. The data is inside the code, so no file is needed.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

To try another company, paste the balance sheet, income statement and cash flow statement from that company's audit report into the prompt in `code/prompt_cashflow.md`. Use AI-generated code **only after it passes checks A–E**.

## Rebuild the page

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Sources and verification status

| Material | Status |
|---|---|
| Wrtn Technologies Inc. 5th-year audit report, Daejoo Accounting, DART 2026-04-14 | Transcribed directly from the original PDF. Korean GAAP, unqualified audit opinion. The prior-year (2024) statements were not audited |
| Week 10 lecture notes "Cash flow statement and financial analysis" | Transcribed from the original |
| Anthropic 2025 figures | Third-party analysis (sec-api.io, Cestrian) citing an S-1 reported as filed 2026-10-26. SEC original not checked |
| OpenAI 2025 figures | Reported by FT as verifying leaked audited financials (CleanTechnica, Yahoo Finance). Not an official company filing. Operating cash flow not reported |
| K-IFRS 1007, Korean GAAP, IFRS 18 | Paragraph numbers not used. Check current text and Korean applicability dates with the Korea Accounting Standards Board |

## Notice

- This page is for education and is not tax, accounting or investment advice.
- The slider values in ②, the mistake simulation in ⑨, the draft values in the showdown, and the cash runway (7.7 months) are explanatory calculations. The direct method in ⑧ is a lecture reconstruction not in the disclosure (it assumes other receivables are part of customer cash).
- The names, settings and artwork of the characters (Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot) belong to the rights holder Ahn Sangsun and may not be used without permission. AbaBot is a lab character and its in-story lines are metaphors only.

© 2026 Ahn Sangsun · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 现金流量表实验室——从直接法、间接法到生成式 AI 检验

**会计·财务分析实验室 10-1** · 撰稿 · 安相善（M-Robo 公司 CEO） · 2026-11-06

▶ 打开页面：https://adminmrobo.github.io/cashflow-lab/index.zh.html

由博士、助手 Haru、果蝇研究员、算盘宝共同进行的单页讲解。以韩文会计科目名称为基础，用**直接法与间接法**两种路径计算现金流量表，用真实披露案例解读“亏损公司的现金”，再将编制原则转为**提示词**，用披露数据对生成式 AI 编写的 **Python 代码**进行**检验**。

> 核心问题：损失581亿韩元，现金为何增加了186亿韩元？

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会自动切换到对应语言版本。若直接通过译文地址访问，则保持该版本。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 本文内容

| 部分 | 栏目 | 内容 | 资料 |
|---|---|---|---|
| 第一部分 | ① 恒等式 | 期末 − 期初 = 经营 + 投资 + 筹资 | SG化学 (株) 2014（第 10 周示例） |
| | ② 直接法 | 按项目统计实际现金——调节余额的旋钮 | SG化学 |
| | ③ 间接法 | 净利润 170 → 经营现金 270，五个步骤 | 首尔 (株) 2014 |
| | ④ 案例 | 净亏损581.2亿，经营现金−511.6亿，筹资+786.2亿 | Wrtn Technologies (株) 2025 审计报告（DART，2026-04-14） |
| | ⑤ 比较 | 净损失中现金损失的比例——公允价值评估损失的影响 | OpenAI·Anthropic（报道·第三方分析） |
| 第二部分 | ⑥ 原则 | 现金流量表编制的八项原则 | K-IFRS 第 1007 号，企业会计准则 |
| | ⑦ 提示词 | 原则 + 检验 A~E + 输出格式 | `code/prompt_cashflow.md` |
| | ⑧ AI 代码 | 用通俗语言解读生成式 AI 编写的 pandas 代码 | `code/wrtn_cashflow.py` |
| | ⑨ 检验 | 开启四种常见错误，观察检验能否捕捉 | 披露数据 |
| | 对决 | 仅依据资产负债表的AI初稿（−507.5亿） vs 与公告对照的核验（−511.6亿） | |

最后是**知识索引**（搜索·关系图）和**本体·文献包**（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS，ZIP）。

## 仓库结构

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## 上传至 GitHub

**通过网页上传：** 新建仓库后，点击 *Add file → Upload files*，将本文件夹中的所有文件和文件夹拖入。`index.html` 与 `README.md` 必须位于仓库根目录。同时上传隐藏文件 `.nojekyll`。

**通过命令行上传：**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## 通过 GitHub Pages 打开

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1~2 分钟后即可在 **https://adminmrobo.github.io/cashflow-lab/** 访问。
3. 确定许可协议后，在 `tools/kg_data.py` 的 `META` 中填写 `license`，再运行 `python tools/build.py` 重新生成（会写入文献包的引用信息）。

页面无需外部脚本即可运行。唯一的外部请求是字体（IBM Plex Sans KR），不使用浏览器存储或 Cookie。

## 运行代码

在 Colab 新单元格中粘贴 `code/wrtn_cashflow.py` 全文并运行。数据已内置于代码中，无需额外文件。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

若要用其他公司尝试，请将该公司审计报告中的资产负债表、利润表和现金流量表粘贴到 `code/prompt_cashflow.md` 的提示词中。AI 生成的代码**必须先通过检验 A~E** 才能使用。

## 重新生成页面

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 来源与核实状态

| 资料 | 状态 |
|---|---|
| Wrtn Technologies (株) 第 5 期审计报告，大洲会计师事务所，DART 2026-04-14 | 直接取自原始 PDF。企业会计准则，审计意见为标准无保留意见。前期（2024）财务报表未经审计 |
| 第 10 周讲义《现金流量表与财务分析》 | 直接取自原文 |
| Anthropic 2025 年数据 | 据 2026-10-26 提交的 S-1 报道的第三方分析（sec-api.io，Cestrian）。SEC 原文未核实 |
| OpenAI 2025 年数据 | 据 FT 核实泄露审计财务报表的报道（CleanTechnica、Yahoo Finance）。非公司官方披露。未报道经营现金流 |
| K-IFRS 第 1007 号、企业会计准则、IFRS 18 | 不使用段落编号。现行条文及在韩国的适用时点请向韩国会计准则委员会确认 |

## 提示

- 本页面仅供教学，不构成税务、会计或投资建议。
- ② 滑块数值、⑨ 错误模拟、对决中的初稿数值、现金跑道（7.7 个月）均为说明性计算。⑧ 直接法为披露数据中没有的教学性重构（假设将应收款项计入客户现金）。
- 角色（博士、助手 Haru、果蝇研究员、算盘宝）的名称、设定和插画均归版权所有人安相善所有，未经许可不得使用。算盘宝为实验室角色，剧中台词仅为比喻。

© 2026 安相善 (Ahn Sangsun) · [自我介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# キャッシュフロー計算書の研究室 — 直接法・間接法から生成AIの検算まで

**会計・財務分析の研究室 10-1** · 執筆 · アン・サンソン（(株)M-Robo 代表） · 2026-11-06

▶ ページを見る: https://adminmrobo.github.io/cashflow-lab/index.ja.html

博士・助手のハル・ショウジョウバエ研究員・アバボットが進める一ページの解説です。勘定科目を韓国語のまま使い、キャッシュフロー計算書を**直接法と間接法**の二つの道で計算し、実際の開示事例で「損失の会社の現金」を読み、作成の原則を**プロンプト**にして、生成AIが書いた**Pythonコード**を開示の数字で**検算**します。

> Core question: the loss is 58.1 billion won, so why did cash rise by 18.6 billion won?

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方: 画面上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語ならその言語版へ移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開く。
- 言語版のファイルは `名前.言語コード.html` の形。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 何を扱うか

| 部 | 段 | 内容 | 資料 |
|---|---|---|---|
| 第1部 | ① 等式 | 期末 − 期首 = 営業 + 投資 + 財務 | (株)SG化学 2014（第10週の例題） |
| | ② 直接法 | 項目別の実際の現金 — 残高を動かして見る調整器 | SG化学 |
| | ③ 間接法 | 当期純利益170 → 営業現金270、五段階 | ソウル(株) 2014 |
| | ④ 事例 | Net loss 58.12 billion won, operating cash −51.16 billion won, financing +78.62 billion won | (株)ウィットンテクノロジーズ 2025 監査報告書（DART、2026-04-14） |
| | ⑤ 比較 | 純損失のうち現金の損失の割合 — 公正価値評価損の効果 | オープンAI・Anthropic（報道・第三者分析） |
| 第2部 | ⑥ 原則 | キャッシュフロー計算書の作成原則八つ | K-IFRS第1007号、一般企業会計基準 |
| | ⑦ プロンプト | 原則 + 検算A〜E + 出力形式 | `code/prompt_cashflow.md` |
| | ⑧ AIのコード | 生成AIが書いたpandasのコードを人の言葉で読む | `code/wrtn_cashflow.py` |
| | ⑨ 検算 | よくある誤り四つをオンにして、検算が捕まえるか見る | 開示の数字 |
| | 対決 | AI draft from balance sheet alone (−50.75 billion won) vs reported-figure cross-check (−51.16 billion won) | |

最後に**知識索引**（検索・関係マップ）と**オントロジー・書誌パッケージ**（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS、ZIP）があります。

## リポジトリの構成

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubにアップロードする

**Webからアップロードする場合:** 新しいリポジトリを作り、*Add file → Upload files*でこのフォルダ内のすべてのファイル・フォルダをドラッグ＆ドロップします。`index.html`と`README.md`がリポジトリの一番上にある必要があります。隠しファイル`.nojekyll`も一緒にアップロードします。

**コマンドラインでアップロードする場合:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pagesで開く

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1〜2分後に **https://adminmrobo.github.io/cashflow-lab/** で開けます。
3. ライセンスを決めたら、`tools/kg_data.py`の`META`に`license`を記入し、`python tools/build.py`で再生成します（パッケージの引用情報に入ります）。

ページは外部スクリプトなしで動作します。外部リクエストはフォント（IBM Plex Sans KR）一つだけで、ブラウザのストレージやCookieは使いません。

## コードの実行

Colabの新しいセルに`code/wrtn_cashflow.py`の全文を貼り付けて実行します。資料はコードに含まれているのでファイルは不要です。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

別の会社で試すには、`code/prompt_cashflow.md`のプロンプトに、その会社の監査報告書の財政状態計算書・損益計算書・キャッシュフロー計算書を貼り付けてください。AIが作ったコードは**必ず検算A〜Eを通してから**使います。

## ページを再生成する

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 出典と確認状況

| 資料 | 状態 |
|---|---|
| (株)ウィットンテクノロジーズ 第5期監査報告書、大朱会計法人、DART 2026-04-14 | 原文PDFから直接転記。一般企業会計基準、監査意見は適正。前期（2024）の財務諸表は監査を受けていない |
| 第10週の講義資料「キャッシュフロー計算書と財務分析」 | 原文から直接転記 |
| Anthropic 2025の数字 | 2026-10-26の提出として報道されたS-1を引用した第三者分析（sec-api.io、Cestrian）。SEC原文は未確認 |
| OpenAI 2025の数字 | 流出した監査財務諸表をFTが検証したという報道（CleanTechnica、Yahoo Finance）。会社の公式開示ではない。営業現金フローは報道されていない |
| K-IFRS第1007号、一般企業会計基準、IFRS 18 | 段落番号は書かない。現行条文と国内適用時点は韓国会計基準院で確認 |

## お知らせ

- このページは教育用であり、税務・会計・投資の助言ではありません。
- ②のスライダーの値、⑨の誤りシミュレーション、対決の初稿の値、キャッシュ・ランウェイ（7.7か月）は説明用の計算です。⑧の直接法は開示にない講義用の再構成です（未収金を顧客からの現金に入れる仮定）。
- キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット）の名前・設定・絵は著作権者アン・サンソンに帰属し、許可なく使用できません。アバボットは研究室のキャラクターで、劇中の台詞は比喩にすぎません。

© 2026 アン・サンソン (Ahn Sangsun) · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Pul oqimi hisoboti laboratoriyasi — toʻgʻridan-toʻgʻri va bilvosita usul, generativ AI tekshiruvigacha

**Moliya va hisobot tadqiqoti 10-1** · Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-06

▶ Sahifani koʻrish: https://adminmrobo.github.io/cashflow-lab/index.uz.html

Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot taqdim etgan bir sahifali tahlil. Hisob moddalari koreyscha nomlari bilan qolgan holda pul oqimi hisobotini **toʻgʻridan-toʻgʻri va bilvosita usul** bilan hisoblaymiz, haqiqiy oshkora misolda "zararli kompaniya pulini" oʻqiymiz, keyin tamoyillarni **prompt** ga aylantirib, generativ AI yozgan **Python kodini** oshkora raqamlar bilan **tekshiramiz**.

> Key question: the net loss is 58.1 billion won, so why did cash rise 18.6 billion won?

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilida koʻriladi.

- Tanlash: sahifaning eng yuqoridagi menyudagi 🌐 til tanlash katakchasi yoki pastki oʻng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nima haqida

| qism | boʻlim | Mazmun | Ma'lumot |
|---|---|---|---|
| 1-qism | ① Ayniyat | Oxirgi − boshlangʻich = operatsion + investitsiya + moliyaviy | (Qisqa) SG kimyo 2014 (10-hafta misoli) |
| | ② Toʻgʻridan-toʻgʻri usul | Har bir modda boʻyicha haqiqiy pul — qoldiqlarni surib koʻring | SG kimyo |
| | ③ Bilvosita usul | Sof foyda 170 → operatsion pul 270, besh pogʻona | Seul (Qisqa) 2014 |
| | ④ Misol | Net loss 58.12 billion, operating cash −51.16 billion, financing +78.62 billion | (Qisqa) Wrtn Technologies 2025 auditorlik hisobot (DART, 2026-04-14) |
| | ⑤ Solishtirish | Sof zarardagi haqiqiy pul zarari ulushi — adolatli qiymat baholash zararining taʼsiri | OpenAI·Anthropic (xabarlar·uchinchi tomon tahlili) |
| 2-qism | ⑥ Tamoyil | Pul oqimi hisobotini tuzish tamoyillari — sakkiz band | K-IFRS 1007, Umumiy buxgalteriya standarti |
| | ⑦ Prompt | Tamoyil + tekshiruv A~E + chiqish shakli | `code/prompt_cashflow.md` |
| | ⑧ AI kodi | Generativ AI yozgan pandas kodini odamcha oʻqish | `code/wrtn_cashflow.py` |
| | ⑨ Tekshiruv | Keng tarqalgan toʻrt xatoni yoqib, tekshiruv ushlashini koʻring | Oshkora raqamlar |
| | Bahs | AI draft based only on the balance sheet (−50.75 billion) vs cross-check against published figures (−51.16 billion) | |

Oxirida **Bilimlar indeksi** (qidiruv va aloqa xaritasi) va **ontologiya va bibliografiya toʻplami** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP) bor.

## Repozitoriy tuzilishi

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubga joylash

**Veb orqali:** yangi repozitoriy yarating, *Add file → Upload files* orqali bu papkadagi barcha fayl va papkalarni torting. `index.html` va `README.md` repozitoriy yuqorisida boʻlishi kerak. Yashirin `.nojekyll` faylini ham qoʻshing.

**Buyruq satri orqali:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pages bilan ochish

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1–2 daqiqadan keyin **https://adminmrobo.github.io/cashflow-lab/** da ochiladi.
3. Litsenziya tanlangach, `tools/kg_data.py` dagi `META` ga `license` yozing va `python tools/build.py` bilan qayta yarating (toʻplamning iqtibos maʼlumotiga kiradi).

Sahifa tashqi skriptlarsiz ishlaydi. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun, brauzer xotirasi va cookie ishlatilmaydi.

## Kodni ishga tushirish

Colab yangi katakchasiga `code/wrtn_cashflow.py` ni toʻliq qoʻyib ishga tushiring. Maʼlumot kod ichida, fayl kerak emas.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Boshqa kompaniyada sinash uchun `code/prompt_cashflow.md` promptiga oʻsha kompaniyaning auditorlik hisobotidagi balans, foyda-zarar va pul oqimi hisobotini qoʻying. AI yozgan kod **avval A~E tekshiruvlaridan oʻtishi shart**.

## Sahifani qayta yaratish

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Manba va tekshirish holati

| Ma'lumot | Holat |
|---|---|
| Wrtn Technologies 5-yil auditorlik hisoboti, Daeju buxgalteriya firmasi, DART 2026-04-14 | Asl PDF dan toʻgʻridan-toʻgʻri koʻchirilgan. Umumiy buxgalteriya standarti, auditorlik xulosasi toʻgʻri. Oʻtgan yil (2024) hisoboti auditdan oʻtmagan |
| 10-hafta maʼruza materiali «Pul oqimi hisoboti va moliyaviy tahlil» | Asl matndan toʻgʻridan-toʻgʻri |
| Anthropic 2025 raqamlari | 2026-10-26 da topshirilgan S-1 ga asoslangan uchinchi tomon tahlili (sec-api.io, Cestrian). SEC asl matni tekshirilmagan |
| OpenAI 2025 raqamlari | Sizib chiqqan auditorlik moliyaviy hisobotni FT tekshirgani haqida xabar (CleanTechnica, Yahoo Finance). Kompaniyaning rasmiy hisoboti emas. Operatsion pul oqimi xabar qilinmagan |
| K-IFRS 1007, Umumiy buxgalteriya standarti, IFRS 18 | Band raqamlari yozilmagan. Joriy modda va Koreyada qoʻllanish sanasi Koreya buxgalteriya standartlari kengashida tekshiriladi |

## Ogohlantirish

- Bu sahifa taʼlim uchun, soliq, buxgalteriya yoki investitsiya maslahati emas.
- ② slayder qiymatlari, ⑨ xato simulyatsiyasi, bahsdagi AI qoralama qiymatlari va pul zaxirasi davri (7.7 oy) tushuntirish uchun hisob. ⑧ toʻgʻridan-toʻgʻri usul oshkorada yoʻq, dars uchun qayta qurilgan (debitorlik mijoz pulida deb faraz qilingan).
- Qahramonlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) nomi, sozlamasi va rasmlari muallif Ahn Sangsunga tegishli, ruxsatsiz ishlatib boʻlmaydi. AbaBot laboratoriya qahramoni, sahnadagi gaplar faqat taqqoslash.

© 2026 Ahn Sangsun · [Haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория отчёта о движении денег — от прямого и косвенного метода до проверки кода ИИ

**Лаборатория финансового анализа 10-1** · Автор: Ан Санъсун (генеральный директор M-Robo) · 2026-11-06

▶ Открыть страницу: https://adminmrobo.github.io/cashflow-lab/index.ru.html

Это одностраничный разбор, который ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Статьи называются по-корейски, и цифры считаются **прямым и косвенным методом**. Затем на реальном примере разбирается «компания с убытком и деньгами», а принципы составления превращаются в **промпт**, и код на **Python**, который написал ИИ, **проверяется** по данным отчётности.

> Key question: the net loss is 58.1 billion won, so why did cash rise 18.6 billion won?

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню откройте список языков 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается сразу.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что здесь разбирается

| Часть | Раздел | Содержание | Материалы |
|---|---|---|---|
| Часть 1 | ① Тождество | Конец − начало = операционная + инвестиционная + финансовая | SG Chemical 2014 (пример 10-й недели) |
| | ② Прямой метод | Реальные деньги по статьям — регулятор, который двигает остатки | SG Chemical |
| | ③ Косвенный метод | Чистая прибыль 170 → денежный поток 270, пять ступеней | Seoul Co. 2014 |
| | ④ Пример | Net loss 58.12 billion, operating cash −51.16 billion, financing +78.62 billion | Wrtn Technologies 2025, аудиторское заключение (DART, 2026-04-14) |
| | ⑤ Сравнение | Доля реального оттока денег от чистого убытка — эффект переоценки по справедливой стоимости | OpenAI и Anthropic (публикации и аналитика третьих сторон) |
| Часть 2 | ⑥ Принципы | Восемь принципов составления отчёта о движении денег | K-IFRS 1007, ОСБУ |
| | ⑦ Промпт | Принципы + проверки A–E + формат вывода | `code/prompt_cashflow.md` |
| | ⑧ Код ИИ | Разбор на понятном языке pandas-кода, который написал ИИ | `code/wrtn_cashflow.py` |
| | ⑨ Проверка | Включите четыре типичные ошибки и посмотрите, поймает ли их проверка | Цифры отчётности |
| | Дуэль | AI draft based only on the balance sheet (−50.75 billion) vs cross-check against published figures (−51.16 billion) | |

В конце есть **индекс знаний** (поиск и карта связей) и **пакет онтологии и библиографии** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Структура репозитория

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Загрузка на GitHub

**Через веб-интерфейс:** создайте новый репозиторий и в *Add file → Upload files* перетащите все файлы и папки этой директории. `index.html` и `README.md` должны лежать в корне. Также загрузите скрытый файл `.nojekyll`.

**Через командную строку:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Открыть через GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Через 1–2 минуты страница откроется по адресу **https://adminmrobo.github.io/cashflow-lab/**.
3. Когда выберете лицензию, заполните `license` в `META` в `tools/kg_data.py` и пересоберите командой `python tools/build.py` (она попадёт в цитирование в пакете).

Страница работает без внешних скриптов. Единственный внешний запрос — шрифт (IBM Plex Sans KR); браузерное хранилище и cookie не используются.

## Запуск кода

Вставьте весь `code/wrtn_cashflow.py` в новую ячейку Colab и запустите. Данные уже внутри кода, файлы не нужны.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Чтобы попробовать другую компанию, вставьте в промпт из `code/prompt_cashflow.md` баланс, отчёт о прибылях и убытках и отчёт о движении денег из аудиторского заключения этой компании. Код, созданный ИИ, **используйте только после прохождения проверок A–E**.

## Пересборка страницы

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Источники и статус проверки

| Материалы | Статус |
|---|---|
| Wrtn Technologies, отчётность пятого года, аудит Daejoo, DART 2026-04-14 | Перенесено непосредственно из PDF. Общие стандарты бухгалтерского учёта, аудиторское мнение — безусловно положительное. Данные 2024 года не аудированы |
| Материалы 10-й недели «Отчёт о движении денег и финансовый анализ» | Перенесено непосредственно из первоисточника |
| Цифры Anthropic за 2025 | Аналитика третьей стороны (sec-api.io, Cestrian) со ссылкой на S-1, поданный 2026-10-26. Первоисточник SEC не проверен |
| Цифры OpenAI за 2025 | Сообщение о проверке FT утёкшей аудированной отчётности (CleanTechnica, Yahoo Finance). Не официальная публикация компании. Операционный денежный поток не опубликован |
| K-IFRS 1007, ОСБУ, IFRS 18 | Номера пунктов не указаны. Действующие редакции и даты применения уточнять у национального регулятора |

## Уведомление

- Эта страница предназначена для обучения и не является налоговой, бухгалтерской или инвестиционной консультацией.
- Значения ползунка ②, моделирование ошибки ⑨, начальные значения черновика в дуэли и запас денежного прочности (7,7 месяца) — учебные расчёты. Прямой метод ⑧ — учебная реконструкция, которой нет в отчётности (предполагается, что дебиторка входит в деньги от клиентов).
- Имена, сеттинг и изображения персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот) принадлежат автору Ан Санъсуну; без разрешения их использовать нельзя. АбаБот — персонаж лаборатории, реплики в сценах — метафоры.

© 2026 Ан Санъсун (Ahn Sangsun) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng nghiên cứu báo cáo lưu chuyển tiền tệ — từ phương pháp trực tiếp, gián tiếp đến kiểm tra mã AI sinh ra

**Phòng nghiên cứu Kế toán·Phân tích tài chính 10-1** · Bài viết · Ahn Sangsun (Giám đốc M-Robo) · 06/11/2026

▶ Xem trang: https://adminmrobo.github.io/cashflow-lab/index.vi.html

Bài giải thích một trang do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Tính báo cáo lưu chuyển tiền tệ theo **phương pháp trực tiếp và gián tiếp**, đọc "công ty lỗ mà tiền vẫn tăng" qua ví dụ thực tế, và chuyển nguyên tắc lập báo cáo thành **prompt** để **kiểm tra** mã **Python** AI sinh ra bằng số liệu công bố.

> Câu hỏi cốt lõi: lỗ 58.1 tỷ won, vậy vì sao tiền mặt lại tăng 18.6 tỷ won?

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản dịch đó. Khi mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung

| Phần | Mục | Nội dung | Tài liệu |
|---|---|---|---|
| Phần 1 | ① Đẳng thức | Cuối kỳ − Đầu kỳ = Kinh doanh + Đầu tư + Tài chính | SG Chemical 2014 (ví dụ tuần 10) |
| | ② Phương pháp trực tiếp | Tiền thực tế theo từng khoản — thanh điều chỉnh số dư | SG Chemical |
| | ③ Phương pháp gián tiếp | Lợi nhuận sau thuế 170 → tiền thuần HĐKD 270, năm bước | Seoul Co., Ltd. 2014 |
| | ④ Ví dụ | Net loss 58.12 billion, operating cash −51.16 billion, financing +78.62 billion | RuttenTech Technologies Co., Ltd. báo cáo kiểm toán 2025 (DART, 14/04/2026) |
| | ⑤ So sánh | Tỷ lệ tiền thực sự mất trong lỗ ròng — tác động của lỗ đánh giá giá trị hợp lý | OpenAI·Anthropic (báo chí·phân tích bên thứ ba) |
| Phần 2 | ⑥ Nguyên tắc | Tám nguyên tắc lập báo cáo lưu chuyển tiền tệ | K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp |
| | ⑦ Prompt | Nguyên tắc + kiểm tra A~E + định dạng đầu ra | `code/prompt_cashflow.md` |
| | ⑧ Mã AI | Đọc mã pandas do AI sinh ra bằng ngôn ngữ thường | `code/wrtn_cashflow.py` |
| | ⑨ Kiểm tra | Bật bốn lỗi thường gặp để xem kiểm tra có phát hiện không | Số liệu công bố |
| | Đối đầu | Bản nháp của AI chỉ nhìn bảng cân đối kế toán (−507.5 trăm triệu won) so với kiểm tra đối chiếu số công bố (−511.6 trăm triệu won) | |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·bản đồ quan hệ) và **Gói bản thể học·thư mục** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP).

## Cấu trúc kho lưu trữ

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Đưa lên GitHub

**Tải lên qua web:** tạo kho mới và dùng *Add file → Upload files* để kéo thả toàn bộ tệp và thư mục trong thư mục này. `index.html` và `README.md` phải nằm ở đầu kho. Cũng tải lên tệp ẩn `.nojekyll`.

**Tải lên bằng dòng lệnh:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Mở bằng GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Sau 1–2 phút có thể mở tại **https://adminmrobo.github.io/cashflow-lab/**.
3. Khi quyết định giấy phép, điền `license` vào `META` trong `tools/kg_data.py` rồi chạy lại `python tools/build.py` (thông tin này sẽ vào phần trích dẫn của gói tài liệu).

Trang chạy không cần script bên ngoài. Chỉ có một yêu cầu bên ngoài là phông chữ (IBM Plex Sans KR), không dùng bộ nhớ trình duyệt hay cookie.

## Chạy mã

Dán toàn bộ `code/wrtn_cashflow.py` vào ô mới trong Colab rồi chạy. Dữ liệu đã nằm trong mã nên không cần tệp nào khác.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Muốn thử với công ty khác, dán báo cáo tình hình tài chính, kết quả kinh doanh và lưu chuyển tiền tệ từ báo cáo kiểm toán của công ty đó vào prompt trong `code/prompt_cashflow.md`. Mã AI tạo ra **phải vượt qua kiểm tra A~E** rồi mới dùng.

## Tạo lại trang

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Nguồn và trạng thái kiểm tra

| Tài liệu | Trạng thái |
|---|---|
| Báo cáo kiểm toán năm thứ 5 của RuttenTech Technologies Co., Ltd., Daejoo Accounting Corp., DART 14/04/2026 | Chép trực tiếp từ bản PDF gốc. Chuẩn mực kế toán doanh nghiệp, ý kiến kiểm toán chấp nhận. Báo cáo tài chính kỳ trước (2024) chưa được kiểm toán |
| Giáo trình tuần 10 "Báo cáo lưu chuyển tiền tệ và phân tích tài chính" | Chép từ bản gốc |
| Số liệu Anthropic 2025 | Phân tích bên thứ ba trích S-1 được báo cáo nộp ngày 26/10/2026 (sec-api.io, Cestrian). Chưa xác nhận bản gốc SEC |
| Số liệu OpenAI 2025 | Báo chí (CleanTechnica, Yahoo Finance) đưa tin FT đã xác minh báo cáo tài chính kiểm toán bị rò rỉ. Không phải công bố chính thức. Chưa có dòng tiền từ hoạt động kinh doanh |
| K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp, IFRS 18 | Không ghi số đoạn. Kiểm tra quy định hiện hành và thời điểm áp dụng tại Hàn Quốc với Ủy ban chuẩn mực kế toán |

## Thông báo

- Trang này chỉ phục vụ giáo dục, không phải tư vấn thuế, kế toán hay đầu tư.
- Giá trị thanh trượt ②, mô phỏng lỗi ⑨, giá trị bản nháp trong trận đối đầu và thời gian sống của tiền (7,7 tháng) chỉ là phép tính minh họa. Phương pháp trực tiếp ⑧ là tái cấu trúc phục vụ bài giảng, không có trong báo cáo công bố (giả định khoản phải thu khác được tính vào tiền thu từ khách hàng).
- Tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot) thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa được phép. AbaBot là nhân vật của phòng nghiên cứu, lời thoại trong truyện chỉ là ví von.

© 2026 Ahn Sangsun · [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 现金流量表实验室——从直接法、间接法到生成式 AI 检验

**会计·财务分析实验室 10-1** · 撰稿 · 安相善（M-Robo 公司 CEO） · 2026-11-06

▶ 打开页面：https://adminmrobo.github.io/cashflow-lab/index.zh.html

由博士、助手 Haru、果蝇研究员、算盘宝共同进行的单页讲解。以韩文会计科目名称为基础，用**直接法与间接法**两种路径计算现金流量表，用真实披露案例解读“亏损公司的现金”，再将编制原则转为**提示词**，用披露数据对生成式 AI 编写的 **Python 代码**进行**检验**。

> 核心问题：损失581亿韩元，现金为何增加了186亿韩元？

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会自动切换到对应语言版本。若直接通过译文地址访问，则保持该版本。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 本文内容

| 部分 | 栏目 | 内容 | 资料 |
|---|---|---|---|
| 第一部分 | ① 恒等式 | 期末 − 期初 = 经营 + 投资 + 筹资 | SG化学 (株) 2014（第 10 周示例） |
| | ② 直接法 | 按项目统计实际现金——调节余额的旋钮 | SG化学 |
| | ③ 间接法 | 净利润 170 → 经营现金 270，五个步骤 | 首尔 (株) 2014 |
| | ④ 案例 | 净亏损581.2亿，经营现金−511.6亿，筹资+786.2亿 | Wrtn Technologies (株) 2025 审计报告（DART，2026-04-14） |
| | ⑤ 比较 | 净损失中现金损失的比例——公允价值评估损失的影响 | OpenAI·Anthropic（报道·第三方分析） |
| 第二部分 | ⑥ 原则 | 现金流量表编制的八项原则 | K-IFRS 第 1007 号，企业会计准则 |
| | ⑦ 提示词 | 原则 + 检验 A~E + 输出格式 | `code/prompt_cashflow.md` |
| | ⑧ AI 代码 | 用通俗语言解读生成式 AI 编写的 pandas 代码 | `code/wrtn_cashflow.py` |
| | ⑨ 检验 | 开启四种常见错误，观察检验能否捕捉 | 披露数据 |
| | 对决 | 仅依据资产负债表的AI初稿（−507.5亿） vs 与公告对照的核验（−511.6亿） | |

最后是**知识索引**（搜索·关系图）和**本体·文献包**（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS，ZIP）。

## 仓库结构

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## 上传至 GitHub

**通过网页上传：** 新建仓库后，点击 *Add file → Upload files*，将本文件夹中的所有文件和文件夹拖入。`index.html` 与 `README.md` 必须位于仓库根目录。同时上传隐藏文件 `.nojekyll`。

**通过命令行上传：**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## 通过 GitHub Pages 打开

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1~2 分钟后即可在 **https://adminmrobo.github.io/cashflow-lab/** 访问。
3. 确定许可协议后，在 `tools/kg_data.py` 的 `META` 中填写 `license`，再运行 `python tools/build.py` 重新生成（会写入文献包的引用信息）。

页面无需外部脚本即可运行。唯一的外部请求是字体（IBM Plex Sans KR），不使用浏览器存储或 Cookie。

## 运行代码

在 Colab 新单元格中粘贴 `code/wrtn_cashflow.py` 全文并运行。数据已内置于代码中，无需额外文件。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

若要用其他公司尝试，请将该公司审计报告中的资产负债表、利润表和现金流量表粘贴到 `code/prompt_cashflow.md` 的提示词中。AI 生成的代码**必须先通过检验 A~E** 才能使用。

## 重新生成页面

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 来源与核实状态

| 资料 | 状态 |
|---|---|
| Wrtn Technologies (株) 第 5 期审计报告，大洲会计师事务所，DART 2026-04-14 | 直接取自原始 PDF。企业会计准则，审计意见为标准无保留意见。前期（2024）财务报表未经审计 |
| 第 10 周讲义《现金流量表与财务分析》 | 直接取自原文 |
| Anthropic 2025 年数据 | 据 2026-10-26 提交的 S-1 报道的第三方分析（sec-api.io，Cestrian）。SEC 原文未核实 |
| OpenAI 2025 年数据 | 据 FT 核实泄露审计财务报表的报道（CleanTechnica、Yahoo Finance）。非公司官方披露。未报道经营现金流 |
| K-IFRS 第 1007 号、企业会计准则、IFRS 18 | 不使用段落编号。现行条文及在韩国的适用时点请向韩国会计准则委员会确认 |

## 提示

- 本页面仅供教学，不构成税务、会计或投资建议。
- ② 滑块数值、⑨ 错误模拟、对决中的初稿数值、现金跑道（7.7 个月）均为说明性计算。⑧ 直接法为披露数据中没有的教学性重构（假设将应收款项计入客户现金）。
- 角色（博士、助手 Haru、果蝇研究员、算盘宝）的名称、设定和插画均归版权所有人安相善所有，未经许可不得使用。算盘宝为实验室角色，剧中台词仅为比喻。

© 2026 安相善 (Ahn Sangsun) · [自我介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Cash Flow Statement Lab — from direct and indirect methods to a generative AI check

**Accounting and financial analysis lab 10-1** · Article · Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-06

▶ View the page: https://adminmrobo.github.io/cashflow-lab/index.en.html

A single-page explainer hosted by Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot. It keeps account names in Korean while building the cash flow statement by the **direct method and the indirect method**, reads a real disclosure of a "loss-making company's cash," then turns the preparation principles into a **prompt**, and **checks** the **Python code** written by generative AI against the disclosed figures.

> Key question: the net loss is 58.1 billion won, so why did cash rise 18.6 billion won?

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if your browser language is supported, you are moved to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (and so on) at the end of the address to open that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## What it covers

| Parts | Sections | Content | Material |
|---|---|---|---|
| Part 1 | ① Identity | Ending − beginning = operating + investing + financing | SG Chemical (Inc.) 2014 (Week 10 example) |
| | ② Direct method | Actual cash by item — a control you adjust by moving the balances | SG Chemical |
| | ③ Indirect method | Net income 170 → operating cash 270, five steps | Seoul Inc. 2014 |
| | ④ Case study | Net loss 58.12 billion, operating cash −51.16 billion, financing +78.62 billion | Wrtn Technologies Inc. 2025 audit report (DART, 2026-04-14) |
| | ⑤ Comparison | Share of the net loss that is actual cash loss — the effect of fair value losses | OpenAI and Anthropic (reports and third-party analysis) |
| Part 2 | ⑥ Principles | Eight principles for preparing the cash flow statement | K-IFRS 1007, Korean GAAP |
| | ⑦ Prompt | Principles + checks A–E + output format | `code/prompt_cashflow.md` |
| | ⑧ AI code | Reading the pandas code written by generative AI in plain language | `code/wrtn_cashflow.py` |
| | ⑨ Checks | Turn on four common mistakes and see whether the checks catch them | Disclosed figures |
| | Showdown | AI draft based only on the balance sheet (−50.75 billion) vs cross-check against published figures (−51.16 billion) | |

At the end: a **knowledge index** (search and relation map) and an **ontology & bibliography package** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Repository layout

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Upload to GitHub

**Uploading in the browser:** create a new repository and drag all files and folders in this folder into *Add file → Upload files*. `index.html` and `README.md` must be at the top level. Also upload the hidden file `.nojekyll`.

**From the command line:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Open with GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. After 1–2 minutes it opens at **https://adminmrobo.github.io/cashflow-lab/**.
3. Once you decide on a license, fill in `license` in `META` in `tools/kg_data.py` and rebuild with `python tools/build.py` (it goes into the package citation).

The page runs without external scripts. The only external request is the font (IBM Plex Sans KR), and it does not use browser storage or cookies.

## Run the code

Paste all of `code/wrtn_cashflow.py` into a new Colab cell and run it. The data is inside the code, so no file is needed.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

To try another company, paste the balance sheet, income statement and cash flow statement from that company's audit report into the prompt in `code/prompt_cashflow.md`. Use AI-generated code **only after it passes checks A–E**.

## Rebuild the page

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Sources and verification status

| Material | Status |
|---|---|
| Wrtn Technologies Inc. 5th-year audit report, Daejoo Accounting, DART 2026-04-14 | Transcribed directly from the original PDF. Korean GAAP, unqualified audit opinion. The prior-year (2024) statements were not audited |
| Week 10 lecture notes "Cash flow statement and financial analysis" | Transcribed from the original |
| Anthropic 2025 figures | Third-party analysis (sec-api.io, Cestrian) citing an S-1 reported as filed 2026-10-26. SEC original not checked |
| OpenAI 2025 figures | Reported by FT as verifying leaked audited financials (CleanTechnica, Yahoo Finance). Not an official company filing. Operating cash flow not reported |
| K-IFRS 1007, Korean GAAP, IFRS 18 | Paragraph numbers not used. Check current text and Korean applicability dates with the Korea Accounting Standards Board |

## Notice

- This page is for education and is not tax, accounting or investment advice.
- The slider values in ②, the mistake simulation in ⑨, the draft values in the showdown, and the cash runway (7.7 months) are explanatory calculations. The direct method in ⑧ is a lecture reconstruction not in the disclosure (it assumes other receivables are part of customer cash).
- The names, settings and artwork of the characters (Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot) belong to the rights holder Ahn Sangsun and may not be used without permission. AbaBot is a lab character and its in-story lines are metaphors only.

© 2026 Ahn Sangsun · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 现金流量表实验室——从直接法、间接法到生成式 AI 检验

**会计·财务分析实验室 10-1** · 撰稿 · 安相善（M-Robo 公司 CEO） · 2026-11-06

▶ 打开页面：https://adminmrobo.github.io/cashflow-lab/index.zh.html

由博士、助手 Haru、果蝇研究员、算盘宝共同进行的单页讲解。以韩文会计科目名称为基础，用**直接法与间接法**两种路径计算现金流量表，用真实披露案例解读“亏损公司的现金”，再将编制原则转为**提示词**，用披露数据对生成式 AI 编写的 **Python 代码**进行**检验**。

> 核心问题：损失581亿韩元，现金为何增加了186亿韩元？

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会自动切换到对应语言版本。若直接通过译文地址访问，则保持该版本。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 本文内容

| 部分 | 栏目 | 内容 | 资料 |
|---|---|---|---|
| 第一部分 | ① 恒等式 | 期末 − 期初 = 经营 + 投资 + 筹资 | SG化学 (株) 2014（第 10 周示例） |
| | ② 直接法 | 按项目统计实际现金——调节余额的旋钮 | SG化学 |
| | ③ 间接法 | 净利润 170 → 经营现金 270，五个步骤 | 首尔 (株) 2014 |
| | ④ 案例 | 净亏损581.2亿，经营现金−511.6亿，筹资+786.2亿 | Wrtn Technologies (株) 2025 审计报告（DART，2026-04-14） |
| | ⑤ 比较 | 净损失中现金损失的比例——公允价值评估损失的影响 | OpenAI·Anthropic（报道·第三方分析） |
| 第二部分 | ⑥ 原则 | 现金流量表编制的八项原则 | K-IFRS 第 1007 号，企业会计准则 |
| | ⑦ 提示词 | 原则 + 检验 A~E + 输出格式 | `code/prompt_cashflow.md` |
| | ⑧ AI 代码 | 用通俗语言解读生成式 AI 编写的 pandas 代码 | `code/wrtn_cashflow.py` |
| | ⑨ 检验 | 开启四种常见错误，观察检验能否捕捉 | 披露数据 |
| | 对决 | 仅依据资产负债表的AI初稿（−507.5亿） vs 与公告对照的核验（−511.6亿） | |

最后是**知识索引**（搜索·关系图）和**本体·文献包**（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS，ZIP）。

## 仓库结构

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## 上传至 GitHub

**通过网页上传：** 新建仓库后，点击 *Add file → Upload files*，将本文件夹中的所有文件和文件夹拖入。`index.html` 与 `README.md` 必须位于仓库根目录。同时上传隐藏文件 `.nojekyll`。

**通过命令行上传：**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## 通过 GitHub Pages 打开

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1~2 分钟后即可在 **https://adminmrobo.github.io/cashflow-lab/** 访问。
3. 确定许可协议后，在 `tools/kg_data.py` 的 `META` 中填写 `license`，再运行 `python tools/build.py` 重新生成（会写入文献包的引用信息）。

页面无需外部脚本即可运行。唯一的外部请求是字体（IBM Plex Sans KR），不使用浏览器存储或 Cookie。

## 运行代码

在 Colab 新单元格中粘贴 `code/wrtn_cashflow.py` 全文并运行。数据已内置于代码中，无需额外文件。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

若要用其他公司尝试，请将该公司审计报告中的资产负债表、利润表和现金流量表粘贴到 `code/prompt_cashflow.md` 的提示词中。AI 生成的代码**必须先通过检验 A~E** 才能使用。

## 重新生成页面

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 来源与核实状态

| 资料 | 状态 |
|---|---|
| Wrtn Technologies (株) 第 5 期审计报告，大洲会计师事务所，DART 2026-04-14 | 直接取自原始 PDF。企业会计准则，审计意见为标准无保留意见。前期（2024）财务报表未经审计 |
| 第 10 周讲义《现金流量表与财务分析》 | 直接取自原文 |
| Anthropic 2025 年数据 | 据 2026-10-26 提交的 S-1 报道的第三方分析（sec-api.io，Cestrian）。SEC 原文未核实 |
| OpenAI 2025 年数据 | 据 FT 核实泄露审计财务报表的报道（CleanTechnica、Yahoo Finance）。非公司官方披露。未报道经营现金流 |
| K-IFRS 第 1007 号、企业会计准则、IFRS 18 | 不使用段落编号。现行条文及在韩国的适用时点请向韩国会计准则委员会确认 |

## 提示

- 本页面仅供教学，不构成税务、会计或投资建议。
- ② 滑块数值、⑨ 错误模拟、对决中的初稿数值、现金跑道（7.7 个月）均为说明性计算。⑧ 直接法为披露数据中没有的教学性重构（假设将应收款项计入客户现金）。
- 角色（博士、助手 Haru、果蝇研究员、算盘宝）的名称、设定和插画均归版权所有人安相善所有，未经许可不得使用。算盘宝为实验室角色，剧中台词仅为比喻。

© 2026 安相善 (Ahn Sangsun) · [自我介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# キャッシュフロー計算書の研究室 — 直接法・間接法から生成AIの検算まで

**会計・財務分析の研究室 10-1** · 執筆 · アン・サンソン（(株)M-Robo 代表） · 2026-11-06

▶ ページを見る: https://adminmrobo.github.io/cashflow-lab/index.ja.html

博士・助手のハル・ショウジョウバエ研究員・アバボットが進める一ページの解説です。勘定科目を韓国語のまま使い、キャッシュフロー計算書を**直接法と間接法**の二つの道で計算し、実際の開示事例で「損失の会社の現金」を読み、作成の原則を**プロンプト**にして、生成AIが書いた**Pythonコード**を開示の数字で**検算**します。

> Core question: the loss is 58.1 billion won, so why did cash rise by 18.6 billion won?

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方: 画面上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語ならその言語版へ移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開く。
- 言語版のファイルは `名前.言語コード.html` の形。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 何を扱うか

| 部 | 段 | 内容 | 資料 |
|---|---|---|---|
| 第1部 | ① 等式 | 期末 − 期首 = 営業 + 投資 + 財務 | (株)SG化学 2014（第10週の例題） |
| | ② 直接法 | 項目別の実際の現金 — 残高を動かして見る調整器 | SG化学 |
| | ③ 間接法 | 当期純利益170 → 営業現金270、五段階 | ソウル(株) 2014 |
| | ④ 事例 | Net loss 58.12 billion won, operating cash −51.16 billion won, financing +78.62 billion won | (株)ウィットンテクノロジーズ 2025 監査報告書（DART、2026-04-14） |
| | ⑤ 比較 | 純損失のうち現金の損失の割合 — 公正価値評価損の効果 | オープンAI・Anthropic（報道・第三者分析） |
| 第2部 | ⑥ 原則 | キャッシュフロー計算書の作成原則八つ | K-IFRS第1007号、一般企業会計基準 |
| | ⑦ プロンプト | 原則 + 検算A〜E + 出力形式 | `code/prompt_cashflow.md` |
| | ⑧ AIのコード | 生成AIが書いたpandasのコードを人の言葉で読む | `code/wrtn_cashflow.py` |
| | ⑨ 検算 | よくある誤り四つをオンにして、検算が捕まえるか見る | 開示の数字 |
| | 対決 | AI draft from balance sheet alone (−50.75 billion won) vs reported-figure cross-check (−51.16 billion won) | |

最後に**知識索引**（検索・関係マップ）と**オントロジー・書誌パッケージ**（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS、ZIP）があります。

## リポジトリの構成

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubにアップロードする

**Webからアップロードする場合:** 新しいリポジトリを作り、*Add file → Upload files*でこのフォルダ内のすべてのファイル・フォルダをドラッグ＆ドロップします。`index.html`と`README.md`がリポジトリの一番上にある必要があります。隠しファイル`.nojekyll`も一緒にアップロードします。

**コマンドラインでアップロードする場合:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pagesで開く

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1〜2分後に **https://adminmrobo.github.io/cashflow-lab/** で開けます。
3. ライセンスを決めたら、`tools/kg_data.py`の`META`に`license`を記入し、`python tools/build.py`で再生成します（パッケージの引用情報に入ります）。

ページは外部スクリプトなしで動作します。外部リクエストはフォント（IBM Plex Sans KR）一つだけで、ブラウザのストレージやCookieは使いません。

## コードの実行

Colabの新しいセルに`code/wrtn_cashflow.py`の全文を貼り付けて実行します。資料はコードに含まれているのでファイルは不要です。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

別の会社で試すには、`code/prompt_cashflow.md`のプロンプトに、その会社の監査報告書の財政状態計算書・損益計算書・キャッシュフロー計算書を貼り付けてください。AIが作ったコードは**必ず検算A〜Eを通してから**使います。

## ページを再生成する

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 出典と確認状況

| 資料 | 状態 |
|---|---|
| (株)ウィットンテクノロジーズ 第5期監査報告書、大朱会計法人、DART 2026-04-14 | 原文PDFから直接転記。一般企業会計基準、監査意見は適正。前期（2024）の財務諸表は監査を受けていない |
| 第10週の講義資料「キャッシュフロー計算書と財務分析」 | 原文から直接転記 |
| Anthropic 2025の数字 | 2026-10-26の提出として報道されたS-1を引用した第三者分析（sec-api.io、Cestrian）。SEC原文は未確認 |
| OpenAI 2025の数字 | 流出した監査財務諸表をFTが検証したという報道（CleanTechnica、Yahoo Finance）。会社の公式開示ではない。営業現金フローは報道されていない |
| K-IFRS第1007号、一般企業会計基準、IFRS 18 | 段落番号は書かない。現行条文と国内適用時点は韓国会計基準院で確認 |

## お知らせ

- このページは教育用であり、税務・会計・投資の助言ではありません。
- ②のスライダーの値、⑨の誤りシミュレーション、対決の初稿の値、キャッシュ・ランウェイ（7.7か月）は説明用の計算です。⑧の直接法は開示にない講義用の再構成です（未収金を顧客からの現金に入れる仮定）。
- キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット）の名前・設定・絵は著作権者アン・サンソンに帰属し、許可なく使用できません。アバボットは研究室のキャラクターで、劇中の台詞は比喩にすぎません。

© 2026 アン・サンソン (Ahn Sangsun) · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Pul oqimi hisoboti laboratoriyasi — toʻgʻridan-toʻgʻri va bilvosita usul, generativ AI tekshiruvigacha

**Moliya va hisobot tadqiqoti 10-1** · Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-06

▶ Sahifani koʻrish: https://adminmrobo.github.io/cashflow-lab/index.uz.html

Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot taqdim etgan bir sahifali tahlil. Hisob moddalari koreyscha nomlari bilan qolgan holda pul oqimi hisobotini **toʻgʻridan-toʻgʻri va bilvosita usul** bilan hisoblaymiz, haqiqiy oshkora misolda "zararli kompaniya pulini" oʻqiymiz, keyin tamoyillarni **prompt** ga aylantirib, generativ AI yozgan **Python kodini** oshkora raqamlar bilan **tekshiramiz**.

> 核心问题：损失581亿韩元，现金为何增加了186亿韩元？

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilida koʻriladi.

- Tanlash: sahifaning eng yuqoridagi menyudagi 🌐 til tanlash katakchasi yoki pastki oʻng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nima haqida

| qism | boʻlim | Mazmun | Ma'lumot |
|---|---|---|---|
| 1-qism | ① Ayniyat | Oxirgi − boshlangʻich = operatsion + investitsiya + moliyaviy | (Qisqa) SG kimyo 2014 (10-hafta misoli) |
| | ② Toʻgʻridan-toʻgʻri usul | Har bir modda boʻyicha haqiqiy pul — qoldiqlarni surib koʻring | SG kimyo |
| | ③ Bilvosita usul | Sof foyda 170 → operatsion pul 270, besh pogʻona | Seul (Qisqa) 2014 |
| | ④ Misol | 净亏损581.2亿，经营现金−511.6亿，筹资+786.2亿 | (Qisqa) Wrtn Technologies 2025 auditorlik hisobot (DART, 2026-04-14) |
| | ⑤ Solishtirish | Sof zarardagi haqiqiy pul zarari ulushi — adolatli qiymat baholash zararining taʼsiri | OpenAI·Anthropic (xabarlar·uchinchi tomon tahlili) |
| 2-qism | ⑥ Tamoyil | Pul oqimi hisobotini tuzish tamoyillari — sakkiz band | K-IFRS 1007, Umumiy buxgalteriya standarti |
| | ⑦ Prompt | Tamoyil + tekshiruv A~E + chiqish shakli | `code/prompt_cashflow.md` |
| | ⑧ AI kodi | Generativ AI yozgan pandas kodini odamcha oʻqish | `code/wrtn_cashflow.py` |
| | ⑨ Tekshiruv | Keng tarqalgan toʻrt xatoni yoqib, tekshiruv ushlashini koʻring | Oshkora raqamlar |
| | Bahs | 仅依据资产负债表的AI初稿（−507.5亿） vs 与公告对照的核验（−511.6亿） | |

Oxirida **Bilimlar indeksi** (qidiruv va aloqa xaritasi) va **ontologiya va bibliografiya toʻplami** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP) bor.

## Repozitoriy tuzilishi

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubga joylash

**Veb orqali:** yangi repozitoriy yarating, *Add file → Upload files* orqali bu papkadagi barcha fayl va papkalarni torting. `index.html` va `README.md` repozitoriy yuqorisida boʻlishi kerak. Yashirin `.nojekyll` faylini ham qoʻshing.

**Buyruq satri orqali:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pages bilan ochish

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1–2 daqiqadan keyin **https://adminmrobo.github.io/cashflow-lab/** da ochiladi.
3. Litsenziya tanlangach, `tools/kg_data.py` dagi `META` ga `license` yozing va `python tools/build.py` bilan qayta yarating (toʻplamning iqtibos maʼlumotiga kiradi).

Sahifa tashqi skriptlarsiz ishlaydi. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun, brauzer xotirasi va cookie ishlatilmaydi.

## Kodni ishga tushirish

Colab yangi katakchasiga `code/wrtn_cashflow.py` ni toʻliq qoʻyib ishga tushiring. Maʼlumot kod ichida, fayl kerak emas.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Boshqa kompaniyada sinash uchun `code/prompt_cashflow.md` promptiga oʻsha kompaniyaning auditorlik hisobotidagi balans, foyda-zarar va pul oqimi hisobotini qoʻying. AI yozgan kod **avval A~E tekshiruvlaridan oʻtishi shart**.

## Sahifani qayta yaratish

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Manba va tekshirish holati

| Ma'lumot | Holat |
|---|---|
| Wrtn Technologies 5-yil auditorlik hisoboti, Daeju buxgalteriya firmasi, DART 2026-04-14 | Asl PDF dan toʻgʻridan-toʻgʻri koʻchirilgan. Umumiy buxgalteriya standarti, auditorlik xulosasi toʻgʻri. Oʻtgan yil (2024) hisoboti auditdan oʻtmagan |
| 10-hafta maʼruza materiali «Pul oqimi hisoboti va moliyaviy tahlil» | Asl matndan toʻgʻridan-toʻgʻri |
| Anthropic 2025 raqamlari | 2026-10-26 da topshirilgan S-1 ga asoslangan uchinchi tomon tahlili (sec-api.io, Cestrian). SEC asl matni tekshirilmagan |
| OpenAI 2025 raqamlari | Sizib chiqqan auditorlik moliyaviy hisobotni FT tekshirgani haqida xabar (CleanTechnica, Yahoo Finance). Kompaniyaning rasmiy hisoboti emas. Operatsion pul oqimi xabar qilinmagan |
| K-IFRS 1007, Umumiy buxgalteriya standarti, IFRS 18 | Band raqamlari yozilmagan. Joriy modda va Koreyada qoʻllanish sanasi Koreya buxgalteriya standartlari kengashida tekshiriladi |

## Ogohlantirish

- Bu sahifa taʼlim uchun, soliq, buxgalteriya yoki investitsiya maslahati emas.
- ② slayder qiymatlari, ⑨ xato simulyatsiyasi, bahsdagi AI qoralama qiymatlari va pul zaxirasi davri (7.7 oy) tushuntirish uchun hisob. ⑧ toʻgʻridan-toʻgʻri usul oshkorada yoʻq, dars uchun qayta qurilgan (debitorlik mijoz pulida deb faraz qilingan).
- Qahramonlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) nomi, sozlamasi va rasmlari muallif Ahn Sangsunga tegishli, ruxsatsiz ishlatib boʻlmaydi. AbaBot laboratoriya qahramoni, sahnadagi gaplar faqat taqqoslash.

© 2026 Ahn Sangsun · [Haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория отчёта о движении денег — от прямого и косвенного метода до проверки кода ИИ

**Лаборатория финансового анализа 10-1** · Автор: Ан Санъсун (генеральный директор M-Robo) · 2026-11-06

▶ Открыть страницу: https://adminmrobo.github.io/cashflow-lab/index.ru.html

Это одностраничный разбор, который ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Статьи называются по-корейски, и цифры считаются **прямым и косвенным методом**. Затем на реальном примере разбирается «компания с убытком и деньгами», а принципы составления превращаются в **промпт**, и код на **Python**, который написал ИИ, **проверяется** по данным отчётности.

> 核心问题：损失581亿韩元，现金为何增加了186亿韩元？

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню откройте список языков 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается сразу.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что здесь разбирается

| Часть | Раздел | Содержание | Материалы |
|---|---|---|---|
| Часть 1 | ① Тождество | Конец − начало = операционная + инвестиционная + финансовая | SG Chemical 2014 (пример 10-й недели) |
| | ② Прямой метод | Реальные деньги по статьям — регулятор, который двигает остатки | SG Chemical |
| | ③ Косвенный метод | Чистая прибыль 170 → денежный поток 270, пять ступеней | Seoul Co. 2014 |
| | ④ Пример | 净亏损581.2亿，经营现金−511.6亿，筹资+786.2亿 | Wrtn Technologies 2025, аудиторское заключение (DART, 2026-04-14) |
| | ⑤ Сравнение | Доля реального оттока денег от чистого убытка — эффект переоценки по справедливой стоимости | OpenAI и Anthropic (публикации и аналитика третьих сторон) |
| Часть 2 | ⑥ Принципы | Восемь принципов составления отчёта о движении денег | K-IFRS 1007, ОСБУ |
| | ⑦ Промпт | Принципы + проверки A–E + формат вывода | `code/prompt_cashflow.md` |
| | ⑧ Код ИИ | Разбор на понятном языке pandas-кода, который написал ИИ | `code/wrtn_cashflow.py` |
| | ⑨ Проверка | Включите четыре типичные ошибки и посмотрите, поймает ли их проверка | Цифры отчётности |
| | Дуэль | 仅依据资产负债表的AI初稿（−507.5亿） vs 与公告对照的核验（−511.6亿） | |

В конце есть **индекс знаний** (поиск и карта связей) и **пакет онтологии и библиографии** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Структура репозитория

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Загрузка на GitHub

**Через веб-интерфейс:** создайте новый репозиторий и в *Add file → Upload files* перетащите все файлы и папки этой директории. `index.html` и `README.md` должны лежать в корне. Также загрузите скрытый файл `.nojekyll`.

**Через командную строку:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Открыть через GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Через 1–2 минуты страница откроется по адресу **https://adminmrobo.github.io/cashflow-lab/**.
3. Когда выберете лицензию, заполните `license` в `META` в `tools/kg_data.py` и пересоберите командой `python tools/build.py` (она попадёт в цитирование в пакете).

Страница работает без внешних скриптов. Единственный внешний запрос — шрифт (IBM Plex Sans KR); браузерное хранилище и cookie не используются.

## Запуск кода

Вставьте весь `code/wrtn_cashflow.py` в новую ячейку Colab и запустите. Данные уже внутри кода, файлы не нужны.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Чтобы попробовать другую компанию, вставьте в промпт из `code/prompt_cashflow.md` баланс, отчёт о прибылях и убытках и отчёт о движении денег из аудиторского заключения этой компании. Код, созданный ИИ, **используйте только после прохождения проверок A–E**.

## Пересборка страницы

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Источники и статус проверки

| Материалы | Статус |
|---|---|
| Wrtn Technologies, отчётность пятого года, аудит Daejoo, DART 2026-04-14 | Перенесено непосредственно из PDF. Общие стандарты бухгалтерского учёта, аудиторское мнение — безусловно положительное. Данные 2024 года не аудированы |
| Материалы 10-й недели «Отчёт о движении денег и финансовый анализ» | Перенесено непосредственно из первоисточника |
| Цифры Anthropic за 2025 | Аналитика третьей стороны (sec-api.io, Cestrian) со ссылкой на S-1, поданный 2026-10-26. Первоисточник SEC не проверен |
| Цифры OpenAI за 2025 | Сообщение о проверке FT утёкшей аудированной отчётности (CleanTechnica, Yahoo Finance). Не официальная публикация компании. Операционный денежный поток не опубликован |
| K-IFRS 1007, ОСБУ, IFRS 18 | Номера пунктов не указаны. Действующие редакции и даты применения уточнять у национального регулятора |

## Уведомление

- Эта страница предназначена для обучения и не является налоговой, бухгалтерской или инвестиционной консультацией.
- Значения ползунка ②, моделирование ошибки ⑨, начальные значения черновика в дуэли и запас денежного прочности (7,7 месяца) — учебные расчёты. Прямой метод ⑧ — учебная реконструкция, которой нет в отчётности (предполагается, что дебиторка входит в деньги от клиентов).
- Имена, сеттинг и изображения персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот) принадлежат автору Ан Санъсуну; без разрешения их использовать нельзя. АбаБот — персонаж лаборатории, реплики в сценах — метафоры.

© 2026 Ан Санъсун (Ahn Sangsun) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng nghiên cứu báo cáo lưu chuyển tiền tệ — từ phương pháp trực tiếp, gián tiếp đến kiểm tra mã AI sinh ra

**Phòng nghiên cứu Kế toán·Phân tích tài chính 10-1** · Bài viết · Ahn Sangsun (Giám đốc M-Robo) · 06/11/2026

▶ Xem trang: https://adminmrobo.github.io/cashflow-lab/index.vi.html

Bài giải thích một trang do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Tính báo cáo lưu chuyển tiền tệ theo **phương pháp trực tiếp và gián tiếp**, đọc "công ty lỗ mà tiền vẫn tăng" qua ví dụ thực tế, và chuyển nguyên tắc lập báo cáo thành **prompt** để **kiểm tra** mã **Python** AI sinh ra bằng số liệu công bố.

> Câu hỏi cốt lõi: lỗ 58.1 tỷ won, vậy vì sao tiền mặt lại tăng 18.6 tỷ won?

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản dịch đó. Khi mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung

| Phần | Mục | Nội dung | Tài liệu |
|---|---|---|---|
| Phần 1 | ① Đẳng thức | Cuối kỳ − Đầu kỳ = Kinh doanh + Đầu tư + Tài chính | SG Chemical 2014 (ví dụ tuần 10) |
| | ② Phương pháp trực tiếp | Tiền thực tế theo từng khoản — thanh điều chỉnh số dư | SG Chemical |
| | ③ Phương pháp gián tiếp | Lợi nhuận sau thuế 170 → tiền thuần HĐKD 270, năm bước | Seoul Co., Ltd. 2014 |
| | ④ Ví dụ | 净亏损581.2亿，经营现金−511.6亿，筹资+786.2亿 | RuttenTech Technologies Co., Ltd. báo cáo kiểm toán 2025 (DART, 14/04/2026) |
| | ⑤ So sánh | Tỷ lệ tiền thực sự mất trong lỗ ròng — tác động của lỗ đánh giá giá trị hợp lý | OpenAI·Anthropic (báo chí·phân tích bên thứ ba) |
| Phần 2 | ⑥ Nguyên tắc | Tám nguyên tắc lập báo cáo lưu chuyển tiền tệ | K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp |
| | ⑦ Prompt | Nguyên tắc + kiểm tra A~E + định dạng đầu ra | `code/prompt_cashflow.md` |
| | ⑧ Mã AI | Đọc mã pandas do AI sinh ra bằng ngôn ngữ thường | `code/wrtn_cashflow.py` |
| | ⑨ Kiểm tra | Bật bốn lỗi thường gặp để xem kiểm tra có phát hiện không | Số liệu công bố |
| | Đối đầu | Bản nháp của AI chỉ nhìn bảng cân đối kế toán (−507.5 trăm triệu won) so với kiểm tra đối chiếu số công bố (−511.6 trăm triệu won) | |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·bản đồ quan hệ) và **Gói bản thể học·thư mục** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP).

## Cấu trúc kho lưu trữ

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Đưa lên GitHub

**Tải lên qua web:** tạo kho mới và dùng *Add file → Upload files* để kéo thả toàn bộ tệp và thư mục trong thư mục này. `index.html` và `README.md` phải nằm ở đầu kho. Cũng tải lên tệp ẩn `.nojekyll`.

**Tải lên bằng dòng lệnh:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Mở bằng GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Sau 1–2 phút có thể mở tại **https://adminmrobo.github.io/cashflow-lab/**.
3. Khi quyết định giấy phép, điền `license` vào `META` trong `tools/kg_data.py` rồi chạy lại `python tools/build.py` (thông tin này sẽ vào phần trích dẫn của gói tài liệu).

Trang chạy không cần script bên ngoài. Chỉ có một yêu cầu bên ngoài là phông chữ (IBM Plex Sans KR), không dùng bộ nhớ trình duyệt hay cookie.

## Chạy mã

Dán toàn bộ `code/wrtn_cashflow.py` vào ô mới trong Colab rồi chạy. Dữ liệu đã nằm trong mã nên không cần tệp nào khác.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Muốn thử với công ty khác, dán báo cáo tình hình tài chính, kết quả kinh doanh và lưu chuyển tiền tệ từ báo cáo kiểm toán của công ty đó vào prompt trong `code/prompt_cashflow.md`. Mã AI tạo ra **phải vượt qua kiểm tra A~E** rồi mới dùng.

## Tạo lại trang

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Nguồn và trạng thái kiểm tra

| Tài liệu | Trạng thái |
|---|---|
| Báo cáo kiểm toán năm thứ 5 của RuttenTech Technologies Co., Ltd., Daejoo Accounting Corp., DART 14/04/2026 | Chép trực tiếp từ bản PDF gốc. Chuẩn mực kế toán doanh nghiệp, ý kiến kiểm toán chấp nhận. Báo cáo tài chính kỳ trước (2024) chưa được kiểm toán |
| Giáo trình tuần 10 "Báo cáo lưu chuyển tiền tệ và phân tích tài chính" | Chép từ bản gốc |
| Số liệu Anthropic 2025 | Phân tích bên thứ ba trích S-1 được báo cáo nộp ngày 26/10/2026 (sec-api.io, Cestrian). Chưa xác nhận bản gốc SEC |
| Số liệu OpenAI 2025 | Báo chí (CleanTechnica, Yahoo Finance) đưa tin FT đã xác minh báo cáo tài chính kiểm toán bị rò rỉ. Không phải công bố chính thức. Chưa có dòng tiền từ hoạt động kinh doanh |
| K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp, IFRS 18 | Không ghi số đoạn. Kiểm tra quy định hiện hành và thời điểm áp dụng tại Hàn Quốc với Ủy ban chuẩn mực kế toán |

## Thông báo

- Trang này chỉ phục vụ giáo dục, không phải tư vấn thuế, kế toán hay đầu tư.
- Giá trị thanh trượt ②, mô phỏng lỗi ⑨, giá trị bản nháp trong trận đối đầu và thời gian sống của tiền (7,7 tháng) chỉ là phép tính minh họa. Phương pháp trực tiếp ⑧ là tái cấu trúc phục vụ bài giảng, không có trong báo cáo công bố (giả định khoản phải thu khác được tính vào tiền thu từ khách hàng).
- Tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot) thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa được phép. AbaBot là nhân vật của phòng nghiên cứu, lời thoại trong truyện chỉ là ví von.

© 2026 Ahn Sangsun · [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# キャッシュフロー計算書の研究室 — 直接法・間接法から生成AIの検算まで

**会計・財務分析の研究室 10-1** · 執筆 · アン・サンソン（(株)M-Robo 代表） · 2026-11-06

▶ ページを見る: https://adminmrobo.github.io/cashflow-lab/index.ja.html

博士・助手のハル・ショウジョウバエ研究員・アバボットが進める一ページの解説です。勘定科目を韓国語のまま使い、キャッシュフロー計算書を**直接法と間接法**の二つの道で計算し、実際の開示事例で「損失の会社の現金」を読み、作成の原則を**プロンプト**にして、生成AIが書いた**Pythonコード**を開示の数字で**検算**します。

> Core question: the loss is 58.1 billion won, so why did cash rise by 18.6 billion won?

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方: 画面上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語ならその言語版へ移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開く。
- 言語版のファイルは `名前.言語コード.html` の形。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 何を扱うか

| 部 | 段 | 内容 | 資料 |
|---|---|---|---|
| 第1部 | ① 等式 | 期末 − 期首 = 営業 + 投資 + 財務 | (株)SG化学 2014（第10週の例題） |
| | ② 直接法 | 項目別の実際の現金 — 残高を動かして見る調整器 | SG化学 |
| | ③ 間接法 | 当期純利益170 → 営業現金270、五段階 | ソウル(株) 2014 |
| | ④ 事例 | Net loss 58.12 billion won, operating cash −51.16 billion won, financing +78.62 billion won | (株)ウィットンテクノロジーズ 2025 監査報告書（DART、2026-04-14） |
| | ⑤ 比較 | 純損失のうち現金の損失の割合 — 公正価値評価損の効果 | オープンAI・Anthropic（報道・第三者分析） |
| 第2部 | ⑥ 原則 | キャッシュフロー計算書の作成原則八つ | K-IFRS第1007号、一般企業会計基準 |
| | ⑦ プロンプト | 原則 + 検算A〜E + 出力形式 | `code/prompt_cashflow.md` |
| | ⑧ AIのコード | 生成AIが書いたpandasのコードを人の言葉で読む | `code/wrtn_cashflow.py` |
| | ⑨ 検算 | よくある誤り四つをオンにして、検算が捕まえるか見る | 開示の数字 |
| | 対決 | AI draft from balance sheet alone (−50.75 billion won) vs reported-figure cross-check (−51.16 billion won) | |

最後に**知識索引**（検索・関係マップ）と**オントロジー・書誌パッケージ**（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS、ZIP）があります。

## リポジトリの構成

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubにアップロードする

**Webからアップロードする場合:** 新しいリポジトリを作り、*Add file → Upload files*でこのフォルダ内のすべてのファイル・フォルダをドラッグ＆ドロップします。`index.html`と`README.md`がリポジトリの一番上にある必要があります。隠しファイル`.nojekyll`も一緒にアップロードします。

**コマンドラインでアップロードする場合:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pagesで開く

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1〜2分後に **https://adminmrobo.github.io/cashflow-lab/** で開けます。
3. ライセンスを決めたら、`tools/kg_data.py`の`META`に`license`を記入し、`python tools/build.py`で再生成します（パッケージの引用情報に入ります）。

ページは外部スクリプトなしで動作します。外部リクエストはフォント（IBM Plex Sans KR）一つだけで、ブラウザのストレージやCookieは使いません。

## コードの実行

Colabの新しいセルに`code/wrtn_cashflow.py`の全文を貼り付けて実行します。資料はコードに含まれているのでファイルは不要です。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

別の会社で試すには、`code/prompt_cashflow.md`のプロンプトに、その会社の監査報告書の財政状態計算書・損益計算書・キャッシュフロー計算書を貼り付けてください。AIが作ったコードは**必ず検算A〜Eを通してから**使います。

## ページを再生成する

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 出典と確認状況

| 資料 | 状態 |
|---|---|
| (株)ウィットンテクノロジーズ 第5期監査報告書、大朱会計法人、DART 2026-04-14 | 原文PDFから直接転記。一般企業会計基準、監査意見は適正。前期（2024）の財務諸表は監査を受けていない |
| 第10週の講義資料「キャッシュフロー計算書と財務分析」 | 原文から直接転記 |
| Anthropic 2025の数字 | 2026-10-26の提出として報道されたS-1を引用した第三者分析（sec-api.io、Cestrian）。SEC原文は未確認 |
| OpenAI 2025の数字 | 流出した監査財務諸表をFTが検証したという報道（CleanTechnica、Yahoo Finance）。会社の公式開示ではない。営業現金フローは報道されていない |
| K-IFRS第1007号、一般企業会計基準、IFRS 18 | 段落番号は書かない。現行条文と国内適用時点は韓国会計基準院で確認 |

## お知らせ

- このページは教育用であり、税務・会計・投資の助言ではありません。
- ②のスライダーの値、⑨の誤りシミュレーション、対決の初稿の値、キャッシュ・ランウェイ（7.7か月）は説明用の計算です。⑧の直接法は開示にない講義用の再構成です（未収金を顧客からの現金に入れる仮定）。
- キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット）の名前・設定・絵は著作権者アン・サンソンに帰属し、許可なく使用できません。アバボットは研究室のキャラクターで、劇中の台詞は比喩にすぎません。

© 2026 アン・サンソン (Ahn Sangsun) · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Cash Flow Statement Lab — from direct and indirect methods to a generative AI check

**Accounting and financial analysis lab 10-1** · Article · Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-06

▶ View the page: https://adminmrobo.github.io/cashflow-lab/index.en.html

A single-page explainer hosted by Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot. It keeps account names in Korean while building the cash flow statement by the **direct method and the indirect method**, reads a real disclosure of a "loss-making company's cash," then turns the preparation principles into a **prompt**, and **checks** the **Python code** written by generative AI against the disclosed figures.

> Key question: the net loss is 58.1 billion won, so why did cash rise 18.6 billion won?

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if your browser language is supported, you are moved to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (and so on) at the end of the address to open that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## What it covers

| Parts | Sections | Content | Material |
|---|---|---|---|
| Part 1 | ① Identity | Ending − beginning = operating + investing + financing | SG Chemical (Inc.) 2014 (Week 10 example) |
| | ② Direct method | Actual cash by item — a control you adjust by moving the balances | SG Chemical |
| | ③ Indirect method | Net income 170 → operating cash 270, five steps | Seoul Inc. 2014 |
| | ④ Case study | Net loss 58.12 billion, operating cash −51.16 billion, financing +78.62 billion | Wrtn Technologies Inc. 2025 audit report (DART, 2026-04-14) |
| | ⑤ Comparison | Share of the net loss that is actual cash loss — the effect of fair value losses | OpenAI and Anthropic (reports and third-party analysis) |
| Part 2 | ⑥ Principles | Eight principles for preparing the cash flow statement | K-IFRS 1007, Korean GAAP |
| | ⑦ Prompt | Principles + checks A–E + output format | `code/prompt_cashflow.md` |
| | ⑧ AI code | Reading the pandas code written by generative AI in plain language | `code/wrtn_cashflow.py` |
| | ⑨ Checks | Turn on four common mistakes and see whether the checks catch them | Disclosed figures |
| | Showdown | AI draft based only on the balance sheet (−50.75 billion) vs cross-check against published figures (−51.16 billion) | |

At the end: a **knowledge index** (search and relation map) and an **ontology & bibliography package** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Repository layout

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Upload to GitHub

**Uploading in the browser:** create a new repository and drag all files and folders in this folder into *Add file → Upload files*. `index.html` and `README.md` must be at the top level. Also upload the hidden file `.nojekyll`.

**From the command line:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Open with GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. After 1–2 minutes it opens at **https://adminmrobo.github.io/cashflow-lab/**.
3. Once you decide on a license, fill in `license` in `META` in `tools/kg_data.py` and rebuild with `python tools/build.py` (it goes into the package citation).

The page runs without external scripts. The only external request is the font (IBM Plex Sans KR), and it does not use browser storage or cookies.

## Run the code

Paste all of `code/wrtn_cashflow.py` into a new Colab cell and run it. The data is inside the code, so no file is needed.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

To try another company, paste the balance sheet, income statement and cash flow statement from that company's audit report into the prompt in `code/prompt_cashflow.md`. Use AI-generated code **only after it passes checks A–E**.

## Rebuild the page

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Sources and verification status

| Material | Status |
|---|---|
| Wrtn Technologies Inc. 5th-year audit report, Daejoo Accounting, DART 2026-04-14 | Transcribed directly from the original PDF. Korean GAAP, unqualified audit opinion. The prior-year (2024) statements were not audited |
| Week 10 lecture notes "Cash flow statement and financial analysis" | Transcribed from the original |
| Anthropic 2025 figures | Third-party analysis (sec-api.io, Cestrian) citing an S-1 reported as filed 2026-10-26. SEC original not checked |
| OpenAI 2025 figures | Reported by FT as verifying leaked audited financials (CleanTechnica, Yahoo Finance). Not an official company filing. Operating cash flow not reported |
| K-IFRS 1007, Korean GAAP, IFRS 18 | Paragraph numbers not used. Check current text and Korean applicability dates with the Korea Accounting Standards Board |

## Notice

- This page is for education and is not tax, accounting or investment advice.
- The slider values in ②, the mistake simulation in ⑨, the draft values in the showdown, and the cash runway (7.7 months) are explanatory calculations. The direct method in ⑧ is a lecture reconstruction not in the disclosure (it assumes other receivables are part of customer cash).
- The names, settings and artwork of the characters (Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot) belong to the rights holder Ahn Sangsun and may not be used without permission. AbaBot is a lab character and its in-story lines are metaphors only.

© 2026 Ahn Sangsun · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 现金流量表实验室——从直接法、间接法到生成式 AI 检验

**会计·财务分析实验室 10-1** · 撰稿 · 安相善（M-Robo 公司 CEO） · 2026-11-06

▶ 打开页面：https://adminmrobo.github.io/cashflow-lab/index.zh.html

由博士、助手 Haru、果蝇研究员、算盘宝共同进行的单页讲解。以韩文会计科目名称为基础，用**直接法与间接法**两种路径计算现金流量表，用真实披露案例解读“亏损公司的现金”，再将编制原则转为**提示词**，用披露数据对生成式 AI 编写的 **Python 代码**进行**检验**。

> 核心问题：损失581亿韩元，现金为何增加了186亿韩元？

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会自动切换到对应语言版本。若直接通过译文地址访问，则保持该版本。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 本文内容

| 部分 | 栏目 | 内容 | 资料 |
|---|---|---|---|
| 第一部分 | ① 恒等式 | 期末 − 期初 = 经营 + 投资 + 筹资 | SG化学 (株) 2014（第 10 周示例） |
| | ② 直接法 | 按项目统计实际现金——调节余额的旋钮 | SG化学 |
| | ③ 间接法 | 净利润 170 → 经营现金 270，五个步骤 | 首尔 (株) 2014 |
| | ④ 案例 | 净亏损581.2亿，经营现金−511.6亿，筹资+786.2亿 | Wrtn Technologies (株) 2025 审计报告（DART，2026-04-14） |
| | ⑤ 比较 | 净损失中现金损失的比例——公允价值评估损失的影响 | OpenAI·Anthropic（报道·第三方分析） |
| 第二部分 | ⑥ 原则 | 现金流量表编制的八项原则 | K-IFRS 第 1007 号，企业会计准则 |
| | ⑦ 提示词 | 原则 + 检验 A~E + 输出格式 | `code/prompt_cashflow.md` |
| | ⑧ AI 代码 | 用通俗语言解读生成式 AI 编写的 pandas 代码 | `code/wrtn_cashflow.py` |
| | ⑨ 检验 | 开启四种常见错误，观察检验能否捕捉 | 披露数据 |
| | 对决 | 仅依据资产负债表的AI初稿（−507.5亿） vs 与公告对照的核验（−511.6亿） | |

最后是**知识索引**（搜索·关系图）和**本体·文献包**（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS，ZIP）。

## 仓库结构

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## 上传至 GitHub

**通过网页上传：** 新建仓库后，点击 *Add file → Upload files*，将本文件夹中的所有文件和文件夹拖入。`index.html` 与 `README.md` 必须位于仓库根目录。同时上传隐藏文件 `.nojekyll`。

**通过命令行上传：**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## 通过 GitHub Pages 打开

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1~2 分钟后即可在 **https://adminmrobo.github.io/cashflow-lab/** 访问。
3. 确定许可协议后，在 `tools/kg_data.py` 的 `META` 中填写 `license`，再运行 `python tools/build.py` 重新生成（会写入文献包的引用信息）。

页面无需外部脚本即可运行。唯一的外部请求是字体（IBM Plex Sans KR），不使用浏览器存储或 Cookie。

## 运行代码

在 Colab 新单元格中粘贴 `code/wrtn_cashflow.py` 全文并运行。数据已内置于代码中，无需额外文件。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

若要用其他公司尝试，请将该公司审计报告中的资产负债表、利润表和现金流量表粘贴到 `code/prompt_cashflow.md` 的提示词中。AI 生成的代码**必须先通过检验 A~E** 才能使用。

## 重新生成页面

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 来源与核实状态

| 资料 | 状态 |
|---|---|
| Wrtn Technologies (株) 第 5 期审计报告，大洲会计师事务所，DART 2026-04-14 | 直接取自原始 PDF。企业会计准则，审计意见为标准无保留意见。前期（2024）财务报表未经审计 |
| 第 10 周讲义《现金流量表与财务分析》 | 直接取自原文 |
| Anthropic 2025 年数据 | 据 2026-10-26 提交的 S-1 报道的第三方分析（sec-api.io，Cestrian）。SEC 原文未核实 |
| OpenAI 2025 年数据 | 据 FT 核实泄露审计财务报表的报道（CleanTechnica、Yahoo Finance）。非公司官方披露。未报道经营现金流 |
| K-IFRS 第 1007 号、企业会计准则、IFRS 18 | 不使用段落编号。现行条文及在韩国的适用时点请向韩国会计准则委员会确认 |

## 提示

- 本页面仅供教学，不构成税务、会计或投资建议。
- ② 滑块数值、⑨ 错误模拟、对决中的初稿数值、现金跑道（7.7 个月）均为说明性计算。⑧ 直接法为披露数据中没有的教学性重构（假设将应收款项计入客户现金）。
- 角色（博士、助手 Haru、果蝇研究员、算盘宝）的名称、设定和插画均归版权所有人安相善所有，未经许可不得使用。算盘宝为实验室角色，剧中台词仅为比喻。

© 2026 安相善 (Ahn Sangsun) · [自我介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# キャッシュフロー計算書の研究室 — 直接法・間接法から生成AIの検算まで

**会計・財務分析の研究室 10-1** · 執筆 · アン・サンソン（(株)M-Robo 代表） · 2026-11-06

▶ ページを見る: https://adminmrobo.github.io/cashflow-lab/index.ja.html

博士・助手のハル・ショウジョウバエ研究員・アバボットが進める一ページの解説です。勘定科目を韓国語のまま使い、キャッシュフロー計算書を**直接法と間接法**の二つの道で計算し、実際の開示事例で「損失の会社の現金」を読み、作成の原則を**プロンプト**にして、生成AIが書いた**Pythonコード**を開示の数字で**検算**します。

> Core question: the loss is 58.1 billion won, so why did cash rise by 18.6 billion won?

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方: 画面上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語ならその言語版へ移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開く。
- 言語版のファイルは `名前.言語コード.html` の形。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 何を扱うか

| 部 | 段 | 内容 | 資料 |
|---|---|---|---|
| 第1部 | ① 等式 | 期末 − 期首 = 営業 + 投資 + 財務 | (株)SG化学 2014（第10週の例題） |
| | ② 直接法 | 項目別の実際の現金 — 残高を動かして見る調整器 | SG化学 |
| | ③ 間接法 | 当期純利益170 → 営業現金270、五段階 | ソウル(株) 2014 |
| | ④ 事例 | Net loss 58.12 billion won, operating cash −51.16 billion won, financing +78.62 billion won | (株)ウィットンテクノロジーズ 2025 監査報告書（DART、2026-04-14） |
| | ⑤ 比較 | 純損失のうち現金の損失の割合 — 公正価値評価損の効果 | オープンAI・Anthropic（報道・第三者分析） |
| 第2部 | ⑥ 原則 | キャッシュフロー計算書の作成原則八つ | K-IFRS第1007号、一般企業会計基準 |
| | ⑦ プロンプト | 原則 + 検算A〜E + 出力形式 | `code/prompt_cashflow.md` |
| | ⑧ AIのコード | 生成AIが書いたpandasのコードを人の言葉で読む | `code/wrtn_cashflow.py` |
| | ⑨ 検算 | よくある誤り四つをオンにして、検算が捕まえるか見る | 開示の数字 |
| | 対決 | AI draft from balance sheet alone (−50.75 billion won) vs reported-figure cross-check (−51.16 billion won) | |

最後に**知識索引**（検索・関係マップ）と**オントロジー・書誌パッケージ**（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS、ZIP）があります。

## リポジトリの構成

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubにアップロードする

**Webからアップロードする場合:** 新しいリポジトリを作り、*Add file → Upload files*でこのフォルダ内のすべてのファイル・フォルダをドラッグ＆ドロップします。`index.html`と`README.md`がリポジトリの一番上にある必要があります。隠しファイル`.nojekyll`も一緒にアップロードします。

**コマンドラインでアップロードする場合:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pagesで開く

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1〜2分後に **https://adminmrobo.github.io/cashflow-lab/** で開けます。
3. ライセンスを決めたら、`tools/kg_data.py`の`META`に`license`を記入し、`python tools/build.py`で再生成します（パッケージの引用情報に入ります）。

ページは外部スクリプトなしで動作します。外部リクエストはフォント（IBM Plex Sans KR）一つだけで、ブラウザのストレージやCookieは使いません。

## コードの実行

Colabの新しいセルに`code/wrtn_cashflow.py`の全文を貼り付けて実行します。資料はコードに含まれているのでファイルは不要です。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

別の会社で試すには、`code/prompt_cashflow.md`のプロンプトに、その会社の監査報告書の財政状態計算書・損益計算書・キャッシュフロー計算書を貼り付けてください。AIが作ったコードは**必ず検算A〜Eを通してから**使います。

## ページを再生成する

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 出典と確認状況

| 資料 | 状態 |
|---|---|
| (株)ウィットンテクノロジーズ 第5期監査報告書、大朱会計法人、DART 2026-04-14 | 原文PDFから直接転記。一般企業会計基準、監査意見は適正。前期（2024）の財務諸表は監査を受けていない |
| 第10週の講義資料「キャッシュフロー計算書と財務分析」 | 原文から直接転記 |
| Anthropic 2025の数字 | 2026-10-26の提出として報道されたS-1を引用した第三者分析（sec-api.io、Cestrian）。SEC原文は未確認 |
| OpenAI 2025の数字 | 流出した監査財務諸表をFTが検証したという報道（CleanTechnica、Yahoo Finance）。会社の公式開示ではない。営業現金フローは報道されていない |
| K-IFRS第1007号、一般企業会計基準、IFRS 18 | 段落番号は書かない。現行条文と国内適用時点は韓国会計基準院で確認 |

## お知らせ

- このページは教育用であり、税務・会計・投資の助言ではありません。
- ②のスライダーの値、⑨の誤りシミュレーション、対決の初稿の値、キャッシュ・ランウェイ（7.7か月）は説明用の計算です。⑧の直接法は開示にない講義用の再構成です（未収金を顧客からの現金に入れる仮定）。
- キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット）の名前・設定・絵は著作権者アン・サンソンに帰属し、許可なく使用できません。アバボットは研究室のキャラクターで、劇中の台詞は比喩にすぎません。

© 2026 アン・サンソン (Ahn Sangsun) · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Pul oqimi hisoboti laboratoriyasi — toʻgʻridan-toʻgʻri va bilvosita usul, generativ AI tekshiruvigacha

**Moliya va hisobot tadqiqoti 10-1** · Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-06

▶ Sahifani koʻrish: https://adminmrobo.github.io/cashflow-lab/index.uz.html

Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot taqdim etgan bir sahifali tahlil. Hisob moddalari koreyscha nomlari bilan qolgan holda pul oqimi hisobotini **toʻgʻridan-toʻgʻri va bilvosita usul** bilan hisoblaymiz, haqiqiy oshkora misolda "zararli kompaniya pulini" oʻqiymiz, keyin tamoyillarni **prompt** ga aylantirib, generativ AI yozgan **Python kodini** oshkora raqamlar bilan **tekshiramiz**.

> Core question: the loss is 58.1 billion won, so why did cash rise by 18.6 billion won?

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilida koʻriladi.

- Tanlash: sahifaning eng yuqoridagi menyudagi 🌐 til tanlash katakchasi yoki pastki oʻng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nima haqida

| qism | boʻlim | Mazmun | Ma'lumot |
|---|---|---|---|
| 1-qism | ① Ayniyat | Oxirgi − boshlangʻich = operatsion + investitsiya + moliyaviy | (Qisqa) SG kimyo 2014 (10-hafta misoli) |
| | ② Toʻgʻridan-toʻgʻri usul | Har bir modda boʻyicha haqiqiy pul — qoldiqlarni surib koʻring | SG kimyo |
| | ③ Bilvosita usul | Sof foyda 170 → operatsion pul 270, besh pogʻona | Seul (Qisqa) 2014 |
| | ④ Misol | Net loss 58.12 billion won, operating cash −51.16 billion won, financing +78.62 billion won | (Qisqa) Wrtn Technologies 2025 auditorlik hisobot (DART, 2026-04-14) |
| | ⑤ Solishtirish | Sof zarardagi haqiqiy pul zarari ulushi — adolatli qiymat baholash zararining taʼsiri | OpenAI·Anthropic (xabarlar·uchinchi tomon tahlili) |
| 2-qism | ⑥ Tamoyil | Pul oqimi hisobotini tuzish tamoyillari — sakkiz band | K-IFRS 1007, Umumiy buxgalteriya standarti |
| | ⑦ Prompt | Tamoyil + tekshiruv A~E + chiqish shakli | `code/prompt_cashflow.md` |
| | ⑧ AI kodi | Generativ AI yozgan pandas kodini odamcha oʻqish | `code/wrtn_cashflow.py` |
| | ⑨ Tekshiruv | Keng tarqalgan toʻrt xatoni yoqib, tekshiruv ushlashini koʻring | Oshkora raqamlar |
| | Bahs | AI draft from balance sheet alone (−50.75 billion won) vs reported-figure cross-check (−51.16 billion won) | |

Oxirida **Bilimlar indeksi** (qidiruv va aloqa xaritasi) va **ontologiya va bibliografiya toʻplami** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP) bor.

## Repozitoriy tuzilishi

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubga joylash

**Veb orqali:** yangi repozitoriy yarating, *Add file → Upload files* orqali bu papkadagi barcha fayl va papkalarni torting. `index.html` va `README.md` repozitoriy yuqorisida boʻlishi kerak. Yashirin `.nojekyll` faylini ham qoʻshing.

**Buyruq satri orqali:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pages bilan ochish

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1–2 daqiqadan keyin **https://adminmrobo.github.io/cashflow-lab/** da ochiladi.
3. Litsenziya tanlangach, `tools/kg_data.py` dagi `META` ga `license` yozing va `python tools/build.py` bilan qayta yarating (toʻplamning iqtibos maʼlumotiga kiradi).

Sahifa tashqi skriptlarsiz ishlaydi. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun, brauzer xotirasi va cookie ishlatilmaydi.

## Kodni ishga tushirish

Colab yangi katakchasiga `code/wrtn_cashflow.py` ni toʻliq qoʻyib ishga tushiring. Maʼlumot kod ichida, fayl kerak emas.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Boshqa kompaniyada sinash uchun `code/prompt_cashflow.md` promptiga oʻsha kompaniyaning auditorlik hisobotidagi balans, foyda-zarar va pul oqimi hisobotini qoʻying. AI yozgan kod **avval A~E tekshiruvlaridan oʻtishi shart**.

## Sahifani qayta yaratish

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Manba va tekshirish holati

| Ma'lumot | Holat |
|---|---|
| Wrtn Technologies 5-yil auditorlik hisoboti, Daeju buxgalteriya firmasi, DART 2026-04-14 | Asl PDF dan toʻgʻridan-toʻgʻri koʻchirilgan. Umumiy buxgalteriya standarti, auditorlik xulosasi toʻgʻri. Oʻtgan yil (2024) hisoboti auditdan oʻtmagan |
| 10-hafta maʼruza materiali «Pul oqimi hisoboti va moliyaviy tahlil» | Asl matndan toʻgʻridan-toʻgʻri |
| Anthropic 2025 raqamlari | 2026-10-26 da topshirilgan S-1 ga asoslangan uchinchi tomon tahlili (sec-api.io, Cestrian). SEC asl matni tekshirilmagan |
| OpenAI 2025 raqamlari | Sizib chiqqan auditorlik moliyaviy hisobotni FT tekshirgani haqida xabar (CleanTechnica, Yahoo Finance). Kompaniyaning rasmiy hisoboti emas. Operatsion pul oqimi xabar qilinmagan |
| K-IFRS 1007, Umumiy buxgalteriya standarti, IFRS 18 | Band raqamlari yozilmagan. Joriy modda va Koreyada qoʻllanish sanasi Koreya buxgalteriya standartlari kengashida tekshiriladi |

## Ogohlantirish

- Bu sahifa taʼlim uchun, soliq, buxgalteriya yoki investitsiya maslahati emas.
- ② slayder qiymatlari, ⑨ xato simulyatsiyasi, bahsdagi AI qoralama qiymatlari va pul zaxirasi davri (7.7 oy) tushuntirish uchun hisob. ⑧ toʻgʻridan-toʻgʻri usul oshkorada yoʻq, dars uchun qayta qurilgan (debitorlik mijoz pulida deb faraz qilingan).
- Qahramonlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) nomi, sozlamasi va rasmlari muallif Ahn Sangsunga tegishli, ruxsatsiz ishlatib boʻlmaydi. AbaBot laboratoriya qahramoni, sahnadagi gaplar faqat taqqoslash.

© 2026 Ahn Sangsun · [Haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория отчёта о движении денег — от прямого и косвенного метода до проверки кода ИИ

**Лаборатория финансового анализа 10-1** · Автор: Ан Санъсун (генеральный директор M-Robo) · 2026-11-06

▶ Открыть страницу: https://adminmrobo.github.io/cashflow-lab/index.ru.html

Это одностраничный разбор, который ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Статьи называются по-корейски, и цифры считаются **прямым и косвенным методом**. Затем на реальном примере разбирается «компания с убытком и деньгами», а принципы составления превращаются в **промпт**, и код на **Python**, который написал ИИ, **проверяется** по данным отчётности.

> Core question: the loss is 58.1 billion won, so why did cash rise by 18.6 billion won?

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню откройте список языков 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается сразу.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что здесь разбирается

| Часть | Раздел | Содержание | Материалы |
|---|---|---|---|
| Часть 1 | ① Тождество | Конец − начало = операционная + инвестиционная + финансовая | SG Chemical 2014 (пример 10-й недели) |
| | ② Прямой метод | Реальные деньги по статьям — регулятор, который двигает остатки | SG Chemical |
| | ③ Косвенный метод | Чистая прибыль 170 → денежный поток 270, пять ступеней | Seoul Co. 2014 |
| | ④ Пример | Net loss 58.12 billion won, operating cash −51.16 billion won, financing +78.62 billion won | Wrtn Technologies 2025, аудиторское заключение (DART, 2026-04-14) |
| | ⑤ Сравнение | Доля реального оттока денег от чистого убытка — эффект переоценки по справедливой стоимости | OpenAI и Anthropic (публикации и аналитика третьих сторон) |
| Часть 2 | ⑥ Принципы | Восемь принципов составления отчёта о движении денег | K-IFRS 1007, ОСБУ |
| | ⑦ Промпт | Принципы + проверки A–E + формат вывода | `code/prompt_cashflow.md` |
| | ⑧ Код ИИ | Разбор на понятном языке pandas-кода, который написал ИИ | `code/wrtn_cashflow.py` |
| | ⑨ Проверка | Включите четыре типичные ошибки и посмотрите, поймает ли их проверка | Цифры отчётности |
| | Дуэль | AI draft from balance sheet alone (−50.75 billion won) vs reported-figure cross-check (−51.16 billion won) | |

В конце есть **индекс знаний** (поиск и карта связей) и **пакет онтологии и библиографии** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Структура репозитория

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Загрузка на GitHub

**Через веб-интерфейс:** создайте новый репозиторий и в *Add file → Upload files* перетащите все файлы и папки этой директории. `index.html` и `README.md` должны лежать в корне. Также загрузите скрытый файл `.nojekyll`.

**Через командную строку:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Открыть через GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Через 1–2 минуты страница откроется по адресу **https://adminmrobo.github.io/cashflow-lab/**.
3. Когда выберете лицензию, заполните `license` в `META` в `tools/kg_data.py` и пересоберите командой `python tools/build.py` (она попадёт в цитирование в пакете).

Страница работает без внешних скриптов. Единственный внешний запрос — шрифт (IBM Plex Sans KR); браузерное хранилище и cookie не используются.

## Запуск кода

Вставьте весь `code/wrtn_cashflow.py` в новую ячейку Colab и запустите. Данные уже внутри кода, файлы не нужны.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Чтобы попробовать другую компанию, вставьте в промпт из `code/prompt_cashflow.md` баланс, отчёт о прибылях и убытках и отчёт о движении денег из аудиторского заключения этой компании. Код, созданный ИИ, **используйте только после прохождения проверок A–E**.

## Пересборка страницы

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Источники и статус проверки

| Материалы | Статус |
|---|---|
| Wrtn Technologies, отчётность пятого года, аудит Daejoo, DART 2026-04-14 | Перенесено непосредственно из PDF. Общие стандарты бухгалтерского учёта, аудиторское мнение — безусловно положительное. Данные 2024 года не аудированы |
| Материалы 10-й недели «Отчёт о движении денег и финансовый анализ» | Перенесено непосредственно из первоисточника |
| Цифры Anthropic за 2025 | Аналитика третьей стороны (sec-api.io, Cestrian) со ссылкой на S-1, поданный 2026-10-26. Первоисточник SEC не проверен |
| Цифры OpenAI за 2025 | Сообщение о проверке FT утёкшей аудированной отчётности (CleanTechnica, Yahoo Finance). Не официальная публикация компании. Операционный денежный поток не опубликован |
| K-IFRS 1007, ОСБУ, IFRS 18 | Номера пунктов не указаны. Действующие редакции и даты применения уточнять у национального регулятора |

## Уведомление

- Эта страница предназначена для обучения и не является налоговой, бухгалтерской или инвестиционной консультацией.
- Значения ползунка ②, моделирование ошибки ⑨, начальные значения черновика в дуэли и запас денежного прочности (7,7 месяца) — учебные расчёты. Прямой метод ⑧ — учебная реконструкция, которой нет в отчётности (предполагается, что дебиторка входит в деньги от клиентов).
- Имена, сеттинг и изображения персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот) принадлежат автору Ан Санъсуну; без разрешения их использовать нельзя. АбаБот — персонаж лаборатории, реплики в сценах — метафоры.

© 2026 Ан Санъсун (Ahn Sangsun) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng nghiên cứu báo cáo lưu chuyển tiền tệ — từ phương pháp trực tiếp, gián tiếp đến kiểm tra mã AI sinh ra

**Phòng nghiên cứu Kế toán·Phân tích tài chính 10-1** · Bài viết · Ahn Sangsun (Giám đốc M-Robo) · 06/11/2026

▶ Xem trang: https://adminmrobo.github.io/cashflow-lab/index.vi.html

Bài giải thích một trang do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Tính báo cáo lưu chuyển tiền tệ theo **phương pháp trực tiếp và gián tiếp**, đọc "công ty lỗ mà tiền vẫn tăng" qua ví dụ thực tế, và chuyển nguyên tắc lập báo cáo thành **prompt** để **kiểm tra** mã **Python** AI sinh ra bằng số liệu công bố.

> Câu hỏi cốt lõi: lỗ 58.1 tỷ won, vậy vì sao tiền mặt lại tăng 18.6 tỷ won?

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản dịch đó. Khi mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung

| Phần | Mục | Nội dung | Tài liệu |
|---|---|---|---|
| Phần 1 | ① Đẳng thức | Cuối kỳ − Đầu kỳ = Kinh doanh + Đầu tư + Tài chính | SG Chemical 2014 (ví dụ tuần 10) |
| | ② Phương pháp trực tiếp | Tiền thực tế theo từng khoản — thanh điều chỉnh số dư | SG Chemical |
| | ③ Phương pháp gián tiếp | Lợi nhuận sau thuế 170 → tiền thuần HĐKD 270, năm bước | Seoul Co., Ltd. 2014 |
| | ④ Ví dụ | Net loss 58.12 billion won, operating cash −51.16 billion won, financing +78.62 billion won | RuttenTech Technologies Co., Ltd. báo cáo kiểm toán 2025 (DART, 14/04/2026) |
| | ⑤ So sánh | Tỷ lệ tiền thực sự mất trong lỗ ròng — tác động của lỗ đánh giá giá trị hợp lý | OpenAI·Anthropic (báo chí·phân tích bên thứ ba) |
| Phần 2 | ⑥ Nguyên tắc | Tám nguyên tắc lập báo cáo lưu chuyển tiền tệ | K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp |
| | ⑦ Prompt | Nguyên tắc + kiểm tra A~E + định dạng đầu ra | `code/prompt_cashflow.md` |
| | ⑧ Mã AI | Đọc mã pandas do AI sinh ra bằng ngôn ngữ thường | `code/wrtn_cashflow.py` |
| | ⑨ Kiểm tra | Bật bốn lỗi thường gặp để xem kiểm tra có phát hiện không | Số liệu công bố |
| | Đối đầu | Bản nháp của AI chỉ nhìn bảng cân đối kế toán (−507.5 trăm triệu won) so với kiểm tra đối chiếu số công bố (−511.6 trăm triệu won) | |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·bản đồ quan hệ) và **Gói bản thể học·thư mục** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP).

## Cấu trúc kho lưu trữ

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Đưa lên GitHub

**Tải lên qua web:** tạo kho mới và dùng *Add file → Upload files* để kéo thả toàn bộ tệp và thư mục trong thư mục này. `index.html` và `README.md` phải nằm ở đầu kho. Cũng tải lên tệp ẩn `.nojekyll`.

**Tải lên bằng dòng lệnh:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Mở bằng GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Sau 1–2 phút có thể mở tại **https://adminmrobo.github.io/cashflow-lab/**.
3. Khi quyết định giấy phép, điền `license` vào `META` trong `tools/kg_data.py` rồi chạy lại `python tools/build.py` (thông tin này sẽ vào phần trích dẫn của gói tài liệu).

Trang chạy không cần script bên ngoài. Chỉ có một yêu cầu bên ngoài là phông chữ (IBM Plex Sans KR), không dùng bộ nhớ trình duyệt hay cookie.

## Chạy mã

Dán toàn bộ `code/wrtn_cashflow.py` vào ô mới trong Colab rồi chạy. Dữ liệu đã nằm trong mã nên không cần tệp nào khác.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Muốn thử với công ty khác, dán báo cáo tình hình tài chính, kết quả kinh doanh và lưu chuyển tiền tệ từ báo cáo kiểm toán của công ty đó vào prompt trong `code/prompt_cashflow.md`. Mã AI tạo ra **phải vượt qua kiểm tra A~E** rồi mới dùng.

## Tạo lại trang

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Nguồn và trạng thái kiểm tra

| Tài liệu | Trạng thái |
|---|---|
| Báo cáo kiểm toán năm thứ 5 của RuttenTech Technologies Co., Ltd., Daejoo Accounting Corp., DART 14/04/2026 | Chép trực tiếp từ bản PDF gốc. Chuẩn mực kế toán doanh nghiệp, ý kiến kiểm toán chấp nhận. Báo cáo tài chính kỳ trước (2024) chưa được kiểm toán |
| Giáo trình tuần 10 "Báo cáo lưu chuyển tiền tệ và phân tích tài chính" | Chép từ bản gốc |
| Số liệu Anthropic 2025 | Phân tích bên thứ ba trích S-1 được báo cáo nộp ngày 26/10/2026 (sec-api.io, Cestrian). Chưa xác nhận bản gốc SEC |
| Số liệu OpenAI 2025 | Báo chí (CleanTechnica, Yahoo Finance) đưa tin FT đã xác minh báo cáo tài chính kiểm toán bị rò rỉ. Không phải công bố chính thức. Chưa có dòng tiền từ hoạt động kinh doanh |
| K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp, IFRS 18 | Không ghi số đoạn. Kiểm tra quy định hiện hành và thời điểm áp dụng tại Hàn Quốc với Ủy ban chuẩn mực kế toán |

## Thông báo

- Trang này chỉ phục vụ giáo dục, không phải tư vấn thuế, kế toán hay đầu tư.
- Giá trị thanh trượt ②, mô phỏng lỗi ⑨, giá trị bản nháp trong trận đối đầu và thời gian sống của tiền (7,7 tháng) chỉ là phép tính minh họa. Phương pháp trực tiếp ⑧ là tái cấu trúc phục vụ bài giảng, không có trong báo cáo công bố (giả định khoản phải thu khác được tính vào tiền thu từ khách hàng).
- Tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot) thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa được phép. AbaBot là nhân vật của phòng nghiên cứu, lời thoại trong truyện chỉ là ví von.

© 2026 Ahn Sangsun · [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Pul oqimi hisoboti laboratoriyasi — toʻgʻridan-toʻgʻri va bilvosita usul, generativ AI tekshiruvigacha

**Moliya va hisobot tadqiqoti 10-1** · Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-06

▶ Sahifani koʻrish: https://adminmrobo.github.io/cashflow-lab/index.uz.html

Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot taqdim etgan bir sahifali tahlil. Hisob moddalari koreyscha nomlari bilan qolgan holda pul oqimi hisobotini **toʻgʻridan-toʻgʻri va bilvosita usul** bilan hisoblaymiz, haqiqiy oshkora misolda "zararli kompaniya pulini" oʻqiymiz, keyin tamoyillarni **prompt** ga aylantirib, generativ AI yozgan **Python kodini** oshkora raqamlar bilan **tekshiramiz**.

> 핵심 질문: 손실이 581억 원인데, 현금은 왜 186억 원 늘었을까?

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilida koʻriladi.

- Tanlash: sahifaning eng yuqoridagi menyudagi 🌐 til tanlash katakchasi yoki pastki oʻng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nima haqida

| qism | boʻlim | Mazmun | Ma'lumot |
|---|---|---|---|
| 1-qism | ① Ayniyat | Oxirgi − boshlangʻich = operatsion + investitsiya + moliyaviy | (Qisqa) SG kimyo 2014 (10-hafta misoli) |
| | ② Toʻgʻridan-toʻgʻri usul | Har bir modda boʻyicha haqiqiy pul — qoldiqlarni surib koʻring | SG kimyo |
| | ③ Bilvosita usul | Sof foyda 170 → operatsion pul 270, besh pogʻona | Seul (Qisqa) 2014 |
| | ④ Misol | 순손실 581.2억, 영업현금 −511.6억, 재무 +786.2억 | (Qisqa) Wrtn Technologies 2025 auditorlik hisobot (DART, 2026-04-14) |
| | ⑤ Solishtirish | Sof zarardagi haqiqiy pul zarari ulushi — adolatli qiymat baholash zararining taʼsiri | OpenAI·Anthropic (xabarlar·uchinchi tomon tahlili) |
| 2-qism | ⑥ Tamoyil | Pul oqimi hisobotini tuzish tamoyillari — sakkiz band | K-IFRS 1007, Umumiy buxgalteriya standarti |
| | ⑦ Prompt | Tamoyil + tekshiruv A~E + chiqish shakli | `code/prompt_cashflow.md` |
| | ⑧ AI kodi | Generativ AI yozgan pandas kodini odamcha oʻqish | `code/wrtn_cashflow.py` |
| | ⑨ Tekshiruv | Keng tarqalgan toʻrt xatoni yoqib, tekshiruv ushlashini koʻring | Oshkora raqamlar |
| | Bahs | 재무상태표만 본 AI 초안(−507.5억) vs 공시 대조 검산(−511.6억) | |

Oxirida **Bilimlar indeksi** (qidiruv va aloqa xaritasi) va **ontologiya va bibliografiya toʻplami** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP) bor.

## Repozitoriy tuzilishi

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubga joylash

**Veb orqali:** yangi repozitoriy yarating, *Add file → Upload files* orqali bu papkadagi barcha fayl va papkalarni torting. `index.html` va `README.md` repozitoriy yuqorisida boʻlishi kerak. Yashirin `.nojekyll` faylini ham qoʻshing.

**Buyruq satri orqali:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pages bilan ochish

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1–2 daqiqadan keyin **https://adminmrobo.github.io/cashflow-lab/** da ochiladi.
3. Litsenziya tanlangach, `tools/kg_data.py` dagi `META` ga `license` yozing va `python tools/build.py` bilan qayta yarating (toʻplamning iqtibos maʼlumotiga kiradi).

Sahifa tashqi skriptlarsiz ishlaydi. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun, brauzer xotirasi va cookie ishlatilmaydi.

## Kodni ishga tushirish

Colab yangi katakchasiga `code/wrtn_cashflow.py` ni toʻliq qoʻyib ishga tushiring. Maʼlumot kod ichida, fayl kerak emas.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Boshqa kompaniyada sinash uchun `code/prompt_cashflow.md` promptiga oʻsha kompaniyaning auditorlik hisobotidagi balans, foyda-zarar va pul oqimi hisobotini qoʻying. AI yozgan kod **avval A~E tekshiruvlaridan oʻtishi shart**.

## Sahifani qayta yaratish

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Manba va tekshirish holati

| Ma'lumot | Holat |
|---|---|
| Wrtn Technologies 5-yil auditorlik hisoboti, Daeju buxgalteriya firmasi, DART 2026-04-14 | Asl PDF dan toʻgʻridan-toʻgʻri koʻchirilgan. Umumiy buxgalteriya standarti, auditorlik xulosasi toʻgʻri. Oʻtgan yil (2024) hisoboti auditdan oʻtmagan |
| 10-hafta maʼruza materiali «Pul oqimi hisoboti va moliyaviy tahlil» | Asl matndan toʻgʻridan-toʻgʻri |
| Anthropic 2025 raqamlari | 2026-10-26 da topshirilgan S-1 ga asoslangan uchinchi tomon tahlili (sec-api.io, Cestrian). SEC asl matni tekshirilmagan |
| OpenAI 2025 raqamlari | Sizib chiqqan auditorlik moliyaviy hisobotni FT tekshirgani haqida xabar (CleanTechnica, Yahoo Finance). Kompaniyaning rasmiy hisoboti emas. Operatsion pul oqimi xabar qilinmagan |
| K-IFRS 1007, Umumiy buxgalteriya standarti, IFRS 18 | Band raqamlari yozilmagan. Joriy modda va Koreyada qoʻllanish sanasi Koreya buxgalteriya standartlari kengashida tekshiriladi |

## Ogohlantirish

- Bu sahifa taʼlim uchun, soliq, buxgalteriya yoki investitsiya maslahati emas.
- ② slayder qiymatlari, ⑨ xato simulyatsiyasi, bahsdagi AI qoralama qiymatlari va pul zaxirasi davri (7.7 oy) tushuntirish uchun hisob. ⑧ toʻgʻridan-toʻgʻri usul oshkorada yoʻq, dars uchun qayta qurilgan (debitorlik mijoz pulida deb faraz qilingan).
- Qahramonlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) nomi, sozlamasi va rasmlari muallif Ahn Sangsunga tegishli, ruxsatsiz ishlatib boʻlmaydi. AbaBot laboratoriya qahramoni, sahnadagi gaplar faqat taqqoslash.

© 2026 Ahn Sangsun · [Haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Cash Flow Statement Lab — from direct and indirect methods to a generative AI check

**Accounting and financial analysis lab 10-1** · Article · Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-06

▶ View the page: https://adminmrobo.github.io/cashflow-lab/index.en.html

A single-page explainer hosted by Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot. It keeps account names in Korean while building the cash flow statement by the **direct method and the indirect method**, reads a real disclosure of a "loss-making company's cash," then turns the preparation principles into a **prompt**, and **checks** the **Python code** written by generative AI against the disclosed figures.

> Key question: the net loss is 58.1 billion won, so why did cash rise 18.6 billion won?

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if your browser language is supported, you are moved to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (and so on) at the end of the address to open that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## What it covers

| Parts | Sections | Content | Material |
|---|---|---|---|
| Part 1 | ① Identity | Ending − beginning = operating + investing + financing | SG Chemical (Inc.) 2014 (Week 10 example) |
| | ② Direct method | Actual cash by item — a control you adjust by moving the balances | SG Chemical |
| | ③ Indirect method | Net income 170 → operating cash 270, five steps | Seoul Inc. 2014 |
| | ④ Case study | Net loss 58.12 billion, operating cash −51.16 billion, financing +78.62 billion | Wrtn Technologies Inc. 2025 audit report (DART, 2026-04-14) |
| | ⑤ Comparison | Share of the net loss that is actual cash loss — the effect of fair value losses | OpenAI and Anthropic (reports and third-party analysis) |
| Part 2 | ⑥ Principles | Eight principles for preparing the cash flow statement | K-IFRS 1007, Korean GAAP |
| | ⑦ Prompt | Principles + checks A–E + output format | `code/prompt_cashflow.md` |
| | ⑧ AI code | Reading the pandas code written by generative AI in plain language | `code/wrtn_cashflow.py` |
| | ⑨ Checks | Turn on four common mistakes and see whether the checks catch them | Disclosed figures |
| | Showdown | AI draft based only on the balance sheet (−50.75 billion) vs cross-check against published figures (−51.16 billion) | |

At the end: a **knowledge index** (search and relation map) and an **ontology & bibliography package** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Repository layout

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Upload to GitHub

**Uploading in the browser:** create a new repository and drag all files and folders in this folder into *Add file → Upload files*. `index.html` and `README.md` must be at the top level. Also upload the hidden file `.nojekyll`.

**From the command line:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Open with GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. After 1–2 minutes it opens at **https://adminmrobo.github.io/cashflow-lab/**.
3. Once you decide on a license, fill in `license` in `META` in `tools/kg_data.py` and rebuild with `python tools/build.py` (it goes into the package citation).

The page runs without external scripts. The only external request is the font (IBM Plex Sans KR), and it does not use browser storage or cookies.

## Run the code

Paste all of `code/wrtn_cashflow.py` into a new Colab cell and run it. The data is inside the code, so no file is needed.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

To try another company, paste the balance sheet, income statement and cash flow statement from that company's audit report into the prompt in `code/prompt_cashflow.md`. Use AI-generated code **only after it passes checks A–E**.

## Rebuild the page

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Sources and verification status

| Material | Status |
|---|---|
| Wrtn Technologies Inc. 5th-year audit report, Daejoo Accounting, DART 2026-04-14 | Transcribed directly from the original PDF. Korean GAAP, unqualified audit opinion. The prior-year (2024) statements were not audited |
| Week 10 lecture notes "Cash flow statement and financial analysis" | Transcribed from the original |
| Anthropic 2025 figures | Third-party analysis (sec-api.io, Cestrian) citing an S-1 reported as filed 2026-10-26. SEC original not checked |
| OpenAI 2025 figures | Reported by FT as verifying leaked audited financials (CleanTechnica, Yahoo Finance). Not an official company filing. Operating cash flow not reported |
| K-IFRS 1007, Korean GAAP, IFRS 18 | Paragraph numbers not used. Check current text and Korean applicability dates with the Korea Accounting Standards Board |

## Notice

- This page is for education and is not tax, accounting or investment advice.
- The slider values in ②, the mistake simulation in ⑨, the draft values in the showdown, and the cash runway (7.7 months) are explanatory calculations. The direct method in ⑧ is a lecture reconstruction not in the disclosure (it assumes other receivables are part of customer cash).
- The names, settings and artwork of the characters (Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot) belong to the rights holder Ahn Sangsun and may not be used without permission. AbaBot is a lab character and its in-story lines are metaphors only.

© 2026 Ahn Sangsun · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 现金流量表实验室——从直接法、间接法到生成式 AI 检验

**会计·财务分析实验室 10-1** · 撰稿 · 安相善（M-Robo 公司 CEO） · 2026-11-06

▶ 打开页面：https://adminmrobo.github.io/cashflow-lab/index.zh.html

由博士、助手 Haru、果蝇研究员、算盘宝共同进行的单页讲解。以韩文会计科目名称为基础，用**直接法与间接法**两种路径计算现金流量表，用真实披露案例解读“亏损公司的现金”，再将编制原则转为**提示词**，用披露数据对生成式 AI 编写的 **Python 代码**进行**检验**。

> 核心问题：损失581亿韩元，现金为何增加了186亿韩元？

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会自动切换到对应语言版本。若直接通过译文地址访问，则保持该版本。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 本文内容

| 部分 | 栏目 | 内容 | 资料 |
|---|---|---|---|
| 第一部分 | ① 恒等式 | 期末 − 期初 = 经营 + 投资 + 筹资 | SG化学 (株) 2014（第 10 周示例） |
| | ② 直接法 | 按项目统计实际现金——调节余额的旋钮 | SG化学 |
| | ③ 间接法 | 净利润 170 → 经营现金 270，五个步骤 | 首尔 (株) 2014 |
| | ④ 案例 | 净亏损581.2亿，经营现金−511.6亿，筹资+786.2亿 | Wrtn Technologies (株) 2025 审计报告（DART，2026-04-14） |
| | ⑤ 比较 | 净损失中现金损失的比例——公允价值评估损失的影响 | OpenAI·Anthropic（报道·第三方分析） |
| 第二部分 | ⑥ 原则 | 现金流量表编制的八项原则 | K-IFRS 第 1007 号，企业会计准则 |
| | ⑦ 提示词 | 原则 + 检验 A~E + 输出格式 | `code/prompt_cashflow.md` |
| | ⑧ AI 代码 | 用通俗语言解读生成式 AI 编写的 pandas 代码 | `code/wrtn_cashflow.py` |
| | ⑨ 检验 | 开启四种常见错误，观察检验能否捕捉 | 披露数据 |
| | 对决 | 仅依据资产负债表的AI初稿（−507.5亿） vs 与公告对照的核验（−511.6亿） | |

最后是**知识索引**（搜索·关系图）和**本体·文献包**（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS，ZIP）。

## 仓库结构

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## 上传至 GitHub

**通过网页上传：** 新建仓库后，点击 *Add file → Upload files*，将本文件夹中的所有文件和文件夹拖入。`index.html` 与 `README.md` 必须位于仓库根目录。同时上传隐藏文件 `.nojekyll`。

**通过命令行上传：**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## 通过 GitHub Pages 打开

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1~2 分钟后即可在 **https://adminmrobo.github.io/cashflow-lab/** 访问。
3. 确定许可协议后，在 `tools/kg_data.py` 的 `META` 中填写 `license`，再运行 `python tools/build.py` 重新生成（会写入文献包的引用信息）。

页面无需外部脚本即可运行。唯一的外部请求是字体（IBM Plex Sans KR），不使用浏览器存储或 Cookie。

## 运行代码

在 Colab 新单元格中粘贴 `code/wrtn_cashflow.py` 全文并运行。数据已内置于代码中，无需额外文件。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

若要用其他公司尝试，请将该公司审计报告中的资产负债表、利润表和现金流量表粘贴到 `code/prompt_cashflow.md` 的提示词中。AI 生成的代码**必须先通过检验 A~E** 才能使用。

## 重新生成页面

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 来源与核实状态

| 资料 | 状态 |
|---|---|
| Wrtn Technologies (株) 第 5 期审计报告，大洲会计师事务所，DART 2026-04-14 | 直接取自原始 PDF。企业会计准则，审计意见为标准无保留意见。前期（2024）财务报表未经审计 |
| 第 10 周讲义《现金流量表与财务分析》 | 直接取自原文 |
| Anthropic 2025 年数据 | 据 2026-10-26 提交的 S-1 报道的第三方分析（sec-api.io，Cestrian）。SEC 原文未核实 |
| OpenAI 2025 年数据 | 据 FT 核实泄露审计财务报表的报道（CleanTechnica、Yahoo Finance）。非公司官方披露。未报道经营现金流 |
| K-IFRS 第 1007 号、企业会计准则、IFRS 18 | 不使用段落编号。现行条文及在韩国的适用时点请向韩国会计准则委员会确认 |

## 提示

- 本页面仅供教学，不构成税务、会计或投资建议。
- ② 滑块数值、⑨ 错误模拟、对决中的初稿数值、现金跑道（7.7 个月）均为说明性计算。⑧ 直接法为披露数据中没有的教学性重构（假设将应收款项计入客户现金）。
- 角色（博士、助手 Haru、果蝇研究员、算盘宝）的名称、设定和插画均归版权所有人安相善所有，未经许可不得使用。算盘宝为实验室角色，剧中台词仅为比喻。

© 2026 安相善 (Ahn Sangsun) · [自我介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# キャッシュフロー計算書の研究室 — 直接法・間接法から生成AIの検算まで

**会計・財務分析の研究室 10-1** · 執筆 · アン・サンソン（(株)M-Robo 代表） · 2026-11-06

▶ ページを見る: https://adminmrobo.github.io/cashflow-lab/index.ja.html

博士・助手のハル・ショウジョウバエ研究員・アバボットが進める一ページの解説です。勘定科目を韓国語のまま使い、キャッシュフロー計算書を**直接法と間接法**の二つの道で計算し、実際の開示事例で「損失の会社の現金」を読み、作成の原則を**プロンプト**にして、生成AIが書いた**Pythonコード**を開示の数字で**検算**します。

> Core question: the loss is 58.1 billion won, so why did cash rise by 18.6 billion won?

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方: 画面上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語ならその言語版へ移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開く。
- 言語版のファイルは `名前.言語コード.html` の形。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 何を扱うか

| 部 | 段 | 内容 | 資料 |
|---|---|---|---|
| 第1部 | ① 等式 | 期末 − 期首 = 営業 + 投資 + 財務 | (株)SG化学 2014（第10週の例題） |
| | ② 直接法 | 項目別の実際の現金 — 残高を動かして見る調整器 | SG化学 |
| | ③ 間接法 | 当期純利益170 → 営業現金270、五段階 | ソウル(株) 2014 |
| | ④ 事例 | Net loss 58.12 billion won, operating cash −51.16 billion won, financing +78.62 billion won | (株)ウィットンテクノロジーズ 2025 監査報告書（DART、2026-04-14） |
| | ⑤ 比較 | 純損失のうち現金の損失の割合 — 公正価値評価損の効果 | オープンAI・Anthropic（報道・第三者分析） |
| 第2部 | ⑥ 原則 | キャッシュフロー計算書の作成原則八つ | K-IFRS第1007号、一般企業会計基準 |
| | ⑦ プロンプト | 原則 + 検算A〜E + 出力形式 | `code/prompt_cashflow.md` |
| | ⑧ AIのコード | 生成AIが書いたpandasのコードを人の言葉で読む | `code/wrtn_cashflow.py` |
| | ⑨ 検算 | よくある誤り四つをオンにして、検算が捕まえるか見る | 開示の数字 |
| | 対決 | AI draft from balance sheet alone (−50.75 billion won) vs reported-figure cross-check (−51.16 billion won) | |

最後に**知識索引**（検索・関係マップ）と**オントロジー・書誌パッケージ**（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS、ZIP）があります。

## リポジトリの構成

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubにアップロードする

**Webからアップロードする場合:** 新しいリポジトリを作り、*Add file → Upload files*でこのフォルダ内のすべてのファイル・フォルダをドラッグ＆ドロップします。`index.html`と`README.md`がリポジトリの一番上にある必要があります。隠しファイル`.nojekyll`も一緒にアップロードします。

**コマンドラインでアップロードする場合:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pagesで開く

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1〜2分後に **https://adminmrobo.github.io/cashflow-lab/** で開けます。
3. ライセンスを決めたら、`tools/kg_data.py`の`META`に`license`を記入し、`python tools/build.py`で再生成します（パッケージの引用情報に入ります）。

ページは外部スクリプトなしで動作します。外部リクエストはフォント（IBM Plex Sans KR）一つだけで、ブラウザのストレージやCookieは使いません。

## コードの実行

Colabの新しいセルに`code/wrtn_cashflow.py`の全文を貼り付けて実行します。資料はコードに含まれているのでファイルは不要です。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

別の会社で試すには、`code/prompt_cashflow.md`のプロンプトに、その会社の監査報告書の財政状態計算書・損益計算書・キャッシュフロー計算書を貼り付けてください。AIが作ったコードは**必ず検算A〜Eを通してから**使います。

## ページを再生成する

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 出典と確認状況

| 資料 | 状態 |
|---|---|
| (株)ウィットンテクノロジーズ 第5期監査報告書、大朱会計法人、DART 2026-04-14 | 原文PDFから直接転記。一般企業会計基準、監査意見は適正。前期（2024）の財務諸表は監査を受けていない |
| 第10週の講義資料「キャッシュフロー計算書と財務分析」 | 原文から直接転記 |
| Anthropic 2025の数字 | 2026-10-26の提出として報道されたS-1を引用した第三者分析（sec-api.io、Cestrian）。SEC原文は未確認 |
| OpenAI 2025の数字 | 流出した監査財務諸表をFTが検証したという報道（CleanTechnica、Yahoo Finance）。会社の公式開示ではない。営業現金フローは報道されていない |
| K-IFRS第1007号、一般企業会計基準、IFRS 18 | 段落番号は書かない。現行条文と国内適用時点は韓国会計基準院で確認 |

## お知らせ

- このページは教育用であり、税務・会計・投資の助言ではありません。
- ②のスライダーの値、⑨の誤りシミュレーション、対決の初稿の値、キャッシュ・ランウェイ（7.7か月）は説明用の計算です。⑧の直接法は開示にない講義用の再構成です（未収金を顧客からの現金に入れる仮定）。
- キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット）の名前・設定・絵は著作権者アン・サンソンに帰属し、許可なく使用できません。アバボットは研究室のキャラクターで、劇中の台詞は比喩にすぎません。

© 2026 アン・サンソン (Ahn Sangsun) · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Pul oqimi hisoboti laboratoriyasi — toʻgʻridan-toʻgʻri va bilvosita usul, generativ AI tekshiruvigacha

**Moliya va hisobot tadqiqoti 10-1** · Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-06

▶ Sahifani koʻrish: https://adminmrobo.github.io/cashflow-lab/index.uz.html

Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot taqdim etgan bir sahifali tahlil. Hisob moddalari koreyscha nomlari bilan qolgan holda pul oqimi hisobotini **toʻgʻridan-toʻgʻri va bilvosita usul** bilan hisoblaymiz, haqiqiy oshkora misolda "zararli kompaniya pulini" oʻqiymiz, keyin tamoyillarni **prompt** ga aylantirib, generativ AI yozgan **Python kodini** oshkora raqamlar bilan **tekshiramiz**.

> 핵심 질문: 손실이 581억 원인데, 현금은 왜 186억 원 늘었을까?

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilida koʻriladi.

- Tanlash: sahifaning eng yuqoridagi menyudagi 🌐 til tanlash katakchasi yoki pastki oʻng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nima haqida

| qism | boʻlim | Mazmun | Ma'lumot |
|---|---|---|---|
| 1-qism | ① Ayniyat | Oxirgi − boshlangʻich = operatsion + investitsiya + moliyaviy | (Qisqa) SG kimyo 2014 (10-hafta misoli) |
| | ② Toʻgʻridan-toʻgʻri usul | Har bir modda boʻyicha haqiqiy pul — qoldiqlarni surib koʻring | SG kimyo |
| | ③ Bilvosita usul | Sof foyda 170 → operatsion pul 270, besh pogʻona | Seul (Qisqa) 2014 |
| | ④ Misol | 순손실 581.2억, 영업현금 −511.6억, 재무 +786.2억 | (Qisqa) Wrtn Technologies 2025 auditorlik hisobot (DART, 2026-04-14) |
| | ⑤ Solishtirish | Sof zarardagi haqiqiy pul zarari ulushi — adolatli qiymat baholash zararining taʼsiri | OpenAI·Anthropic (xabarlar·uchinchi tomon tahlili) |
| 2-qism | ⑥ Tamoyil | Pul oqimi hisobotini tuzish tamoyillari — sakkiz band | K-IFRS 1007, Umumiy buxgalteriya standarti |
| | ⑦ Prompt | Tamoyil + tekshiruv A~E + chiqish shakli | `code/prompt_cashflow.md` |
| | ⑧ AI kodi | Generativ AI yozgan pandas kodini odamcha oʻqish | `code/wrtn_cashflow.py` |
| | ⑨ Tekshiruv | Keng tarqalgan toʻrt xatoni yoqib, tekshiruv ushlashini koʻring | Oshkora raqamlar |
| | Bahs | 재무상태표만 본 AI 초안(−507.5억) vs 공시 대조 검산(−511.6억) | |

Oxirida **Bilimlar indeksi** (qidiruv va aloqa xaritasi) va **ontologiya va bibliografiya toʻplami** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP) bor.

## Repozitoriy tuzilishi

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubga joylash

**Veb orqali:** yangi repozitoriy yarating, *Add file → Upload files* orqali bu papkadagi barcha fayl va papkalarni torting. `index.html` va `README.md` repozitoriy yuqorisida boʻlishi kerak. Yashirin `.nojekyll` faylini ham qoʻshing.

**Buyruq satri orqali:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pages bilan ochish

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1–2 daqiqadan keyin **https://adminmrobo.github.io/cashflow-lab/** da ochiladi.
3. Litsenziya tanlangach, `tools/kg_data.py` dagi `META` ga `license` yozing va `python tools/build.py` bilan qayta yarating (toʻplamning iqtibos maʼlumotiga kiradi).

Sahifa tashqi skriptlarsiz ishlaydi. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun, brauzer xotirasi va cookie ishlatilmaydi.

## Kodni ishga tushirish

Colab yangi katakchasiga `code/wrtn_cashflow.py` ni toʻliq qoʻyib ishga tushiring. Maʼlumot kod ichida, fayl kerak emas.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Boshqa kompaniyada sinash uchun `code/prompt_cashflow.md` promptiga oʻsha kompaniyaning auditorlik hisobotidagi balans, foyda-zarar va pul oqimi hisobotini qoʻying. AI yozgan kod **avval A~E tekshiruvlaridan oʻtishi shart**.

## Sahifani qayta yaratish

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Manba va tekshirish holati

| Ma'lumot | Holat |
|---|---|
| Wrtn Technologies 5-yil auditorlik hisoboti, Daeju buxgalteriya firmasi, DART 2026-04-14 | Asl PDF dan toʻgʻridan-toʻgʻri koʻchirilgan. Umumiy buxgalteriya standarti, auditorlik xulosasi toʻgʻri. Oʻtgan yil (2024) hisoboti auditdan oʻtmagan |
| 10-hafta maʼruza materiali «Pul oqimi hisoboti va moliyaviy tahlil» | Asl matndan toʻgʻridan-toʻgʻri |
| Anthropic 2025 raqamlari | 2026-10-26 da topshirilgan S-1 ga asoslangan uchinchi tomon tahlili (sec-api.io, Cestrian). SEC asl matni tekshirilmagan |
| OpenAI 2025 raqamlari | Sizib chiqqan auditorlik moliyaviy hisobotni FT tekshirgani haqida xabar (CleanTechnica, Yahoo Finance). Kompaniyaning rasmiy hisoboti emas. Operatsion pul oqimi xabar qilinmagan |
| K-IFRS 1007, Umumiy buxgalteriya standarti, IFRS 18 | Band raqamlari yozilmagan. Joriy modda va Koreyada qoʻllanish sanasi Koreya buxgalteriya standartlari kengashida tekshiriladi |

## Ogohlantirish

- Bu sahifa taʼlim uchun, soliq, buxgalteriya yoki investitsiya maslahati emas.
- ② slayder qiymatlari, ⑨ xato simulyatsiyasi, bahsdagi AI qoralama qiymatlari va pul zaxirasi davri (7.7 oy) tushuntirish uchun hisob. ⑧ toʻgʻridan-toʻgʻri usul oshkorada yoʻq, dars uchun qayta qurilgan (debitorlik mijoz pulida deb faraz qilingan).
- Qahramonlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) nomi, sozlamasi va rasmlari muallif Ahn Sangsunga tegishli, ruxsatsiz ishlatib boʻlmaydi. AbaBot laboratoriya qahramoni, sahnadagi gaplar faqat taqqoslash.

© 2026 Ahn Sangsun · [Haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория отчёта о движении денег — от прямого и косвенного метода до проверки кода ИИ

**Лаборатория финансового анализа 10-1** · Автор: Ан Санъсун (генеральный директор M-Robo) · 2026-11-06

▶ Открыть страницу: https://adminmrobo.github.io/cashflow-lab/index.ru.html

Это одностраничный разбор, который ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Статьи называются по-корейски, и цифры считаются **прямым и косвенным методом**. Затем на реальном примере разбирается «компания с убытком и деньгами», а принципы составления превращаются в **промпт**, и код на **Python**, который написал ИИ, **проверяется** по данным отчётности.

> 핵심 질문: 손실이 581억 원인데, 현금은 왜 186억 원 늘었을까?

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню откройте список языков 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается сразу.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что здесь разбирается

| Часть | Раздел | Содержание | Материалы |
|---|---|---|---|
| Часть 1 | ① Тождество | Конец − начало = операционная + инвестиционная + финансовая | SG Chemical 2014 (пример 10-й недели) |
| | ② Прямой метод | Реальные деньги по статьям — регулятор, который двигает остатки | SG Chemical |
| | ③ Косвенный метод | Чистая прибыль 170 → денежный поток 270, пять ступеней | Seoul Co. 2014 |
| | ④ Пример | 순손실 581.2억, 영업현금 −511.6억, 재무 +786.2억 | Wrtn Technologies 2025, аудиторское заключение (DART, 2026-04-14) |
| | ⑤ Сравнение | Доля реального оттока денег от чистого убытка — эффект переоценки по справедливой стоимости | OpenAI и Anthropic (публикации и аналитика третьих сторон) |
| Часть 2 | ⑥ Принципы | Восемь принципов составления отчёта о движении денег | K-IFRS 1007, ОСБУ |
| | ⑦ Промпт | Принципы + проверки A–E + формат вывода | `code/prompt_cashflow.md` |
| | ⑧ Код ИИ | Разбор на понятном языке pandas-кода, который написал ИИ | `code/wrtn_cashflow.py` |
| | ⑨ Проверка | Включите четыре типичные ошибки и посмотрите, поймает ли их проверка | Цифры отчётности |
| | Дуэль | 재무상태표만 본 AI 초안(−507.5억) vs 공시 대조 검산(−511.6억) | |

В конце есть **индекс знаний** (поиск и карта связей) и **пакет онтологии и библиографии** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Структура репозитория

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Загрузка на GitHub

**Через веб-интерфейс:** создайте новый репозиторий и в *Add file → Upload files* перетащите все файлы и папки этой директории. `index.html` и `README.md` должны лежать в корне. Также загрузите скрытый файл `.nojekyll`.

**Через командную строку:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Открыть через GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Через 1–2 минуты страница откроется по адресу **https://adminmrobo.github.io/cashflow-lab/**.
3. Когда выберете лицензию, заполните `license` в `META` в `tools/kg_data.py` и пересоберите командой `python tools/build.py` (она попадёт в цитирование в пакете).

Страница работает без внешних скриптов. Единственный внешний запрос — шрифт (IBM Plex Sans KR); браузерное хранилище и cookie не используются.

## Запуск кода

Вставьте весь `code/wrtn_cashflow.py` в новую ячейку Colab и запустите. Данные уже внутри кода, файлы не нужны.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Чтобы попробовать другую компанию, вставьте в промпт из `code/prompt_cashflow.md` баланс, отчёт о прибылях и убытках и отчёт о движении денег из аудиторского заключения этой компании. Код, созданный ИИ, **используйте только после прохождения проверок A–E**.

## Пересборка страницы

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Источники и статус проверки

| Материалы | Статус |
|---|---|
| Wrtn Technologies, отчётность пятого года, аудит Daejoo, DART 2026-04-14 | Перенесено непосредственно из PDF. Общие стандарты бухгалтерского учёта, аудиторское мнение — безусловно положительное. Данные 2024 года не аудированы |
| Материалы 10-й недели «Отчёт о движении денег и финансовый анализ» | Перенесено непосредственно из первоисточника |
| Цифры Anthropic за 2025 | Аналитика третьей стороны (sec-api.io, Cestrian) со ссылкой на S-1, поданный 2026-10-26. Первоисточник SEC не проверен |
| Цифры OpenAI за 2025 | Сообщение о проверке FT утёкшей аудированной отчётности (CleanTechnica, Yahoo Finance). Не официальная публикация компании. Операционный денежный поток не опубликован |
| K-IFRS 1007, ОСБУ, IFRS 18 | Номера пунктов не указаны. Действующие редакции и даты применения уточнять у национального регулятора |

## Уведомление

- Эта страница предназначена для обучения и не является налоговой, бухгалтерской или инвестиционной консультацией.
- Значения ползунка ②, моделирование ошибки ⑨, начальные значения черновика в дуэли и запас денежного прочности (7,7 месяца) — учебные расчёты. Прямой метод ⑧ — учебная реконструкция, которой нет в отчётности (предполагается, что дебиторка входит в деньги от клиентов).
- Имена, сеттинг и изображения персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот) принадлежат автору Ан Санъсуну; без разрешения их использовать нельзя. АбаБот — персонаж лаборатории, реплики в сценах — метафоры.

© 2026 Ан Санъсун (Ahn Sangsun) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng nghiên cứu báo cáo lưu chuyển tiền tệ — từ phương pháp trực tiếp, gián tiếp đến kiểm tra mã AI sinh ra

**Phòng nghiên cứu Kế toán·Phân tích tài chính 10-1** · Bài viết · Ahn Sangsun (Giám đốc M-Robo) · 06/11/2026

▶ Xem trang: https://adminmrobo.github.io/cashflow-lab/index.vi.html

Bài giải thích một trang do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Tính báo cáo lưu chuyển tiền tệ theo **phương pháp trực tiếp và gián tiếp**, đọc "công ty lỗ mà tiền vẫn tăng" qua ví dụ thực tế, và chuyển nguyên tắc lập báo cáo thành **prompt** để **kiểm tra** mã **Python** AI sinh ra bằng số liệu công bố.

> Câu hỏi cốt lõi: lỗ 58.1 tỷ won, vậy vì sao tiền mặt lại tăng 18.6 tỷ won?

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản dịch đó. Khi mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung

| Phần | Mục | Nội dung | Tài liệu |
|---|---|---|---|
| Phần 1 | ① Đẳng thức | Cuối kỳ − Đầu kỳ = Kinh doanh + Đầu tư + Tài chính | SG Chemical 2014 (ví dụ tuần 10) |
| | ② Phương pháp trực tiếp | Tiền thực tế theo từng khoản — thanh điều chỉnh số dư | SG Chemical |
| | ③ Phương pháp gián tiếp | Lợi nhuận sau thuế 170 → tiền thuần HĐKD 270, năm bước | Seoul Co., Ltd. 2014 |
| | ④ Ví dụ | 순손실 581.2억, 영업현금 −511.6억, 재무 +786.2억 | RuttenTech Technologies Co., Ltd. báo cáo kiểm toán 2025 (DART, 14/04/2026) |
| | ⑤ So sánh | Tỷ lệ tiền thực sự mất trong lỗ ròng — tác động của lỗ đánh giá giá trị hợp lý | OpenAI·Anthropic (báo chí·phân tích bên thứ ba) |
| Phần 2 | ⑥ Nguyên tắc | Tám nguyên tắc lập báo cáo lưu chuyển tiền tệ | K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp |
| | ⑦ Prompt | Nguyên tắc + kiểm tra A~E + định dạng đầu ra | `code/prompt_cashflow.md` |
| | ⑧ Mã AI | Đọc mã pandas do AI sinh ra bằng ngôn ngữ thường | `code/wrtn_cashflow.py` |
| | ⑨ Kiểm tra | Bật bốn lỗi thường gặp để xem kiểm tra có phát hiện không | Số liệu công bố |
| | Đối đầu | Bản nháp của AI chỉ nhìn bảng cân đối kế toán (−507.5 trăm triệu won) so với kiểm tra đối chiếu số công bố (−511.6 trăm triệu won) | |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·bản đồ quan hệ) và **Gói bản thể học·thư mục** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP).

## Cấu trúc kho lưu trữ

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Đưa lên GitHub

**Tải lên qua web:** tạo kho mới và dùng *Add file → Upload files* để kéo thả toàn bộ tệp và thư mục trong thư mục này. `index.html` và `README.md` phải nằm ở đầu kho. Cũng tải lên tệp ẩn `.nojekyll`.

**Tải lên bằng dòng lệnh:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Mở bằng GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Sau 1–2 phút có thể mở tại **https://adminmrobo.github.io/cashflow-lab/**.
3. Khi quyết định giấy phép, điền `license` vào `META` trong `tools/kg_data.py` rồi chạy lại `python tools/build.py` (thông tin này sẽ vào phần trích dẫn của gói tài liệu).

Trang chạy không cần script bên ngoài. Chỉ có một yêu cầu bên ngoài là phông chữ (IBM Plex Sans KR), không dùng bộ nhớ trình duyệt hay cookie.

## Chạy mã

Dán toàn bộ `code/wrtn_cashflow.py` vào ô mới trong Colab rồi chạy. Dữ liệu đã nằm trong mã nên không cần tệp nào khác.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Muốn thử với công ty khác, dán báo cáo tình hình tài chính, kết quả kinh doanh và lưu chuyển tiền tệ từ báo cáo kiểm toán của công ty đó vào prompt trong `code/prompt_cashflow.md`. Mã AI tạo ra **phải vượt qua kiểm tra A~E** rồi mới dùng.

## Tạo lại trang

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Nguồn và trạng thái kiểm tra

| Tài liệu | Trạng thái |
|---|---|
| Báo cáo kiểm toán năm thứ 5 của RuttenTech Technologies Co., Ltd., Daejoo Accounting Corp., DART 14/04/2026 | Chép trực tiếp từ bản PDF gốc. Chuẩn mực kế toán doanh nghiệp, ý kiến kiểm toán chấp nhận. Báo cáo tài chính kỳ trước (2024) chưa được kiểm toán |
| Giáo trình tuần 10 "Báo cáo lưu chuyển tiền tệ và phân tích tài chính" | Chép từ bản gốc |
| Số liệu Anthropic 2025 | Phân tích bên thứ ba trích S-1 được báo cáo nộp ngày 26/10/2026 (sec-api.io, Cestrian). Chưa xác nhận bản gốc SEC |
| Số liệu OpenAI 2025 | Báo chí (CleanTechnica, Yahoo Finance) đưa tin FT đã xác minh báo cáo tài chính kiểm toán bị rò rỉ. Không phải công bố chính thức. Chưa có dòng tiền từ hoạt động kinh doanh |
| K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp, IFRS 18 | Không ghi số đoạn. Kiểm tra quy định hiện hành và thời điểm áp dụng tại Hàn Quốc với Ủy ban chuẩn mực kế toán |

## Thông báo

- Trang này chỉ phục vụ giáo dục, không phải tư vấn thuế, kế toán hay đầu tư.
- Giá trị thanh trượt ②, mô phỏng lỗi ⑨, giá trị bản nháp trong trận đối đầu và thời gian sống của tiền (7,7 tháng) chỉ là phép tính minh họa. Phương pháp trực tiếp ⑧ là tái cấu trúc phục vụ bài giảng, không có trong báo cáo công bố (giả định khoản phải thu khác được tính vào tiền thu từ khách hàng).
- Tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot) thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa được phép. AbaBot là nhân vật của phòng nghiên cứu, lời thoại trong truyện chỉ là ví von.

© 2026 Ahn Sangsun · [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория отчёта о движении денег — от прямого и косвенного метода до проверки кода ИИ

**Лаборатория финансового анализа 10-1** · Автор: Ан Санъсун (генеральный директор M-Robo) · 2026-11-06

▶ Открыть страницу: https://adminmrobo.github.io/cashflow-lab/index.ru.html

Это одностраничный разбор, который ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Статьи называются по-корейски, и цифры считаются **прямым и косвенным методом**. Затем на реальном примере разбирается «компания с убытком и деньгами», а принципы составления превращаются в **промпт**, и код на **Python**, который написал ИИ, **проверяется** по данным отчётности.

> 핵심 질문: 손실이 581억 원인데, 현금은 왜 186억 원 늘었을까?

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню откройте список языков 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается сразу.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что здесь разбирается

| Часть | Раздел | Содержание | Материалы |
|---|---|---|---|
| Часть 1 | ① Тождество | Конец − начало = операционная + инвестиционная + финансовая | SG Chemical 2014 (пример 10-й недели) |
| | ② Прямой метод | Реальные деньги по статьям — регулятор, который двигает остатки | SG Chemical |
| | ③ Косвенный метод | Чистая прибыль 170 → денежный поток 270, пять ступеней | Seoul Co. 2014 |
| | ④ Пример | 순손실 581.2억, 영업현금 −511.6억, 재무 +786.2억 | Wrtn Technologies 2025, аудиторское заключение (DART, 2026-04-14) |
| | ⑤ Сравнение | Доля реального оттока денег от чистого убытка — эффект переоценки по справедливой стоимости | OpenAI и Anthropic (публикации и аналитика третьих сторон) |
| Часть 2 | ⑥ Принципы | Восемь принципов составления отчёта о движении денег | K-IFRS 1007, ОСБУ |
| | ⑦ Промпт | Принципы + проверки A–E + формат вывода | `code/prompt_cashflow.md` |
| | ⑧ Код ИИ | Разбор на понятном языке pandas-кода, который написал ИИ | `code/wrtn_cashflow.py` |
| | ⑨ Проверка | Включите четыре типичные ошибки и посмотрите, поймает ли их проверка | Цифры отчётности |
| | Дуэль | 재무상태표만 본 AI 초안(−507.5억) vs 공시 대조 검산(−511.6억) | |

В конце есть **индекс знаний** (поиск и карта связей) и **пакет онтологии и библиографии** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Структура репозитория

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Загрузка на GitHub

**Через веб-интерфейс:** создайте новый репозиторий и в *Add file → Upload files* перетащите все файлы и папки этой директории. `index.html` и `README.md` должны лежать в корне. Также загрузите скрытый файл `.nojekyll`.

**Через командную строку:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Открыть через GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Через 1–2 минуты страница откроется по адресу **https://adminmrobo.github.io/cashflow-lab/**.
3. Когда выберете лицензию, заполните `license` в `META` в `tools/kg_data.py` и пересоберите командой `python tools/build.py` (она попадёт в цитирование в пакете).

Страница работает без внешних скриптов. Единственный внешний запрос — шрифт (IBM Plex Sans KR); браузерное хранилище и cookie не используются.

## Запуск кода

Вставьте весь `code/wrtn_cashflow.py` в новую ячейку Colab и запустите. Данные уже внутри кода, файлы не нужны.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Чтобы попробовать другую компанию, вставьте в промпт из `code/prompt_cashflow.md` баланс, отчёт о прибылях и убытках и отчёт о движении денег из аудиторского заключения этой компании. Код, созданный ИИ, **используйте только после прохождения проверок A–E**.

## Пересборка страницы

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Источники и статус проверки

| Материалы | Статус |
|---|---|
| Wrtn Technologies, отчётность пятого года, аудит Daejoo, DART 2026-04-14 | Перенесено непосредственно из PDF. Общие стандарты бухгалтерского учёта, аудиторское мнение — безусловно положительное. Данные 2024 года не аудированы |
| Материалы 10-й недели «Отчёт о движении денег и финансовый анализ» | Перенесено непосредственно из первоисточника |
| Цифры Anthropic за 2025 | Аналитика третьей стороны (sec-api.io, Cestrian) со ссылкой на S-1, поданный 2026-10-26. Первоисточник SEC не проверен |
| Цифры OpenAI за 2025 | Сообщение о проверке FT утёкшей аудированной отчётности (CleanTechnica, Yahoo Finance). Не официальная публикация компании. Операционный денежный поток не опубликован |
| K-IFRS 1007, ОСБУ, IFRS 18 | Номера пунктов не указаны. Действующие редакции и даты применения уточнять у национального регулятора |

## Уведомление

- Эта страница предназначена для обучения и не является налоговой, бухгалтерской или инвестиционной консультацией.
- Значения ползунка ②, моделирование ошибки ⑨, начальные значения черновика в дуэли и запас денежного прочности (7,7 месяца) — учебные расчёты. Прямой метод ⑧ — учебная реконструкция, которой нет в отчётности (предполагается, что дебиторка входит в деньги от клиентов).
- Имена, сеттинг и изображения персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот) принадлежат автору Ан Санъсуну; без разрешения их использовать нельзя. АбаБот — персонаж лаборатории, реплики в сценах — метафоры.

© 2026 Ан Санъсун (Ahn Sangsun) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Cash Flow Statement Lab — from direct and indirect methods to a generative AI check

**Accounting and financial analysis lab 10-1** · Article · Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-06

▶ View the page: https://adminmrobo.github.io/cashflow-lab/index.en.html

A single-page explainer hosted by Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot. It keeps account names in Korean while building the cash flow statement by the **direct method and the indirect method**, reads a real disclosure of a "loss-making company's cash," then turns the preparation principles into a **prompt**, and **checks** the **Python code** written by generative AI against the disclosed figures.

> Key question: the net loss is 58.1 billion won, so why did cash rise 18.6 billion won?

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if your browser language is supported, you are moved to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (and so on) at the end of the address to open that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## What it covers

| Parts | Sections | Content | Material |
|---|---|---|---|
| Part 1 | ① Identity | Ending − beginning = operating + investing + financing | SG Chemical (Inc.) 2014 (Week 10 example) |
| | ② Direct method | Actual cash by item — a control you adjust by moving the balances | SG Chemical |
| | ③ Indirect method | Net income 170 → operating cash 270, five steps | Seoul Inc. 2014 |
| | ④ Case study | Net loss 58.12 billion, operating cash −51.16 billion, financing +78.62 billion | Wrtn Technologies Inc. 2025 audit report (DART, 2026-04-14) |
| | ⑤ Comparison | Share of the net loss that is actual cash loss — the effect of fair value losses | OpenAI and Anthropic (reports and third-party analysis) |
| Part 2 | ⑥ Principles | Eight principles for preparing the cash flow statement | K-IFRS 1007, Korean GAAP |
| | ⑦ Prompt | Principles + checks A–E + output format | `code/prompt_cashflow.md` |
| | ⑧ AI code | Reading the pandas code written by generative AI in plain language | `code/wrtn_cashflow.py` |
| | ⑨ Checks | Turn on four common mistakes and see whether the checks catch them | Disclosed figures |
| | Showdown | AI draft based only on the balance sheet (−50.75 billion) vs cross-check against published figures (−51.16 billion) | |

At the end: a **knowledge index** (search and relation map) and an **ontology & bibliography package** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Repository layout

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Upload to GitHub

**Uploading in the browser:** create a new repository and drag all files and folders in this folder into *Add file → Upload files*. `index.html` and `README.md` must be at the top level. Also upload the hidden file `.nojekyll`.

**From the command line:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Open with GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. After 1–2 minutes it opens at **https://adminmrobo.github.io/cashflow-lab/**.
3. Once you decide on a license, fill in `license` in `META` in `tools/kg_data.py` and rebuild with `python tools/build.py` (it goes into the package citation).

The page runs without external scripts. The only external request is the font (IBM Plex Sans KR), and it does not use browser storage or cookies.

## Run the code

Paste all of `code/wrtn_cashflow.py` into a new Colab cell and run it. The data is inside the code, so no file is needed.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

To try another company, paste the balance sheet, income statement and cash flow statement from that company's audit report into the prompt in `code/prompt_cashflow.md`. Use AI-generated code **only after it passes checks A–E**.

## Rebuild the page

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Sources and verification status

| Material | Status |
|---|---|
| Wrtn Technologies Inc. 5th-year audit report, Daejoo Accounting, DART 2026-04-14 | Transcribed directly from the original PDF. Korean GAAP, unqualified audit opinion. The prior-year (2024) statements were not audited |
| Week 10 lecture notes "Cash flow statement and financial analysis" | Transcribed from the original |
| Anthropic 2025 figures | Third-party analysis (sec-api.io, Cestrian) citing an S-1 reported as filed 2026-10-26. SEC original not checked |
| OpenAI 2025 figures | Reported by FT as verifying leaked audited financials (CleanTechnica, Yahoo Finance). Not an official company filing. Operating cash flow not reported |
| K-IFRS 1007, Korean GAAP, IFRS 18 | Paragraph numbers not used. Check current text and Korean applicability dates with the Korea Accounting Standards Board |

## Notice

- This page is for education and is not tax, accounting or investment advice.
- The slider values in ②, the mistake simulation in ⑨, the draft values in the showdown, and the cash runway (7.7 months) are explanatory calculations. The direct method in ⑧ is a lecture reconstruction not in the disclosure (it assumes other receivables are part of customer cash).
- The names, settings and artwork of the characters (Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot) belong to the rights holder Ahn Sangsun and may not be used without permission. AbaBot is a lab character and its in-story lines are metaphors only.

© 2026 Ahn Sangsun · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 现金流量表实验室——从直接法、间接法到生成式 AI 检验

**会计·财务分析实验室 10-1** · 撰稿 · 安相善（M-Robo 公司 CEO） · 2026-11-06

▶ 打开页面：https://adminmrobo.github.io/cashflow-lab/index.zh.html

由博士、助手 Haru、果蝇研究员、算盘宝共同进行的单页讲解。以韩文会计科目名称为基础，用**直接法与间接法**两种路径计算现金流量表，用真实披露案例解读“亏损公司的现金”，再将编制原则转为**提示词**，用披露数据对生成式 AI 编写的 **Python 代码**进行**检验**。

> 核心问题：损失581亿韩元，现金为何增加了186亿韩元？

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会自动切换到对应语言版本。若直接通过译文地址访问，则保持该版本。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 本文内容

| 部分 | 栏目 | 内容 | 资料 |
|---|---|---|---|
| 第一部分 | ① 恒等式 | 期末 − 期初 = 经营 + 投资 + 筹资 | SG化学 (株) 2014（第 10 周示例） |
| | ② 直接法 | 按项目统计实际现金——调节余额的旋钮 | SG化学 |
| | ③ 间接法 | 净利润 170 → 经营现金 270，五个步骤 | 首尔 (株) 2014 |
| | ④ 案例 | 净亏损581.2亿，经营现金−511.6亿，筹资+786.2亿 | Wrtn Technologies (株) 2025 审计报告（DART，2026-04-14） |
| | ⑤ 比较 | 净损失中现金损失的比例——公允价值评估损失的影响 | OpenAI·Anthropic（报道·第三方分析） |
| 第二部分 | ⑥ 原则 | 现金流量表编制的八项原则 | K-IFRS 第 1007 号，企业会计准则 |
| | ⑦ 提示词 | 原则 + 检验 A~E + 输出格式 | `code/prompt_cashflow.md` |
| | ⑧ AI 代码 | 用通俗语言解读生成式 AI 编写的 pandas 代码 | `code/wrtn_cashflow.py` |
| | ⑨ 检验 | 开启四种常见错误，观察检验能否捕捉 | 披露数据 |
| | 对决 | 仅依据资产负债表的AI初稿（−507.5亿） vs 与公告对照的核验（−511.6亿） | |

最后是**知识索引**（搜索·关系图）和**本体·文献包**（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS，ZIP）。

## 仓库结构

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## 上传至 GitHub

**通过网页上传：** 新建仓库后，点击 *Add file → Upload files*，将本文件夹中的所有文件和文件夹拖入。`index.html` 与 `README.md` 必须位于仓库根目录。同时上传隐藏文件 `.nojekyll`。

**通过命令行上传：**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## 通过 GitHub Pages 打开

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1~2 分钟后即可在 **https://adminmrobo.github.io/cashflow-lab/** 访问。
3. 确定许可协议后，在 `tools/kg_data.py` 的 `META` 中填写 `license`，再运行 `python tools/build.py` 重新生成（会写入文献包的引用信息）。

页面无需外部脚本即可运行。唯一的外部请求是字体（IBM Plex Sans KR），不使用浏览器存储或 Cookie。

## 运行代码

在 Colab 新单元格中粘贴 `code/wrtn_cashflow.py` 全文并运行。数据已内置于代码中，无需额外文件。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

若要用其他公司尝试，请将该公司审计报告中的资产负债表、利润表和现金流量表粘贴到 `code/prompt_cashflow.md` 的提示词中。AI 生成的代码**必须先通过检验 A~E** 才能使用。

## 重新生成页面

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 来源与核实状态

| 资料 | 状态 |
|---|---|
| Wrtn Technologies (株) 第 5 期审计报告，大洲会计师事务所，DART 2026-04-14 | 直接取自原始 PDF。企业会计准则，审计意见为标准无保留意见。前期（2024）财务报表未经审计 |
| 第 10 周讲义《现金流量表与财务分析》 | 直接取自原文 |
| Anthropic 2025 年数据 | 据 2026-10-26 提交的 S-1 报道的第三方分析（sec-api.io，Cestrian）。SEC 原文未核实 |
| OpenAI 2025 年数据 | 据 FT 核实泄露审计财务报表的报道（CleanTechnica、Yahoo Finance）。非公司官方披露。未报道经营现金流 |
| K-IFRS 第 1007 号、企业会计准则、IFRS 18 | 不使用段落编号。现行条文及在韩国的适用时点请向韩国会计准则委员会确认 |

## 提示

- 本页面仅供教学，不构成税务、会计或投资建议。
- ② 滑块数值、⑨ 错误模拟、对决中的初稿数值、现金跑道（7.7 个月）均为说明性计算。⑧ 直接法为披露数据中没有的教学性重构（假设将应收款项计入客户现金）。
- 角色（博士、助手 Haru、果蝇研究员、算盘宝）的名称、设定和插画均归版权所有人安相善所有，未经许可不得使用。算盘宝为实验室角色，剧中台词仅为比喻。

© 2026 安相善 (Ahn Sangsun) · [自我介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# キャッシュフロー計算書の研究室 — 直接法・間接法から生成AIの検算まで

**会計・財務分析の研究室 10-1** · 執筆 · アン・サンソン（(株)M-Robo 代表） · 2026-11-06

▶ ページを見る: https://adminmrobo.github.io/cashflow-lab/index.ja.html

博士・助手のハル・ショウジョウバエ研究員・アバボットが進める一ページの解説です。勘定科目を韓国語のまま使い、キャッシュフロー計算書を**直接法と間接法**の二つの道で計算し、実際の開示事例で「損失の会社の現金」を読み、作成の原則を**プロンプト**にして、生成AIが書いた**Pythonコード**を開示の数字で**検算**します。

> Core question: the loss is 58.1 billion won, so why did cash rise by 18.6 billion won?

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方: 画面上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語ならその言語版へ移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開く。
- 言語版のファイルは `名前.言語コード.html` の形。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 何を扱うか

| 部 | 段 | 内容 | 資料 |
|---|---|---|---|
| 第1部 | ① 等式 | 期末 − 期首 = 営業 + 投資 + 財務 | (株)SG化学 2014（第10週の例題） |
| | ② 直接法 | 項目別の実際の現金 — 残高を動かして見る調整器 | SG化学 |
| | ③ 間接法 | 当期純利益170 → 営業現金270、五段階 | ソウル(株) 2014 |
| | ④ 事例 | Net loss 58.12 billion won, operating cash −51.16 billion won, financing +78.62 billion won | (株)ウィットンテクノロジーズ 2025 監査報告書（DART、2026-04-14） |
| | ⑤ 比較 | 純損失のうち現金の損失の割合 — 公正価値評価損の効果 | オープンAI・Anthropic（報道・第三者分析） |
| 第2部 | ⑥ 原則 | キャッシュフロー計算書の作成原則八つ | K-IFRS第1007号、一般企業会計基準 |
| | ⑦ プロンプト | 原則 + 検算A〜E + 出力形式 | `code/prompt_cashflow.md` |
| | ⑧ AIのコード | 生成AIが書いたpandasのコードを人の言葉で読む | `code/wrtn_cashflow.py` |
| | ⑨ 検算 | よくある誤り四つをオンにして、検算が捕まえるか見る | 開示の数字 |
| | 対決 | AI draft from balance sheet alone (−50.75 billion won) vs reported-figure cross-check (−51.16 billion won) | |

最後に**知識索引**（検索・関係マップ）と**オントロジー・書誌パッケージ**（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS、ZIP）があります。

## リポジトリの構成

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubにアップロードする

**Webからアップロードする場合:** 新しいリポジトリを作り、*Add file → Upload files*でこのフォルダ内のすべてのファイル・フォルダをドラッグ＆ドロップします。`index.html`と`README.md`がリポジトリの一番上にある必要があります。隠しファイル`.nojekyll`も一緒にアップロードします。

**コマンドラインでアップロードする場合:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pagesで開く

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1〜2分後に **https://adminmrobo.github.io/cashflow-lab/** で開けます。
3. ライセンスを決めたら、`tools/kg_data.py`の`META`に`license`を記入し、`python tools/build.py`で再生成します（パッケージの引用情報に入ります）。

ページは外部スクリプトなしで動作します。外部リクエストはフォント（IBM Plex Sans KR）一つだけで、ブラウザのストレージやCookieは使いません。

## コードの実行

Colabの新しいセルに`code/wrtn_cashflow.py`の全文を貼り付けて実行します。資料はコードに含まれているのでファイルは不要です。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

別の会社で試すには、`code/prompt_cashflow.md`のプロンプトに、その会社の監査報告書の財政状態計算書・損益計算書・キャッシュフロー計算書を貼り付けてください。AIが作ったコードは**必ず検算A〜Eを通してから**使います。

## ページを再生成する

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 出典と確認状況

| 資料 | 状態 |
|---|---|
| (株)ウィットンテクノロジーズ 第5期監査報告書、大朱会計法人、DART 2026-04-14 | 原文PDFから直接転記。一般企業会計基準、監査意見は適正。前期（2024）の財務諸表は監査を受けていない |
| 第10週の講義資料「キャッシュフロー計算書と財務分析」 | 原文から直接転記 |
| Anthropic 2025の数字 | 2026-10-26の提出として報道されたS-1を引用した第三者分析（sec-api.io、Cestrian）。SEC原文は未確認 |
| OpenAI 2025の数字 | 流出した監査財務諸表をFTが検証したという報道（CleanTechnica、Yahoo Finance）。会社の公式開示ではない。営業現金フローは報道されていない |
| K-IFRS第1007号、一般企業会計基準、IFRS 18 | 段落番号は書かない。現行条文と国内適用時点は韓国会計基準院で確認 |

## お知らせ

- このページは教育用であり、税務・会計・投資の助言ではありません。
- ②のスライダーの値、⑨の誤りシミュレーション、対決の初稿の値、キャッシュ・ランウェイ（7.7か月）は説明用の計算です。⑧の直接法は開示にない講義用の再構成です（未収金を顧客からの現金に入れる仮定）。
- キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット）の名前・設定・絵は著作権者アン・サンソンに帰属し、許可なく使用できません。アバボットは研究室のキャラクターで、劇中の台詞は比喩にすぎません。

© 2026 アン・サンソン (Ahn Sangsun) · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Pul oqimi hisoboti laboratoriyasi — toʻgʻridan-toʻgʻri va bilvosita usul, generativ AI tekshiruvigacha

**Moliya va hisobot tadqiqoti 10-1** · Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-06

▶ Sahifani koʻrish: https://adminmrobo.github.io/cashflow-lab/index.uz.html

Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot taqdim etgan bir sahifali tahlil. Hisob moddalari koreyscha nomlari bilan qolgan holda pul oqimi hisobotini **toʻgʻridan-toʻgʻri va bilvosita usul** bilan hisoblaymiz, haqiqiy oshkora misolda "zararli kompaniya pulini" oʻqiymiz, keyin tamoyillarni **prompt** ga aylantirib, generativ AI yozgan **Python kodini** oshkora raqamlar bilan **tekshiramiz**.

> 핵심 질문: 손실이 581억 원인데, 현금은 왜 186억 원 늘었을까?

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilida koʻriladi.

- Tanlash: sahifaning eng yuqoridagi menyudagi 🌐 til tanlash katakchasi yoki pastki oʻng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nima haqida

| qism | boʻlim | Mazmun | Ma'lumot |
|---|---|---|---|
| 1-qism | ① Ayniyat | Oxirgi − boshlangʻich = operatsion + investitsiya + moliyaviy | (Qisqa) SG kimyo 2014 (10-hafta misoli) |
| | ② Toʻgʻridan-toʻgʻri usul | Har bir modda boʻyicha haqiqiy pul — qoldiqlarni surib koʻring | SG kimyo |
| | ③ Bilvosita usul | Sof foyda 170 → operatsion pul 270, besh pogʻona | Seul (Qisqa) 2014 |
| | ④ Misol | 순손실 581.2억, 영업현금 −511.6억, 재무 +786.2억 | (Qisqa) Wrtn Technologies 2025 auditorlik hisobot (DART, 2026-04-14) |
| | ⑤ Solishtirish | Sof zarardagi haqiqiy pul zarari ulushi — adolatli qiymat baholash zararining taʼsiri | OpenAI·Anthropic (xabarlar·uchinchi tomon tahlili) |
| 2-qism | ⑥ Tamoyil | Pul oqimi hisobotini tuzish tamoyillari — sakkiz band | K-IFRS 1007, Umumiy buxgalteriya standarti |
| | ⑦ Prompt | Tamoyil + tekshiruv A~E + chiqish shakli | `code/prompt_cashflow.md` |
| | ⑧ AI kodi | Generativ AI yozgan pandas kodini odamcha oʻqish | `code/wrtn_cashflow.py` |
| | ⑨ Tekshiruv | Keng tarqalgan toʻrt xatoni yoqib, tekshiruv ushlashini koʻring | Oshkora raqamlar |
| | Bahs | 재무상태표만 본 AI 초안(−507.5억) vs 공시 대조 검산(−511.6억) | |

Oxirida **Bilimlar indeksi** (qidiruv va aloqa xaritasi) va **ontologiya va bibliografiya toʻplami** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP) bor.

## Repozitoriy tuzilishi

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubga joylash

**Veb orqali:** yangi repozitoriy yarating, *Add file → Upload files* orqali bu papkadagi barcha fayl va papkalarni torting. `index.html` va `README.md` repozitoriy yuqorisida boʻlishi kerak. Yashirin `.nojekyll` faylini ham qoʻshing.

**Buyruq satri orqali:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pages bilan ochish

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1–2 daqiqadan keyin **https://adminmrobo.github.io/cashflow-lab/** da ochiladi.
3. Litsenziya tanlangach, `tools/kg_data.py` dagi `META` ga `license` yozing va `python tools/build.py` bilan qayta yarating (toʻplamning iqtibos maʼlumotiga kiradi).

Sahifa tashqi skriptlarsiz ishlaydi. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun, brauzer xotirasi va cookie ishlatilmaydi.

## Kodni ishga tushirish

Colab yangi katakchasiga `code/wrtn_cashflow.py` ni toʻliq qoʻyib ishga tushiring. Maʼlumot kod ichida, fayl kerak emas.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Boshqa kompaniyada sinash uchun `code/prompt_cashflow.md` promptiga oʻsha kompaniyaning auditorlik hisobotidagi balans, foyda-zarar va pul oqimi hisobotini qoʻying. AI yozgan kod **avval A~E tekshiruvlaridan oʻtishi shart**.

## Sahifani qayta yaratish

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Manba va tekshirish holati

| Ma'lumot | Holat |
|---|---|
| Wrtn Technologies 5-yil auditorlik hisoboti, Daeju buxgalteriya firmasi, DART 2026-04-14 | Asl PDF dan toʻgʻridan-toʻgʻri koʻchirilgan. Umumiy buxgalteriya standarti, auditorlik xulosasi toʻgʻri. Oʻtgan yil (2024) hisoboti auditdan oʻtmagan |
| 10-hafta maʼruza materiali «Pul oqimi hisoboti va moliyaviy tahlil» | Asl matndan toʻgʻridan-toʻgʻri |
| Anthropic 2025 raqamlari | 2026-10-26 da topshirilgan S-1 ga asoslangan uchinchi tomon tahlili (sec-api.io, Cestrian). SEC asl matni tekshirilmagan |
| OpenAI 2025 raqamlari | Sizib chiqqan auditorlik moliyaviy hisobotni FT tekshirgani haqida xabar (CleanTechnica, Yahoo Finance). Kompaniyaning rasmiy hisoboti emas. Operatsion pul oqimi xabar qilinmagan |
| K-IFRS 1007, Umumiy buxgalteriya standarti, IFRS 18 | Band raqamlari yozilmagan. Joriy modda va Koreyada qoʻllanish sanasi Koreya buxgalteriya standartlari kengashida tekshiriladi |

## Ogohlantirish

- Bu sahifa taʼlim uchun, soliq, buxgalteriya yoki investitsiya maslahati emas.
- ② slayder qiymatlari, ⑨ xato simulyatsiyasi, bahsdagi AI qoralama qiymatlari va pul zaxirasi davri (7.7 oy) tushuntirish uchun hisob. ⑧ toʻgʻridan-toʻgʻri usul oshkorada yoʻq, dars uchun qayta qurilgan (debitorlik mijoz pulida deb faraz qilingan).
- Qahramonlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) nomi, sozlamasi va rasmlari muallif Ahn Sangsunga tegishli, ruxsatsiz ishlatib boʻlmaydi. AbaBot laboratoriya qahramoni, sahnadagi gaplar faqat taqqoslash.

© 2026 Ahn Sangsun · [Haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория отчёта о движении денег — от прямого и косвенного метода до проверки кода ИИ

**Лаборатория финансового анализа 10-1** · Автор: Ан Санъсун (генеральный директор M-Robo) · 2026-11-06

▶ Открыть страницу: https://adminmrobo.github.io/cashflow-lab/index.ru.html

Это одностраничный разбор, который ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Статьи называются по-корейски, и цифры считаются **прямым и косвенным методом**. Затем на реальном примере разбирается «компания с убытком и деньгами», а принципы составления превращаются в **промпт**, и код на **Python**, который написал ИИ, **проверяется** по данным отчётности.

> 핵심 질문: 손실이 581억 원인데, 현금은 왜 186억 원 늘었을까?

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню откройте список языков 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается сразу.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что здесь разбирается

| Часть | Раздел | Содержание | Материалы |
|---|---|---|---|
| Часть 1 | ① Тождество | Конец − начало = операционная + инвестиционная + финансовая | SG Chemical 2014 (пример 10-й недели) |
| | ② Прямой метод | Реальные деньги по статьям — регулятор, который двигает остатки | SG Chemical |
| | ③ Косвенный метод | Чистая прибыль 170 → денежный поток 270, пять ступеней | Seoul Co. 2014 |
| | ④ Пример | 순손실 581.2억, 영업현금 −511.6억, 재무 +786.2억 | Wrtn Technologies 2025, аудиторское заключение (DART, 2026-04-14) |
| | ⑤ Сравнение | Доля реального оттока денег от чистого убытка — эффект переоценки по справедливой стоимости | OpenAI и Anthropic (публикации и аналитика третьих сторон) |
| Часть 2 | ⑥ Принципы | Восемь принципов составления отчёта о движении денег | K-IFRS 1007, ОСБУ |
| | ⑦ Промпт | Принципы + проверки A–E + формат вывода | `code/prompt_cashflow.md` |
| | ⑧ Код ИИ | Разбор на понятном языке pandas-кода, который написал ИИ | `code/wrtn_cashflow.py` |
| | ⑨ Проверка | Включите четыре типичные ошибки и посмотрите, поймает ли их проверка | Цифры отчётности |
| | Дуэль | 재무상태표만 본 AI 초안(−507.5억) vs 공시 대조 검산(−511.6억) | |

В конце есть **индекс знаний** (поиск и карта связей) и **пакет онтологии и библиографии** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Структура репозитория

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Загрузка на GitHub

**Через веб-интерфейс:** создайте новый репозиторий и в *Add file → Upload files* перетащите все файлы и папки этой директории. `index.html` и `README.md` должны лежать в корне. Также загрузите скрытый файл `.nojekyll`.

**Через командную строку:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Открыть через GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Через 1–2 минуты страница откроется по адресу **https://adminmrobo.github.io/cashflow-lab/**.
3. Когда выберете лицензию, заполните `license` в `META` в `tools/kg_data.py` и пересоберите командой `python tools/build.py` (она попадёт в цитирование в пакете).

Страница работает без внешних скриптов. Единственный внешний запрос — шрифт (IBM Plex Sans KR); браузерное хранилище и cookie не используются.

## Запуск кода

Вставьте весь `code/wrtn_cashflow.py` в новую ячейку Colab и запустите. Данные уже внутри кода, файлы не нужны.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Чтобы попробовать другую компанию, вставьте в промпт из `code/prompt_cashflow.md` баланс, отчёт о прибылях и убытках и отчёт о движении денег из аудиторского заключения этой компании. Код, созданный ИИ, **используйте только после прохождения проверок A–E**.

## Пересборка страницы

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Источники и статус проверки

| Материалы | Статус |
|---|---|
| Wrtn Technologies, отчётность пятого года, аудит Daejoo, DART 2026-04-14 | Перенесено непосредственно из PDF. Общие стандарты бухгалтерского учёта, аудиторское мнение — безусловно положительное. Данные 2024 года не аудированы |
| Материалы 10-й недели «Отчёт о движении денег и финансовый анализ» | Перенесено непосредственно из первоисточника |
| Цифры Anthropic за 2025 | Аналитика третьей стороны (sec-api.io, Cestrian) со ссылкой на S-1, поданный 2026-10-26. Первоисточник SEC не проверен |
| Цифры OpenAI за 2025 | Сообщение о проверке FT утёкшей аудированной отчётности (CleanTechnica, Yahoo Finance). Не официальная публикация компании. Операционный денежный поток не опубликован |
| K-IFRS 1007, ОСБУ, IFRS 18 | Номера пунктов не указаны. Действующие редакции и даты применения уточнять у национального регулятора |

## Уведомление

- Эта страница предназначена для обучения и не является налоговой, бухгалтерской или инвестиционной консультацией.
- Значения ползунка ②, моделирование ошибки ⑨, начальные значения черновика в дуэли и запас денежного прочности (7,7 месяца) — учебные расчёты. Прямой метод ⑧ — учебная реконструкция, которой нет в отчётности (предполагается, что дебиторка входит в деньги от клиентов).
- Имена, сеттинг и изображения персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот) принадлежат автору Ан Санъсуну; без разрешения их использовать нельзя. АбаБот — персонаж лаборатории, реплики в сценах — метафоры.

© 2026 Ан Санъсун (Ahn Sangsun) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng nghiên cứu báo cáo lưu chuyển tiền tệ — từ phương pháp trực tiếp, gián tiếp đến kiểm tra mã AI sinh ra

**Phòng nghiên cứu Kế toán·Phân tích tài chính 10-1** · Bài viết · Ahn Sangsun (Giám đốc M-Robo) · 06/11/2026

▶ Xem trang: https://adminmrobo.github.io/cashflow-lab/index.vi.html

Bài giải thích một trang do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Tính báo cáo lưu chuyển tiền tệ theo **phương pháp trực tiếp và gián tiếp**, đọc "công ty lỗ mà tiền vẫn tăng" qua ví dụ thực tế, và chuyển nguyên tắc lập báo cáo thành **prompt** để **kiểm tra** mã **Python** AI sinh ra bằng số liệu công bố.

> Câu hỏi cốt lõi: lỗ 58.1 tỷ won, vậy vì sao tiền mặt lại tăng 18.6 tỷ won?

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản dịch đó. Khi mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung

| Phần | Mục | Nội dung | Tài liệu |
|---|---|---|---|
| Phần 1 | ① Đẳng thức | Cuối kỳ − Đầu kỳ = Kinh doanh + Đầu tư + Tài chính | SG Chemical 2014 (ví dụ tuần 10) |
| | ② Phương pháp trực tiếp | Tiền thực tế theo từng khoản — thanh điều chỉnh số dư | SG Chemical |
| | ③ Phương pháp gián tiếp | Lợi nhuận sau thuế 170 → tiền thuần HĐKD 270, năm bước | Seoul Co., Ltd. 2014 |
| | ④ Ví dụ | 순손실 581.2억, 영업현금 −511.6억, 재무 +786.2억 | RuttenTech Technologies Co., Ltd. báo cáo kiểm toán 2025 (DART, 14/04/2026) |
| | ⑤ So sánh | Tỷ lệ tiền thực sự mất trong lỗ ròng — tác động của lỗ đánh giá giá trị hợp lý | OpenAI·Anthropic (báo chí·phân tích bên thứ ba) |
| Phần 2 | ⑥ Nguyên tắc | Tám nguyên tắc lập báo cáo lưu chuyển tiền tệ | K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp |
| | ⑦ Prompt | Nguyên tắc + kiểm tra A~E + định dạng đầu ra | `code/prompt_cashflow.md` |
| | ⑧ Mã AI | Đọc mã pandas do AI sinh ra bằng ngôn ngữ thường | `code/wrtn_cashflow.py` |
| | ⑨ Kiểm tra | Bật bốn lỗi thường gặp để xem kiểm tra có phát hiện không | Số liệu công bố |
| | Đối đầu | Bản nháp của AI chỉ nhìn bảng cân đối kế toán (−507.5 trăm triệu won) so với kiểm tra đối chiếu số công bố (−511.6 trăm triệu won) | |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·bản đồ quan hệ) và **Gói bản thể học·thư mục** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP).

## Cấu trúc kho lưu trữ

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Đưa lên GitHub

**Tải lên qua web:** tạo kho mới và dùng *Add file → Upload files* để kéo thả toàn bộ tệp và thư mục trong thư mục này. `index.html` và `README.md` phải nằm ở đầu kho. Cũng tải lên tệp ẩn `.nojekyll`.

**Tải lên bằng dòng lệnh:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Mở bằng GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Sau 1–2 phút có thể mở tại **https://adminmrobo.github.io/cashflow-lab/**.
3. Khi quyết định giấy phép, điền `license` vào `META` trong `tools/kg_data.py` rồi chạy lại `python tools/build.py` (thông tin này sẽ vào phần trích dẫn của gói tài liệu).

Trang chạy không cần script bên ngoài. Chỉ có một yêu cầu bên ngoài là phông chữ (IBM Plex Sans KR), không dùng bộ nhớ trình duyệt hay cookie.

## Chạy mã

Dán toàn bộ `code/wrtn_cashflow.py` vào ô mới trong Colab rồi chạy. Dữ liệu đã nằm trong mã nên không cần tệp nào khác.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Muốn thử với công ty khác, dán báo cáo tình hình tài chính, kết quả kinh doanh và lưu chuyển tiền tệ từ báo cáo kiểm toán của công ty đó vào prompt trong `code/prompt_cashflow.md`. Mã AI tạo ra **phải vượt qua kiểm tra A~E** rồi mới dùng.

## Tạo lại trang

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Nguồn và trạng thái kiểm tra

| Tài liệu | Trạng thái |
|---|---|
| Báo cáo kiểm toán năm thứ 5 của RuttenTech Technologies Co., Ltd., Daejoo Accounting Corp., DART 14/04/2026 | Chép trực tiếp từ bản PDF gốc. Chuẩn mực kế toán doanh nghiệp, ý kiến kiểm toán chấp nhận. Báo cáo tài chính kỳ trước (2024) chưa được kiểm toán |
| Giáo trình tuần 10 "Báo cáo lưu chuyển tiền tệ và phân tích tài chính" | Chép từ bản gốc |
| Số liệu Anthropic 2025 | Phân tích bên thứ ba trích S-1 được báo cáo nộp ngày 26/10/2026 (sec-api.io, Cestrian). Chưa xác nhận bản gốc SEC |
| Số liệu OpenAI 2025 | Báo chí (CleanTechnica, Yahoo Finance) đưa tin FT đã xác minh báo cáo tài chính kiểm toán bị rò rỉ. Không phải công bố chính thức. Chưa có dòng tiền từ hoạt động kinh doanh |
| K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp, IFRS 18 | Không ghi số đoạn. Kiểm tra quy định hiện hành và thời điểm áp dụng tại Hàn Quốc với Ủy ban chuẩn mực kế toán |

## Thông báo

- Trang này chỉ phục vụ giáo dục, không phải tư vấn thuế, kế toán hay đầu tư.
- Giá trị thanh trượt ②, mô phỏng lỗi ⑨, giá trị bản nháp trong trận đối đầu và thời gian sống của tiền (7,7 tháng) chỉ là phép tính minh họa. Phương pháp trực tiếp ⑧ là tái cấu trúc phục vụ bài giảng, không có trong báo cáo công bố (giả định khoản phải thu khác được tính vào tiền thu từ khách hàng).
- Tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot) thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa được phép. AbaBot là nhân vật của phòng nghiên cứu, lời thoại trong truyện chỉ là ví von.

© 2026 Ahn Sangsun · [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng nghiên cứu báo cáo lưu chuyển tiền tệ — từ phương pháp trực tiếp, gián tiếp đến kiểm tra mã AI sinh ra

**Phòng nghiên cứu Kế toán·Phân tích tài chính 10-1** · Bài viết · Ahn Sangsun (Giám đốc M-Robo) · 06/11/2026

▶ Xem trang: https://adminmrobo.github.io/cashflow-lab/index.vi.html

Bài giải thích một trang do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Tính báo cáo lưu chuyển tiền tệ theo **phương pháp trực tiếp và gián tiếp**, đọc "công ty lỗ mà tiền vẫn tăng" qua ví dụ thực tế, và chuyển nguyên tắc lập báo cáo thành **prompt** để **kiểm tra** mã **Python** AI sinh ra bằng số liệu công bố.

> Câu hỏi cốt lõi: lỗ 58.1 tỷ won, vậy vì sao tiền mặt lại tăng 18.6 tỷ won?

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản dịch đó. Khi mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung

| Phần | Mục | Nội dung | Tài liệu |
|---|---|---|---|
| Phần 1 | ① Đẳng thức | Cuối kỳ − Đầu kỳ = Kinh doanh + Đầu tư + Tài chính | SG Chemical 2014 (ví dụ tuần 10) |
| | ② Phương pháp trực tiếp | Tiền thực tế theo từng khoản — thanh điều chỉnh số dư | SG Chemical |
| | ③ Phương pháp gián tiếp | Lợi nhuận sau thuế 170 → tiền thuần HĐKD 270, năm bước | Seoul Co., Ltd. 2014 |
| | ④ Ví dụ | Lỗ ròng 58.12 tỷ, dòng tiền kinh doanh −51.16 tỷ, tài chính +78.62 tỷ | RuttenTech Technologies Co., Ltd. báo cáo kiểm toán 2025 (DART, 14/04/2026) |
| | ⑤ So sánh | Tỷ lệ tiền thực sự mất trong lỗ ròng — tác động của lỗ đánh giá giá trị hợp lý | OpenAI·Anthropic (báo chí·phân tích bên thứ ba) |
| Phần 2 | ⑥ Nguyên tắc | Tám nguyên tắc lập báo cáo lưu chuyển tiền tệ | K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp |
| | ⑦ Prompt | Nguyên tắc + kiểm tra A~E + định dạng đầu ra | `code/prompt_cashflow.md` |
| | ⑧ Mã AI | Đọc mã pandas do AI sinh ra bằng ngôn ngữ thường | `code/wrtn_cashflow.py` |
| | ⑨ Kiểm tra | Bật bốn lỗi thường gặp để xem kiểm tra có phát hiện không | Số liệu công bố |
| | Đối đầu | Bản nháp của AI chỉ nhìn bảng cân đối kế toán (−507.5 trăm triệu won) so với kiểm tra đối chiếu số công bố (−511.6 trăm triệu won) | |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·bản đồ quan hệ) và **Gói bản thể học·thư mục** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP).

## Cấu trúc kho lưu trữ

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Đưa lên GitHub

**Tải lên qua web:** tạo kho mới và dùng *Add file → Upload files* để kéo thả toàn bộ tệp và thư mục trong thư mục này. `index.html` và `README.md` phải nằm ở đầu kho. Cũng tải lên tệp ẩn `.nojekyll`.

**Tải lên bằng dòng lệnh:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Mở bằng GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Sau 1–2 phút có thể mở tại **https://adminmrobo.github.io/cashflow-lab/**.
3. Khi quyết định giấy phép, điền `license` vào `META` trong `tools/kg_data.py` rồi chạy lại `python tools/build.py` (thông tin này sẽ vào phần trích dẫn của gói tài liệu).

Trang chạy không cần script bên ngoài. Chỉ có một yêu cầu bên ngoài là phông chữ (IBM Plex Sans KR), không dùng bộ nhớ trình duyệt hay cookie.

## Chạy mã

Dán toàn bộ `code/wrtn_cashflow.py` vào ô mới trong Colab rồi chạy. Dữ liệu đã nằm trong mã nên không cần tệp nào khác.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Muốn thử với công ty khác, dán báo cáo tình hình tài chính, kết quả kinh doanh và lưu chuyển tiền tệ từ báo cáo kiểm toán của công ty đó vào prompt trong `code/prompt_cashflow.md`. Mã AI tạo ra **phải vượt qua kiểm tra A~E** rồi mới dùng.

## Tạo lại trang

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Nguồn và trạng thái kiểm tra

| Tài liệu | Trạng thái |
|---|---|
| Báo cáo kiểm toán năm thứ 5 của RuttenTech Technologies Co., Ltd., Daejoo Accounting Corp., DART 14/04/2026 | Chép trực tiếp từ bản PDF gốc. Chuẩn mực kế toán doanh nghiệp, ý kiến kiểm toán chấp nhận. Báo cáo tài chính kỳ trước (2024) chưa được kiểm toán |
| Giáo trình tuần 10 "Báo cáo lưu chuyển tiền tệ và phân tích tài chính" | Chép từ bản gốc |
| Số liệu Anthropic 2025 | Phân tích bên thứ ba trích S-1 được báo cáo nộp ngày 26/10/2026 (sec-api.io, Cestrian). Chưa xác nhận bản gốc SEC |
| Số liệu OpenAI 2025 | Báo chí (CleanTechnica, Yahoo Finance) đưa tin FT đã xác minh báo cáo tài chính kiểm toán bị rò rỉ. Không phải công bố chính thức. Chưa có dòng tiền từ hoạt động kinh doanh |
| K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp, IFRS 18 | Không ghi số đoạn. Kiểm tra quy định hiện hành và thời điểm áp dụng tại Hàn Quốc với Ủy ban chuẩn mực kế toán |

## Thông báo

- Trang này chỉ phục vụ giáo dục, không phải tư vấn thuế, kế toán hay đầu tư.
- Giá trị thanh trượt ②, mô phỏng lỗi ⑨, giá trị bản nháp trong trận đối đầu và thời gian sống của tiền (7,7 tháng) chỉ là phép tính minh họa. Phương pháp trực tiếp ⑧ là tái cấu trúc phục vụ bài giảng, không có trong báo cáo công bố (giả định khoản phải thu khác được tính vào tiền thu từ khách hàng).
- Tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot) thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa được phép. AbaBot là nhân vật của phòng nghiên cứu, lời thoại trong truyện chỉ là ví von.

© 2026 Ahn Sangsun · [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Cash Flow Statement Lab — from direct and indirect methods to a generative AI check

**Accounting and financial analysis lab 10-1** · Article · Ahn Sangsun (CEO, M-Robo Inc.) · 2026-11-06

▶ View the page: https://adminmrobo.github.io/cashflow-lab/index.en.html

A single-page explainer hosted by Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot. It keeps account names in Korean while building the cash flow statement by the **direct method and the indirect method**, reads a real disclosure of a "loss-making company's cash," then turns the preparation principles into a **prompt**, and **checks** the **Python code** written by generative AI against the disclosed figures.

> Key question: the net loss is 58.1 billion won, so why did cash rise 18.6 billion won?

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on first visit to the Korean page, if your browser language is supported, you are moved to that language version. Opening a translated address keeps that language.
- Add `?lang=en` (and so on) at the end of the address to open that language directly.
- Translated files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## What it covers

| Parts | Sections | Content | Material |
|---|---|---|---|
| Part 1 | ① Identity | Ending − beginning = operating + investing + financing | SG Chemical (Inc.) 2014 (Week 10 example) |
| | ② Direct method | Actual cash by item — a control you adjust by moving the balances | SG Chemical |
| | ③ Indirect method | Net income 170 → operating cash 270, five steps | Seoul Inc. 2014 |
| | ④ Case study | Net loss 58.12 billion, operating cash −51.16 billion, financing +78.62 billion | Wrtn Technologies Inc. 2025 audit report (DART, 2026-04-14) |
| | ⑤ Comparison | Share of the net loss that is actual cash loss — the effect of fair value losses | OpenAI and Anthropic (reports and third-party analysis) |
| Part 2 | ⑥ Principles | Eight principles for preparing the cash flow statement | K-IFRS 1007, Korean GAAP |
| | ⑦ Prompt | Principles + checks A–E + output format | `code/prompt_cashflow.md` |
| | ⑧ AI code | Reading the pandas code written by generative AI in plain language | `code/wrtn_cashflow.py` |
| | ⑨ Checks | Turn on four common mistakes and see whether the checks catch them | Disclosed figures |
| | Showdown | AI draft based only on the balance sheet (−50.75 billion) vs cross-check against published figures (−51.16 billion) | |

At the end: a **knowledge index** (search and relation map) and an **ontology & bibliography package** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Repository layout

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Upload to GitHub

**Uploading in the browser:** create a new repository and drag all files and folders in this folder into *Add file → Upload files*. `index.html` and `README.md` must be at the top level. Also upload the hidden file `.nojekyll`.

**From the command line:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Open with GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. After 1–2 minutes it opens at **https://adminmrobo.github.io/cashflow-lab/**.
3. Once you decide on a license, fill in `license` in `META` in `tools/kg_data.py` and rebuild with `python tools/build.py` (it goes into the package citation).

The page runs without external scripts. The only external request is the font (IBM Plex Sans KR), and it does not use browser storage or cookies.

## Run the code

Paste all of `code/wrtn_cashflow.py` into a new Colab cell and run it. The data is inside the code, so no file is needed.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

To try another company, paste the balance sheet, income statement and cash flow statement from that company's audit report into the prompt in `code/prompt_cashflow.md`. Use AI-generated code **only after it passes checks A–E**.

## Rebuild the page

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Sources and verification status

| Material | Status |
|---|---|
| Wrtn Technologies Inc. 5th-year audit report, Daejoo Accounting, DART 2026-04-14 | Transcribed directly from the original PDF. Korean GAAP, unqualified audit opinion. The prior-year (2024) statements were not audited |
| Week 10 lecture notes "Cash flow statement and financial analysis" | Transcribed from the original |
| Anthropic 2025 figures | Third-party analysis (sec-api.io, Cestrian) citing an S-1 reported as filed 2026-10-26. SEC original not checked |
| OpenAI 2025 figures | Reported by FT as verifying leaked audited financials (CleanTechnica, Yahoo Finance). Not an official company filing. Operating cash flow not reported |
| K-IFRS 1007, Korean GAAP, IFRS 18 | Paragraph numbers not used. Check current text and Korean applicability dates with the Korea Accounting Standards Board |

## Notice

- This page is for education and is not tax, accounting or investment advice.
- The slider values in ②, the mistake simulation in ⑨, the draft values in the showdown, and the cash runway (7.7 months) are explanatory calculations. The direct method in ⑧ is a lecture reconstruction not in the disclosure (it assumes other receivables are part of customer cash).
- The names, settings and artwork of the characters (Doctor, assistant Haru, the Fruit Fly Researcher and AbaBot) belong to the rights holder Ahn Sangsun and may not be used without permission. AbaBot is a lab character and its in-story lines are metaphors only.

© 2026 Ahn Sangsun · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 现金流量表实验室——从直接法、间接法到生成式 AI 检验

**会计·财务分析实验室 10-1** · 撰稿 · 安相善（M-Robo 公司 CEO） · 2026-11-06

▶ 打开页面：https://adminmrobo.github.io/cashflow-lab/index.zh.html

由博士、助手 Haru、果蝇研究员、算盘宝共同进行的单页讲解。以韩文会计科目名称为基础，用**直接法与间接法**两种路径计算现金流量表，用真实披露案例解读“亏损公司的现金”，再将编制原则转为**提示词**，用披露数据对生成式 AI 编写的 **Python 代码**进行**检验**。

> 核心问题：损失581亿韩元，现金为何增加了186亿韩元？

## 语言

本系列提供韩文原版和 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩文页面时，若浏览器语言为受支持语言，会自动切换到对应语言版本。若直接通过译文地址访问，则保持该版本。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 本文内容

| 部分 | 栏目 | 内容 | 资料 |
|---|---|---|---|
| 第一部分 | ① 恒等式 | 期末 − 期初 = 经营 + 投资 + 筹资 | SG化学 (株) 2014（第 10 周示例） |
| | ② 直接法 | 按项目统计实际现金——调节余额的旋钮 | SG化学 |
| | ③ 间接法 | 净利润 170 → 经营现金 270，五个步骤 | 首尔 (株) 2014 |
| | ④ 案例 | 净亏损581.2亿，经营现金−511.6亿，筹资+786.2亿 | Wrtn Technologies (株) 2025 审计报告（DART，2026-04-14） |
| | ⑤ 比较 | 净损失中现金损失的比例——公允价值评估损失的影响 | OpenAI·Anthropic（报道·第三方分析） |
| 第二部分 | ⑥ 原则 | 现金流量表编制的八项原则 | K-IFRS 第 1007 号，企业会计准则 |
| | ⑦ 提示词 | 原则 + 检验 A~E + 输出格式 | `code/prompt_cashflow.md` |
| | ⑧ AI 代码 | 用通俗语言解读生成式 AI 编写的 pandas 代码 | `code/wrtn_cashflow.py` |
| | ⑨ 检验 | 开启四种常见错误，观察检验能否捕捉 | 披露数据 |
| | 对决 | 仅依据资产负债表的AI初稿（−507.5亿） vs 与公告对照的核验（−511.6亿） | |

最后是**知识索引**（搜索·关系图）和**本体·文献包**（JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS，ZIP）。

## 仓库结构

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## 上传至 GitHub

**通过网页上传：** 新建仓库后，点击 *Add file → Upload files*，将本文件夹中的所有文件和文件夹拖入。`index.html` 与 `README.md` 必须位于仓库根目录。同时上传隐藏文件 `.nojekyll`。

**通过命令行上传：**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## 通过 GitHub Pages 打开

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1~2 分钟后即可在 **https://adminmrobo.github.io/cashflow-lab/** 访问。
3. 确定许可协议后，在 `tools/kg_data.py` 的 `META` 中填写 `license`，再运行 `python tools/build.py` 重新生成（会写入文献包的引用信息）。

页面无需外部脚本即可运行。唯一的外部请求是字体（IBM Plex Sans KR），不使用浏览器存储或 Cookie。

## 运行代码

在 Colab 新单元格中粘贴 `code/wrtn_cashflow.py` 全文并运行。数据已内置于代码中，无需额外文件。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

若要用其他公司尝试，请将该公司审计报告中的资产负债表、利润表和现金流量表粘贴到 `code/prompt_cashflow.md` 的提示词中。AI 生成的代码**必须先通过检验 A~E** 才能使用。

## 重新生成页面

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 来源与核实状态

| 资料 | 状态 |
|---|---|
| Wrtn Technologies (株) 第 5 期审计报告，大洲会计师事务所，DART 2026-04-14 | 直接取自原始 PDF。企业会计准则，审计意见为标准无保留意见。前期（2024）财务报表未经审计 |
| 第 10 周讲义《现金流量表与财务分析》 | 直接取自原文 |
| Anthropic 2025 年数据 | 据 2026-10-26 提交的 S-1 报道的第三方分析（sec-api.io，Cestrian）。SEC 原文未核实 |
| OpenAI 2025 年数据 | 据 FT 核实泄露审计财务报表的报道（CleanTechnica、Yahoo Finance）。非公司官方披露。未报道经营现金流 |
| K-IFRS 第 1007 号、企业会计准则、IFRS 18 | 不使用段落编号。现行条文及在韩国的适用时点请向韩国会计准则委员会确认 |

## 提示

- 本页面仅供教学，不构成税务、会计或投资建议。
- ② 滑块数值、⑨ 错误模拟、对决中的初稿数值、现金跑道（7.7 个月）均为说明性计算。⑧ 直接法为披露数据中没有的教学性重构（假设将应收款项计入客户现金）。
- 角色（博士、助手 Haru、果蝇研究员、算盘宝）的名称、设定和插画均归版权所有人安相善所有，未经许可不得使用。算盘宝为实验室角色，剧中台词仅为比喻。

© 2026 安相善 (Ahn Sangsun) · [自我介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# キャッシュフロー計算書の研究室 — 直接法・間接法から生成AIの検算まで

**会計・財務分析の研究室 10-1** · 執筆 · アン・サンソン（(株)M-Robo 代表） · 2026-11-06

▶ ページを見る: https://adminmrobo.github.io/cashflow-lab/index.ja.html

博士・助手のハル・ショウジョウバエ研究員・アバボットが進める一ページの解説です。勘定科目を韓国語のまま使い、キャッシュフロー計算書を**直接法と間接法**の二つの道で計算し、実際の開示事例で「損失の会社の現金」を読み、作成の原則を**プロンプト**にして、生成AIが書いた**Pythonコード**を開示の数字で**検算**します。

> Core question: the loss is 58.1 billion won, so why did cash rise by 18.6 billion won?

## 言語

このシリーズは韓国語の原本と外国語版6つで見られる。

- 選び方: 画面上部のメニューの🌐言語選択ボックスか、右下の🌐バナーから選ぶ。選んだ言語はブラウザに記憶される。
- 自動切り替え: 韓国語のページに初めて入ったとき、ブラウザの言語が対応言語ならその言語版へ移動する。翻訳版のアドレスで入った場合はそのまま開く。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開く。
- 言語版のファイルは `名前.言語コード.html` の形。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## 何を扱うか

| 部 | 段 | 内容 | 資料 |
|---|---|---|---|
| 第1部 | ① 等式 | 期末 − 期首 = 営業 + 投資 + 財務 | (株)SG化学 2014（第10週の例題） |
| | ② 直接法 | 項目別の実際の現金 — 残高を動かして見る調整器 | SG化学 |
| | ③ 間接法 | 当期純利益170 → 営業現金270、五段階 | ソウル(株) 2014 |
| | ④ 事例 | Net loss 58.12 billion won, operating cash −51.16 billion won, financing +78.62 billion won | (株)ウィットンテクノロジーズ 2025 監査報告書（DART、2026-04-14） |
| | ⑤ 比較 | 純損失のうち現金の損失の割合 — 公正価値評価損の効果 | オープンAI・Anthropic（報道・第三者分析） |
| 第2部 | ⑥ 原則 | キャッシュフロー計算書の作成原則八つ | K-IFRS第1007号、一般企業会計基準 |
| | ⑦ プロンプト | 原則 + 検算A〜E + 出力形式 | `code/prompt_cashflow.md` |
| | ⑧ AIのコード | 生成AIが書いたpandasのコードを人の言葉で読む | `code/wrtn_cashflow.py` |
| | ⑨ 検算 | よくある誤り四つをオンにして、検算が捕まえるか見る | 開示の数字 |
| | 対決 | AI draft from balance sheet alone (−50.75 billion won) vs reported-figure cross-check (−51.16 billion won) | |

最後に**知識索引**（検索・関係マップ）と**オントロジー・書誌パッケージ**（JSON-LD・Turtle・CSV・CSL-JSON・BibTeX・RIS、ZIP）があります。

## リポジトリの構成

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubにアップロードする

**Webからアップロードする場合:** 新しいリポジトリを作り、*Add file → Upload files*でこのフォルダ内のすべてのファイル・フォルダをドラッグ＆ドロップします。`index.html`と`README.md`がリポジトリの一番上にある必要があります。隠しファイル`.nojekyll`も一緒にアップロードします。

**コマンドラインでアップロードする場合:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pagesで開く

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1〜2分後に **https://adminmrobo.github.io/cashflow-lab/** で開けます。
3. ライセンスを決めたら、`tools/kg_data.py`の`META`に`license`を記入し、`python tools/build.py`で再生成します（パッケージの引用情報に入ります）。

ページは外部スクリプトなしで動作します。外部リクエストはフォント（IBM Plex Sans KR）一つだけで、ブラウザのストレージやCookieは使いません。

## コードの実行

Colabの新しいセルに`code/wrtn_cashflow.py`の全文を貼り付けて実行します。資料はコードに含まれているのでファイルは不要です。

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

別の会社で試すには、`code/prompt_cashflow.md`のプロンプトに、その会社の監査報告書の財政状態計算書・損益計算書・キャッシュフロー計算書を貼り付けてください。AIが作ったコードは**必ず検算A〜Eを通してから**使います。

## ページを再生成する

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## 出典と確認状況

| 資料 | 状態 |
|---|---|
| (株)ウィットンテクノロジーズ 第5期監査報告書、大朱会計法人、DART 2026-04-14 | 原文PDFから直接転記。一般企業会計基準、監査意見は適正。前期（2024）の財務諸表は監査を受けていない |
| 第10週の講義資料「キャッシュフロー計算書と財務分析」 | 原文から直接転記 |
| Anthropic 2025の数字 | 2026-10-26の提出として報道されたS-1を引用した第三者分析（sec-api.io、Cestrian）。SEC原文は未確認 |
| OpenAI 2025の数字 | 流出した監査財務諸表をFTが検証したという報道（CleanTechnica、Yahoo Finance）。会社の公式開示ではない。営業現金フローは報道されていない |
| K-IFRS第1007号、一般企業会計基準、IFRS 18 | 段落番号は書かない。現行条文と国内適用時点は韓国会計基準院で確認 |

## お知らせ

- このページは教育用であり、税務・会計・投資の助言ではありません。
- ②のスライダーの値、⑨の誤りシミュレーション、対決の初稿の値、キャッシュ・ランウェイ（7.7か月）は説明用の計算です。⑧の直接法は開示にない講義用の再構成です（未収金を顧客からの現金に入れる仮定）。
- キャラクター（博士・助手のハル・ショウジョウバエ研究員・アバボット）の名前・設定・絵は著作権者アン・サンソンに帰属し、許可なく使用できません。アバボットは研究室のキャラクターで、劇中の台詞は比喩にすぎません。

© 2026 アン・サンソン (Ahn Sangsun) · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Pul oqimi hisoboti laboratoriyasi — toʻgʻridan-toʻgʻri va bilvosita usul, generativ AI tekshiruvigacha

**Moliya va hisobot tadqiqoti 10-1** · Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · 2026-11-06

▶ Sahifani koʻrish: https://adminmrobo.github.io/cashflow-lab/index.uz.html

Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot taqdim etgan bir sahifali tahlil. Hisob moddalari koreyscha nomlari bilan qolgan holda pul oqimi hisobotini **toʻgʻridan-toʻgʻri va bilvosita usul** bilan hisoblaymiz, haqiqiy oshkora misolda "zararli kompaniya pulini" oʻqiymiz, keyin tamoyillarni **prompt** ga aylantirib, generativ AI yozgan **Python kodini** oshkora raqamlar bilan **tekshiramiz**.

> Câu hỏi cốt lõi: lỗ 58.1 tỷ won, vậy vì sao tiền mặt lại tăng 18.6 tỷ won?

## Til

Bu seriya koreyscha asl nusxa va 6 ta chet tilida koʻriladi.

- Tanlash: sahifaning eng yuqoridagi menyudagi 🌐 til tanlash katakchasi yoki pastki oʻng 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlansa, oʻsha tildagi sahifaga oʻtadi. Tarjima manzili bilan kirsangiz, shu tilda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nima haqida

| qism | boʻlim | Mazmun | Ma'lumot |
|---|---|---|---|
| 1-qism | ① Ayniyat | Oxirgi − boshlangʻich = operatsion + investitsiya + moliyaviy | (Qisqa) SG kimyo 2014 (10-hafta misoli) |
| | ② Toʻgʻridan-toʻgʻri usul | Har bir modda boʻyicha haqiqiy pul — qoldiqlarni surib koʻring | SG kimyo |
| | ③ Bilvosita usul | Sof foyda 170 → operatsion pul 270, besh pogʻona | Seul (Qisqa) 2014 |
| | ④ Misol | Lỗ ròng 58.12 tỷ, dòng tiền kinh doanh −51.16 tỷ, tài chính +78.62 tỷ | (Qisqa) Wrtn Technologies 2025 auditorlik hisobot (DART, 2026-04-14) |
| | ⑤ Solishtirish | Sof zarardagi haqiqiy pul zarari ulushi — adolatli qiymat baholash zararining taʼsiri | OpenAI·Anthropic (xabarlar·uchinchi tomon tahlili) |
| 2-qism | ⑥ Tamoyil | Pul oqimi hisobotini tuzish tamoyillari — sakkiz band | K-IFRS 1007, Umumiy buxgalteriya standarti |
| | ⑦ Prompt | Tamoyil + tekshiruv A~E + chiqish shakli | `code/prompt_cashflow.md` |
| | ⑧ AI kodi | Generativ AI yozgan pandas kodini odamcha oʻqish | `code/wrtn_cashflow.py` |
| | ⑨ Tekshiruv | Keng tarqalgan toʻrt xatoni yoqib, tekshiruv ushlashini koʻring | Oshkora raqamlar |
| | Bahs | Bản nháp của AI chỉ nhìn bảng cân đối kế toán (−507.5 trăm triệu won) so với kiểm tra đối chiếu số công bố (−511.6 trăm triệu won) | |

Oxirida **Bilimlar indeksi** (qidiruv va aloqa xaritasi) va **ontologiya va bibliografiya toʻplami** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP) bor.

## Repozitoriy tuzilishi

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## GitHubga joylash

**Veb orqali:** yangi repozitoriy yarating, *Add file → Upload files* orqali bu papkadagi barcha fayl va papkalarni torting. `index.html` va `README.md` repozitoriy yuqorisida boʻlishi kerak. Yashirin `.nojekyll` faylini ham qoʻshing.

**Buyruq satri orqali:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## GitHub Pages bilan ochish

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. 1–2 daqiqadan keyin **https://adminmrobo.github.io/cashflow-lab/** da ochiladi.
3. Litsenziya tanlangach, `tools/kg_data.py` dagi `META` ga `license` yozing va `python tools/build.py` bilan qayta yarating (toʻplamning iqtibos maʼlumotiga kiradi).

Sahifa tashqi skriptlarsiz ishlaydi. Tashqi soʻrov faqat shrift (IBM Plex Sans KR) uchun, brauzer xotirasi va cookie ishlatilmaydi.

## Kodni ishga tushirish

Colab yangi katakchasiga `code/wrtn_cashflow.py` ni toʻliq qoʻyib ishga tushiring. Maʼlumot kod ichida, fayl kerak emas.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Boshqa kompaniyada sinash uchun `code/prompt_cashflow.md` promptiga oʻsha kompaniyaning auditorlik hisobotidagi balans, foyda-zarar va pul oqimi hisobotini qoʻying. AI yozgan kod **avval A~E tekshiruvlaridan oʻtishi shart**.

## Sahifani qayta yaratish

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Manba va tekshirish holati

| Ma'lumot | Holat |
|---|---|
| Wrtn Technologies 5-yil auditorlik hisoboti, Daeju buxgalteriya firmasi, DART 2026-04-14 | Asl PDF dan toʻgʻridan-toʻgʻri koʻchirilgan. Umumiy buxgalteriya standarti, auditorlik xulosasi toʻgʻri. Oʻtgan yil (2024) hisoboti auditdan oʻtmagan |
| 10-hafta maʼruza materiali «Pul oqimi hisoboti va moliyaviy tahlil» | Asl matndan toʻgʻridan-toʻgʻri |
| Anthropic 2025 raqamlari | 2026-10-26 da topshirilgan S-1 ga asoslangan uchinchi tomon tahlili (sec-api.io, Cestrian). SEC asl matni tekshirilmagan |
| OpenAI 2025 raqamlari | Sizib chiqqan auditorlik moliyaviy hisobotni FT tekshirgani haqida xabar (CleanTechnica, Yahoo Finance). Kompaniyaning rasmiy hisoboti emas. Operatsion pul oqimi xabar qilinmagan |
| K-IFRS 1007, Umumiy buxgalteriya standarti, IFRS 18 | Band raqamlari yozilmagan. Joriy modda va Koreyada qoʻllanish sanasi Koreya buxgalteriya standartlari kengashida tekshiriladi |

## Ogohlantirish

- Bu sahifa taʼlim uchun, soliq, buxgalteriya yoki investitsiya maslahati emas.
- ② slayder qiymatlari, ⑨ xato simulyatsiyasi, bahsdagi AI qoralama qiymatlari va pul zaxirasi davri (7.7 oy) tushuntirish uchun hisob. ⑧ toʻgʻridan-toʻgʻri usul oshkorada yoʻq, dars uchun qayta qurilgan (debitorlik mijoz pulida deb faraz qilingan).
- Qahramonlar (doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi, AbaBot) nomi, sozlamasi va rasmlari muallif Ahn Sangsunga tegishli, ruxsatsiz ishlatib boʻlmaydi. AbaBot laboratoriya qahramoni, sahnadagi gaplar faqat taqqoslash.

© 2026 Ahn Sangsun · [Haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория отчёта о движении денег — от прямого и косвенного метода до проверки кода ИИ

**Лаборатория финансового анализа 10-1** · Автор: Ан Санъсун (генеральный директор M-Robo) · 2026-11-06

▶ Открыть страницу: https://adminmrobo.github.io/cashflow-lab/index.ru.html

Это одностраничный разбор, который ведут Доктор, ассистент Хару, Исследователь-дрозофила и АбаБот. Статьи называются по-корейски, и цифры считаются **прямым и косвенным методом**. Затем на реальном примере разбирается «компания с убытком и деньгами», а принципы составления превращаются в **промпт**, и код на **Python**, который написал ИИ, **проверяется** по данным отчётности.

> Câu hỏi cốt lõi: lỗ 58.1 tỷ won, vậy vì sao tiền mặt lại tăng 18.6 tỷ won?

## Язык

Эта серия доступна на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню откройте список языков 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом заходе на корейскую страницу, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается сразу.
- Чтобы открыть нужный язык сразу, добавьте в конец адреса, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Что здесь разбирается

| Часть | Раздел | Содержание | Материалы |
|---|---|---|---|
| Часть 1 | ① Тождество | Конец − начало = операционная + инвестиционная + финансовая | SG Chemical 2014 (пример 10-й недели) |
| | ② Прямой метод | Реальные деньги по статьям — регулятор, который двигает остатки | SG Chemical |
| | ③ Косвенный метод | Чистая прибыль 170 → денежный поток 270, пять ступеней | Seoul Co. 2014 |
| | ④ Пример | Lỗ ròng 58.12 tỷ, dòng tiền kinh doanh −51.16 tỷ, tài chính +78.62 tỷ | Wrtn Technologies 2025, аудиторское заключение (DART, 2026-04-14) |
| | ⑤ Сравнение | Доля реального оттока денег от чистого убытка — эффект переоценки по справедливой стоимости | OpenAI и Anthropic (публикации и аналитика третьих сторон) |
| Часть 2 | ⑥ Принципы | Восемь принципов составления отчёта о движении денег | K-IFRS 1007, ОСБУ |
| | ⑦ Промпт | Принципы + проверки A–E + формат вывода | `code/prompt_cashflow.md` |
| | ⑧ Код ИИ | Разбор на понятном языке pandas-кода, который написал ИИ | `code/wrtn_cashflow.py` |
| | ⑨ Проверка | Включите четыре типичные ошибки и посмотрите, поймает ли их проверка | Цифры отчётности |
| | Дуэль | Bản nháp của AI chỉ nhìn bảng cân đối kế toán (−507.5 trăm triệu won) so với kiểm tra đối chiếu số công bố (−511.6 trăm triệu won) | |

В конце есть **индекс знаний** (поиск и карта связей) и **пакет онтологии и библиографии** (JSON-LD, Turtle, CSV, CSL-JSON, BibTeX, RIS, ZIP).

## Структура репозитория

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Загрузка на GitHub

**Через веб-интерфейс:** создайте новый репозиторий и в *Add file → Upload files* перетащите все файлы и папки этой директории. `index.html` и `README.md` должны лежать в корне. Также загрузите скрытый файл `.nojekyll`.

**Через командную строку:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Открыть через GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Через 1–2 минуты страница откроется по адресу **https://adminmrobo.github.io/cashflow-lab/**.
3. Когда выберете лицензию, заполните `license` в `META` в `tools/kg_data.py` и пересоберите командой `python tools/build.py` (она попадёт в цитирование в пакете).

Страница работает без внешних скриптов. Единственный внешний запрос — шрифт (IBM Plex Sans KR); браузерное хранилище и cookie не используются.

## Запуск кода

Вставьте весь `code/wrtn_cashflow.py` в новую ячейку Colab и запустите. Данные уже внутри кода, файлы не нужны.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Чтобы попробовать другую компанию, вставьте в промпт из `code/prompt_cashflow.md` баланс, отчёт о прибылях и убытках и отчёт о движении денег из аудиторского заключения этой компании. Код, созданный ИИ, **используйте только после прохождения проверок A–E**.

## Пересборка страницы

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Источники и статус проверки

| Материалы | Статус |
|---|---|
| Wrtn Technologies, отчётность пятого года, аудит Daejoo, DART 2026-04-14 | Перенесено непосредственно из PDF. Общие стандарты бухгалтерского учёта, аудиторское мнение — безусловно положительное. Данные 2024 года не аудированы |
| Материалы 10-й недели «Отчёт о движении денег и финансовый анализ» | Перенесено непосредственно из первоисточника |
| Цифры Anthropic за 2025 | Аналитика третьей стороны (sec-api.io, Cestrian) со ссылкой на S-1, поданный 2026-10-26. Первоисточник SEC не проверен |
| Цифры OpenAI за 2025 | Сообщение о проверке FT утёкшей аудированной отчётности (CleanTechnica, Yahoo Finance). Не официальная публикация компании. Операционный денежный поток не опубликован |
| K-IFRS 1007, ОСБУ, IFRS 18 | Номера пунктов не указаны. Действующие редакции и даты применения уточнять у национального регулятора |

## Уведомление

- Эта страница предназначена для обучения и не является налоговой, бухгалтерской или инвестиционной консультацией.
- Значения ползунка ②, моделирование ошибки ⑨, начальные значения черновика в дуэли и запас денежного прочности (7,7 месяца) — учебные расчёты. Прямой метод ⑧ — учебная реконструкция, которой нет в отчётности (предполагается, что дебиторка входит в деньги от клиентов).
- Имена, сеттинг и изображения персонажей (Доктор, ассистент Хару, Исследователь-дрозофила, АбаБот) принадлежат автору Ан Санъсуну; без разрешения их использовать нельзя. АбаБот — персонаж лаборатории, реплики в сценах — метафоры.

© 2026 Ан Санъсун (Ahn Sangsun) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng nghiên cứu báo cáo lưu chuyển tiền tệ — từ phương pháp trực tiếp, gián tiếp đến kiểm tra mã AI sinh ra

**Phòng nghiên cứu Kế toán·Phân tích tài chính 10-1** · Bài viết · Ahn Sangsun (Giám đốc M-Robo) · 06/11/2026

▶ Xem trang: https://adminmrobo.github.io/cashflow-lab/index.vi.html

Bài giải thích một trang do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt. Tính báo cáo lưu chuyển tiền tệ theo **phương pháp trực tiếp và gián tiếp**, đọc "công ty lỗ mà tiền vẫn tăng" qua ví dụ thực tế, và chuyển nguyên tắc lập báo cáo thành **prompt** để **kiểm tra** mã **Python** AI sinh ra bằng số liệu công bố.

> Câu hỏi cốt lõi: lỗ 58.1 tỷ won, vậy vì sao tiền mặt lại tăng 18.6 tỷ won?

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: dùng ô 🌐 chọn ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ sẽ chuyển sang bản dịch đó. Khi mở địa chỉ bản dịch thì giữ nguyên.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/cashflow-lab/index.vi.html) |
<!-- /i18n:langtable -->

## Nội dung

| Phần | Mục | Nội dung | Tài liệu |
|---|---|---|---|
| Phần 1 | ① Đẳng thức | Cuối kỳ − Đầu kỳ = Kinh doanh + Đầu tư + Tài chính | SG Chemical 2014 (ví dụ tuần 10) |
| | ② Phương pháp trực tiếp | Tiền thực tế theo từng khoản — thanh điều chỉnh số dư | SG Chemical |
| | ③ Phương pháp gián tiếp | Lợi nhuận sau thuế 170 → tiền thuần HĐKD 270, năm bước | Seoul Co., Ltd. 2014 |
| | ④ Ví dụ | Lỗ ròng 58.12 tỷ, dòng tiền kinh doanh −51.16 tỷ, tài chính +78.62 tỷ | RuttenTech Technologies Co., Ltd. báo cáo kiểm toán 2025 (DART, 14/04/2026) |
| | ⑤ So sánh | Tỷ lệ tiền thực sự mất trong lỗ ròng — tác động của lỗ đánh giá giá trị hợp lý | OpenAI·Anthropic (báo chí·phân tích bên thứ ba) |
| Phần 2 | ⑥ Nguyên tắc | Tám nguyên tắc lập báo cáo lưu chuyển tiền tệ | K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp |
| | ⑦ Prompt | Nguyên tắc + kiểm tra A~E + định dạng đầu ra | `code/prompt_cashflow.md` |
| | ⑧ Mã AI | Đọc mã pandas do AI sinh ra bằng ngôn ngữ thường | `code/wrtn_cashflow.py` |
| | ⑨ Kiểm tra | Bật bốn lỗi thường gặp để xem kiểm tra có phát hiện không | Số liệu công bố |
| | Đối đầu | Bản nháp của AI chỉ nhìn bảng cân đối kế toán (−507.5 trăm triệu won) so với kiểm tra đối chiếu số công bố (−511.6 trăm triệu won) | |

Cuối trang có **Chỉ mục tri thức** (tìm kiếm·bản đồ quan hệ) và **Gói bản thể học·thư mục** (JSON-LD·Turtle·CSV·CSL-JSON·BibTeX·RIS, ZIP).

## Cấu trúc kho lưu trữ

```
index.html                  ← 해설 페이지 (단일 파일, 캐릭터 그림 포함)
.nojekyll · .gitignore      ← GitHub Pages 설정, 올리지 않을 파일
README.md
code/
  prompt_cashflow.md        ← 생성AI에 붙여 넣는 프롬프트 (원칙 + 검산 A~E)
  wrtn_cashflow.py          ← 뤼튼 2025 간접법·직접법 재구성·검산 (Colab에 그대로)
  sg_chemical.py            ← 10주차 예제 직접법·간접법
data/
  wrtn_2025_balance.csv           ← 재무상태표 영업 관련 계정 (기초·기말, 원)
  wrtn_2025_cashflow_disclosed.csv← 공시 현금흐름표 조정 항목 (원)
docs/
  wrtn_output.txt, sg_output.txt  ← 코드 실제 실행 결과
  IMG_10-1_cashflow.md            ← 이미지 제작 명세서
  COVER_00_index.md               ← 글 표지 생성 지시문 (Genspark 등)
tools/
  template.html, kg_data.py, build.py  ← index.html 다시 만들기
assets/
  sprites_page.js           ← 이 페이지에 쓴 캐릭터 표정 21종 (base64)
```

## Đưa lên GitHub

**Tải lên qua web:** tạo kho mới và dùng *Add file → Upload files* để kéo thả toàn bộ tệp và thư mục trong thư mục này. `index.html` và `README.md` phải nằm ở đầu kho. Cũng tải lên tệp ẩn `.nojekyll`.

**Tải lên bằng dòng lệnh:**

```bash
cd cashflow-lab
git init -b main
git config user.name  "adminmrobo"
git config user.email "sangsun.ahn@gmail.com"
git add .
git commit -m "현금흐름표 연구실 10-1 첫 공개"
git remote add origin https://github.com/adminmrobo/cashflow-lab.git
git push -u origin main
```

## Mở bằng GitHub Pages

1. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
2. Sau 1–2 phút có thể mở tại **https://adminmrobo.github.io/cashflow-lab/**.
3. Khi quyết định giấy phép, điền `license` vào `META` trong `tools/kg_data.py` rồi chạy lại `python tools/build.py` (thông tin này sẽ vào phần trích dẫn của gói tài liệu).

Trang chạy không cần script bên ngoài. Chỉ có một yêu cầu bên ngoài là phông chữ (IBM Plex Sans KR), không dùng bộ nhớ trình duyệt hay cookie.

## Chạy mã

Dán toàn bộ `code/wrtn_cashflow.py` vào ô mới trong Colab rồi chạy. Dữ liệu đã nằm trong mã nên không cần tệp nào khác.

```
python code/wrtn_cashflow.py
```

```
영업활동 현금흐름: -511.6 억원 (공시 -511.6 )
현금 증가: 186.4 | 기초 90.1 → 기말 276.5
검산 A·B·C·E 통과
[검산 D: 공시 조정액 vs 재무상태표 증감, 차이가 있는 계정]  선급비용 · 미지급금 · 미지급비용
```

Muốn thử với công ty khác, dán báo cáo tình hình tài chính, kết quả kinh doanh và lưu chuyển tiền tệ từ báo cáo kiểm toán của công ty đó vào prompt trong `code/prompt_cashflow.md`. Mã AI tạo ra **phải vượt qua kiểm tra A~E** rồi mới dùng.

## Tạo lại trang

```
python tools/build.py      # template.html + code/ + docs/ + kg_data.py → index.html
```

## Nguồn và trạng thái kiểm tra

| Tài liệu | Trạng thái |
|---|---|
| Báo cáo kiểm toán năm thứ 5 của RuttenTech Technologies Co., Ltd., Daejoo Accounting Corp., DART 14/04/2026 | Chép trực tiếp từ bản PDF gốc. Chuẩn mực kế toán doanh nghiệp, ý kiến kiểm toán chấp nhận. Báo cáo tài chính kỳ trước (2024) chưa được kiểm toán |
| Giáo trình tuần 10 "Báo cáo lưu chuyển tiền tệ và phân tích tài chính" | Chép từ bản gốc |
| Số liệu Anthropic 2025 | Phân tích bên thứ ba trích S-1 được báo cáo nộp ngày 26/10/2026 (sec-api.io, Cestrian). Chưa xác nhận bản gốc SEC |
| Số liệu OpenAI 2025 | Báo chí (CleanTechnica, Yahoo Finance) đưa tin FT đã xác minh báo cáo tài chính kiểm toán bị rò rỉ. Không phải công bố chính thức. Chưa có dòng tiền từ hoạt động kinh doanh |
| K-IFRS 1007, Chuẩn mực kế toán doanh nghiệp, IFRS 18 | Không ghi số đoạn. Kiểm tra quy định hiện hành và thời điểm áp dụng tại Hàn Quốc với Ủy ban chuẩn mực kế toán |

## Thông báo

- Trang này chỉ phục vụ giáo dục, không phải tư vấn thuế, kế toán hay đầu tư.
- Giá trị thanh trượt ②, mô phỏng lỗi ⑨, giá trị bản nháp trong trận đối đầu và thời gian sống của tiền (7,7 tháng) chỉ là phép tính minh họa. Phương pháp trực tiếp ⑧ là tái cấu trúc phục vụ bài giảng, không có trong báo cáo công bố (giả định khoản phải thu khác được tính vào tiền thu từ khách hàng).
- Tên, thiết lập và hình ảnh nhân vật (Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm, AbaBot) thuộc bản quyền của Ahn Sangsun, không được sử dụng khi chưa được phép. AbaBot là nhân vật của phòng nghiên cứu, lời thoại trong truyện chỉ là ví von.

© 2026 Ahn Sangsun · [Giới thiệu](https://adminmrobo.github.io/who_am_i/who_am_i.html)
