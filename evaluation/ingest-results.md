# Ingest 검증 결과

[평가 요약](summary.md) · [운영 Schema](../WIKI_SCHEMA.md)

기존 프로젝트 Step 5, Step 7.2 평가 보고서의 공개용 요약이다.

| 지표 | 최초 Ingest | 추가 Ingest 이후 |
|---|---:|---:|
| 원본 자료 | 7 | 8 |
| 연구 지식 페이지 | 14 | 15 |
| 관리 파일 | 3 | 3 |
| WikiLink 출현 횟수 | 83 | 94 |
| 검증 판정 | PASS 7, Partial 1 | PASS 7, Partial 1 |

최초 Ingest는 원본 7개를 분석하여 문헌·개념·이론·방법론 등의 지식 14개를 생성했다. 모든 페이지의 필수 YAML 메타데이터 및 출처 파일과 링크 대상을 확인했다.

추가 Ingest에서는 이미 등록된 신규 FEDS 문헌 1편을 분석하여 [문헌 페이지](../wiki/literature/Venable-et-al-2016.md)의 원형을 생성하고 기존 관련 지식 4개를 갱신했다. 나머지 10개는 SHA-256 일치로 보존되었다. 관리 문서 3개도 갱신했다. WikiLink는 11회 증가했고 대상 존재 여부를 확인했다.

## 직접 근거와 누적 지식

기존 간접 인용만 존재하던 FEDS를 원문과 직접 대조하고 관련 방법론 페이지에 연결했다. 기존 연구자 의사결정과 draft 상태를 보존했다. 최초 Ingest의 원본 7개와 추가 Ingest의 원본 8개는 각각 작업 전후 SHA-256이 일치했다.

두 Ingest의 Partial은 일부 PDF 시각 요소 검증 제한에 해당한다. FEDS의 핵심 Fig.2·Table 1은 직접 대조했으며 Fig.1·Table 2는 문자 추출 기준으로 확인했다. 동일 Query 재검증은 별도 단계에서 수행했다.

[Query 결과](query-results.md) · [Lint 결과](lint-results.md)
