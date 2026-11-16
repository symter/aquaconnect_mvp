<div align="center">

# 🐟 AquaConnect MVP

**수산질병관리원과 양식 어가를 잇는 현장 관리 앱**

현장 메모 · 수온 관측 · 위험도 리포트 · 어가 공유를 한곳에서

![Flutter](https://img.shields.io/badge/Flutter-Web-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.12-0175C2?logo=dart&logoColor=white)
![Riverpod](https://img.shields.io/badge/state-Riverpod-00B4AB)
![Express](https://img.shields.io/badge/API-Express-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/DB-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Railway](https://img.shields.io/badge/deploy-Railway-0B0D0E?logo=railway&logoColor=white)

</div>

---

## 📑 목차

- [프로젝트 구성](#-프로젝트-구성)
- [빠르게 실행하기](#-빠르게-실행하기)
- [양식장 기능 개발 명세](#-양식장-기능-개발-명세)
  - [1. 개요](#1-개요)
  - [2. 데이터 모델](#2-데이터-모델)
  - [3. 서버 API](#3-서버-api-apifarms)
  - [4. 앱 화면](#4-앱-화면)
  - [5. 위험도 자동 갱신](#5-위험도--헤드라인--수온-자동-갱신)
  - [6. 다른 기능과의 연동](#6-다른-기능과의-연동)
  - [7. 목업 모드](#7-목업-모드)
  - [8. 알려진 한계 · 후속 과제](#8-알려진-한계--후속-과제)

---

## 🗂 프로젝트 구성

```
aquaconnect_mvp/
├── lib/                # Flutter 앱 (Web 우선)
│   ├── core/           #   라우터 · 테마 · 프로바이더 · 공용 위젯
│   ├── data/           #   모델 · 저장소(remote / mock) · 서비스
│   └── features/       #   화면 (home, memo, calendar, reports, mypage …)
├── server/             # Express + PostgreSQL API  → server/README.md
├── admin/              # Next.js 관리자 대시보드  → admin/README.md
├── design/             # 화면 디자인 시안 (.dc.html)
└── web/                # Flutter Web 정적 파일 (postcode.html 등)
```

| 영역 | 설명 | 문서 |
| --- | --- | --- |
| 📱 앱 | Flutter Web, Riverpod, go_router | 이 문서 |
| 🖥 서버 | Express + PostgreSQL, Railway 배포, NIFS 수온 프록시 | [server/README.md](server/README.md) |
| 🛠 관리자 | Next.js 대시보드 (커뮤니티·계정·AI 리포트 관리) | [admin/README.md](admin/README.md) |

## 🚀 빠르게 실행하기

**목업 모드** (서버 없이 메모리 데이터로 실행, 기본값)

```bash
flutter run -d chrome
```

**서버 연결 모드**

```bash
flutter run -d chrome \
  --dart-define=USE_MOCK=false \
  --dart-define=API_BASE_URL=https://<railway-service>.up.railway.app
```

> [!TIP]
> 로컬 서버 실행·마이그레이션·시드 방법은 [server/README.md](server/README.md#로컬-개발)를 보세요.

---

## 🐠 양식장 기능 개발 명세

> [!NOTE]
> **기준 커밋** `ee2d3f5` (2026-11-16)
> **범위** 양식장 등록·수정·삭제, 담당자 지정, 관측소 연결, 위험도·헤드라인 갱신, 홈 목록·검색, 양식장 그룹.
> 양식장에 딸린 메모·리포트·공유 링크·AI 리포트는 "연동" 수준으로만 다룹니다.

### 1. 개요

양식장(`farm`)은 수산질병관리원(`organization`)이 관리하는 어가 단위입니다. 모든 메모·리포트·공유 링크·AI 리포트가 양식장에 매달리며, 양식장은 항상 하나의 관리원에 속합니다.

```mermaid
erDiagram
    organizations ||--o{ members : "구성원"
    organizations ||--o{ farms : "관리"
    members |o--o{ farms : "담당자"
    farms |o--o{ memos : "SET NULL"
    farms ||--o{ reports : "CASCADE"
    farms ||--o{ share_links : "CASCADE"
    farms ||--o{ inquiries : "CASCADE"
    farms |o--o{ ai_reports : "CASCADE"
```

<details>
<summary><b>📂 관련 파일 위치</b></summary>

| 구분 | 위치 |
| --- | --- |
| 모델 | [farm.dart](lib/data/models/farm.dart) · [farm_group.dart](lib/data/models/farm_group.dart) · [risk_level.dart](lib/data/models/risk_level.dart) |
| 저장소 인터페이스 | [farm_repository.dart](lib/data/repositories/farm_repository.dart) |
| 구현 (원격 / 목업) | [remote_farm_repository.dart](lib/data/repositories/remote/remote_farm_repository.dart) · [mock_farm_repository.dart](lib/data/repositories/mock/mock_farm_repository.dart) |
| 프로바이더 | `farmsProvider`, `farmByIdProvider` — [data_providers.dart](lib/core/providers/data_providers.dart)<br>`farmListPrefsProvider` — [farm_group_provider.dart](lib/core/providers/farm_group_provider.dart) |
| 서버 라우트 | [server/src/routes/farms.js](server/src/routes/farms.js) (`/api/farms`) |
| 위험도 산정 | [reportGenerator.js](server/src/lib/reportGenerator.js) · Dart 사본 [report_generator.dart](lib/data/logic/report_generator.dart) (목업 전용) |

</details>

### 2. 데이터 모델

#### 2.1 DB 테이블 `farms`

정의: [001_init.sql](server/migrations/001_init.sql), [004_nullable_readings.sql](server/migrations/004_nullable_readings.sql)

| 컬럼 | 타입 | 제약 / 기본값 | 의미 |
| --- | --- | --- | --- |
| `id` | uuid | PK, `gen_random_uuid()` | |
| `org_id` | uuid | NOT NULL, FK → `organizations` · CASCADE | 소속 관리원 |
| `name` | text | NOT NULL | 양식장명 |
| `region` | text | NOT NULL | 지역 *(현재는 관측소 이름, [§4.1](#41-양식장-등록--수정-시트))* |
| `address` | text | NOT NULL | 도로명 주소 + 상세 주소 (한 컬럼) |
| `nearest_station_code` | text | NOT NULL | 연결된 수온 관측소 코드 (빈 문자열 허용) |
| `nearest_station_name` | text | NOT NULL | 관측소 이름 |
| `risk_level` | text | `'good'` · `danger`/`warning`/`good` | 최신 리포트 기준 위험도 |
| `headline` | text | `''` | 카드에 쓰는 한 줄 상태 |
| `water_temp` | numeric | NULL 허용 | 관측소 최신 수온 |
| `last_visit_days` | integer | `0` | ⚠️ **사용 안 함** — API가 메모에서 매번 계산 |
| `assigned_member_id` | uuid | FK → `members` · SET NULL | 담당자 |
| `owner_contact` | text | NULL 허용 *(API에서는 필수)* | 어가 연락처 |
| `created_at` | timestamptz | `now()` | |

#### 2.2 API / 앱 모델 `Farm`

서버 `toFarmJson()`과 Dart `Farm.fromJson()`이 같은 형태를 씁니다.

| 필드 | 타입 | 출처 |
| --- | --- | --- |
| `id` `orgId` `name` `region` `address` | `string` | `farms` |
| `nearestStationCode` `nearestStationName` | `string` | `farms` |
| `riskLevel` | `danger` \| `warning` \| `good` | `farms.risk_level` |
| `headline` | `string` | `farms.headline` |
| `waterTemp` | `number?` | `farms.water_temp` |
| `lastVisitDays` | `int?` | 🔢 **계산값** — 관리원(`author_type='institute'`) 메모 중 최근 작성일로부터 지난 일수. 없으면 `null` |
| `assignedMemberId` `assignedMemberName` `assignedMemberPhone` | `string?` | `members` 조인 |
| `ownerContact` | `string?` | `farms.owner_contact` |

#### 2.3 위험도 `RiskLevel`

| key | 배지 | 색 |
| --- | --- | --- |
| `danger` | 🔴 **위험** | 흰 글자 / `AppColors.danger` |
| `warning` | 🟠 **주의** | `warningDark` / `warningTint` |
| `good` | 🟢 **양호** | `good` / `goodTint` |

알 수 없는 key는 `good`으로 읽습니다.

#### 2.4 양식장 그룹 `FarmGroup` *(기기 로컬)*

```dart
class FarmGroup     { String id; String name; List<String> farmIds; }
class FarmListPrefs { FarmSort sort = FarmSort.region; List<FarmGroup> groups; }
enum  FarmSort      { region /* 지역별 */, group /* 그룹별 */, risk /* 위험도순 */ }
```

- `SharedPreferences` 키 `aquaconnect.farm_list.sort`, `aquaconnect.farm_list.groups`(JSON)에 저장합니다.
- 양식장 하나는 **최대 한 그룹**에만 속합니다. 저장할 때 다른 그룹에서 같은 `farmId`를 빼냅니다.
- 그룹 id는 클라이언트에서 `g-<microsecondsSinceEpoch>` 형식으로 만듭니다.
- 저장값이 깨져 있으면 빈 목록으로 시작합니다(홈이 깨지지 않도록).

> [!WARNING]
> 그룹은 **서버 API가 없어** 기기·구성원 사이에 공유되지 않습니다.

### 3. 서버 API (`/api/farms`)

모든 엔드포인트는 `requireAuth`가 필요하고, 요청자의 `org_id`로 범위를 제한합니다. 다른 관리원의 양식장은 `404`로 응답합니다.

| 메서드 | 경로 | 설명 | 응답 |
| :---: | --- | --- | --- |
| ![GET](https://img.shields.io/badge/GET-2E7D32) | `/api/farms` | 관리원 전체 양식장 (이름순) | `200 Farm[]` |
| ![GET](https://img.shields.io/badge/GET-2E7D32) | `/api/farms/:id` | 단건 조회 | `200` · `404` |
| ![POST](https://img.shields.io/badge/POST-1565C0) | `/api/farms` | 등록 | `201` · `400` |
| ![PUT](https://img.shields.io/badge/PUT-EF6C00) | `/api/farms/:id` | 수정 | `200` · `400` · `404` |
| ![DELETE](https://img.shields.io/badge/DELETE-C62828) | `/api/farms/:id` | 삭제 | `204` · `404` |

#### 3.1 요청 본문 (POST / PUT)

```jsonc
{
  "name": "신일수산 1양식장",
  "address": "전남 완도군 노화읍 ... 2동 양식장",
  "ownerContact": "01012345678",
  "region": "완도",
  "nearestStationCode": "DT_0027",
  "nearestStationName": "완도",
  "assignedMemberId": "uuid"   // PUT 전용, 선택
}
```

`validateFarmBody`는 앞뒤 공백을 지운 뒤 값이 비어 있으면 `400`을 돌려줍니다.

| 필드 | 오류 메시지 |
| --- | --- |
| `name` | 양식장명을 입력해주세요. |
| `address` | 위치(주소)를 입력해주세요. |
| `ownerContact` | 전화번호를 입력해주세요. |

`region`, `nearestStationCode`, `nearestStationName`은 생략하면 `''`가 됩니다.

#### 3.2 처리 규칙

<table>
<tr><th width="33%">➕ 등록 (POST)</th><th width="33%">✏️ 수정 (PUT)</th><th width="33%">🗑 삭제 (DELETE)</th></tr>
<tr valign="top">
<td>

1. 등록한 구성원이 **자동으로 담당자**가 됨
2. `refreshReportQuietly()`로 첫 리포트를 만들어 위험도·헤드라인·수온을 채움 ([§5](#5-위험도--헤드라인--수온-자동-갱신))
3. 변경 이력 `farm / create`

</td>
<td>

1. 본문에 `assignedMemberId`가 **있을 때만** 담당자 변경. 같은 관리원의 `active` 구성원이 아니면 `400`
2. 관측소 코드가 바뀌면 `water_temp = NULL` 후 리포트 재생성
3. 바뀐 필드가 있을 때만 변경 이력 `farm / update`

</td>
<td>

1. 행을 즉시 삭제 (소프트 삭제 없음)
2. 변경 이력 `farm / delete` (`entity_id = null`, `entity_name = 양식장명`)
3. 연결 데이터 처리는 아래 표 참고

</td>
</tr>
</table>

<details>
<summary><b>변경 이력에 남는 필드</b></summary>

| 컬럼 | 이력 라벨 |
| --- | --- |
| `name` | 양식장명 |
| `address` | 주소 |
| `owner_contact` | 어가 연락처 |
| `region` | 지역 |
| `nearest_station_name` | 관측소 |
| `assigned_member_name` | 담당자 |

</details>

**삭제할 때 연결 데이터 처리**

| 연결 데이터 | 동작 |
| --- | --- |
| `memos.farm_id` | `SET NULL` — 메모는 남고 "양식장 미지정"이 됨 |
| `reports` `share_links` `inquiries` `ai_reports`(farm) `ai_report_sends` | `CASCADE` — 함께 삭제 |
| 기기 로컬 그룹의 `farmIds` | 정리하지 않음 — 화면에서 없는 id는 무시 |

#### 3.3 권한

> [!IMPORTANT]
> 현재 `/api/farms`에는 **역할 검사가 없습니다.** 원장·수산질병관리사·직원 누구나 등록·수정·삭제·담당자 변경을 할 수 있습니다.
> (`roles.js`의 `DIRECTOR_ONLY`는 직원 관리·초대·관리원 정보·변경 이력에만 적용됩니다.) → [§8](#8-알려진-한계--후속-과제)

### 4. 앱 화면

```mermaid
flowchart LR
    MY["마이페이지"] --> FM["등록 양식장 관리<br/>/mypage/farms"]
    MY --> FG["양식장 그룹 관리<br/>/mypage/farm-groups"]
    FM -- "+ / ✏️" --> FS["등록·수정 시트"]
    HOME["홈 · 관리 양식장"] -- "상세 보기" --> RD["양식장 종합 리포트<br/>/reports/:farmId"]
```

#### 4.1 양식장 등록 / 수정 시트

📄 [farm_form_sheet.dart](lib/features/mypage/farm_form_sheet.dart) — `existing`이 있으면 수정 모드

| 항목 | 필수 | 동작 |
| --- | :---: | --- |
| 양식장명 | ✅ | 자유 입력 |
| 위치 | ✅ | **직접 입력 불가.** 탭하거나 🔍 → Daum 우편번호 팝업(`web/postcode.html`, `postMessage`로 결과 전달)에서 도로명 주소 선택 |
| 상세 주소 | | 자유 입력. 저장할 때 `"도로명 상세"`로 이어 붙임. 수정 모드에서는 빈 칸으로 열림 |
| 전화번호 | ✅ | 전화 키패드 |
| 인근 수온 관측소 | | 주소를 고르면 자동 추천 (아래 흐름) |
| 다른 관측소 직접 선택 | | 드롭다운. 고르면 이후 추천이 선택을 덮어쓰지 않음 |
| 담당자 | | **수정 모드에서만.** 활성 구성원 + (비활성이어도) 현재 담당자 |

**관측소 추천 흐름**

```mermaid
flowchart TD
    A["주소찾기로 주소 선택"] --> B["Nominatim 지오코딩<br/>(AddressGeocoder.locate)"]
    B -- "결과 없음" --> C["끝 단어를 떼고 재시도<br/>최대 4회 · 최소 2단어"]
    C --> B
    B -- "좌표 찾음" --> D["sortByDistance()<br/>가까운 관측소 1위 추천"]
    D --> E{"사용자가 직접<br/>골랐나?"}
    E -- "아니오" --> F["추천 관측소 자동 선택"]
    E -- "예" --> G["직접 고른 값 유지"]
    C -- "끝내 실패" --> H["'직접 선택해주세요' 안내"]
```

- 추천 표시 예: `완도 · 약 3.2km`
- 추천은 실패해도 괜찮습니다. 응답 전에 주소가 바뀌었으면 결과를 버립니다.

**저장할 때 관측소 결정 순서**

`선택한 관측소` → `(수정) 기존 관측소` → `(등록) 내 바다 관측소` → `빈 값`

`region`에는 관측소 이름이 들어가고, 관측소가 비면 기존 값을 유지합니다. 저장에 성공하면 `farmsProvider`를 무효화하고 시트를 닫습니다. 실패하면 스낵바 `저장에 실패했습니다: …`를 띄웁니다.

#### 4.2 등록 양식장 관리

📄 [farm_management_screen.dart](lib/features/mypage/farm_management_screen.dart) · `/mypage/farms`

- 마이페이지 → **등록 양식장 관리** (오른쪽에 `N곳` 표시)
- 검색창 + 양식장 카드: 이름 / 주소 / 연락처 / `인근 관측소 · ○○`
- ✏️ 수정 시트 · 🗑 확인 다이얼로그("되돌릴 수 없습니다") 후 삭제 · ➕ FAB로 등록

#### 4.3 양식장 그룹 관리

📄 [farm_group_screen.dart](lib/features/mypage/farm_group_screen.dart) · `/mypage/farm-groups`

- 그룹 목록: 이름, `N곳 · 양식장명, …`, 삭제 버튼. 탭하면 편집 시트가 열립니다.
- **지역(시·군)별로 그룹 자동 만들기**: 주소의 시·군·구(`regionOf`)마다 그룹을 만들고, 같은 이름의 그룹은 건너뜁니다.
- 편집 시트: 그룹 이름(필수, 중복 불가) + 양식장 체크 목록. 다른 그룹에 있는 양식장에는 `'○○'에서 이동`이 붙습니다.
- 그룹을 지워도 양식장은 남습니다("그룹 미지정"으로 이동).

#### 4.4 홈 · 관리 양식장

📄 [farm_region_list.dart](lib/features/home/farm_region_list.dart)

- 관리원의 모든 양식장을 **시·군·구별로 접어서** 보여 줍니다. 찾지 못하면 `지역 미등록`으로 묶습니다.
- **지역 메뉴**: `지역 전체` + 지역별 곳 수. 많은 순으로 정렬하고 `지역 미등록`은 맨 뒤에 둡니다.
- **검색**: 공백·하이픈·대소문자를 무시하고 이름·주소·연락처에서 찾습니다. 초성 검색을 지원하며, 결과가 한 지역뿐이면 그 지역을 자동으로 펼칩니다.
- **행**: 이름 · 읍·면·동 · `오늘 메모` / `최근 메모 N일 전` / `메모 기록 없음` · 위험도 배지
- 펼치면 주소 / 최근 메모 / 연락처와 **상세 보기** 버튼(`/reports/:farmId`)이 나옵니다.

#### 4.5 공통 검색

📄 [korean_search.dart](lib/core/utils/korean_search.dart) — `searchFarms(farms, query)`

| 규칙 | 예 |
| --- | --- |
| 대상 필드 | 이름 · 주소 · `region` · 관측소 · 담당자명 |
| 공백·대소문자 무시 | `신일 수산` = `신일수산` |
| 초성 검색 | `ㅇㄷ` → **완도** |
| 입력 중인 글자 | `완ㄷ` → **완도** |
| 정렬 | 이름이 검색어로 시작 → 이름에 포함 → 그 외 필드 일치 (같은 순위는 원래 순서 유지) |

> [!NOTE]
> 홈 목록([§4.4](#44-홈--관리-양식장))은 이 함수를 쓰지 않고 자체 `_matches`를 씁니다. 검색 대상 필드가 서로 다릅니다.

#### 4.6 양식장 종합 리포트

📄 [report_detail_screen.dart](lib/features/reports/report_detail_screen.dart) · `/reports/:farmId`

양식장 상세 화면 역할을 합니다. 헤더 → 해양환경 데이터(연결 관측소) → 현장 기록(7일 폐사) → 메모 타임라인 → 후속 조치 제안 → AI 관리 리포트 진입 → **리포트 새로고침** → 어가 화면 미리보기 / 링크 공유 순으로 보여 줍니다.

### 5. 위험도 · 헤드라인 · 수온 자동 갱신

`farms.risk_level` / `headline` / `water_temp`는 사용자가 직접 바꾸지 않습니다. 규칙 기반 리포트(`buildAndPersistReport`)를 만들 때마다 다시 씁니다.

```mermaid
sequenceDiagram
    autonumber
    participant App as 앱
    participant API as farms.js / memos.js
    participant Gen as buildAndPersistReport
    participant NIFS as NIFS 수온
    participant DB as PostgreSQL

    App->>API: 양식장 등록 · 관측소 변경 · 메모 저장
    API->>Gen: refreshReportQuietly(farmId)
    Gen->>DB: 메모 조회
    Gen->>NIFS: 관측소 실시간 수온
    NIFS-->>Gen: 수온 (실패하면 null)
    Gen->>DB: reports INSERT
    Gen->>DB: farms UPDATE risk_level · headline · water_temp
    opt 위험도가 올라감
        Gen->>DB: 구성원 전원에게 risk 알림
    end
```

#### 5.1 갱신 시점

| 시점 | 호출 위치 |
| --- | --- |
| 양식장 등록 | `farms.js` POST |
| 관측소 변경 | `farms.js` PUT |
| 메모 작성·수정·삭제·가져오기 | `memos.js` (4곳) |
| 관리자 대시보드에서 메모 삭제 | `admin.js` |
| 종합 리포트 첫 조회(리포트가 없을 때) · "리포트 새로고침" | `reports.js` `GET /:farmId` · `POST /:farmId/generate` |

> [!TIP]
> `refreshReportQuietly()`는 예외를 삼키고 로그만 남깁니다. NIFS가 느리거나 장애가 나도 양식장·메모 저장은 실패하지 않습니다.

#### 5.2 산정 규칙 (최근 7일)

- **폐사**: 메모 태그와 본문에서 `폐사 N마리`를 찾아 일별로 더합니다.
- **수온**: 관측소 실시간값을 먼저 쓰고, 없으면 저장된 `farms.water_temp`를 씁니다. 둘 다 없으면 추이를 비워 둡니다.

| 위험도 | 조건 *(하나라도 해당하면)* |
| --- | --- |
| 🔴 `danger` | 주간 폐사 **≥ 15** · 평균 수온 **≥ 29.5℃** |
| 🟠 `warning` | 주간 폐사 **≥ 5** · 평균 수온 **≥ 28.0℃** · 7일 수온 상승 **≥ 0.6℃** |
| 🟢 `good` | 그 외 |

#### 5.3 카드 헤드라인 (`farmHeadline`)

| 우선순위 | 조건 | 헤드라인 |
| :---: | --- | --- |
| 1 | 주간 폐사 > 0 | `최근 7일 폐사 N마리` |
| 2 | `danger` | `고수온 위험` |
| 3 | `warning` | `고수온 주의` |
| 4 | 그 외 | `특이사항 없음` |

#### 5.4 위험도 상승 알림

새 위험도가 이전보다 높으면(`good` < `warning` < `danger`) 관리원 구성원 전원에게 `type='risk'` 알림을 보냅니다.

| 항목 | 값 |
| --- | --- |
| 제목 | `{양식장명} 위험도 {위험 \| 주의}` |
| 본문 | `{헤드라인} — {리포트 headline}` |
| 링크 | `/reports/{farmId}` |

### 6. 다른 기능과의 연동

| 기능 | 양식장과의 관계 |
| --- | --- |
| 📝 메모 | `memos.farm_id`. 관리원 메모의 최근 작성일이 `lastVisitDays`가 됨 |
| 🔗 공유 링크 (`/r/:token`) | 양식장 단위로 발급. 문의 버튼은 담당자 전화(`assignedMemberPhone`)로 연결 |
| 📄 어가 관리 리포트 | `FarmMonthlyReportBuilder`가 `region`으로 `○○ 해역`, 담당자명(없으면 `담당 관리사`)을 채움 |
| 🤖 AI 관리 리포트 | `ai_reports.farm_id` (type=farm). 매월 자동 생성은 지난달 메모가 있는 양식장만 대상 ([monthlyReports.js](server/src/lib/monthlyReports.js)) |
| 🕘 변경 이력 | `audit_logs.entity_type = 'farm'` |
| 🛠 관리자 대시보드 | 메모·리포트 목록에 양식장명을 조인해 표시 |

### 7. 목업 모드

`MockFarmRepository`는 `MockSeed.farms` 메모리 목록을 직접 바꿉니다. 서버와 다른 점은 다음과 같습니다.

- 등록할 때 담당자 자동 지정, 리포트 생성, 변경 이력, 알림이 **없습니다.**
- 삭제해도 연결 데이터를 정리하지 않습니다.
- 위험도는 Dart 사본 `report_generator.dart`로 계산합니다.

> [!CAUTION]
> 위험도 임계값을 바꿀 때는 **JS([reportGenerator.js](server/src/lib/reportGenerator.js))와 Dart([report_generator.dart](lib/data/logic/report_generator.dart)) 두 곳을 함께** 고쳐야 합니다.

### 8. 알려진 한계 · 후속 과제

| # | 항목 | 현재 상태 | 제안 |
| :---: | --- | --- | --- |
| 1 | 🔐 권한 | 모든 역할이 양식장 CRUD·담당자 변경 가능 | 삭제·담당자 변경을 원장 전용으로 할지 결정 |
| 2 | ☁️ 그룹 저장 위치 | 기기 로컬에만 저장, 구성원 사이 공유 없음 | `farm_groups` 테이블 + API |
| 3 | 🔀 그룹별 정렬 미연결 | 그룹 화면은 "홈의 그룹별 정렬"을 안내하지만 홈은 지역별만 지원. `FarmSort`를 쓰는 곳이 없음 | 홈에 정렬 메뉴를 붙이거나 안내 문구 수정 |
| 4 | 🏷 `region` 의미 | 시·군·구가 아니라 관측소 이름이 들어감 | 필드 이름/용도 정리 |
| 5 | 🏠 상세 주소 | 도로명 주소와 한 컬럼에 저장, 수정할 때 분리 안 됨 | `address_detail` 컬럼 분리 |
| 6 | 🗑 하드 삭제 | 리포트·공유 링크·문의·AI 리포트가 함께 지워지고 복구 불가 | 소프트 삭제(보관) 검토 |
| 7 | 🔍 검색 불일치 | 홈과 공통 검색의 대상 필드가 다름 | 하나로 통일 |
| 8 | 🧹 미사용 코드 | `farms.last_visit_days` 컬럼, [FarmCard](lib/core/widgets/farm_card.dart) 위젯 | 제거 또는 재사용 |
| 9 | 📍 관측소 추천 정확도 | Nominatim이 한국 도로명 주소를 잘 못 찾음 | Kakao 로컬 API(키 필요) 검토 |
| 10 | ☎️ 전화번호 검증 | 비어 있는지만 확인 | 형식 검증·정규화 |

---

<div align="center">
<sub>AquaConnect MVP · 수산질병관리원 현장 관리</sub>
</div>
