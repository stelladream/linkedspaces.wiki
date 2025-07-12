
# 🎯 Task Workflow: POI 멀티모달 DB 구축

## 🧱 1. POI 데이터 소싱 (OSM 및 외부 연동)
- OSM PBF → osmium/osm2pgsql → PostgreSQL + PostGIS에 저장  
- **보완:** `tourism=*`, `amenity=*`, `historic=*` 등 필터 기준 명시  
- **카테고리 맵핑:** OSM 속성 → 내부 `category` 매핑 테이블  
- 선택 사항: Wikidata 연동 → 설명 및 이미지 enrichment  

---

## 🎨 2. 멀티모달 콘텐츠 임베딩
- 이미지 임베딩: CLIP 또는 MobileNet + pgvector/FAISS 저장  
- 텍스트 임베딩: 후기·코멘트·질문 → Sentence-BERT 계열로 처리  
- 음성 임베딩: STT + 감정 분석 이후 벡터 추출  
- **보완:** 벡터 재생성 주기 정의 & similarity 알고리즘 기준 설정  

---

## 👥 3. 테스트용 사용자 일정 데이터셋 구성
- 테마별 샘플 데이터 생성 (ex. 가족 여행, 배낭 여행 등)  
- 멀티언어 콘텐츠 포함 (EN, KO, JP 등)  
- 사진, 음성, 코멘트 포함 후기 데이터 구축  
- **보완:** 템플릿 기반 자동 생성 스크립트 도입, 감성 태그 포함  

---

## 🔎 4. 사용자 쿼리 및 기능 테스트
- SQL 쿼리 테스트: 일정 조회, POI 검색, 후기 집계, 유사도 검색  
- 벡터 유사도 테스트: 임베딩 기반 POI Top-N 추천 정확도 확인  
- **보완:** 벤치마크 지표 정의 (정확도, 응답시간, P@5 등), 자동화 테스트 환경 설정  

---

## 🛠️ 5. API 및 백엔드 연동
- REST API 설계: `/api/poi/search`, `/api/itinerary/{id}` 등  
- 캐싱 고려: 인기 POI, 최근 일정 등 Redis 캐시 적용  
- **보완:** 사용자 인증/권한 처리 명시, rate limit 및 보안 설정 고려  

---

## 📊 6. 통계 및 운영 대시보드
- 통계 지표: 사용자당 일정 수, POI 후기 수, 일자별 방문 POI 수, 인기 키워드  
- 운영 UI: Superset, Metabase 또는 커스텀 대시보드  
- **보완:** soft-delete, audit logging 테이블 구성  

---

## 🧪 7. 고도화 및 피드백 루프
- AB 테스트: 요약 방식, 추천 알고리즘 등 비교 실험  
- 태그·요약 개선: 사용자 피드백 수집 → NLP 모델 fine-tuning  
- 모니터링: 벡터 오류율, 오탐률, latency 대시보드화  

---

## ✔️ 요약 플로우


    A[POI 데이터 수집 (OSM)] --> B[PostGIS POI 저장]
    B --> C[멀티모달 임베딩 처리]
    C --> D[테스트 일정 데이터셋 구축]
    D --> E[쿼리 및 추천 기능 검증]
    E --> F[API/백엔드 연결]
    F --> G[운영 통계 대시보드 구성]
    G --> H[AB 테스트 및 반복 개선]
```

