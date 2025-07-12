# 🗺️ LinkedSpaces: POI 멀티모달 여행 데이터 플랫폼

`LinkedSpaces`는 여행자의 멀티모달 데이터를 기반으로 POI(Point of Interest)를 자동 태깅, 추천, 탐색하는 시스템입니다. 이 위키는 전체 프로젝트의 구조, 데이터 스키마, 쿼리 예시, 작업 흐름 등을 문서화한 공간입니다.

---

## 📚 문서 개요

### 🚧 [Task Workflow](https://github.com/stelladream/linkedspaces/wiki/1%E2%80%90Task-Workflow)

- OSM 기반 POI DB 구축 → 이미지/텍스트 벡터화 → 초기 데이터 수집 → 쿼리 테스트 및 평가 → 개선 반복
- 구축 순서와 필요 도구, 후속 과제 등을 단계별로 명시

### 📌 [DB Schema](https://github.com/stelladream/linkedspaces/wiki/2%E2%80%90DB-Schema)
- POI, 사용자, 일정, 후기 등 모든 핵심 데이터를 구조화한 PostgreSQL 스키마 제공
- PostGIS 기반 좌표 저장, 사용자 콘텐츠 및 벡터 임베딩 연동 구조 포함

### 🛠 [사용자 쿼리 예시](https://github.com/stelladream/linkedspaces/wiki/3%E2%80%90%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%BF%BC%EB%A6%AC-%EC%98%88%EC%8B%9C)
- 사용자별 일정 조회, 특정 지역/태그 기반 POI 검색, 후기 분석, 벡터 기반 유사도 추천 등 실용적인 SQL 예제 20+개 제공
- 결과, 활용 시나리오, 참고 사항을 포함한 Markdown 문서 형식


---

## 🎯 목표
- 사용자의 여행 경험을 반영한 실시간 POI 추천 및 콘텐츠 구성
- 벡터 유사도 기반 다국적 POI 자동 검색
- 감정/주제 기반 후기 요약 및 시각적 UI 제공

---
