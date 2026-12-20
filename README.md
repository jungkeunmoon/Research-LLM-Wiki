# Research LLM Wiki

박사과정 연구자료를 AI 기반으로 누적·연결하고 근거를 추적할 수 있도록 구축한 Markdown 지식관리 프로젝트의 Phase 1 과제 제출용 자료입니다. Karpathy 방식의 LLM Wiki 접근을 적용하여 원본 자료에서 지식을 구조화하고, 새 자료가 들어올 때 기존 지식과의 관계를 반영하며, 질문과 품질 점검에 재사용하도록 설계했습니다.

이 저장소는 실제 연구용 Wiki에서 공개 가능한 문헌·개념·방법론 예시와 실습 검증 결과를 선별한 공개용 편집본입니다. 아래 성과 수치는 **기존 연구용 Wiki의 실습 결과**입니다. 원문 파일, 비공개 연구자료 및 상세 평가 기록은 수록 범위에서 제외했습니다.

## 기술 구성

| 구성 | 역할 |
|---|---|
| VS Code | 파일 기반 연구환경 및 문서 편집 |
| Codex Extension | 주 AI Agent, 실제 Phase 1 Ingest·Query·Lint 수행 |
| Claude Code | 공통 Schema를 사용하는 보조 Agent 진입 지침 |
| Obsidian | Markdown 지식 탐색 및 WikiLink 기반 연결 관리 |
| Markdown | 원본과 구분된 지식 페이지, 운영 규칙 및 평가 기록 |

## 운영 방식

원본 자료 보존 → Ingest → 구조화된 Wiki → Query 및 Lint → 승인된 지식 갱신의 순환 구조를 사용합니다.

| 절차 | 운영 정책 |
|---|---|
| Ingest | 원본 분석, 기존 페이지 우선 확인, 신규·기존 지식 갱신, 링크·인덱스·이력 관리 후 보고 |
| Query | Wiki와 필요시 원문을 조회하여 직접 근거와 해석을 구분. 기본 읽기 전용, 명시적 저장 요청 시에만 반영 |
| Lint | 메타데이터·출처·링크·정합성 점검 후 발견사항 및 수정안을 제시. 연구자 승인 후 수정 및 이력 기록 |

AI는 일반 지식 정리와 연결을 담당하며 Evidence(확인 사실), Analysis(해석), Decision(연구자 확정), Pending(추가 확인)을 구분합니다. 연구자는 연구 방향과 주요 의사결정, Lint 수정, 외부 검색 및 공개 범위를 승인합니다. 세부 권한은 [Schema v0.1 공개 편집본](WIKI_SCHEMA.md)에 명시합니다.

## 실습 성과

| 항목 | 기존 연구용 Wiki 결과 |
|---|---|
| 최종 원본 / 지식 / 관리 파일 | 8개 / 15개 / 3개 |
| 최초 및 추가 Ingest | 2회, 지식 14 → 15개 |
| 추가 Ingest | 신규 1개 생성, 기존 4개 갱신, 기존 10개 보존 |
| WikiLink 출현 횟수 | 83 → 94 → 96개 |
| Query | 4건 및 동일 질문 재검증 1건 PASS |
| 운영 규칙 시나리오 | 9/9 PASS |
| Lint | 발견사항 14개 중 승인된 6개 해결 |
| 주요 주장 표본 24개 | PASS 20 → 22, Partial 3 → 2, FAIL 1 → 0 |
| 원본 무결성 | 최종 원본 8개 SHA-256 일치 |
| 종합 | Phase 1 MVP 기능 PASS, 연구 지식 및 연구설계 종합 품질 Partial |

## 자료 탐색

- 운영 지침 — [Codex](AGENTS.md), [Claude Code](CLAUDE.md), [공통 Schema](WIKI_SCHEMA.md)
- Wiki 예시 — [인덱스](wiki/index.md), [개요](wiki/overview.md), [공개용 작업 이력](wiki/log.md)
- 평가 — [종합](evaluation/summary.md), [Ingest](evaluation/ingest-results.md), [Query](evaluation/query-results.md), [Lint](evaluation/lint-results.md)
- 화면 자료 준비 — [자산 관리](assets/README.md)

## 구현 범위 및 보호 정책

Phase 1은 로컬 파일 중심 MVP이며 Vector DB, MCP·외부 시스템 연동과 자동 멀티에이전트 기능은 구현 범위에서 제외되었습니다. 평가는 자체 검증과 표본 대조에 기반하며 전체 연구 지식의 정확도, 연구 실증 성과 및 시간·토큰 절감률을 측정하는 단계는 수행하지 않았습니다. 일부 PDF 시각 요소 및 추가 문헌의 확인이 남아 있으며 연구 지식 페이지의 원래 검토 상태는 draft였습니다.

개인정보, 기업 기밀, 실제 보안 로그, 미공개 연구 의사결정, 원본 PDF, 원본 해시 목록 및 개인 환경설정은 공개 대상에서 제외합니다. 공개 예시는 문헌의 독자적인 요약과 서지정보를 제공하며, 확인된 경우 DOI도 제공합니다. 외부 공개는 연구자의 검토 및 승인 후 진행합니다. Schema는 AI 운영 지침이며 기술적 접근제어는 별도로 필요합니다.
