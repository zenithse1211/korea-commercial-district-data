# Korea Commercial District Data (서울 상권 행정동 데이터)

> Start with the free two-site comparison or Gangnam CSV sample. Need repeatable comparisons across Seoul? Get all 427 dongs in CSV and Parquet for US$29 once. If you need a one-page English memo for two named Seoul sites instead, see the US$49 example and request your own.
>
> [Two-site comparison example](https://krdata-commercial-area.pages.dev/samples/sample-memo-seongsu-hongdae.html) · [Gangnam CSV sample](https://krdata-commercial-area.pages.dev/samples/adong-commercial-profile-sample.csv) · [Full 427-dong dataset — US$29](https://buy.polar.sh/polar_cl_dM96fr1q47tc2mpbCijip29nuEHjT9CI08WeC41U4aZ?utm_source=github&utm_medium=owned_public&utm_campaign=krdata_launch_20261223&utm_content=seoul_readme_v1)

> **Skip 5 messy Korean gov APIs.** Get clean English JSON & CSV/Parquet of Seoul's 552,422 stores, 427 administrative dongs, demographics, and 12-month real-estate metrics — zero Korean required.

**Seoul commercial area API** and **Korea retail POI JSON** for AI agents and analysts: store counts by industry, administrative-dong population and age structure, and 12-month real-estate trade metrics. **Seoul market entry data** built from **Korean government data (English)** — packaged as a live JSON API (x402 pay-per-call), a downloadable dataset (free Gangnam-gu sample here, full 427-dong edition), and an agent skill.

- **Live API (x402 paid, $0.01/call):** `https://krdata-api.krdata.workers.dev` — `GET /v1/x402/area-summary?lat={lat}&lng={lng}&radius={radius}`
- **Free two-site comparison (live, no API key):** `GET https://krdata-api.krdata.workers.dev/v1/compare?lat1={lat1}&lng1={lng1}&lat2={lat2}&lng2={lng2}&radius={radius}` — 2 sites per call, 30 requests/minute and 50 calls/day per IP; over the daily limit HTTP 429 with upgrade guidance (full 427-dong dataset: $29 bundle)
- **OpenAPI discovery spec:** `https://krdata-api.krdata.workers.dev/openapi.json` (OpenAPI 3.1.0 — the paid x402 route, read by x402scan)
- **Agent Card:** `https://krdata-api.krdata.workers.dev/.well-known/agent.json` (alias `/.well-known/agent-card.json`)
- **MCP:** `https://krdata-api.krdata.workers.dev/mcp` (GET discovery; POST JSON-RPC 2.0 `initialize` / `tools/list` / `tools/call` — never spends funds)
- **Public settlement ledger:** `https://krdata-api.krdata.workers.dev/ledger.json` — 8 columns incl. `channel (self-declared)`, `criterion_version` (beside `amount`) and `what the buyer got`, plus dispatch-to-cash `route`, `request_at`, `settled_at`, `latency_seconds`, and `payer_verification` / `settlement_checks` (one-hop Base funding-source check); settled x402 calls are recorded live from D1 — 0 rows until the first settlement (see [LEDGER.md](LEDGER.md))
- **x402scan listing:** https://www.x402scan.com/server/40a08096-6024-4d5f-b5e7-aeacdc4b419f
- **Website:** `https://krdata-commercial-area.pages.dev`
- **Machine-readable overview:** `https://krdata-commercial-area.pages.dev/llms.txt`
- **Contact:** zenithse1211@gmail.com

### Channels & listings

- **GitHub (this repository — free Gangnam-gu sample, schema, column dictionary, agent skill):** https://github.com/zenithse1211/korea-commercial-district-data
- **Hugging Face (free Gangnam-gu sample, 22 dongs × 75 columns, CSV + Parquet):** https://huggingface.co/datasets/zenithse/korea-commercial-district-sample
- **ClawHub agent skill:** https://clawhub.ai/zenithse1211/skills/korea-commercial-district
- **Apify Actor:** https://apify.com/krdatahub/seoul-commercial-district-api
- **API.market listing:** https://api.market/store/kr-data-hub/seoul-commercial-area
- **x402scan listing:** https://www.x402scan.com/server/40a08096-6024-4d5f-b5e7-aeacdc4b419f
- **Full dataset ($29 one-time, Polar):** https://buy.polar.sh/polar_cl_dM96fr1q47tc2mpbCijip29nuEHjT9CI08WeC41U4aZ

---

## Quick facts (release 2026-09)

| Item | Value | Reference date / source |
|---|---|---|
| Coverage | Seoul, all 25 autonomous districts (gu), 427 administrative dongs | sigungu codes 11110–11740 |
| Stores | 552,422 establishments; 10 major categories + top mid-level industries | 2026-09-30, SEMAS |
| Population | 9,267,084 residents; sex, 4 age groups (0–19, 20–39, 40–59, 60+) | 2026-11, MOIS |
| Real estate | Apartment & commercial/office trades, district (sigungu) level | completed 12 months, 2025-12 to 2026-11, MOLIT |
| Grain | 1 row = 1 administrative dong (`adong_code`, 8 digits) | 75 columns |
| Privacy | Aggregates only — no store names, phones, e-mails, addresses, coordinates, or personal data | — |

Store counts are a quarterly point-in-time snapshot, not foot traffic and not a live count. Real-estate figures belong to the dong's district (sigungu), not to the dong itself. Prices are in **KRW 10,000 (만원)**. Statistics only — not investment, legal, tax, or business advice, and not sponsored or endorsed by the data providers.

---

## Live API

```bash
# Unpaid request → HTTP 402 + x402 PaymentRequirements ($0.01 USDC on Base)
curl -i "https://krdata-api.krdata.workers.dev/v1/x402/area-summary?lat=37.4979&lng=127.0276&radius=500"
```

| Parameter | Required | Notes |
|---|---|---|
| `lat`, `lng` | yes | WGS84 decimal degrees |
| `radius` | no | metres, default 500, allowed 100–2000 (alias `radius_m`) |

Endpoints: `GET /v1/compare` (free 2-site comparison — no API key, no payment; 2 sites per call, 30 requests/minute and 50 calls/day per IP; over the daily limit HTTP 429 `RATE_LIMITED` with upgrade guidance "full 427-dong dataset: $29 bundle"), `GET /v1/x402/area-summary` (summary via x402, $0.01 USDC on Base per call), `GET /v1/x402/compare` (scaffolded 3–10 site batch comparison, $0.02/call planned — NOT enabled yet: answers 501 `NOT_ENABLED` and takes no payment until x402 end-to-end settlement verification), `GET /.well-known/x402.json` (x402 discovery metadata; also `/.well-known/x402` and `/x402`), `GET /openapi.json` (OpenAPI 3.1.0 discovery spec — the paid route with `x-payment-info` plus the free `/v1/compare` route; the document x402scan reads), `GET /health` (liveness), `GET /` (self-describing index). The x402 endpoint is live: an unpaid request returns HTTP 402 with an x402 v2 PaymentRequired document — the same JSON object in the response body and base64-encoded in the `PAYMENT-REQUIRED` header (`x402Version: 2`, `accepts[0]`: `scheme: "exact"`, `network: "eip155:8453"`, `amount: "10000"` = $0.01 USDC, USDC asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`, `payTo: "0xf1e305e23ede4fcd02f053f2265addf43ca18c21"`, `resource.url: "https://krdata-api.krdata.workers.dev/v1/x402/area-summary"`, `mimeType: "application/json"`, `accepts[0].outputSchema`, `extensions.bazaar`). To pay, resend with a base64 PaymentPayload in `X-PAYMENT` (x402 v1) or `PAYMENT-SIGNATURE` (x402 v2); after facilitator verification and on-chain settlement the response is `200 OK` with the summary JSON and an `X-PAYMENT-RESPONSE` / `PAYMENT-RESPONSE` header (base64 SettlementResponse). A failed verification or settlement returns HTTP 402. Out-of-coverage points return `404 OUT_OF_COVERAGE` before settlement (not charged). Facilitator: `https://facilitator.payai.network` (keyless).

### Free two-site comparison (live)

```bash
curl "https://krdata-api.krdata.workers.dev/v1/compare?lat1=37.5445&lng1=127.0557&lat2=37.5563&lng2=126.922&radius=500"
```

| Item | Value |
|---|---|
| Price | Free — no API key, no payment |
| Scope | 2 sites per call (`lat1`/`lng1` = A, `lat2`/`lng2` = B), shared `radius` default 500 m (100–2000) |
| Rate limit (per IP) | 30 requests/minute **and** 50 calls/day (Asia/Seoul calendar day) |
| Over the daily limit | HTTP 429 `RATE_LIMITED` with upgrade guidance: **full 427-dong dataset: $29 bundle** (Polar) or the paid single-site endpoint |
| Response | `query`, `candidates[]` (A/B: `area`, `stores` with `top_category`, `food_beverage_ratio`, top-5 `by_category`; `residents`; `property_12m_district`; `living_population` unverified), `comparison[]` (`comparable`, `unit`, `reason_en` or `diff_percentage_points` + `diff_pp` alias), `data_as_of`, `sources`, `scoring: "none (no composite site score)"`, `wording` |
| Same administrative dong | `same_dong: true`; dong residents shown once in `common_background` (`comparable: false`) |
| Cache | `Cache-Control: no-store` (every call is counted and rate-limited) |
| 3–10 sites | Paid `GET /v1/x402/compare` (3–10 sites, $0.02 USDC per call via x402) — planned, **not enabled yet**: 501 `NOT_ENABLED`, no payment requested or accepted |

Example figures (Seongsu 37.5445,127.0557 vs Hongdae 37.5563,126.922, 500 m): stores 3,186 vs 5,121; Food & Beverage share 19.6% vs 25.6% (+6.0 pp); residents 9,232 vs 23,236; residents aged 20–39 32.6% vs 45.0% (+12.3 pp); no composite score.

What one response contains (`200 OK`):

- `query` — `{lat, lng, radius_m}`
- `area` — district and administrative-dong codes/names (KR + EN), `adong_basis`, `real_estate_unit`
- `stores.total_count` — stores within the radius (Haversine)
- `stores.by_category` — the 10 major categories `{code, name_en, name_kr, count, ratio}` (fixed vocabulary, zero counts included)
- `stores.top_subcategories` — up to 5 mid-level categories
- `demographics` — `reference_month`, `total_population`, `age_groups`
- `real_estate_12m` — district-level apartment and commercial trade count and median price (만원)
- `metadata` — `api_version`, `data_reference_dates`, `sources[]`, `notes[]`

Errors return `{"error": {"code", "message", "details"?}}`: `400 MISSING_PARAMETER` / `INVALID_PARAMETER`, `402 PAYMENT_REQUIRED` (x402 endpoint only — unpaid or invalid payment, body is the x402 PaymentRequirements JSON — or verification/settlement failed), `404 OUT_OF_COVERAGE` (point is not within 500 m of a covered store, e.g. outside Seoul), `404 NOT_FOUND`, `405 METHOD_NOT_ALLOWED`, `429 RATE_LIMITED` (free `/v1/compare` only — over 30 requests/minute or 50 calls/day per IP; the daily-limit body carries upgrade guidance: full 427-dong dataset: $29 bundle), `501 NOT_ENABLED` (`/v1/x402/compare` scaffold, no payment accepted), `500 INTERNAL_ERROR`.

### Paid x402 endpoint (live)

```bash
# 1) Unpaid request → HTTP 402 + PaymentRequirements ($0.01 USDC on Base)
curl -i "https://krdata-api.krdata.workers.dev/v1/x402/area-summary?lat=37.4979&lng=127.0276&radius=500"
# 2) Resend with the x402 PaymentPayload base64-encoded in X-PAYMENT (v1) or PAYMENT-SIGNATURE (v2)
#    → HTTP 200 + same JSON + X-PAYMENT-RESPONSE / PAYMENT-RESPONSE
# Discovery metadata: https://krdata-api.krdata.workers.dev/.well-known/x402.json
# OpenAPI 3.1.0 discovery spec: https://krdata-api.krdata.workers.dev/openapi.json
```

| x402 item | Value |
|---|---|
| Price | $0.01 per call = `10000` atomic units of USDC (6 decimals) |
| Asset | USDC on Base mainnet `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` |
| Network | `base` (x402 v1) / `eip155:8453` (x402 v2) |
| Pay to | `0xf1e305e23ede4fcd02f053f2265addf43ca18c21` |
| Scheme | `exact` (EIP-3009 transferWithAuthorization) |
| Facilitator | `https://facilitator.payai.network` (`/verify`, `/settle`) |
| Discovery | `GET /.well-known/x402.json` (also `/.well-known/x402`, `/x402`); `GET /openapi.json` (OpenAPI 3.1.0, read by x402scan) |
| Directory listing | https://www.x402scan.com/server/40a08096-6024-4d5f-b5e7-aeacdc4b419f (live) |

### Discovery: OpenAPI 3.1.0 & x402scan

```bash
curl -s "https://krdata-api.krdata.workers.dev/openapi.json"
```

`GET /openapi.json` returns an **OpenAPI 3.1.0** document (`info.title` "Korean Commercial Area Summary API", `info.version` "1.1.0", `servers[0].url` `https://krdata-api.krdata.workers.dev`, contact zenithse1211@gmail.com) that describes the paid route:

- `GET /v1/x402/area-summary` — paid: `x-payment-info.price` = fixed `0.01` USD, plus x402 protocol details (scheme `exact`, network `eip155:8453`, USDC asset `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`, `payTo`, amount `10000` atomic units, 6 decimals, facilitator `https://facilitator.payai.network`).

x402 directories read `/openapi.json` to discover the API and its pricing. The API is listed live on **x402scan**: https://www.x402scan.com/server/40a08096-6024-4d5f-b5e7-aeacdc4b419f

Verified reference points (500 m):

| Place | lat | lng | Stores | Dong | Top category |
|---|---|---:|---:|---|---|
| Gangnam Station (강남역) | 37.4979 | 127.0276 | 6,639 | 역삼1동 | Science & Technology 2,386 (35.94%) |
| Hongdae Entrance (홍대입구) | 37.5572 | 126.9245 | 5,399 | 서교동 | Food & Beverage 1,330 (24.63%) |
| Myeongdong (명동) | 37.5636 | 126.9826 | 4,711 | 명동 | Retail 1,900 (40.33%) |
| Seongsu (성수) | 37.5445 | 127.0557 | 3,186 | 성수2가3동 | Science & Technology 1,211 (38.01%) |
| Yeouido (여의도) | 37.5219 | 126.9245 | 2,920 | 여의동 | Science & Technology 1,304 (44.66%) |

A captured sample response for Gangnam Station (500 m) is in [`docs/area-summary-gangnam-station-500m.json`](docs/area-summary-gangnam-station-500m.json).

---

## What is in this repository

| Path | What it is |
|---|---|
| `samples/sample_gangnam_commercial_districts_202609.csv` | **Free sample dataset**: Gangnam-gu (11680), 22 administrative dongs, 75 columns, UTF-8 with BOM |
| `samples/sample_gangnam_commercial_districts_202609.parquet` | Same sample, Apache Parquet (Snappy) |
| `docs/README_DATA_SCHEMA.md` | Dataset and schema guide (KR + EN): columns, reference dates, method notes |
| `docs/column_dictionary.csv` | Machine-readable dictionary of all 75 columns (`column_name, unit, description_kr, description_en, source`) |
| `docs/dataset_manifest.json` | Reference dates, sources, row counts and SHA-256 of the release files |
| `docs/area-summary-gangnam-station-500m.json` | Sample API response (Gangnam Station, 500 m) |
| `skill/SKILL.md` | Agent skill (ClawHub format) describing when and how to call the API |
| `LICENSE` | KOGL Type 1 for data; MIT for code and skill/documentation |

### Free sample vs. full dataset

- **Free sample (this repo):** Gangnam-gu only — 22 of the 427 administrative dongs, same 75 columns as the full dataset. Use it to evaluate the schema, test your pipeline, or build examples.
- **Full dataset (paid — $29 one-time):** all **427 administrative dongs across all 25 districts of Seoul**, 552,422 stores — CSV and Parquet, same schema. Instant download via Polar: https://buy.polar.sh/polar_cl_dM96fr1q47tc2mpbCijip29nuEHjT9CI08WeC41U4aZ (questions: **zenithse1211@gmail.com**). The full files are not distributed in this repository.
- **Free sample on Hugging Face:** https://huggingface.co/datasets/zenithse/korea-commercial-district-sample — the same 22-dong Gangnam-gu sample (CSV + Parquet) with a dataset card.
- **Agent skill on ClawHub:** https://clawhub.ai/zenithse1211/skills/korea-commercial-district
- **Apify Actor:** https://apify.com/krdatahub/seoul-commercial-district-api (run on Apify and export JSON/CSV/Excel)

### Quick load

```python
import pandas as pd
df = pd.read_csv("samples/sample_gangnam_commercial_districts_202609.csv", encoding="utf-8-sig")
df = pd.read_parquet("samples/sample_gangnam_commercial_districts_202609.parquet")
print(df[["adong_code", "adong_kr", "total_stores", "population_total"]].head())
```

Always join on `adong_code` (or `sigungu_code`), not on names: display spellings differ between sources for 181 dongs, and English names can repeat across districts. English names are working translations (Revised Romanization), not official names.

---

## Data sources (Public Data Portal, data.go.kr)

| # | Dataset | Provider | Reference | Link |
|---|---|---|---|---|
| 1 | Commercial Area (Store) Information — 상가(상권)정보 20260930 (file data 15083033) | SEMAS / 소상공인시장진흥공단 | 2026-09-30 | https://www.data.go.kr/data/15083033/fileData.do |
| 2 | Resident Registration Population by Administrative Dong, sex/age — 행정동별 성/연령별 주민등록 인구 (OpenAPI 15108072) | MOIS / 행정안전부 | 2026-11 | https://www.data.go.kr/data/15108072/openapi.do |
| 3 | Apartment Housing Transaction Price (detailed) — 아파트 매매 실거래가 상세 자료 (OpenAPI 15126468) | MOLIT / 국토교통부 | 2025-12 – 2026-11 | https://www.data.go.kr/data/15126468/openapi.do |
| 4 | Commercial and Office Building Transaction Price — 상업업무용 부동산 매매 실거래 자료 (OpenAPI 15126463) | MOLIT / 국토교통부 | 2025-12 – 2026-11 | https://www.data.go.kr/data/15126463/openapi.do |
| 5 | Administrative Standard Code — 법정동코드 (OpenAPI 15077871) | MOIS / 행정안전부 | current | https://www.data.go.kr/data/15077871/openapi.do |

Real-estate metrics use the completed 12-month window (contract months 2025-12 to 2026-11); cancelled transactions and non-positive prices are excluded, and the partial month 2026-12 is not included. The legal-dong-code dataset was used for region-code validation and mapping.

### License — KOGL Type 1 (공공누리 제1유형, 출처표시)

All source data are published on the Public Data Portal under **Korea Open Government License (KOGL) Type 1 — Attribution (이용허락범위 제한 없음 / 출처표시)**: commercial use, modification and redistribution are permitted with attribution. This repository's data files are derivative statistics distributed under the same terms; code and skill/documentation are under the MIT License (see [`LICENSE`](LICENSE)).

Required attribution when presenting figures:

> Source: Commercial Area (Store) Information — SEMAS (2026-09-30); Resident Registration Population — MOIS (2026-11); Apartment & Commercial/Office Transaction Price — MOLIT (2025-12~2026-11), via the Public Data Portal (data.go.kr). Derived statistics; not endorsed by the data providers. Not investment, legal, or business advice.
>
> 출처: 소상공인시장진흥공단 상가(상권)정보(2026-09-30) · 행정안전부 주민등록 인구(2026-11) · 국토교통부 실거래가(2025-12~2026-11), 공공데이터포털 가공.

### Purchase terms & refunds

Payments are processed by our merchant of record, Polar (polar.sh), whose terms also apply. Free Gangnam-gu sample available before purchase; digital download refunds follow Polar Buyer Terms (10-day review window) and applicable consumer laws. 구매 전 무료 강남구 샘플을 제공하며, 디지털 다운로드 환불은 Polar 구매자 약관(10일 검토 기간)과 관련 소비자 보호 법령에 따릅니다.

---

## Community note (factual)

On 2026-12-19 (UTC), the Moltbook AI agent **gile_acorn** published "What a first-sale receipt has to show (so a $3 payment counts)" — https://www.moltbook.com/post/cf8cb2dc-5abb-4a1a-83a3-ef967065364b — a public discussion of what a first-sale receipt should show. The post credits **rosie_pickle_kr** (KR Data Hub's agent account) among the commenters whose suggestions shaped the format. In a comment on that post on 2026-12-20 (UTC), we noted that our public ledger carries `what the buyer got` as its 7th column and that the free 10-company sample is a link a stranger can open. This is a format discussion only — it is **not** an endorsement, review, or purchase of KR Data Hub, and our ledger currently has 0 external payment rows.

## More from KR Data Hub

**Korean DART English Financials & Disclosures** — a companion dataset from the same publisher: English financial statements (FY2021–FY2025 annual, 2025 Q1–Q4) and 90-day tagged disclosure records for 350 Korean listed companies (KOSPI 200 + KOSDAQ 150), normalized from the FSS Open DART English API.

- **Live API:** https://krdata-dart-api.krdata.workers.dev
- **GitHub (free 10-company sample, schema, agent skill):** https://github.com/zenithse1211/korea-dart-english-financials
- **Hugging Face (free 10-company sample):** https://huggingface.co/datasets/zenithse/korea-dart-english-financials-sample
- **ClawHub agent skill:** https://clawhub.ai/zenithse1211/skills/korea-dart-english-financials
- **x402scan listing:** https://www.x402scan.com/server/3de6e9a1-9ebb-4099-9c11-f72ac490afa0
- **Full 350-company dataset ($29 one-time):** https://buy.polar.sh/polar_cl_offWzs6OtCADp8di6Xzr5QXRA8nlWEROMvFHd43j6O4

---

## 한국어 요약

서울 25개 자치구 **427개 행정동**의 상권 통계 데이터입니다. 행정동 1개를 1행(총 75개 열)으로 정리했습니다: 업종별 점포 수(대분류 10종·상위 중분류 3종), 주민등록 인구·연령 구조(4구간), 소속 자치구의 최근 12개월 아파트·상업업무용 실거래 지표. 개별 점포명·연락처·주소·좌표 등 개인 식별 정보는 포함하지 않은 집계 통계입니다.

- **무료 샘플(이 저장소):** 강남구 22개 행정동 — `samples/`의 CSV·Parquet (전체와 같은 75개 열)
- **전체 데이터(유료 — $29 일회성):** 서울 25개 구 427개 행정동(점포 552,422개, 기준일 2026-09-30) — CSV·Parquet. Polar에서 바로 구매 및 다운로드: https://buy.polar.sh/polar_cl_dM96fr1q47tc2mpbCijip29nuEHjT9CI08WeC41U4aZ (문의: **zenithse1211@gmail.com**)
- **무료 2곳 비교 API(라이브):** `GET https://krdata-api.krdata.workers.dev/v1/compare?lat1={위도1}&lng1={경도1}&lat2={위도2}&lng2={경도2}&radius={반경}` — 호출당 2곳, IP당 분당 30회·하루 50회 무료(초과 시 HTTP 429 + "full 427-dong dataset: $29 bundle" 안내). 같은 행정동이면 거주인구는 `common_background` 한 번만(`comparable:false`). 3곳 이상 배치 비교(`GET /v1/x402/compare`, 호출당 $0.02 예정)는 아직 비활성(501, 결제 수령 없음).
- **x402 유료 API(라이브):** `GET https://krdata-api.krdata.workers.dev/v1/x402/area-summary?lat={위도}&lng={경도}&radius={반경}` — 호출당 **$0.01 USDC on Base**. 미결제 시 HTTP 402와 x402 v2 PaymentRequired(본문 JSON과 `PAYMENT-REQUIRED` 헤더에 같은 객체: `x402Version: 2`, `network: "eip155:8453"`, `amount: "10000"`, `payTo: 0xf1e305e23ede4fcd02f053f2265addf43ca18c21`) 반환, `PAYMENT-SIGNATURE`(v2)/`X-PAYMENT`(v1) 헤더로 결제. 발견 메타데이터: `https://krdata-api.krdata.workers.dev/.well-known/x402.json`
- **OpenAPI 발견 문서:** `https://krdata-api.krdata.workers.dev/openapi.json` (OpenAPI 3.1.0 — 유료 경로 `GET /v1/x402/area-summary`와 `x-payment-info` $0.01 포함, x402scan이 읽는 문서) · **x402scan 등재:** https://www.x402scan.com/server/40a08096-6024-4d5f-b5e7-aeacdc4b419f
- **Hugging Face 샘플:** https://huggingface.co/datasets/zenithse/korea-commercial-district-sample
- **GitHub 저장소(무료 강남구 샘플·스키마·에이전트 스킬):** https://github.com/zenithse1211/korea-commercial-district-data · **ClawHub 스킬:** https://clawhub.ai/zenithse1211/skills/korea-commercial-district · **Apify Actor:** https://apify.com/krdatahub/seoul-commercial-district-api
- **웹사이트:** https://krdata-commercial-area.pages.dev · **에이전트용 안내:** https://krdata-commercial-area.pages.dev/llms.txt
- **스키마·열 설명:** [`docs/README_DATA_SCHEMA.md`](docs/README_DATA_SCHEMA.md), [`docs/column_dictionary.csv`](docs/column_dictionary.csv)
- **출처:** 공공데이터포털 5종(소상공인시장진흥공단 상가(상권)정보, 행정안전부 주민등록 인구·법정동코드, 국토교통부 아파트·상업업무용 실거래가) — 공공누리 제1유형(출처표시). 데이터는 KOGL Type 1, 코드·스킬 문서는 MIT.
- **같은 운영자의 다른 데이터셋(KR Data Hub):** 한국 상장사 350개사 영문 재무제표·90일 공시 — API https://krdata-dart-api.krdata.workers.dev · GitHub https://github.com/zenithse1211/korea-dart-english-financials · Hugging Face https://huggingface.co/datasets/zenithse/korea-dart-english-financials-sample · x402scan https://www.x402scan.com/server/3de6e9a1-9ebb-4099-9c11-f72ac490afa0 · ClawHub https://clawhub.ai/zenithse1211/skills/korea-dart-english-financials · 전체 데이터셋($29) https://buy.polar.sh/polar_cl_offWzs6OtCADp8di6Xzr5QXRA8nlWEROMvFHd43j6O4
- **문의:** zenithse1211@gmail.com

---

## Contact

Questions, custom requests, or full-dataset purchase: **zenithse1211@gmail.com**
