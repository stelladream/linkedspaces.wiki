# 📄 여행 POI 멀티모달 데이터베이스 스키마

## ✅ 1. 사용자 테이블 (`user`)
**자체 로그인 + 소셜 로그인(OAuth) 모두 지원하도록 구성됨**

```sql
CREATE TABLE "user" (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),      -- 고유 사용자 ID
    email TEXT UNIQUE NOT NULL,                         -- 이메일 (로그인/식별)
    password_hash TEXT,                                 -- 비밀번호 해시 (자체 로그인 시 사용)
    provider TEXT,                                      -- OAuth 공급자 (예: 'google', 'kakao')
    provider_user_id TEXT,                              -- 공급자 내부 사용자 ID
    nickname TEXT,                                      -- 닉네임
    gender TEXT CHECK (gender IN ('male', 'female', 'other')),
    birth_year INTEGER CHECK (birth_year BETWEEN 1900 AND EXTRACT(YEAR FROM CURRENT_DATE)::INTEGER),
    country TEXT,                                       -- ISO 국가 코드 (예: 'KR', 'US')
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

---

## 🔐 설명

- `password_hash`: 자체 로그인 사용자만 사용, bcrypt 등으로 해시 저장
- `provider`, `provider_user_id`: 소셜 로그인 사용자만 사용
- `birth_year`: 연도 단위 생년 정보만 저장 (연속형 분석에 적합)
- `CHECK` 제약조건으로 비정상 생년 입력 방지

---

## 🔄 유효한 사용자 생성 예시

**자체 로그인 사용자:**
```sql
INSERT INTO "user" (email, password_hash, nickname, birth_year, country)
VALUES ('alice@email.com', '$2b$10$abc123...', 'alice', 1997, 'KR');
```

**소셜 로그인 사용자:**
```sql
INSERT INTO "user" (email, provider, provider_user_id, nickname, country)
VALUES ('bob@gmail.com', 'google', 'google-oauth-id-123', 'bob', 'US');
```

---

---

## ✅ 2. 여행 일정 (`itinerary`)
**사용자의 여행 일정을 저장하며, 방문 지역(region) 항목이 포함되어 있음**

```sql
CREATE TABLE itinerary (
    id SERIAL PRIMARY KEY,                           
    user_id UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE, 
    title TEXT NOT NULL,                             -- 일정 제목 (예: "2024 일본 여행")
    region TEXT,                                     -- 방문 지역 (예: "간사이", "제주도", "파리")
    start_date DATE NOT NULL,                        -- 시작일
    end_date DATE NOT NULL,                          -- 종료일
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP   -- 등록 시각
);
```

---

## 📌 컬럼 설명

| 컬럼명     | 설명 |
|------------|------|
| `user_id`  | 해당 일정을 등록한 사용자 (user 테이블 FK) |
| `title`    | 여행의 제목 |
| `region`   | 대표 여행 지역 (예: 제주도, 파리, 간사이 등) |
| `start_date`, `end_date` | 여행 기간 |
| `created_at` | 등록 시각 (자동 생성) |

---

## 🔄 예시

```sql
INSERT INTO itinerary (user_id, title, region, start_date, end_date)
VALUES (
    'user-uuid-1234',
    '2024 일본 벚꽃 여행',
    '간사이',
    '2024-03-28',
    '2024-04-04'
);
```

---

이 테이블은 사용자 여행 기록을 관리하며, 검색/추천/통계용 지역 필터링에 활용됩니다.

---

## ✅ 3. 하루 단위 일정 (`itinerary_day`)

**각 여행 일정(`itinerary`)에 속한 하루 단위의 계획을 저장합니다.**

```sql
CREATE TABLE itinerary_day (
    id SERIAL PRIMARY KEY,
    itinerary_id INTEGER NOT NULL REFERENCES itinerary(id) ON DELETE CASCADE, -- 외래 키
    travel_date DATE NOT NULL,                       -- 해당 날짜 (예: 2024-03-02)
    day_sequence INTEGER NOT NULL,                   -- 일정 내에서의 순서 (예: Day 1 → 1)
    UNIQUE (itinerary_id, day_sequence)
);
```

---

## 🔗 관계 설명

- `itinerary_id`는 **외래키(Foreign Key)** 로, `itinerary` 테이블의 `id`를 참조합니다.
- 일정이 삭제되면 해당 일정의 모든 하루 계획도 함께 삭제됩니다 (`ON DELETE CASCADE`).

---

## 📌 컬럼 설명

| 컬럼명        | 설명 |
|---------------|------|
| `id`          | 하루 일정 고유 ID |
| `itinerary_id`| 어떤 전체 일정에 속하는지 지정하는 외래키 |
| `travel_date` | 여행 날짜 (실제 날짜) |
| `day_sequence`| 여행 일정 내에서의 순서 (Day 1 = 1, Day 2 = 2 등) |

---

## 🔄 예시

```sql
INSERT INTO itinerary_day (itinerary_id, travel_date, day_sequence)
VALUES
    (1, '2024-03-28', 1),
    (1, '2024-03-29', 2),
    (1, '2024-03-30', 3);
```

---

## 🧭 예시 관계 흐름

```
itinerary (여행 일정)
    └── itinerary_day (Day 1, Day 2, ...)
```

이 테이블은 여행 일정을 하루 단위로 나누어 **여행 루트, POI 방문 순서 구성의 기반**이 됩니다.

---

## ✅ 4. 장소 정보 (`poi`)

---

## 🛠️ 테이블 정의

```sql
CREATE TABLE poi (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,                              -- 장소 이름 (예: Golden Gate Bridge)
    category TEXT,                                    -- 분류 (예: 다리, 랜드마크)
    location GEOMETRY(Point, 4326),                   -- 위도/경도 (PostGIS)
    region TEXT,                                      -- 지역명 (예: San Francisco)
    summary TEXT,                                     -- 사용자 콘텐츠 기반 AI 요약
    representative_image_urls TEXT[],                 -- 대표 이미지 배열
    tag_keywords TEXT[],                              -- 자동 추출된 주요 키워드 태그
    total_story_count INTEGER DEFAULT 0,              -- 사용자 후기 수
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP    -- 생성 시각
);
```

---

## ✅ 주요 필드 설명

| 필드명 | 설명 |
|--------|------|
| `representative_image_urls` | 대표 이미지 여러 장을 배열 형태로 저장 (썸네일 갤러리용) |
| `total_story_count` | 사용자 후기(댓글 포함) 총 수 |
| `summary` | 사용자 콘텐츠 기반 요약 텍스트 (예: GPT, TextRank 활용) |
| `tag_keywords` | 태그 버튼으로 노출될 키워드 목록 (예: '주차 편함', '경치 좋음') |

---

## 📌 UI 요소 연동

| UI 요소 | 연동되는 DB 필드 |
|---------|------------------|
| 장소 대표 사진 모음 | `representative_image_urls` |
| AI 기반 장소 설명 | `summary` |
| 인기 키워드/태그 | `tag_keywords` |
| 이야기 수/후기 수 | `total_story_count` |

---

## 🧠 활용 시나리오

- `poi_user_content` 테이블에서 아래 정보를 자동 추출하여 `poi` 테이블에 반영:
  - 가장 많이 업로드된 사진 → 대표 이미지
  - 후기 내용 기반 GPT/TextRank 요약 → summary
  - 댓글 내용 기반 키워드 추출 → tag_keywords
- `total_story_count`는 댓글 수를 정기적으로 집계하여 업데이트

---

## 📥 예시 데이터

```sql
INSERT INTO poi (
    name, category, location, region,
    summary, representative_image_urls, tag_keywords, total_story_count
)
VALUES (
    'Golden Gate Bridge',
    'Landmark',
    ST_GeomFromText('POINT(-122.4783 37.8199)', 4326),
    'San Francisco',
    '장대한 구조와 해안 풍경으로 유명한 랜드마크. 일출과 일몰 시간의 뷰가 특히 인상적이며 관광객에게 인기 많은 포토 스팟입니다.',
    ARRAY[
        'https://example.com/golden1.jpg',
        'https://example.com/golden2.jpg',
        'https://example.com/golden3.jpg'
    ],
    ARRAY['경치 좋음', '사진 명소', '산책로 인접'],
    408
);
```

---

## 🔗 관련 테이블 연계

- `poi_user_content`: 사용자 개별 콘텐츠 (사진, 후기, 음성 등)
- `poi_comment` (선택): 대댓글/좋아요 등 고도화 기능 필요 시 별도 도입

---

본 스키마는 **추천 시스템, 여행기 생성, 태그 기반 필터링** 등 다양한 기능과의 연계에 유연하게 대응할 수 있도록 설계되었습니다.

---

## ✅ 5. 하루 방문 장소 (`itinerary_poi`)
여행 일정을 구성할 때, 특정 일자(itinerary_day)에 방문한 POI 목록을 저장하는 테이블입니다.  
사용자가 언제, 어떤 장소를 방문했는지를 정렬 가능한 순서로 기록합니다.

---

## ✅ 테이블 정의

```sql
CREATE TABLE itinerary_poi (
    id SERIAL PRIMARY KEY,
    itinerary_day_id INTEGER REFERENCES itinerary_day(id) ON DELETE CASCADE,  -- 어느 날의 일정인지
    poi_id INTEGER REFERENCES poi(id) ON DELETE CASCADE,                      -- 방문한 POI
    visit_order INTEGER,                                                     -- 하루 중 몇 번째로 방문했는지
    user_memo TEXT,                                                          -- 간단한 메모 또는 메모리 노트
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🧾 필드 설명

| 필드명 | 설명 |
|--------|------|
| `itinerary_day_id` | 하루 일정과의 외래키 관계 (여행 일정 중 어느 날인지) |
| `poi_id` | 방문한 장소 POI ID |
| `visit_order` | 방문 순서 (1, 2, 3...) |
| `user_memo` | 사용자가 직접 남긴 간단한 메모 (선택 사항) |
| `created_at` | 기록된 시각 |

---

## 🔗 관계 구조

```
itinerary ─── 1:N ─── itinerary_day ─── 1:N ─── itinerary_poi ─── N:1 ─── poi
```

---

## 📌 예시 레코드

| itinerary_day_id | poi_id | visit_order | user_memo |
|------------------|--------|-------------|------------|
| 301              | 1      | 1           | 일출 보기 딱 좋아요! |
| 301              | 7      | 2           | 주변 카페에서 쉬었음 |
| 301              | 10     | 3           | 석양 명소로 추천합니다 |

---

## 📍 UI/UX 연계 포인트

| 요소 | 설명 |
|------|------|
| 하루 여행 경로 지도 표시 | `visit_order`를 기반으로 경로 연결 |
| 일정 요약 | `user_memo`로 당일 장소별 메모 제공 |
| 장소 카드 리스트 | `poi`와 join하여 상세 장소 정보 포함 가능 |

---

## 💡 활용 시나리오

- 하루 일정 페이지에서 "Day 1: 총 3개 장소 방문" 요약 제공
- 지도 위에 `visit_order`를 따라 경로 시각화
- 일정 자동 생성 시 `visit_order`에 따라 POI 정렬

---

## ✅ 6. 사용자 콘텐츠 (`poi_user_content`)

> 사용자가 여행 중 특정 장소(POI)에서 남긴 콘텐츠(사진, 댓글, 음성 등)를 저장합니다.

```sql
CREATE TABLE poi_user_content (
    id SERIAL PRIMARY KEY,
    poi_id INTEGER REFERENCES poi(id) ON DELETE CASCADE,
    user_id INTEGER REFERENCES users(id),
    photo_urls TEXT[],                  -- 사진 배열
    comment TEXT,                       -- 텍스트 후기
    voice_path TEXT,                    -- 음성 메모 경로 (선택적)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 🧾 예시 레코드

| 필드 | 예시 값 |
|------|----------|
| poi_id | 1 (Golden Gate Bridge) |
| user_id | 42 |
| photo_urls | ['https://img.com/user42/pic1.jpg', 'https://img.com/user42/pic2.jpg'] |
| comment | 아침 햇살과 안개가 어우러져 정말 멋졌어요! |
| voice_path | /voice/user42/golden_gate.m4a |
| created_at | 2025-07-10 08:12:55 |

---

## 🔗 활용

- 사진, 후기, 음성 등 **생생한 사용자 경험 저장**
- `poi` 테이블의 `summary`, `representative_image_urls`, `tag_keywords` 생성의 원천
- 댓글/후기 기능도 이 테이블로 충분히 구현 가능

---

## ✅ 6-2. (선택) 댓글 테이블: `poi_comment`

> 대댓글, 좋아요 수 등 **정교한 커뮤니티 기능**이 필요할 경우 별도 운영

```sql
CREATE TABLE poi_comment (
    id SERIAL PRIMARY KEY,
    poi_id INTEGER REFERENCES poi(id) ON DELETE CASCADE,
    user_id INTEGER REFERENCES users(id),
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    like_count INTEGER DEFAULT 0,
    parent_comment_id INTEGER REFERENCES poi_comment(id) ON DELETE CASCADE  -- 대댓글
);
```

### 🔍 사용 시기

- 좋아요 기능이 필요한 경우
- 대댓글 구조가 필요한 경우
- 댓글 정렬/검색이 자주 발생하는 경우

---

## 📌 비교 정리

| 항목 | poi_user_content | poi_comment |
|------|------------------|-------------|
| 주요 역할 | 후기 + 사진/음성 포함한 콘텐츠 저장 | 댓글 중심 기능 분리 |
| 대댓글 지원 | ❌ 없음 | ✅ 있음 |
| 사진 포함 여부 | ✅ 있음 | ❌ 없음 (텍스트만) |
| 사용 권장 | 기본 후기 중심 앱 | 커뮤니티 기능 강조 앱 |

---

---

## ✅ 7. POI 벡터 임베딩 (`poi_embedding`)
```sql
CREATE TABLE poi_embedding (
    poi_id INTEGER PRIMARY KEY REFERENCES poi(id) ON DELETE CASCADE,
    image_vector VECTOR(512),
    text_vector VECTOR(512),
    combined_vector VECTOR(512),
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## ✅ 8. POI 태그 정보 (`poi_tag`)
```sql
CREATE TABLE poi_tag (
    poi_id INTEGER REFERENCES poi(id) ON DELETE CASCADE,
    tag TEXT,
    PRIMARY KEY (poi_id, tag)
);
```

---

## 🧭 테이블 간 관계 요약 (ERD 개념)

```
"user"
  └── "itinerary"
        └── "itinerary_day"
              └── "itinerary_poi"
                    └── "poi"
                          ├── "poi_tag"
                          ├── "poi_embedding"
                          └── "poi_user_content" ← "user"
```

---

## 🔧 확장 고려 사항

- `user_embedding`: 사용자별 벡터 기반 취향 임베딩 저장
- `poi_user_content_embedding`: 사용자 콘텐츠 단위 임베딩 저장 (선택)

# 📘 테이블 간 관계 및 연관성 정리

## ✅ 테이블 관계 요약

| 테이블            | 관계 대상 테이블           | 관계 설명                | 관계 유형 |
|------------------|----------------------------|---------------------------|-----------|
| `user`           | `itinerary`                | 사용자 1명 → 일정 여러 개 | 1:N       |
| `itinerary`      | `itinerary_day`            | 일정 1개 → 여러 하루 일정 | 1:N       |
| `itinerary_day`  | `itinerary_poi`            | 하루 일정 1개 → 여러 POI 방문 | 1:N   |
| `poi`            | `itinerary_poi`            | POI 1개 → 여러 방문기록    | 1:N       |
| `poi`            | `poi_user_content`         | POI 1개 → 사용자 콘텐츠 여러 개 | 1:N |
| `user`           | `poi_user_content`         | 사용자 1명 → 여러 콘텐츠   | 1:N       |
| `poi`            | `poi_embedding`            | POI 1개 ↔ 임베딩 1개       | 1:1       |
| `poi`            | `poi_tag`                  | POI 1개 → 여러 태그        | 1:N       |
| `poi_user_content` | `itinerary` / `itinerary_day` | 콘텐츠가 일정과 연동될 경우 연결 | (Optional) |

---

## 🧭 ERD 구조 (ASCII 다이어그램)

```
"user"
  ├──< "itinerary"
  │       ├──< "itinerary_day"
  │       │       ├──< "itinerary_poi"
  │       │       │       └──> "poi"
  │       └──< "poi_user_content"
  │
  └──< "poi_user_content" ─────┐
                               └──> "poi"
                                     ├── "poi_embedding"
                                     └── "poi_tag"
```

---

## 🔍 관계 요약 키워드

- `1:N`: 한 개의 상위 테이블 항목이 여러 하위 테이블 항목을 가짐
- `1:1`: 한 개의 항목과 하나의 대응 데이터가 있음
- Optional FK: `poi_user_content`는 일정과 연결될 수도, 안 될 수도 있음