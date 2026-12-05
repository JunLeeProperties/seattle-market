# 인수인계 (Handoff) — Jun Lee 시애틀 마켓 대시보드

다른 AI / 사람이 이어서 작업할 때 이 파일부터 읽으세요.

## 누구 / 무엇
- Jun Lee, Compass 부동산 브로커 (Greater Seattle). 425.766.9692 · junleeproperties.com · 영어/한국어/중국어
- 한국어 커뮤니티(카톡 단톡방)와 영어 손님용 시장 지표 웹페이지 + 월간 PDF 리포트

## 결과물
| 무엇 | 위치 |
|---|---|
| 라이브 웹페이지 | https://junleeproperties.github.io/seattle-market/ (영어: `?lang=en`) |
| 저장소 | github.com/JunLeeProperties/seattle-market (GitHub Pages, main 브랜치 루트) |
| 월간 PDF 리포트 (21쪽) | `report/YYYY-MM.pdf`. 10월호는 Claude Design 캔버스에서 편집(JunLee_Market_Report_2026-10_v2.pdf), 11월호부터는 저장소 밖 `compass/market-pulse-monthly/report-design/` 스크립트로 만듦 |

## 파일 구조
- `index.html` — 빌드 결과(직접 고치지 말 것). `src/build.py` 실행으로 생성
- `notes.json` — **모든 분석·의견 문장**. 페이지가 실행 중에도 이 파일을 읽어 반영
  - `areas.<도시ID>`: `label/tag/cls`(판정), `sub`(한 줄 요약), `read`(데이터 분석 4문장, 합니다체), `watch`(다음 달 볼 것), `jun_memo`(현장에서 보는 Jun의 의견, 자유 형식 문단 — Jun이 직접 제공하거나 작성을 요청한 내용만 사용, 미작성 지역은 빈 문자열)
  - `overview_title` + `overview`: 전체 시장 의견. 월간 분석 맨 앞(지역 고르기 위) 카드에 표시(주간 카드와 같은 모양). `overview`는 빈 줄로 문단을 나누고, 첫 문단만 보이고 나머지는 "더 읽기". `en.overview_title`, `en.overview`는 영어
  - `weekly`: 통합 주간 의견 `{title, paragraphs:[], source}`. `en.weekly`도 같은 구조. 카운티별 '이번 주 읽기'는 사용하지 않음.
  - `en`: 위와 같은 구조의 영어 버전
- `src/template.html` — 페이지 원본 (자리표시 `__LOGO__ __FACE__ __QR__ __DATA__ __WEEKLY__ __NOTES__`)
- `src/data.json` — 17개 지역 월간 데이터 (카운티 3 + 도시 14). NWMLS 시계열 2024-01~2026-11(35개월, 인덱스 34=2026년 11월), 도시 가격(p)은 NWMLS 3개월 이동(msp roll3, psrc=n3)
- `src/long.json` — NWMLS 10년 월별 원자료(2016-01~2026-11, 17개 지역, inv/cs/msia/mmt/mplpor/msp; 도시 msp는 roll3). data.json의 `L`에 합쳐 넣되 최근 35개월은 data.json 스냅샷 값으로 덮어씀
- `src/weekly.json` — 주간 데이터 배열 `[{start,end,King:[신규,펜딩,거래,가격인하,취소],...}]`
- `src/img.json` — 로고/사진/QR base64
- 빌드: `python3 src/build.py` → `index.html` 생성 → commit & push → 1~2분 뒤 반영

## 정기 업데이트
- **매주**: Jun이 카운티별 주간 카드 이미지 3장(NWMLS)을 줌 → `src/weekly.json`에 한 주 추가 → `notes.json`의 `weekly`(+`en.weekly`) 문장 갱신 → 빌드·푸시. 증감율은 자동 계산. 카드의 %와 직접 계산이 다르면 Jun에게 확인 (11/2~9 피어스 가격인하 222 vs 카드 3%↓ 불일치 확인 대기 중)
- **매월**: Jun이 NWMLS InfoSparks에 로그인 → 3개 카운티·14개 도시 지표 수집 (도시 가격은 calc=roll3 msp·mpsf) → `src/data.json` 갱신 → 17개 지역 분석 문장 재작성 → 빌드·푸시, PDF 리포트도 새로 제작
  - 다음 달 할 일: 시애틀은 단독주택/콘도를 나눠 받아 "콘도 재고" 가설 확인

## 마켓 리포트 PDF + QR
- QR → https://junleeproperties.github.io/seattle-market/report/ (고정 주소, QR 재인쇄 불필요)
- 매달: `report/YYYY-MM.pdf` 추가 → `report/reports.json`에 `{"file":"YYYY-MM.pdf","ym":"YYYY-MM","pages":N}` 한 줄 추가 → 푸시. 최신 달이 자동으로 맨 위, 나머지는 '지난 리포트'로 쌓임
- PDF 만들기(11월호부터): `make_report.py`가 지난달 디자인 파일을 틀로 숫자·표·그래프만 새 달 NWMLS 원자료로 다시 채움 → `dc2print.py` + Chrome 인쇄 → `check_report.py`가 PDF 글자와 그래프 좌표를 원자료와 따로 계산해 대조. 문구·디자인은 그대로.

## 판정 방식
재고 소진 기간·판매 소요일·최초 리스팅가 대비를 그 지역 예년(2024·2025년 9~11월 평균, 인덱스 8,9,10,20,21,22)과 비교. msi/dom ±15%, po ±0.8%p → 신호 점수. 거기에 거래 건수·새 매물·가격 흐름을 사람이 보고 최종 판정(뚜렷/기우는 중/신호 엇갈림)을 `notes.json`에 적음.

## Jun의 요청 스타일
- 리포트는 데이터 중심, AI 평가 금지. 의견은 "Jun의 의견" 칸에만, Jun 본인 말로
- 한국어: 데이터 설명은 따뜻한 "~합니다". Jun 의견은 본인이 제공한 문체와 의미를 유지하고, 명백한 띄어쓰기·문장부호만 정리. 딱딱하거나 번역투 금지
- 메기(seattlemaggiesun) 리포트 참고하되 베끼지 말 것
- 글 속 숫자에는 소수점을 쓰지 않음. 반올림하거나 "약", "대략"으로 씀(예: 23.1% → 23%, "4분의 1 가까이"). 숫자 카드, 표, 그래프는 소수점 그대로 둠. 낱말을 가운뎃점으로 잇지 않음(취소·만료 → "취소, 만료", 벨뷰·커클랜드 → "벨뷰와 커클랜드"). "Jun Lee · Compass"처럼 띄어 쓴 구분용 점은 괜찮음. (Jun, 2026-12-04)

## 남은 일
- Jun의 의견은 지역별 자유 형식 문단으로 관리. Jun이 명시적으로 요청한 지역은 데이터에 근거해 의견을 작성할 수 있음. 2026-11-16 스노호미시·페더럴웨이·타코마의 의견 작성 요청을 반영했고, 벨뷰·커클랜드·린우드와 피어스 문구를 수정. Renton, Kent, Maple-Valley, Redmond, Everett, Bothell은 빈칸 유지. 매수/매도 구분과 자동 생성 초안은 사용하지 않음. 12/4 Jun 요청으로 11월부터는 17개 지역 모두 의견이 있음(아래 2026-12-04 참고).
- (선택) market.junleeproperties.com 연결: DNS CNAME `market` → `junleeproperties.github.io` 추가 후 저장소에 `CNAME` 파일
- NWMLS 데이터 공개 게시 규정 확인

## 2026-11-16 지역 의견 수정 근거
- 스노호미시·페더럴웨이·타코마: `src/data.json`의 2026년 10월 지표와 시계열을 바탕으로 Jun의 요청에 따라 작성. 스노호미시는 조정 중이라는 점과 긍정적인 신호를 함께 설명. 페더럴웨이는 셀러 우세가 아닌 지표 간 차이로 혼조세를 설명. 타코마는 중간가 상승과 sqft당 가격 하락을 구분.
- 벨뷰의 최근 펜딩 소폭 증가 및 커클랜드 98034의 $1M 이하 매물 증가·펜딩 유지: Jun이 직접 제공한 관찰. 저장된 월간 데이터에는 펜딩·ZIP별 가격대 데이터가 없으므로 임의의 증가율이나 비교 기간을 덧붙이지 않음.
- 린우드 라이트레일의 가격 방어 효과는 Jun이 요청한 가설이며 인과관계로 확정하지 않음. 교통 연결 사실 확인: https://www.soundtransit.org/get-to-know-us/news-events/news-releases/light-rail-to-lynnwood-opens (2024-08-30 개통).
- Renton/Kent/Maple-Valley 개별 의견은 비우되, 전체 시장 의견과 King 카운티 내 지역 관련 내용은 유지.

## 2026-11-16 공유 전 검수
- 주간 수치는 Active를 신규 매물로 사용하며 First Look/Back On Market은 제외. 취소·만료는 Canceled+Expired. 11/9~16 기간은 직전 기간을 이어 붙인 것으로 Jun이 날짜를 따로 확인해 준 것은 아님.
- 피어스 직전 주 가격 인하 222건은 원자료 확인 대기. 현 주 322건과의 +45.0%는 계산상 맞지만 기준값 검증 전까지 확인 중 표시 유지.
- 도시 가격은 8~10월 3개월 기준, 카운티 가격과 기타 월간 지표는 10월. 가격 구성이나 협상 조건의 원인은 집계값만으로 단정하지 않음.
- 월간 장기/단기 시계열 17개 지역 일치 확인. 원본 NWMLS 내보내기와의 재대조는 수행하지 못함. 기존 Jun 관찰(도시별 펜딩, 98034 등)은 월간 JSON에 해당 원자료가 없음.
- 통합 주간 의견, 전체 시장 의견 및 관련 지역 의견을 회사 브리핑과 함께 정리. 미작성 지역 의견은 계속 빈칸 유지.

### 공식 공개 자료 대조에서 발견한 미해결 차이
- https://www.nwmls.com/wp-content/uploads/2026/11/Recaps-October2026.pdf (RES+CONDO)와 사이트 카운티 값이 다름. 원본 InfoSparks 필터/집계 설정 확인 없이 한쪽으로 덮어쓰지 않음. 월간 섹션에 안내 표시.
- King: 사이트 중간가 857750 / active 9509 / closed 1772, 공식 851250 / 7592 / 1756.
- Snohomish: 사이트 680000 / 3455 / 684, 공식 699250 / 2848 / 692.
- Pierce: 사이트 549953 / 4102 / 829, 공식 560000 / 3098 / 786.
- 내보낸 원본 또는 InfoSparks 필터가 보이는 화면 필요. 도시 원자료도 별도 검증 필요. 시계열 내부 일치/계산 검증은 원자료 정확성 인증이 아님.

## 2026-11-22 화면 개선 (Impeccable 검토 반영)
- 지역별 주소: `?area=bellevue`처럼 지역 ID(소문자)를 붙이면 그 지역이 바로 열림. 판정 칸의 "이 지역 링크 복사" 버튼이 이 주소를 복사(휴대폰은 공유창).
- 순서: 지역 선택 → 판정·숫자 → 데이터 분석·Jun의 의견 → 트렌드 → 전체 시장 의견 → 도시 비교. Jun이 확인한 순서. (12/4에 바뀜, 아래 참고)
- 그래프는 화면 폭에 맞춰 다시 그림(휴대폰 축 글씨 12px). 맨 위에 월간 리포트 PDF 버튼(`report/`), 주간 의견은 첫 문단 + "더 읽기", 스크롤 시 "지금 보는 지역" 바.
- 검토 기록 `.impeccable/`은 공개 저장소에 커밋하지 않음.

## 2026-12-04 11월 월간 갱신
- 숫자: NWMLS InfoSparks(2026-12-04 조회), 모든 주택 유형·필터 없음. 카운티는 월별, 도시 가격(msp·mpsf)은 roll3, 도시 나머지 지표는 월별. 지표 코드: inv, cs, nl, pl(펜딩), msia, mmt, mplpor, msp, mpsf.
- 갱신 도구와 원자료는 공개 저장소 밖 `compass/market-pulse-monthly/`에 있음 (입력표 CSV → `update_month.py`가 data.json·long.json·template 월 표기 갱신).
- 10월 값은 NWMLS가 늦게 들어온 거래를 반영해 조금 바뀌었지만(예: 킹 거래 1,772 → 1,796), 사이트의 10월 값은 게시한 그대로 두고 11월만 추가함.
- 11월 판정: 16개 지역이 신호 3개 모두 바이어 쪽, 에버렛만 1개(신호 엇갈림). 지역 문장(read·sub·watch)은 숫자로 다시 씀. 주간 글은 그대로 둠.
- Jun의 의견(17개 지역 jun_memo + 전체 의견과 제목, 한·영): Jun 요청(12/4)으로 11/23 회사 브리핑 내용과 11월 NWMLS 숫자를 함께 정리. 브리핑에 도시·카운티 얘기가 있으면 반영하고, 브리핑과 NWMLS 숫자가 다른 곳(Eastside 매물·가격, 피어스 거래량·판매 소요일)은 둘 다 적음. 브리핑에서 나온 숫자는 넣지 않음. 브리핑에 없던 지역은 NWMLS 숫자만 보고 씀. 데이터로 본 시장(read·sub·watch)에는 브리핑 내용을 넣지 않음. 숫자 대조 스크립트는 저장소 밖 `compass/market-pulse-monthly/2026-11/`.
- 화면(12/4): 전체 시장 의견을 월간 분석 맨 앞 카드로 옮김(지역 고르기 위, 주간 카드와 같은 모양). 순서: 주간 → 월간(전체 시장 의견 → 지역별로 보기: 지역 선택 → 판정·숫자 → Jun의 의견·데이터 분석 → 트렌드) → 도시 비교.
- 작년 11월 현재 매물 3곳(킹 6,335, 시애틀 2,660, 켄트 288)은 PDF와 같게 12/4 조회 값으로 맞춤(% 표시는 그대로). 그 밖의 과거 값 일부(2023년 초, 2024년 봄 등)는 12/4 조회 값과 달라서 그래프의 그 구간이 PDF와 다르게 보임. 확인 필요.
- 맨 위 리포트 버튼은 최신 PDF 달로 맞춤(지금 "11월 마켓 리포트 PDF"). `report/index.html`의 불러오기 실패 대비 링크도 최신 달로 바꿈.
