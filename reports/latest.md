# 사이트 점검 리포트 (2026-12-30 11:14 KST)

**문제 9건 발견**

| 사이트 | 결과 | 서버 깨우기 | 로그인 |
|---|---|---|---|
| 가전무쌍 | ✅ | 0초 | 성공 |
| Persona | ✅ | 41초 | 성공 |
| Moodiary | ✅ | 67초 | 성공 |
| Neatly | ❌ 2건 | 28초 | 성공 |
| ClearWay | ✅ | 26초 | 건너뜀 |
| NewsDeliver | ❌ 7건 | 19초 | ❌ 실패 |

## Neatly
https://neatly.junyoungp.dev


### `/calendar` (5.7초 · 두 번 확인)
- **콘솔 에러**: Access to XMLHttpRequest at 'https://neatly-backend-xzdm.onrender.com/calendar/suggestions' from origin 'https://neatly.junyoungp.dev' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.
- **요청 실패**: GET /calendar/suggestions (net::ERR_FAILED)

## NewsDeliver
https://news.junyoungp.dev

- **로그인 실패** (로그인 화면에서 넘어가지 않음)

### `/` (3.6초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/age-news
- **API/리소스 실패**: GET 503 /api/v1/home

### `/news` (3.7초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/news

### `/global-news` (3.5초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/global-news

### `/search` (3.7초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/search

### `/subscribe` (3.7초 · 두 번 확인)
- **API/리소스 실패**: GET 503 /api/v1/subscribe
