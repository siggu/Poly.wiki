# 데이터 크롤링

## 목차

- [크롤링 방식](#크롤링-방식)

- [링크 수집](#링크-수집)

  - [크롤링 규칙](#크롤링-규칙crawl_rules-tab_selectors)

  - [링크 중복 수집](#링크-중복-수집)

  - [링크 수집 전처리](#링크-수집-전처리)

- [크롤링 속도 개선](#크롤링-속도-개선)

- [LLM 기반 데이터 구조화](#llm-기반-데이터-구조화)

  - [2단계 파이프라인](#2단계-파이프라인)

## 크롤링 방식

파이썬을 이용한 데이터 크롤링은 주로

1. `requests`+`BeautifulSoup`

2. `Selenium`

하는 방식으로 나눌 수 있습니다.

두 방식의 차이는 정적 페이지를 크롤링하느냐 동적 페이지를 크롤링하느냐의 차이입니다.

수집하려는 모든 보건소 웹사이트는 **정적 페이지로 구성**되어 있었기에 `requests`와 `BeautifulSoup`를 이용한 크롤링을 수행했습니다.

</br>

## 링크 수집

모든 보건소 웹사이트는 정적 페이지로 구성되어 있지만, 각 보건소마다 웹사이트의 구조가 다르다는 문제가 있었습니다.

하나의 선택자 규칙만으로 모든 보건소를 커버할 수 없었을 뿐더러, `gnb`, `lnb`, `sub-menu` 등 크롤링해야 하는 메뉴의 구조도 제각각이었습니다.

</br>

### 크롤링 규칙(`CRAWL_RULES`, `TAB_SELECTORS`)

위 문제를 해결하기 위해, 각 보건소마다 크롤링 규칙(`CRAWL_RULES`)을 별도로 정의하여 해결했습니다.

```python
CRAWL_RULES = [
    {
        "name": "동작구 건강관리청 LNB",
        "domain": "dongjak",
        "main_selector": ".left-area .left-mdp1 > li > a",
        "sub_selector": [
            ".left-mdp1 > li.on > ul > li > a",
            ".tab-list li a",
        ],
    },
    ...
    {
        "name": "서울시 임신출산정보센터",
        "domain": "seoul-agi",
        "single_page": True,
        "menu_container": "#content-menu",
        "main_selector": ".menu-item > .menu-link",
        "sub_selector": ".menu-sub-item > a.menu-sub-link",
    },
]

```

또한 페이지 내부에서도 탭이 존재하는 경우가 있어, 탭 선택 규칙(`TAB_SELECTORS`)도 별도로 정의하여 해결했습니다.

```python
TAB_SELECTORS = [
    ".tabmenu ul li a",  # 강남구
    ".tab-list li a",  # 동작구
    ".tab-nav ul li a",  # 강북구
    ...
    ".tab_panel ul li button",  # 성북구
    ".content-tab ul li a",  # 양천구
]
```

이외에도 HTTP 설정, 쿠키 설정, SSL 설정 등 각 보건소의 특수 설정도 별도로 정의하여 크롤링을 수행했습니다.

</br>

### 링크 중복 수집

크롤링을 위한 초기 항목(링크) 수집 단계에서 아래와 같은 문제가 발생했습니다.

<img src="final/crawling/duplicated_links.png" width="70%"/>

`dep1`(모자보건)과 `dep2`(임신준비 지원)와 `dep2` 아래 `dep3` 중 첫 번째 정책 링크만 동일하게 설정되어 있는 경우가 존재했습니다.

똑같은 링크로 여러 번 수집되는 문제가 있어 이를 해결하기 위해 나중에 수집되는 링크는 무시하도록 설정했었습니다.

결국 위와 같은 경우 제목은 `dep1`의 제목으로, 내용은 `dep3`의 내용으로 수집되는 문제가 발생했습니다.

처음에는 하나의 크롤러로 분리를 했다가 여러 보건소에서 동일한 현상이 발생하여 하나의 전략으로 통일하여 해결했습니다.

해결 방법은 다음과 같습니다.

```python
DISTRICT_CONFIGS: Dict[str, Dict[str, Any]] = {
    "은평구": {
        "strategy_class": EPStrategy,
        "filter_text": "사업안내",
        "output_dir": "app/crawling/output/은평구",
        "max_workers": MAX_WORKERS_DEFAULT,
        "depth_scores": {2: 5000, 3: 10000, 4: 20000},  # 구체성 점수
    },
    ...
    "용산구": {
        "strategy_class": YongsanStrategy,
        "filter_text": None,
        "output_dir": "app/crawling/output/용산구",
        "max_workers": MAX_WORKERS_DEFAULT,
        "depth_scores": {1: 5000, 2: 10000},
    },
}
```

`depth_scores`라는 필드를 추가하여 `depth`가 증가할수록 점수가 높아지고, 최종 제목을 `depth`가 가장 높은 항목으로 설정하도록 변경했습니다.

</br>

### 링크 수집 전처리

보건소에서 제공하는 정보들 중에 취지에 맞는 정보도 있었지만 그렇지 않은 불필요한 정보들도 존재했습니다.

| <img src="final/crawling/junggu_improper_info.png" width="80%"> |                         <img src="final/crawling/seocho_improper_info.png" width="80%">                         |
| :-------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------: |
|          중구 - 보건사업 > 위생 > 공중위생 업종의 정의          | 서초구 - 생애주기건강관리 > 건강도시서초 > 담배연기 제로 서초 > 금연 FAQ > 흡연과태료 의견제출 및 이의제기 안내 |

이를 해결하기 위해 특정 단어들을 블랙리스트에 추가하여 링크 수집단에서 미리 제외할 수 있도록 설정했습니다.

```python
KEYWORD_FILTER = {
    "blacklist": [
        # 비건강/의료 관련 키워드
        "교육",
        "캠페인",
        "건강도시",
        "조사",
        ...
        "동물",
        "사진",
        "기관정보",
        "자료실",
        "정의",
    ]
}
```

</br>

## 크롤링 속도 개선

기존 크롤링 워크플로우는 다음과 같은 단계로 구성되어 있었습니다.

```
1. collect_initial_items: 초기 항목(링크) 수집
2. save_initial_items: 초기 항목 저장 (선택)
3. process_items_for_workflow: 항목 처리 및 구조화
4. persist_results: 결과 저장
5. print_workflow_summary: 요약 출력
6. on_workflow_complete: 완료 후 처리
```

수집된 링크에 대해서 하나씩 항목 처리 및 구조화(`process_items_for_workflow`)를 진행하고 있었기 때문에 매우 느린 속도를 보였습니다.

```
=================================================
⏱️  속도 측정 결과 요약
=================================================
[3_LLM_API호출]
  총 호출 횟수: 48회
  총 소요 시간: 189.83초
  평균 시간: 3.95초
  최소 시간: 2.05초
  최대 시간: 7.02초

[4_Sleep대기]
  총 호출 횟수: 48회
  총 소요 시간: 48.30초
  평균 시간: 1.01초
  최소 시간: 1.00초
  최대 시간: 1.02초

[5_페이지처리_전체]
  총 호출 횟수: 48회
  총 소요 시간: 229.48초
  평균 시간: 4.78초
  최소 시간: 2.79초
  최대 시간: 8.11초

[6_워크플로우_전체]
  총 호출 횟수: 1회
  총 소요 시간: 288.85초
  평균 시간: 288.85초
  최소 시간: 288.85초
  최대 시간: 288.85초
```

위 보건소의 경우는 수집된 링크가 48개밖에 되지 않지만, 수집된 링크가 제일 많은 보건소의 경우 160개가 넘는 항목이 존재하여 전체 워크플로우가 20분 이상 소요되는 문제가 있었습니다.

이를 개선하기 위해, 항목 처리 및 구조화 단계(`process_items_for_workflow`)를 [concurrent.futures.ThreadPoolExecutor](https://docs.python.org/3/library/concurrent.futures.html#concurrent.futures.ThreadPoolExecutor)을 이용하여 링크들을 병렬로 처리하도록 변경했습니다.

```
====================================================
⏱️  속도 측정 결과 요약
====================================================

[3_LLM_API호출]
  총 호출 횟수: 48회
  총 소요 시간: 166.59초
  평균 시간: 3.62초
  최소 시간: 1.26초
  최대 시간: 8.62초

[4_Sleep대기]
  총 호출 횟수: 48회
  총 소요 시간: 48.42초
  평균 시간: 1.01초
  최소 시간: 1.00초
  최대 시간: 1.04초

[5_페이지처리_전체]
  총 호출 횟수: 48회
  총 소요 시간: 225.83초
  평균 시간: 4.91초
  최소 시간: 2.07초
  최대 시간: 11.51초

[6_워크플로우_전체]
  총 호출 횟수: 1회
  총 소요 시간: 81.18초
  평균 시간: 81.18초
  최소 시간: 81.18초
  최대 시간: 81.18초
====================================================
```

> 약 3.5배 속도 개선 효과

</br>

## LLM 기반 데이터 구조화

의료 복지 정책을 사용자에게 제공할 때, 원본 텍스트에서 지원 대상과 지원 내용을 요약하여 제공하게 됩니다.

이를 위해 LLM을 이용하여 원본 텍스트에서 지원 대상과 지원 내용을 추출하는 방식을 사용했습니다.

### 2단계 파이프라인

LLM을 이용한 데이터 구조화는 2단계 파이프라인으로 구성되어 있습니다.

#### 전체 흐름

```
원본 HTML (raw_text)
    |
    | (텍스트 전처리)
    ↓
정제된 텍스트 (최대 20만 자)
    |
    | (1단계: 요약 생성)
    ↓
구조화된 데이터 (title, support_target, support_content)
    |
    | (2단계: 품질 평가)
    ↓
최종 데이터 + 품질 점수 (eval_target, eval_content)
```

#### 텍스트 전처리

##### 1. HTML 노이즈 제거

본문 HTML에서 불필요한 요소들은 제외하고 메인 컨텐츠를 찾아 정책 정보만 추출하게 합니다.

```python
def _extract_text_content(
    self, soup: BeautifulSoup, max_chars: int = 200000
) -> str:
    soup_copy = BeautifulSoup(str(soup), "html.parser")

    # 불필요한 요소 제외
    for selector in [
        "nav", "header", "footer", ".sidebar",
        ".menu", ".navigation", "#nav", "#header", "#footer",
        ".ad", ".advertisement", "script", "style", "noscript",
        ".cookie-banner", ".popup",
    ]:
        for el in soup_copy.select(selector):
            el.decompose()

    content_area = None

    # 메인 컨텐츠 영역 탐색
    for selector in [
        "main", "#content", "#main", ".content",
        ".main-content", ".contentArea", ".content-area",
        "article", ".article", "[role='main']",
        ".s_con_right", ".content-container", "sub-right",
    ]:
        content_area = soup_copy.select_one(selector)
        if content_area:
            break
    if not content_area:
        content_area = soup_copy.find("body") or soup_copy
```

##### 2. 테이블 추출 및 포맷팅

정책 정보가 테이블(표) 형태로 제공되는 경우가 많아, LLM이 조금이라도 이해하기 쉽도록 테이블을 별도로 추출하여 `[표 시작]` ~ `[표 끝]` 형태로 포맷팅합니다.

```python
def _extract_text_content(
    self, soup: BeautifulSoup, max_chars: int = 200000
) -> str:
    ...

    # 테이블 추출 및 포맷팅
    for table in content_area.find_all("table"):
        table_lines = ["[표 시작]"]
        headers = [
            th.get_text(strip=True)
            for th in table.find_all("th")
            if th.get_text(strip=True)
        ]
        if headers:
            header_line = " | ".join(headers)
            table_lines.append(header_line)
            table_lines.append("-" * len(header_line))
        for row in table.find_all("tr"):
            cells = [
                cell.get_text(strip=True)
                for cell in row.find_all(["td", "th"])
                if cell.get_text(strip=True)
            ]
            if cells:
                table_lines.append(" | ".join(cells))
        table_lines.append("[표 끝]\n")
        text_parts.append("\n".join(table_lines))
        table.decompose()
```

#### 1단계: 요약 생성

- 목적: 비정형 텍스트에서 구조화된 정보 추출

- 입력: 정제된 HTML 텍스트 (최대 20만 자), 제목 힌트 (옵션)

- 출력: 구조화된 데이터 (제목, 지원 대상, 지원 내용)

  ```python
  # ─────────────────────────────────────────────────────────────────────
  # 1단계: 요약 생성용 LLM 출력 스키마(점수 없음)
  # ─────────────────────────────────────────────────────────────────────
  class _LLMSummary(BaseModel):
      title: Optional[str] = None
      support_target: str
      support_content: str
  ```

- 프롬프트 규칙:

  ```python
  def _summarize_from_raw(
      self, raw_text: str, title_hint: Optional[str]
  ) -> _LLMSummary:
      RULES_SUMMARY = """
      너는 한국 복지/보건 사업 문서를 구조적으로 요약한다.

      [필드 분리]
      - support_target: '누가/어떤 조건으로' (지원 자격)
      - support_content: '무엇을/얼마나/어떻게/언제까지' (지원 내용)
      - 섞이지 않게 분리. 원문에 없는 조건/수치 생성 금지.
      - 대상 신호가 없으면 support_target='정보 없음'.

      [출력(JSON만)]
      {
      "title": "<제목 또는 null>",
      "support_target": "...",
      "support_content": "..."
      }
      """
  ```

#### 2단계: 품질 평가

- 목적: 요약문의 품질 점수 부여

- 입력: 요약된 지원 대상 텍스트, 요약된 지원 내용 텍스트

- 출력: 품질 점수 (지원 대상: 1~10, 지원 내용: 0~10)

  ```python
  # ─────────────────────────────────────────────────────────────────────
  # 2단계: 요약 평가용 LLM 출력 스키마(요약만 기반)
  # ─────────────────────────────────────────────────────────────────────
  class _LLMEval(BaseModel):
      eval_target: int = Field(ge=0, le=10, description="1~10")
      eval_content: int = Field(ge=0, le=10, description="0~10")

  ```

- 프롬프트 규칙:

  ```python
  def _evaluate_summary_only(self, target_text: str, content_text: str) -> _LLMEval:
      """
      주의: raw_text를 절대 사용하지 않는다.
      오로지 요약된 support_target / support_content만 입력으로 평가한다.
      """
      RULES_EVAL = """
      너는 아래 '요약문'만을 근거로 점수를 부여한다. 원문은 보지 않는다. 추론/추가 생성 금지.
      - "미취학 아동, 초·중·고등학교 학생, 성인"같은 연속적인 연령군 나열은 단일 조건으로 본다.
      - 동시에 충족해야 하는 조건만 복수 정성조건으로 인정한다.
      - "지역주민" 단독은 기본점수로 둔다.

      [지원대상 eval_target]
      1 : 정보 없음
      2 : 일반 거주 조건(지역주민/서울시민 등)
      3 : 단일 정성 조건 1개(청년/노인/장애/임산부/부부 등)
      4 : 일반 거주 조건 + 단일 정성 조건
      5 : 단일 정량 조건 1개(소득/병명/기간 등)
      6 : 정성 조건 2개
      7 : 정량 + 정성 복합조건
      8 : 다중 복합조건 or 정성 조건 4개
      9 : 명시적 행정기준 포함 복합조건
      10 : 예외 조항 포함 복합조건

      [지원내용 eval_content — 단일 종합(0~10, 정수)]
      - 0 : 지원내용 없음
      - 2 : 모호한 서술(‘지원합니다’ 등)
      - 4 : 항목은 있으나 금액/기간/횟수 등 핵심 세부 미기재
      - 6 : 금액/기간/횟수 중 1개 이상 구체 정보 포함
      - 8 : 지원항목 다수 + 절차/제외조건 등 복수 요소 포함
      - 10: 금액/횟수/기간/절차/예외 모두 구체적으로 명시


      [출력(JSON만)]
      {
      "eval_target": 1|2|3|4|5|6|7|8|9|10,
      "eval_content": 0|1|2|3|4|5|6|7|8|9|10
      }
      """
  ```
