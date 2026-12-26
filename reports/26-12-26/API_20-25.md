# API 전체 점검 (2026-12-26 20:25 KST)

**문제 20건** · 주의 0건

| 사이트 | 결과 | 확인한 API | 주의 | 건너뜀 | 로그인 |
|---|---|---|---|---|---|
| 가전무쌍 | ❌ 3건 | 23개 | 0 | 11 | 성공 |
| Persona | ✅ | 14개 | 0 | 5 | 성공 |
| Moodiary | ✅ | 11개 | 0 | 9 | 성공 |
| Neatly | ✅ | 18개 | 0 | 10 | 성공 |
| ClearWay | ✅ | 29개 | 0 | 8 | 성공 |
| NewsDeliver | ❌ 17건 | 39개 | 0 | 20 | 실패 (HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.) |

## 가전무쌍
https://api-gajeon.junyoungp.dev

- ❌ `가격 수집` 데이터가 오래됨: 가격 이력을 못 읽음 (HTTP 404)
- ❌ `기상청 날씨` 데이터가 오래됨: 데이터 없음 (HTTP 404)
- ❌ `에어코리아 미세먼지` 데이터가 오래됨: 데이터 없음 (HTTP 404)

## NewsDeliver
https://newsdeliver.onrender.com

- ❌ `/api/v1/auth/login` 테스트 계정 로그인 실패: HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/subscribe` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/news` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/global-news` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/search` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/categories` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/api/age-news` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/api/v1/home` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/api/v1/news` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/api/v1/global-news` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/api/v1/search` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/api/v1/subscribe` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/age-news/teen` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `/api/v1/age-news/teen` HTTP 503 현재 점검 중이에요. 잠시 후 다시 시도해 주세요.
- ❌ `국내 뉴스 수집` 데이터가 오래됨: 기사를 못 읽음 (HTTP 503)
- ❌ `해외 뉴스 수집` 데이터가 오래됨: 기사를 못 읽음 (HTTP 503)

## 데이터 최신성

| 사이트 | 항목 | 상태 |
|---|---|---|
| 가전무쌍 | 가격 수집 | ❌ 가격 이력을 못 읽음 (HTTP 404) |
| 가전무쌍 | 기상청 날씨 | ❌ 데이터 없음 (HTTP 404) |
| 가전무쌍 | 에어코리아 미세먼지 | ❌ 데이터 없음 (HTTP 404) |
| NewsDeliver | 국내 뉴스 수집 | ❌ 기사를 못 읽음 (HTTP 503) |
| NewsDeliver | 해외 뉴스 수집 | ❌ 기사를 못 읽음 (HTTP 503) |

<details><summary>건너뛴 API 목록</summary>

**가전무쌍**: /api/category (필수 값 모름) · /api/auth/password-reset/check (제외 목록) · /api/admin/backtest (제외 목록) · /api/admin/backtest-weather (제외 목록) · /api/recommend (제외 목록) · /api/report (제외 목록) · /api/ai-analysis (제외 목록) · /api/ai-compare (제외 목록) · /api/product/similar (필수 값 모름) · /api/auth/{provider}/login (경로 값 못 찾음) · /api/auth/{provider}/callback (제외 목록)

**Persona**: /api/v1/auth/password-reset/check (제외 목록) · /api/v1/collections (제외 목록) · /api/v1/auth/{provider}/login (경로 값 못 찾음) · /api/v1/auth/{provider}/callback (제외 목록) · /api/v1/collections/{collection_id} (제외 목록)

**Moodiary**: /api/report/monthly (제외 목록) · /api/report/recap (제외 목록) · /api/payment/packages (제외 목록) · /api/payment/quota (제외 목록) · /api/payment/history (제외 목록) · /api/admin/payments (제외 목록) · /api/auth/{provider}/login (경로 값 못 찾음) · /api/auth/{provider}/callback (제외 목록) · /api/consult/{consult_id} (경로 값 못 찾음)

**Neatly**: /register/check-email (필수 값 모름) · /auth/gmail (제외 목록) · /auth/gmail/callback (제외 목록) · /briefing/today (제외 목록) · /emails/sync/status (제외 목록) · /auth/social/{provider}/login (경로 값 못 찾음) · /auth/social/{provider}/callback (제외 목록) · /emails/{message_id} (경로 값 못 찾음) · /chat/rooms/{room_id}/messages (경로 값 못 찾음) · /chat/rooms/{room_id}/read-status (경로 값 못 찾음)

**ClearWay**: /api/v1/flights/lowest-fares (필수 값 모름) · /api/v1/bookings/lookup (제외 목록) · /api/v1/admin/flight-sync/status (제외 목록) · /api/v1/auth/{provider}/login (경로 값 못 찾음) · /api/v1/auth/{provider}/callback (제외 목록) · /api/v1/flights/{flight_id}/seats (필수 값 모름) · /api/v1/notices/{notice_id} (경로 값 못 찾음) · /api/v1/chat/rooms/{room_id}/messages (경로 값 못 찾음)

**NewsDeliver**: /auth/sso (제외 목록) · /logout (제외 목록) · /subscribe/payment/success (제외 목록) · /subscribe/payment/fail (제외 목록) · /verify-email (제외 목록) · /api/admin/fetch-status (제외 목록) · /api/v1/auth/password-reset/check (제외 목록) · /internal/jobs/fetch-news (제외 목록) · /internal/jobs/newsletter (제외 목록) · /oauth/{provider}/login (제외 목록) · /oauth/{provider} (제외 목록) · /oauth/{provider}/callback (제외 목록) · /news/{news_id} (경로 값 못 찾음) · /news/{news_id}/delete (제외 목록) · /news/{news_id}/comments (경로 값 못 찾음) · /api/news/{news_id} (경로 값 못 찾음) · /press/edit/{news_id} (제외 목록) · /press/delete/{news_id} (제외 목록) · /api/chat/room/{room_id}/messages (경로 값 못 찾음) · /api/v1/news/{news_id} (경로 값 못 찾음)

</details>
