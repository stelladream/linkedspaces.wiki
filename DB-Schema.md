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
```sql
CREATE TABLE poi (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    category TEXT,
    location GEOMETRY(Point, 4326),
    region TEXT,
    description TEXT,
    image_url TEXT[],
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## ✅ 5. 하루 방문 장소 (`itinerary_poi`)
```sql
CREATE TABLE itinerary_poi (
    id SERIAL PRIMARY KEY,
    itinerary_day_id INTEGER NOT NULL REFERENCES itinerary_day(id) ON DELETE CASCADE,
    poi_id INTEGER NOT NULL REFERENCES poi(id) ON DELETE CASCADE,
    visit_order INTEGER NOT NULL,
    note TEXT
);
```

---

## ✅ 6. 사용자 콘텐츠 (`poi_user_content`)
```sql
CREATE TABLE poi_user_content (
    id SERIAL PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    poi_id INTEGER NOT NULL REFERENCES poi(id) ON DELETE CASCADE,
    itinerary_id INTEGER REFERENCES itinerary(id) ON DELETE SET NULL,
    itinerary_day_id INTEGER REFERENCES itinerary_day(id) ON DELETE SET NULL,
    photo_path TEXT,
    voice_note_path TEXT,
    comment TEXT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    season TEXT,
    emotion_tag TEXT[],
    gps_lat DOUBLE PRECISION,
    gps_lng DOUBLE PRECISION
);
```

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