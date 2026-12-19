# 마케팅링크킷 (UTMKit) v1.0 — 39호 · 체험판

마케터·쇼핑몰·1인 브랜드·SNS 운영자를 위한 **UTM 링크 일괄 생성기**입니다. 원본 URL 1개와 캠페인명을 넣으면 인스타그램 프로필·스토리·릴스, 네이버 블로그·파워링크, 유튜브, 카카오톡 채널, 이메일 뉴스레터 **8개 채널의 UTM 링크**를 한 번에 만들고, 대소문자·공백·한글 인코딩 규칙을 자동 검증하며, 내장 순수 JS **QR 코드(SVG·PNG)**와 **A4 캠페인 링크 시트·CSV·JSON 백업**까지 단일 HTML에서 끝냅니다 (설치 0 · 서버 전송 0 · 외부 CDN 0 · localStorage 저장).

- 체험판: **링크 대장 5건까지** 저장 · **일괄 생성 2개 채널까지** · 인쇄물 워터마크 “체험판 — 마케팅링크킷 정식판 아님” · QR PNG 저장 잠김(SVG 저장 가능) · CSV/JSON 잠김 · 정식판 출시 알림 신청.
- 정식판(크몽 9,000원 · 1회 결제): 대장 무제한 · 8개 채널 일괄 · 워터마크 0 · QR PNG/SVG 무제한 · CSV·JSON 백업/복원 · 외부 링크 0.

## 기능
1. **원본 URL · 기존 쿼리 보존** — `shop.example.com/sale?ref=blog`처럼 넣으면 https가 자동으로 붙고, 기존 쿼리는 그대로 보존되며, 이미 붙어 있던 `utm_*` 값은 새 값으로 교체합니다.
2. **채널 프리셋 8종 · 단일 UTM 생성기** — 인스타그램 프로필(instagram/social/profile_link) · 스토리(story) · 릴스(reels) · 네이버 블로그(naver_blog/referral/blog_post) · 네이버 파워링크(naver/cpc/powerlink) · 유튜브(youtube/video/description) · 카카오톡 채널(kakao/message/channel_talk) · 이메일 뉴스레터(email/newsletter/newsletter) + 직접 입력.
3. **캠페인 네이밍 규칙 검증** — 소문자 자동 변환 · 공백 → `_`(source·medium·campaign) / `-`(content·term) · 한글·특수문자 UTF-8 URL 인코딩 · 예약문자(`& = ? # / \ %`) 제거 · 필수값(원본 URL·utm_source·utm_medium·utm_campaign) 누락 실시간 경고 · 표준 medium 권장 · 2,000자 초과 안내 · 파라미터 순서 고정.
4. **다채널 일괄 생성** — 원본 URL 1개 → 8개 채널 링크 한 번에. 선택 채널만 생성, 검색광고 키워드(`utm_term`) 공통 적용, 결과 행별 복사·QR·저장·전체 복사·전체 대장 저장.
5. **내장 순수 JS QR 코드 (외부 API 0)** — PNG 256·512·1024px · SVG · 여백 0·2·4·8모듈 · 제목 라벨(최대 40자, PNG·SVG 모두 인쇄). QR 버전 1~15(ECC M).
6. **캠페인 링크 대장** — 번호 `LK-YYYYMMDD-001`~ · 복사·QR·삭제 · 새로고침 유지 · localStorage `utmkit_v1_links` · `utmkit_v1_form`.
7. **A4 캠페인 링크 시트** — 대장의 링크를 채널별 QR과 함께 A4 1장으로 인쇄·PDF 저장 (`@media print`).
8. **CSV · JSON · 초기화(정식판)** — `UTMKit_캠페인링크.csv`(UTF-8 BOM · `= + - @` 수식 주입 방어 · 10열 · [요약]) · `UTMKit_백업_YYYY-MM-DD.json` 백업/복원(손상·타 앱 거부) · 전체 초기화 2회 확인.

## 실서버 검증
- `tests/qa.py` 로컬 브라우저 QA **220/220** (정식판·체험판) — Python 독립 모델 대조, qrcode 참조 행렬 일치, cv2 실제 디코딩 일치
- `tests/live_check.py` — https://lightpia74.github.io/utmkit/ HTTP 200 · SHA-256 일치

---
브랜드 로고: 최종 확정 3D 엘루(160×160 WebP data URI)를 파비콘과 상단 흰색 둥근 배지에 인라인 — 외부 요청 0.
