# `DIY/type/<N>.md` 작성 가이드 (후대 에이전트를 위한 조언)

이 문서는 교재 사진(`materials/textbook*`)을 바탕으로 타이핑·암기용 학습 노트인 **`DIY/type/<N>.md`**를 작성하거나 다듬는 에이전트를 위한 실전 지침서다.

`DIY/material/<N>.md`가 상세 해설서라면, **`DIY/type/<N>.md`는 고정폭(monospace) 에디터에서 눈으로 구조를 찍어 누르고 직접 타이핑하며 외우는 압축 노트**다. ‘많이 적을수록 친절하다’는 AI 특유의 과잉 친절을 버리고 아래 6가지 원칙을 엄격히 지킨다.

---

## 0. 절대 표기 제약 (Hard Rules)

1. **독일어 특수문자 금지 (ASCII 치환 필수)**
   * 영문/한글 키보드로 즉시 타이핑할 수 있어야 하므로 모든 독일어는 `ae`, `oe`, `ue`, `ss`로 표기한다 (`ä`, `ö`, `ü`, `ß`, `Ä`, `Ö`, `Ü` 사용 금지).
2. **예문 줄(`* ...`) 내 마크다운 꾸밈 금지**
   * 백틱(`` ` ``)은 파일 어디에도 쓰지 않는다.
   * 이탤릭(`*...*`)은 오직 `> ...` 어휘 해설 줄 안의 영어 연상 힌트에만 쓰고, `* ...` 독일어 예문 줄 안에는 절대 넣지 않는다.
3. **수록 범위**
   * 교재의 제목, 도입문, 본문 대화(Dialog), 어휘 상자(Wörter und Phrasen), 문화(Landeskunde), 문법(Grammatik)만 순서대로 담고 연습문제(Übungen)는 제외한다.

---

## 1. 문장 들여쓰기: ‘줄 길이 끊기’가 아니라 ‘구문 트리 시각화’

AI가 가장 자주 범하는 실수는 문장을 3~4단어씩 적당한 호흡으로 끊어, 문법 층위가 다른 성분들을 같은 들여쓰기 레벨에 나열하는 것이다. 들여쓰기는 **오직 통사 구조(괄호·절·병렬 범위)를 드러낼 때만** 쓴다.

* **짧고 자명한 단문·주절은 쪼개지 않는다.**
  * `* Ja, hier ist mein Reisepass.` / `* Lieber auf ein Konto.`처럼 이미 구조가 뻔한 짧은 문장을 두세 줄로 쪼개지 않는다.
* **단문의 동사괄호(Satzklammer)**
  * 화법조동사·분리동사 구문은 상위 불릿에 `[앞 성분 + 정동사]`, 하위 불릿에 `[중간 성분]`과 `[문장 끝 본동사/분리전철]`을 둔다.
* **주절 + 종속절(`weil`, `wenn`, `dass` 등)의 3단 구조**
  * **0단계:** 주절 전체
  * **1단계:** `접속사 + 주어 ...`와 문장 맨 끝 `정동사`를 **같은 레벨**에 놓아 종속절의 양끝 괄호를 맞춘다.
  * **2단계:** 그 정동사에 걸리는 내부 목적어·동사원형구를 한 단계 더 들여쓴다.
* **`und` / `oder` 병렬 대칭**
  * 공통 요소 아래에 `[병렬항 A]` / `und(oder)` / `[병렬항 B]`를 대칭으로 두어 어디까지 묶이는지 한눈에 보이게 한다.

### 나쁜 예 (AI의 기계적 줄바꿈) vs 좋은 예 (구문 트리)

```markdown
# Bad: zur Bank(주절 부사구)와 weil 절이 같은 레벨, moechte가 뒷구절에만 붙은 것처럼 보임
* Minho geht heute
    * zur Bank,
    * weil er die Reiseschecks einloesen
    * und ein Konto eroeffnen moechte.

# Good: 주절(0단) -> 종속절 괄호 weil er ... moechte(1단) -> 병렬 동사원형구(2단)
* Minho geht heute zur Bank,
    * weil er
        * die Reiseschecks einloesen
        * und
        * ein Konto eroeffnen
    * moechte.
```

```markdown
# Bad: in bar까지 einzahlen에 걸리는 것('현금으로 입금?')처럼 오독 유발
* Moechten Sie das Geld
    * in bar
    * oder auf ein Konto
    * einzahlen?

# Good: '[현금으로 받기] 또는 [계좌에 입금하기]' 대칭 구조가 즉시 보임
* Moechten Sie das Geld
    * in bar
    * oder
    * auf ein Konto einzahlen?
```

---

## 2. 어휘(`>`) 선별: 기출 생략 & 최소 재료 원칙

1. **이전 과(`1 ~ N-1`) 학습자를 존중한다**
   * 이미 앞 챕터에서 정착된 기초 어휘(`gehen`, `kommen`, `haben`, `tun`, `muss`, `soll` 등)를 다시 풀이하지 않는다.
   * 같은 파일 안에서도 앞에서 이미 풀이한 단어(`die Reise`, `weisen`, `sparen` 등)를 뒤에서 중복 기재하지 않는다.
2. **투명한 합성어는 구성 요소만 적는다**
   * `die Reise` + `der Scheck`만 알면 `der Reisescheck`(여행자수표)의 뜻·성·복수형(독일어 합성명사는 항상 뒷명사를 따름)은 100% 도출된다. 긴 합성어 행을 빼야 표의 공백 패딩도 줄고 핵심 재료만 남는다.
3. **명사 표기 스키마 고정**
   * 항상 `> 관사 단수 -> 복수 : 한국어 뜻` 순서를 유지한다 (동음이의어라도 한글을 앞으로 빼지 않는다).
4. **교재 어휘 상자의 어색한 뜻은 문맥·문법에 맞게 교정한다**
   * 교재 단어장이라도 기계적으로 베끼지 않는다 (예: 수표를 바꾸는 `einloesen`에 적힌 ‘환불받다’ → `현금화하다, 교환하다`; 자동사 `eingehen`에 섞인 타동사 ‘입금하다’ → `들어오다, 입금되다`).
5. **문법 기능어·격 지배는 한 줄에 함께 적는다**
   * `weil : ~때문에 (동사 맨 끝, *while*)`, `einzahlen : 입금하다 (auf + 4격)`, `anlegen : 저축하다, 투자하다 (auf + 3격)`, `unterschreiben : 서명하다 (비분리, *subscribe*)`.

---

## 3. 블록 분리와 어간(어근) 우측 정렬

한 문장의 어휘 해설 안에서도 모든 단어를 한 덩어리로 뭉치지 않고 **품사·어근 패밀리별로 빈 줄을 띄워 블록을 나눈다** (`[명사 묶음]` / `[어근별 파생 동사·형용사 묶음]` / `[문법 기능어]`).

특히 같은 어근에 전철(접두사)이 붙는 단어군은 기계적인 좌측 정렬을 버리고, **앞에 공백을 넣어 어간이 세로로 나란히 정렬되게(우측 정렬)** 배치한다. 그러면 전철(`ein-`, `er-`, `an-`, `aus-`, `unter-`)이 왼쪽으로 툭 튀어나와 조어 원리가 설명 없이도 눈에 박힌다.

```markdown
> die Reise  -> Reisen  : 여행 (*rise*: 일어나 출발)
> der Scheck -> Schecks : 수표 (*check*)
> das Konto  -> Konten  : 계좌 (*account*)

>    loesen : 풀다 (*loose*)
> einloesen : 현금화하다, 교환하다

>    offen  : 열린 (*open*)
>   oeffnen : 열다
> eroeffnen : 개설하다, 새로 열다
```

```markdown
>    voll    : 가득 찬  (*full*)
>    fuellen : 채우다   (*fill*)
> ausfuellen : 기입하다 (*fill out*)
```

---

## 4. 영어 연상 힌트 `(*...*)`: 학술 어원학이 아니라 ‘최단 거리 암기 훅’

학습자는 영어를 할 줄 안다. 단, 우리의 목표는 엄밀한 역사언어학 논문 표기가 아니라 **가독성을 해치지 않는 선에서 단어가 머리에 꽂히는 짧은 힌트**를 주는 것이다.

1. **영어 단어는 무조건 1개만 쓴다**
   * `(*cheque* / *check*)`, `(*near* / *nigh*)`, `(*pass* / *passport*)`처럼 슬래시로 두 개씩 늘어놓지 않는다. 가장 직관적인 하나(`(*check*)`, `(*pass*)`)만 남긴다.
2. **한국어 뜻과 영어 단어만으로 바로 이어지면 설명을 일절 붙이지 않는다**
   * Bad: `die Bank -> Banken : 은행 (*bench* -> 환전상 탁자 -> *bank*)` (`Bank`는 그냥 영어 `bank`에서 0초 만에 직결되는데 굳이 `bench`부터 돌아갈 이유가 없다!)
   * Good:
     ```markdown
     > die Bank -> Banken : 은행 (*bank*)
     > die Bank -> Baenke : 벤치 (*bench*)
     ```
   * 마찬가지로 `stellen : 세우다, 두다 (*stall*)` / `anstellen : 고용하다 (*install*)`, `schreiben : 쓰다 (*scribe*)` / `unterschreiben : 서명하다 (비분리, *subscribe*)`처럼 영어 단어 하나면 충분한 곳에 사족을 달지 않는다.
3. **어간 정렬로 이미 구조가 보이는 파생어는 어근 줄에만 힌트를 둔다**
   * 위 줄에 `loesen : 풀다 (*loose*)`, `offen : 열린 (*open*)`, `legen : 놓다, 두다 (*lay*)`가 있으면 바로 아래 `einloesen`, `eroeffnen`, `anlegen`에 또 영어 풀이를 중복하지 않는다.
4. **의미 점프가 클 때만 2~3어절 징검다리를 놓는다**
   * 영어 단어의 현대 뜻과 독일어 뜻 사이에 한 단계 연상이 꼭 필요한 경우에만 극도로 압축해 적는다.
   * 예: `여행 (*rise*: 일어나 출발)`, `돈 (*yield*: 치르다)`, `수, 숫자 (*teller*: 세다)`, `현금의 (*bare*: 날것의 돈)`, `계좌이체, 지로 (*gyro*: 순환)`, `이자 (*census*: 공과금 -> 이자)`, `요금, 수수료 (*bear*: 부담할 몫)`.
5. **현대 영어에서도 안 쓰는 고어·억지 어원은 버린다**
   * `meed`, `brook`, `nigh`, `roost`, `erstwhile`처럼 힌트 자체가 낯선 영어 고어이거나 억지 끼워맞추기인 경우에는 과감히 힌트를 생략한다.

---

## 5. 고정폭(Monospace) 열 정렬: `->`, `:`, 그리고 `(` 시작점까지 맞추기

같은 블록(빈 줄 없이 이어진 줄들) 안에서는 다음 세 가지 세로열이 고정폭 폰트에서 칼같이 맞아야 한다:
1. 명사 복수형 화살표 **`->`**
2. 뜻 구분 콜론 **`:`**
3. 뒤따르는 보충/어원 괄호 **`(`**

> **주의 (한글 전각 폭 계산):** 고정폭 에디터에서 영문·숫자·공백·기호는 **1칸**, **한글 음절은 2칸**을 차지한다. 글자 수(`len()`)가 아니라 **화면 표시 폭(display column width)** 기준으로 공백을 채워야 `(` 위치가 어긋나지 않는다. 또한 한국어 뜻 중간에 `개설하다, (새로) 열다`처럼 불필요한 괄호를 넣어 세로 정렬선을 어지럽히지 않는다.

```markdown
# Bad: 글자 수만 보거나 공백을 안 맞춰 '(' 시작 열이 삐뚤빼뚤함
>   stellen : 세우다, 두다 (*stall*)
> anstellen : 고용하다 (*install*)

# Good: '세우다, 두다'(12칸) vs '고용하다'(8칸) + 공백 4칸 -> '('가 정확히 27열에서 일치
>   stellen : 세우다, 두다 (*stall*)
> anstellen : 고용하다     (*install*)
```

```markdown
# Good: ':' 열(21열)과 '(' 열(32열)이 모두 일치
> das Geld -> Gelder : 돈       (*yield*: 치르다)
> die Zahl -> Zahlen : 수, 숫자 (*teller*: 세다)
```

---

## 6. 문법(Grammatik) 섹션: 평행 대조 시각화

어순이나 형태가 바뀌는 문법 규칙(평서문 → 명령문, 주문장 → 부문장 정동사 후치 등)은 짧은 예문을 여러 줄 불릿으로 잘게 쪼개지 말고, **위아래 두 줄을 나란히 놓고 공백으로 열을 맞춰 무엇이 어디로 이동했는지 눈으로 즉시 보이게** 만든다.

```markdown
# 명령법 도치 대조
* Sie legen das Geld auf dem Sparkonto an.
* Legen Sie das Geld auf dem Sparkonto an!

* Sie sind  ruhig.
* Seien Sie ruhig!
```

```markdown
# 주문장(2번째 자리 정동사) -> 부문장(문장 끝 정동사) 이동 시각화
*      Sie koennen dann mehr Zinsen bekommen.
* Weil Sie         dann mehr Zinsen bekommen koennen, ...

*      Man moechte Miete oder Gebuehren ueberweisen.
* Wenn man         Miete oder Gebuehren ueberweisen moechte, ...
```

---

## 7. 작성 후 필수 자동 점검 스크립트

파일을 저장한 뒤에는 반드시 아래 두 명령으로 **금칙 문자(`äöüß`, 백틱)**와 **블록별 `:`, `(` 모니터 열 정렬**을 검증한다.

```bash
# 1) 움라우트·에스체트·백틱 잔존 여부 확인 (출력이 없어야 정상)
grep -n '[äöüßÄÖÜ`]' DIY/type/<N>.md

# 2) 블록별 ':' 및 '(' 고정폭 열(column) 위치 확인
python3 -c '
import sys, unicodedata
def w(s):
    return sum(2 if unicodedata.east_asian_width(c) in ("W", "F") else 1 for c in s)
with open(sys.argv[1]) as f:
    for i, line in enumerate(f, 1):
        line = line.rstrip("\n")
        if line.startswith(">"):
            c_col = w(line[:line.index(":")]) if ":" in line else -1
            p_col = w(line[:line.index("(")]) if "(" in line else -1
            print(f"{i:3d} [:= {c_col:2d} | (= {p_col:2d}]: {line}")
        elif line == "":
            print("")
' DIY/type/<N>.md
```
