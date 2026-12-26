# 사이트 점검 리포트 (2026-12-26 20:17 KST)

**문제 7건 발견**

| 사이트 | 결과 | 서버 깨우기 | 로그인 |
|---|---|---|---|
| 가전무쌍 | ✅ | 0초 | 성공 |
| Persona | ✅ | 44초 | 성공 |
| Moodiary | ✅ | 59초 | 성공 |
| Neatly | ✅ | 28초 | 성공 |
| ClearWay | ✅ | 24초 | 건너뜀 |
| NewsDeliver | ❌ 7건 | 21초 | ❌ 실패 |

## NewsDeliver
https://news.junyoungp.dev

- **로그인 실패** (로그인 화면에서 넘어가지 않음)

### `/` (3.8초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/age-news
- **API/리소스 실패**: GET 503 /api/v1/home

### `/news` (3.7초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/news

### `/global-news` (3.6초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/global-news

### `/search` (3.6초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/search

### `/subscribe` (3.8초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/subscribe
