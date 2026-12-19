# Seoul Commercial Districts 2026-09 — Dataset & Schema Guide
# 서울 상권 행정동 데이터셋 (2026-09 기준) — 데이터 스키마 설명서

> **한 줄 요약 (KR)** · 서울특별시 25개 자치구 · 427개 행정동의 상가(상권) 점포 구성, 주민등록 인구·연령 구조, 소속 자치구의 최근 12개월 아파트·상업업무용 실거래 지표를 **행정동 1행**으로 정리한 집계 통계 데이터셋입니다. 개별 점포·개인을 식별할 수 있는 정보는 포함하지 않습니다.
>
> **In one line (EN)** · A district-and-neighborhood-level aggregate dataset for all 427 administrative dongs in Seoul's 25 autonomous districts: store counts by industry, resident population and age structure, and the host district's 12-month apartment and commercial real-estate trade metrics — one row per administrative dong, with no store-level or personal identifiers.

---

## 1. Files / 파일 구성

| File | Rows | Description |
|---|---:|---|
| `seoul_commercial_districts_202609.csv` | 427 (+ header) | **Full dataset.** UTF-8 with BOM (Excel-friendly), comma-separated. 전체판 (427개 행정동). |
| `seoul_commercial_districts_202609.parquet` | 427 | **Full dataset**, Apache Parquet (Snappy). Same rows and columns as the CSV. 전체판 (Parquet). |
| `sample_gangnam_commercial_districts_202609.csv` | 22 (+ header) | **Free sample**: Gangnam-gu (11680) only, 22 administrative dongs, same 75 columns. 무료 샘플 (강남구 22개 동). |
| `sample_gangnam_commercial_districts_202609.parquet` | 22 | Free sample, Parquet. 무료 샘플 (Parquet). |
| `column_dictionary.csv` | 75 | Column dictionary: `column_name, unit, description_kr, description_en, source`. 열 설명서 (영문+한글). |
| `dataset_manifest.json` | — | File sizes, SHA-256, row counts, reference dates, sources, license. 파일 해시·행수·기준일 요약. |
| `README_DATA_SCHEMA.md` | — | This document. 이 문서. |

Column names are ASCII `snake_case`. Korean names and explanations are in `column_dictionary.csv` and in §5 below.
열 이름은 영문 `snake_case`이며, 한글 설명은 `column_dictionary.csv`와 아래 §5에 있습니다.

---

## 2. Coverage & Grain / 범위와 단위

- **Grain / 행 단위**: 1 row = 1 administrative dong (`adong_code`, 8 digits) · 1행 = 행정동 1개.
- **Coverage / 범위**: Seoul, all **25 autonomous districts (gu)**, **427 administrative dongs (haengjeong-dong)** — Jongno-gu `11110` to Gangdong-gu `11740`.
  서울특별시 25개 자치구 · 427개 행정동 (종로구 `11110` ~ 강동구 `11740`).
  - Store data (SEMAS 상가(상권)정보, 2026-09-30) has 427 distinct `행정동코드` values with **0 missing**; the MOIS population API for 2026-11 returns the **same 427 codes** (427/427 matched by code). 일부 문헌의 "426개"는 연도 차이로 보이며, 이 데이터셋은 원본 두 자료에서 확인되는 **427개 행정동 전부**를 포함합니다.
  - Display names differ between sources for 181 dongs (`당산1동` vs `당산제1동`); the identifier in this dataset is always the code. 명칭 표기가 다른 동이 181개 있으므로 **이름이 아니라 코드**로 결합해야 합니다.
- **Language / 언어**: `*_kr` = Korean, `*_en` = English (Revised Romanization of Korean; working translations prepared for this product, **not official English names**). English names can repeat across districts (e.g. `Sinsa-dong` exists in Gangnam-gu `11680510` and Gwanak-gu `11620685`) — always join on `adong_code`.
  `*_en`은 국어의 로마자 표기법에 따른 실무 영문 표기이며 공식 영문명이 아닙니다. 같은 영문명이 다른 구에 있을 수 있으므로 반드시 코드로 결합하세요.

---

## 3. Reference Dates / 기준일

| Data block / 데이터 블록 | Reference date / 기준일 | Provider / 제공기관 |
|---|---|---|
| Store counts & industry mix / 점포 수·업종 | **2026-09-30** (분기 파일 20260930) | 소상공인시장진흥공단 SEMAS |
| Population & age structure / 인구·연령 | **2026-11** (월간) | 행정안전부 MOIS |
| Real-estate trades / 실거래 | **2025-12 ~ 2026-11** (완결 12개월, 계약월 기준) | 국토교통부 MOLIT |

- These are also carried on every row as metadata columns: `stores_reference_date`, `demographics_reference_month`, `real_estate_period_start`, `real_estate_period_end`, `dataset_version`.
  모든 행에 기준일 메타열이 함께 들어 있습니다.
- Partial month `2026-12` was excluded from the real-estate window (SEOUL trades were collected through 2026-12 but the month was incomplete on the collection date 2026-12-19). 실거래 지표에서 부분 월 2026-12는 제외했습니다.

---

## 4. Sources & License / 출처 및 라이선스

| Block | Dataset (data.go.kr) | URL |
|---|---|---|
| Stores | 소상공인시장진흥공단_상가(상권)정보_20260930 (file data 15083033) | https://www.data.go.kr/data/15083033/fileData.do |
| Population | 행정안전부_행정동별(통반단위) 성/연령별 주민등록 인구수 (OpenAPI 15108072) | https://www.data.go.kr/data/15108072/openapi.do |
| Apartment trades | 국토교통부_아파트 매매 실거래가 상세 자료 (OpenAPI 15126468) | https://www.data.go.kr/data/15126468/openapi.do |
| Commercial trades | 국토교통부_상업업무용 부동산 매매 실거래가 자료 (OpenAPI 15126463) | https://www.data.go.kr/data/15126463/openapi.do |

**License / 라이선스**: 모든 원천 데이터는 공공데이터포털 **이용허락범위 제한 없음(공공누리 제1유형 — 출처표시)** 조건으로 제공됩니다. 출처를 밝히면 상업적 이용·가공·재배포가 가능합니다.
All source data are published on the Public Data Portal under **“no restriction on use” (Korea Open Government License Type 1 — attribution required)**. Commercial use, modification and redistribution are permitted with attribution.

Required attribution / 출처 표기 예시:
> 출처: 소상공인시장진흥공단 상가(상권)정보(2026-09-30), 행정안전부 주민등록 인구(2026-11), 국토교통부 실거래가(2025-12~2026-11) — 공공데이터포털 가공.
> Source: SEMAS Commercial Area (Store) Information (2026-09-30); MOIS Resident Registration Population (2026-11); MOLIT Real Estate Transaction Price (2025-12~2026-11), via Public Data Portal (data.go.kr). Derived statistics computed by the publisher.

This product is derived from public data; it is **not sponsored or endorsed by** the data providers. 이 데이터셋은 원천 기관의 후원·보증을 받은 것이 아닙니다.

---

## 5. Column Schema / 열 구성 (75 columns)

### 5.1 Identifiers — 6 columns / 식별자

| Column | Type | Description (EN) | 설명 (KR) |
|---|---|---|---|
| `sigungu_code` | string(5) | District (sigungu) code, e.g. `11110` | 시군구 5자리 코드 |
| `sigungu_kr` | string | District name (Korean) | 시군구 한글명 (예: 종로구) |
| `sigungu_en` | string | District name (English) | 시군구 영문명 (예: Jongno-gu) |
| `adong_code` | string(8) | Administrative dong code, e.g. `11110515` (primary key) | 행정동 8자리 코드 (기본키) |
| `adong_kr` | string | Administrative dong name (Korean) | 행정동 한글명 (예: 청운효자동) |
| `adong_en` | string | Administrative dong name (English) | 행정동 영문명 (예: Cheongunhyoja-dong) |

### 5.2 Store counts by industry — 21 columns / 업종별 점포 수

| Column | Type | Description (EN) | 설명 (KR) |
|---|---|---|---|
| `total_stores` | int | Total stores in the dong (2026-09-30) | 행정동 총 점포 수 |
| `stores_<CODE>_count` | int | Store count in major category `<CODE>` | 대분류 `<CODE>` 점포 수 |
| `stores_<CODE>_ratio` | float | Share of `<CODE>` in `total_stores` (4 dp) | 대분류 `<CODE>` 비율 (소수 4자리) |

Major categories `<CODE>` — SEMAS Commercial Area Industry Classification (상권업종 대분류), 10 codes:

| Code | Korean | English |
|---|---|---|
| `G2` | 소매 | Retail |
| `I1` | 숙박 | Accommodation |
| `I2` | 음식 | Food & Beverage |
| `L1` | 부동산 | Real Estate |
| `M1` | 과학·기술 | Science & Technology |
| `N1` | 시설관리·임대 | Facility Management & Rental |
| `P1` | 교육 | Education |
| `Q1` | 보건의료 | Health & Medical |
| `R1` | 예술·스포츠 | Arts & Sports |
| `S2` | 수리·개인 | Repair & Personal Services |

### 5.3 Top industries (mid-level categories) — 18 columns / 상위 업종 (중분류)

Top 3 mid-level industries (중분류, 75 codes) in the dong by store count; ties broken by code.
점포 수 기준 상위 중분류 업종 3개 (동률이면 코드순).

| Column | Type | Description (EN) | 설명 (KR) |
|---|---|---|---|
| `top_industry_<N>_code` | string | Mid-level industry code, N = 1..3 | 상위 업종 N순위 중분류 코드 |
| `top_industry_<N>_kr` | string | Korean name | 한글명 |
| `top_industry_<N>_en` | string | English working translation | 영문명 |
| `top_industry_<N>_major_code` | string | Major category code of the industry | 소속 대분류 코드 |
| `top_industry_<N>_count` | int | Store count | 점포 수 |
| `top_industry_<N>_ratio` | float | Share of `total_stores` (4 dp) | 비율 |

### 5.4 Population & age structure (2026-11) — 12 columns / 인구·연령

| Column | Type | Description (EN) | 설명 (KR) |
|---|---|---|---|
| `population_total` | int | Resident registration population | 주민등록 총인구 |
| `population_male` | int | Male | 남성 인구 |
| `population_female` | int | Female | 여성 인구 |
| `stores_per_1000_population` | float | Derived: `total_stores ÷ population_total × 1,000` (1 dp) | 인구 1,000명당 점포 수 (파생) |
| `age_0_19_count` / `age_0_19_ratio` | int / float | Aged 0–19 | 0~19세 인구 / 비율 |
| `age_20_39_count` / `age_20_39_ratio` | int / float | Aged 20–39 | 20~39세 인구 / 비율 |
| `age_40_59_count` / `age_40_59_ratio` | int / float | Aged 40–59 | 40~59세 인구 / 비율 |
| `age_60_plus_count` / `age_60_plus_ratio` | int / float | Aged 60+ | 60세 이상 인구 / 비율 |

Age groups are built from the MOIS 10-year bands: 0–19 = 0s+10s, 20–39 = 20s+30s, 40–59 = 40s+50s, 60+ = 60s and above. 인구 API의 10세 단위 구간을 4구간으로 합산했습니다.

### 5.5 Real estate — district level, 12 months — 9 columns / 실거래 지표 (시군구 단위)

**These values belong to the dong's autonomous district (sigungu), not to the dong itself** (`real_estate_unit = sigungu`).
**이 값들은 행정동이 아니라 소속 시군구(자치구)의 값입니다** (`real_estate_unit = sigungu`).

| Column | Type | Description (EN) | 설명 (KR) |
|---|---|---|---|
| `apartment_trade_count_12m` | int | Apartment sale transactions | 아파트 매매 실거래 건수 |
| `apartment_median_price_manwon` | float | Median price (KRW 10,000) | 중위가격 (만원) |
| `apartment_p25_price_manwon` | float | 25th percentile price (만원) | 25백분위 가격 (만원) |
| `apartment_p75_price_manwon` | float | 75th percentile price (만원) | 75백분위 가격 (만원) |
| `commercial_trade_count_12m` | int | Commercial/office sale transactions | 상업업무용 매매 실거래 건수 |
| `commercial_median_price_manwon` | float | Median price (만원) | 중위가격 (만원) |
| `commercial_p25_price_manwon` | float | 25th percentile price (만원) | 25백분위 가격 (만원) |
| `commercial_p75_price_manwon` | float | 75th percentile price (만원) | 75백분위 가격 (만원) |
| `real_estate_unit` | string | Always `sigungu` | 집계 단위 |

### 5.6 Metadata carried on every row — 9 columns / 기준일·출처 메타열

| Column | Example | Description |
|---|---|---|
| `stores_reference_date` | `2026-09-30` | Store data reference date / 상가정보 기준일 |
| `demographics_reference_month` | `2026-11` | Population reference month / 인구 기준월 |
| `real_estate_period_start` | `2025-12` | Real-estate window start / 실거래 시작월 |
| `real_estate_period_end` | `2026-11` | Real-estate window end / 실거래 끝월 |
| `source_stores` | SEMAS … | Store source / 상가 출처 |
| `source_demographics` | MOIS … | Population source / 인구 출처 |
| `source_real_estate` | MOLIT … | Real-estate source / 실거래 출처 |
| `license` | 이용허락범위 제한 없음 … | License / 라이선스 |
| `dataset_version` | `seoul_commercial_districts_202609` | Version id / 데이터셋 버전 |

Total: 6 + 21 + 18 + 12 + 9 + 9 = **75 columns**. See `column_dictionary.csv` for machine-readable row-level descriptions of every column.

---

## 6. Method Notes / 산출 방법

1. **Join by code only / 코드 결합**: `adong_code` (8 digits) + `"00"` = MOIS `admmCd` (10 digits). 427/427 matched, 0 unmatched rows. Names are not used for joining (181 dong names differ by `제`).
2. **Store counts / 점포 수**: every row of the SEMAS store file within the dong counts as one establishment; no deduplication or filtering was applied (552,422 stores in Seoul, 0 duplicate store IDs, 0 missing coordinates, 0 rows outside Seoul's bounding box). Counts are a point-in-time snapshot (2026-09-30), not a live count.
3. **Ratios / 비율**: rounded to 4 decimal places; components may not add to exactly 1.0000 because of rounding.
4. **Top industries / 상위 업종**: top 3 among 75 mid-level categories by store count; tie-break by category code.
5. **Real estate / 실거래**:
   - Window: contract months `2025-12` to `2026-11` (completed 12 months). Partial month `2026-12` excluded.
   - Excluded rows: cancelled contracts (`cdealType == 'O'`), missing/non-numeric/non-positive `dealAmount`.
   - Included: brokered and direct deals; share deals (`shareDealingType == '지분'`) and repeated source rows for the same building are kept as reported by MOLIT (no de-duplication).
   - Prices are in **KRW 10,000 (만원)**; percentiles use linear interpolation (`p25`/`p75`).
   - Small districts can have few trades in a month; 12-month counts and medians are shown instead of monthly series. The monthly series and full transaction files are not part of this dataset.
6. **Population / 인구**: MOIS resident registration population by administrative dong (`lv=3`), reference month 2026-11. Male + female = total and age-band sum = total for all 427 dongs (0 mismatches).
7. **English names / 영문명**: Revised Romanization of Korean, prepared for this product; not official translations. join by codes.

---

## 7. Privacy & Compliance / 개인정보·활용 제한

- This dataset contains **administrative-dong and district aggregates only**. It includes **no store names (상호명), no phone numbers, no e-mail, no individual addresses, no coordinates, and no personal data**.
- The smallest cell is an administrative dong with 131 stores; no cell can identify a person or a single business.
- It is **not a lead list, contact database or personal-data product**; do not attempt to re-identify businesses or individuals from it.
- 원본 상가(상권)정보의 개별 레코드(상호명·주소·좌표 등)는 이 데이터셋에 포함되지 않습니다. 이 데이터셋은 행정동·시군구 단위 집계 통계이며 리드 DB가 아닙니다.

---

## 8. Quick Facts (this release) / 이번 배포 요약

- Administrative dongs: **427** (25 districts) · 표본(무료) = 강남구 22개 동
- Total stores: **552,422** — 음식 137,173 (24.8%) · 소매 111,395 (20.2%) · 과학·기술 101,488 (18.4%) · 수리·개인 53,596 (9.7%) · 교육 44,913 (8.1%) · 시설관리·임대 26,525 · 부동산 23,539 · 예술·스포츠 21,316 · 보건의료 18,731 · 숙박 13,746
- Total population (2026-11): **9,267,084**
- Dong store count: min **131** (종로구 창신3동), max **14,136** (강남구 역삼1동)
- Top industry #1 most often: 한식 (224 dongs), 이용·미용 (48), 섬유·의복·신발 소매 (31), 일반 교육 (22), 본사·경영 컨설팅 (18)
- Apartment median price (district, 12m): **54,500만원** (도봉구) ~ **263,000만원** (강남구)

---

## 9. Loading Examples / 불러오기 예시

```python
# CSV (UTF-8 with BOM)
import pandas as pd
df = pd.read_csv("seoul_commercial_districts_202609.csv", encoding="utf-8-sig")

# Parquet (needs pyarrow / fastparquet)
df = pd.read_parquet("seoul_commercial_districts_202609.parquet")
```

```sql
-- SQLite / DuckDB
SELECT adong_code, adong_kr, sigungu_kr, total_stores,
       stores_I2_count, stores_I2_ratio, top_industry_1_kr, population_total
FROM 'seoul_commercial_districts_202609.parquet'
ORDER BY total_stores DESC LIMIT 10;
```

---

## 10. Versioning / 갱신

- `dataset_version` = `seoul_commercial_districts_202609` (store reference date 2026-09-30).
- Source cadence: SEMAS store file is quarterly (next expected 2027-01-31 for the 2026-12 quarter); MOIS population monthly; MOLIT trades monthly (published ~1 month after month end).
- 원천 갱신 주기: 상가정보 분기(차기 2027-01-31 예정), 인구 월간, 실거래 월간. 갱신 시 `dataset_version`과 파일명의 기준일을 바꿔 새 버전으로 배포합니다.
- File hashes and sizes: `dataset_manifest.json`.
