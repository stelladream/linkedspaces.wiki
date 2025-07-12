
# 🌐 POI 멀티모달 데이터베이스 구축 니다.



## ✅  Task


### 📌 1. OSM 기반 POI 구축

- POI 필터링 기준 명시 (`tourism=*`, `historic=*`, `amenity=*` 등)
- OSM → 내부 카테고리 매핑 테이블 필요
- Wikidata 연동: 설명/이미지 보완 자동화
- 도시별 POI 데이터 분리 저장 구조 고려

### 📌 2. 멀티모달 벡터 DB 구축

- PostgreSQL + pgvector 또는 FAISS 기반 구조 확정
- 벡터 재생성 주기 정의 (ex. 월 1회)
- 유사도 기준: cosine similarity 또는 dot product 등 실험
- 모델 추론 환경: ONNX or GPU Inference 환경 여부 판단

### 📌 3. 초기 테스트 데이터 생성

- 여행 시나리오 기반 템플릿 데이터 생성 (가족 여행, 도시 탐방 등)
- 다국어 후기 및 사진 메타 포함 (EN, KO, JP)
- 자동 생성 스크립트 개발로 효율성 확보
- 후기 기반 감성 태그 포함

### 📌 4. 사용자 쿼리 테스트

- 핵심 기능 중심 쿼리 세트 정의 (SQL + 벡터)
- 쿼리 자동화 테스트 환경 구축 (ex. Postman, Jupyter)
- 응답 시간, 추천 정확도 등 정량적 지표 수집
- 에러 케이스/경계 조건 테스트 포함

---

## 🧠 고급 단계 (선택 사항)

- API Gateway + Redis Caching 도입
- 사용자 인증 및 위치 정보 보호 설계
- AB 테스트 환경 마련 (추천/요약 모델 비교)
- Superset 또는 Metabase 기반 관리자 대시보드 구축

---

## 🔄 통합 흐름

OSM 기반 POI 구축 -> POI DB 저장 (PostgreSQL + PostGIS) -> 이미지/텍스트 벡터 생성 및 저장 -> 테스트용 일정/후기 콘텐츠 생성 -> 사용자 쿼리 실행 및 정확도 평가 -> 최적화 및 개선 반복


