# 확장 아트 아카이브

카드 번호로 포켓몬 카드 확장 아트 도안을 찾는 비영리 아카이브. 설계는 `docs/designs/extended-art-archive-mvp.md`, 디자인 토큰은 `DESIGN.md`.

**AWS 운영은 2026년 12월 30일 종료했다.** 비용과 런타임 구성, 삭제 결과는 [AWS 운영 종료 기록](docs/operations/aws-shutdown-2026-12-30.md)에 있다. 초기 화면과 작업 이력은 [인수인계 기록](docs/HANDOFF.md), 화면 지도는 `docs/designs/screen-map/index.html`에서 볼 수 있다.

## 로컬 실행

Node 22와 Docker가 필요하다. `.env.local`의 `DATABASE_URL`을 로컬 PostgreSQL에 연결하고, 예전 운영 AWS 자격증명과 S3 버킷 설정은 로컬 환경에서 제거한다. 로그인 기능을 사용하려면 `openssl rand -hex 32`로 로컬용 `AUTH_SECRET`을 생성한다. 파일 업로드를 개발할 때는 [CI 설정](.github/workflows/test.yml)의 로컬 S3 호환 엔드포인트와 테스트용 자격증명·버킷을 참고한다.

```bash
npm ci
docker compose up -d --wait db
export DATABASE_URL=postgresql://pokeca:pokeca@127.0.0.1:5432/pokeca
npm run db:migrate
npm run dev
```

도안은 모두 사이트에 보관한다. 원본(PNG·JPEG·PDF)을 올리면 서버가 PNG·JPEG에서 webp 미리보기를 만든다. PDF 원본은 미리보기 이미지를 같이 올린다.

## 테스트

통합·브라우저 테스트는 별도의 PostgreSQL과 S3 호환 테스트 버킷을 사용한다. 환경 변수, 마이그레이션, 버킷 초기화 순서는 [CI 설정](.github/workflows/test.yml)에 있다.

```bash
npm test          # Vitest: 단위 + PostgreSQL·스토리지 통합 테스트
npm run test:e2e  # Playwright: 데스크톱·모바일, axe 접근성 검사
```

GitHub Actions는 브랜치에 푸시할 때 lint와 타입 검사, 두 테스트를 실행한다.

## 접근 규칙

- 데이터 접근은 Next.js 서버에서 PostgreSQL과 Drizzle을 통해 처리한다. 로그인과 세션은 Auth.js가 처리한다. [서버 아키텍처](CLAUDE.md#프론트엔드-아키텍처-ddd-수직-슬라이스)

## 카드 넣기 (CSV)

```bash
npm run cards:import -- cards.csv          # 검사만: 몇 장이 새로 들어가고 갱신되는지 보여 준다
npm run cards:import -- cards.csv --apply  # 실제로 넣는다
```

- 컬럼: `set_code, collector_number, name_ko, rarity, illustrator, alias_set_code_ja, alias_number_ja, name_ja, alias_set_code_en, alias_number_en, name_en`. 앞의 셋만 필수이고 순서는 자유다.
- DB에 없는 세트는 `set_name_ko` 컬럼에 세트 이름을 같이 준다.
- 같은 카드(`set_code` + `collector_number`)는 갱신되고, 그 카드의 별칭은 파일 내용으로 바뀐다. 여러 번 돌려도 결과가 같다.
- 오류가 하나라도 있으면 줄 번호와 함께 보여 주고 아무것도 넣지 않는다.
- 대상 DB는 `DATABASE_URL`이다. `--apply` 실행 전에 로컬 DB 주소를 확인한다.
- 실제 한글판 카드 목록은 `data/cards-kr.csv`(1,430장, 일본판 별칭 포함)에 있다. 공식 한국 사이트에서 다시 받는 방법(`npm run cards:fetch`, `npm run cards:aliases-ja`)은 [`data/README.md`](data/README.md).

## 어드민 계정 만들기

어드민은 이메일·비밀번호로 로그인한다. 계정은 아래 순서로 직접 만든다.

1. `.env.local`의 `DATABASE_URL`이 로컬 DB인지 확인한다.
2. `npm run admin:create -- <이메일> <로컬-테스트-비밀번호>`로 계정을 등록한다.
3. `/admin/login`으로 로그인한다.

## 작가 계정

- 작가 로그인은 카카오·구글뿐이다(`/artist/login`). 처음 로그인하면 작가 신청 폼(`/artist/signup`)으로 가고, 어드민 승인이 관문이다.
- 어드민이 `/admin/artists`에서 승인하면 작가가 `/artist/new`로 도안을 올리고, 올린 도안은 바로 카드 페이지와 작가 페이지(`/artists/<주소 이름>`)에 공개된다.
- 작가는 자기 도안을 카드 번호를 입력해 내릴 수 있다(철회, 파일 삭제). 숨김·복구는 어드민만 한다.
- "업로드 막기"(거절)는 새 업로드와 작가 페이지만 막는다. 이미 올린 작품은 어드민이 따로 숨긴다.
- 로컬 데모 작가: `npm run demo:seed` 뒤 작가 페이지 `/artists/byeolbit`.

### 카카오·구글 로그인 설정

`.env.local`에 `AUTH_SECRET`과 사용하는 제공자의 `AUTH_KAKAO_ID`·`AUTH_KAKAO_SECRET` 또는 `AUTH_GOOGLE_ID`·`AUTH_GOOGLE_SECRET`을 설정한다. 제공자 콘솔에서 로컬 앱의 호스트와 포트에 맞춰 `/api/auth/callback/kakao` 또는 `/api/auth/callback/google`을 리디렉션 URI에 등록한다.

## 배포 환경 변수

`.env.example`의 값 전부. 특히 `CRON_SECRET`(정리 작업 인증)과 `REPORT_HASH_SECRET`(신고 IP 대역 해시)은 임의의 긴 문자열로 넣는다.

신고 알림 메일은 Resend로 보낸다. Resend에서 보내는 도메인을 인증하고 `RESEND_API_KEY`, `REPORT_NOTIFY_TO`(받는 주소), `REPORT_NOTIFY_FROM`(인증한 도메인의 주소)을 넣는다. 셋 중 하나라도 비면 메일 없이 서버 로그에만 남고, 신고 저장에는 영향이 없다.
