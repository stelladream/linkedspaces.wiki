# 📄 여행 POI 멀티모달 데이터베이스 스키마

## ✅ 1. 사용자 테이블 (`user`)
```sql
CREATE TABLE "user" (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT UNIQUE NOT NULL,
    nickname TEXT,
    gender TEXT CHECK (gender IN ('male', 'female', 'other')),
    birth_date DATE,
    country TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## ✅ 2. 여행 일정 (`itinerary`)
```sql
CREATE TABLE itinerary (
    id SERIAL PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    title TEXT NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## ✅ 3. 하루 단위 일정 (`itinerary_day`)
```sql
CREATE TABLE itinerary_day (
    id SERIAL PRIMARY KEY,
    itinerary_id INTEGER NOT NULL REFERENCES itinerary(id) ON DELETE CASCADE,
    travel_date DATE NOT NULL,
    day_sequence INTEGER NOT NULL,
    UNIQUE (itinerary_id, day_sequence)
);
```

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