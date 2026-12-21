# 해외 보안·AI 동향 (daily-global-security-briefing)

해외 보안·AI 이슈를 매일 5건 선정해 기록하는 일일 브리핑 저장소입니다.
국내 보안 뉴스를 기록하는 [daily-security-briefing](https://github.com/shcho-hub/daily-security-briefing)의 해외판으로, 치킨부하가 운영합니다.

- 웹페이지: https://shcho-hub.github.io/daily-global-security-briefing/
- 갱신 주기: 매일 오전 7시부터 3시간마다 (7·10·13·16·19·22시 KST). 갱신 시 새 이슈가 있으면 추가·보완합니다.
- 선정 기준: 최근 24~48시간 내 해외 보안·AI 이슈 중 영향이 큰 5건. 출처 확인 가능한 것만 기록합니다.

## 원문 + 번역 원칙

각 항목은 **원문 제목·요약(영어 등 원문)을 먼저 쓰고, 바로 뒤에 한글 번역을 붙입니다.**
원문 전체를 복제하지 않고 제목과 핵심 요약 수준으로 정리하며(저작권 배려), 번역은 그 요약의 한글 번역입니다.
모든 항목에 출처 이름과 링크를 포함합니다.

## 구조

```
index.html            정적 웹페이지 (data/index.json과 날짜별 JSON을 읽어 표시)
data/index.json       날짜 목록 (최신 날짜가 맨 앞)
data/YYYY-MM-DD.json  날짜별 항목 배열
docs/update-guide.md  갱신 절차
```

## 항목 형식

날짜 파일은 아래 필드를 가진 객체의 JSON 배열입니다.

| 필드 | 설명 |
| --- | --- |
| `id` | `YYYY-MM-DD-슬러그` 형식의 고유 ID (중복 방지 기준) |
| `category` | 취약점 / 랜섬웨어 / AI 보안 / 정책 / 공급망 등 |
| `severity` | critical / high / medium / low |
| `tag` | 보고용 심각도/상태 태그 (예: 크리티컬·실제 악용, 하이·인증 우회) |
| `titleOriginal` | 원문 제목 |
| `titleKo` | 제목 한글 번역 |
| `summaryOriginal` | 원문 핵심 요약 |
| `summaryKo` | 요약 한글 번역 |
| `actionKo` | 조치 사항 (한글) |
| `sourceName` | 출처 이름 |
| `sourceUrl` | 출처 링크 |
| `publishedAt` | 출처 발행일 (YYYY-MM-DD) |
| `updatedAt` | 기록·갱신 시각 (ISO 8601, KST) |

갱신 절차는 [docs/update-guide.md](docs/update-guide.md)를 따릅니다.

## 채팅 보고 형식

갱신 후 채팅 보고는 국내 브리핑(치킨이)과 같은 형식을 따릅니다. 항목마다 심각도/상태 태그, 제목, 핵심 요약과 조치, 출처 링크를 적고, 원문 제목·요약 뒤에 한글 번역을 붙입니다.

```
[📢 융합해킹팀 공유용 추가 보안 동향 | 12/21 19:00]

1. [크리티컬·실제 악용] 제목 (CVE, CVSS)
- 핵심 내용 2~3줄, 조치 사항 포함
- 원문: Original title / summary
- 번역: 한글 번역
- 출처: URL
```
