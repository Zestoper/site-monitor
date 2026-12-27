# 사이트 점검 리포트 (2026-12-27 10:03 KST)

**문제 9건 발견**

| 사이트 | 결과 | 서버 깨우기 | 로그인 |
|---|---|---|---|
| 가전무쌍 | ✅ | 0초 | 성공 |
| Persona | ✅ | 32초 | 성공 |
| Moodiary | ✅ | 65초 | 성공 |
| Neatly | ✅ | 0초 | 성공 |
| ClearWay | ✅ | 24초 | 건너뜀 |
| NewsDeliver | ❌ 9건 | 0초 | ❌ 실패 |

## NewsDeliver
https://news.junyoungp.dev

- **로그인 실패** (로그인 화면에서 넘어가지 않음)

### `/` (3.7초 · 두 번 확인)
- **콘솔 에러**: Access to fetch at 'https://newsdeliver.onrender.com/api/age-news?group=teen' from origin 'https://news.junyoungp.dev' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to 'no
- **요청 실패**: GET /api/age-news (net::ERR_FAILED)
- **API/리소스 실패**: GET 503 /api/v1/home
- **API/리소스 실패**: GET 503 /api/age-news

### `/news` (3.6초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/news

### `/global-news` (3.7초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/global-news

### `/search` (3.7초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/search

### `/subscribe` (3.8초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/subscribe
