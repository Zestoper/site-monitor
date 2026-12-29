# 사이트 점검 리포트 (2026-12-29 22:06 KST)

**문제 7건 발견**

| 사이트 | 결과 | 서버 깨우기 | 로그인 |
|---|---|---|---|
| 가전무쌍 | ✅ | 0초 | 성공 |
| Persona | ✅ | 36초 | 성공 |
| Moodiary | ✅ | 81초 | 성공 |
| Neatly | ✅ | 0초 | 성공 |
| ClearWay | ✅ | 27초 | 건너뜀 |
| NewsDeliver | ❌ 7건 | 0초 | ❌ 실패 |

## NewsDeliver
https://news.junyoungp.dev

- **로그인 실패** (로그인 화면에서 넘어가지 않음)

### `/` (3.5초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/home
- **API/리소스 실패**: GET 503 /api/age-news

### `/news` (3.6초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/news

### `/global-news` (3.6초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/global-news

### `/search` (3.6초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/search

### `/subscribe` (3.6초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/subscribe
