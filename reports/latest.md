# 사이트 점검 리포트 (2026-12-22 21:07 KST)

**문제 13건 발견**

| 사이트 | 결과 | 서버 깨우기 | 로그인 |
|---|---|---|---|
| 가전무쌍 | ✅ | 0초 | 성공 |
| Persona | ✅ | 0초 | 성공 |
| Moodiary | ✅ | 0초 | 성공 |
| Neatly | ✅ | 27초 | 성공 |
| ClearWay | ✅ | 0초 | 건너뜀 |
| NewsDeliver | ❌ 13건 | 0초 | ❌ 실패 |

## NewsDeliver
https://news.junyoungp.dev

- **로그인 실패** (로그인 화면에서 넘어가지 않음)

### `/` (3.7초 · 두 번 확인)
- **콘솔 에러**: Access to fetch at 'https://newsdeliver.onrender.com/api/v1/home' from origin 'https://news.junyoungp.dev' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to 'no-cors' to fe
- **요청 실패**: GET /api/v1/home (net::ERR_FAILED)
- **콘솔 에러**: Access to fetch at 'https://newsdeliver.onrender.com/api/age-news?group=teen' from origin 'https://news.junyoungp.dev' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to 'no
- **요청 실패**: GET /api/age-news (net::ERR_FAILED)

### `/news` (3.7초 · 두 번 확인)
- **콘솔 에러**: Access to fetch at 'https://newsdeliver.onrender.com/api/v1/news?page=1' from origin 'https://news.junyoungp.dev' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to 'no-cors
- **요청 실패**: GET /api/v1/news (net::ERR_FAILED)

### `/global-news` (3.7초 · 두 번 확인)
- **콘솔 에러**: Access to fetch at 'https://newsdeliver.onrender.com/api/v1/global-news?page=1' from origin 'https://news.junyoungp.dev' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to '
- **요청 실패**: GET /api/v1/global-news (net::ERR_FAILED)

### `/search` (3.7초 · 두 번 확인)
- **콘솔 에러**: Access to fetch at 'https://newsdeliver.onrender.com/api/v1/search?' from origin 'https://news.junyoungp.dev' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to 'no-cors' to
- **요청 실패**: GET /api/v1/search (net::ERR_FAILED)

### `/subscribe` (3.8초 · 두 번 확인)
- **콘솔 에러**: Access to fetch at 'https://newsdeliver.onrender.com/api/v1/subscribe' from origin 'https://news.junyoungp.dev' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to 'no-cors' 
- **요청 실패**: GET /api/v1/subscribe (net::ERR_FAILED)
