# 별말씀 (binary_star)
가입 없이 모르는 사람의 이야기를 읽고 공감하고, 내 이야기도 남기는 곳. 4개 언어(ko·en·ja·zh-TW), 첫 화면은 실시간 3D "밤의 언덕". · https://star.binaryworld.kr

## 실행
- 필요: Node 22, 로컬 MySQL 의 `star` DB
- 설정: `.env.local` 에 환경변수 (이름은 `.env.example`, 값은 여기 안 적음)
```bash
npm install
npm run geo:download   # 위치 파일·OG 글꼴 (처음 한 번)
npm run db:migrate     # 스키마 바꿨을 때 (prisma migrate dev)
npm run db:seed        # 방 + 테스트 이야기
npm run dev            # http://localhost:3100  (server.ts: Next + 웹소켓 /ws 같은 포트)
npm test               # vitest
npm run lint && npm run build
```
- 위치 흉내(개발 모드만): `/api/dev/geo?set=JP,Tokyo,35.7,139.7`, 해제 `?clear=1`
- 오늘의 이야기 의식 바로 보기(개발 모드만): `/api/dev/daily`

## 배포
master 에 push → Jenkins `binaryworld-star` 잡이 Dockerfile 로 이미지 빌드 → `/home/binary/binaryworld/infra/docker-compose.yml` 의 `star` 서비스(컨테이너 `star-app`, 포트 3100) 재시작. **push = 바로 실서비스 반영.**
- 컨테이너는 시작 때 `prisma migrate deploy` 를 돌림
- Caddy 조각은 `deploy/Caddyfile.star`, Jenkins 잡 참고본은 `deploy/jenkins/config.xml`
- 사이트 앞에 Cloudflare 가 있음. 앱이 진짜 방문자 IP 를 보려면 Caddy 의 `trusted_proxies` 설정이 필요함
- 운영 비밀값은 서버 `/home/binary/binaryworld/infra/.env` → compose → 환경변수
- 관리자 화면: `/ko/admin?key=...` (키는 환경변수 `STAR_ADMIN_KEY`, 없으면 404)

## 폴더 지도
| 기능 | 주소 | 코드 |
|---|---|---|
| 밤의 언덕 (첫 화면, 3D) | `/{lang}` | `app/[lang]/page.tsx` · `components/hill/` (HillScene 3D 장면 · scenery 풍경 · sprites 요정 · useHillSocket) · `lib/hill.ts` |
| 실시간 접속 | `/ws` | `server.ts` · `lib/realtime/` (hub·protocol·emit) |
| 주제 방 (넘기기) | `/{lang}/room/{slug}` | `app/[lang]/room/[slug]/` · `components/StorySwiper`·`StoryCard` |
| 이야기 쓰기 | `/{lang}/room/{slug}/write` | `components/WriteForm` · `lib/stories.ts` · 검수 `lib/moderation.ts` |
| 1위 | `/{lang}/room/{slug}/top` | `lib/stories.ts` |
| 공유 링크·OG | `/{lang}/s/{id}` | `app/[lang]/s/[id]/` (opengraph-image · 인스타용 story-image) |
| 내 이야기·지구본 | `/{lang}/me/{token}` | `app/[lang]/me/` · `components/Globe.tsx` |
| 주제 제안 | `/{lang}/propose` | `lib/proposals.ts` |
| 소원·방명록·후원 | `/{lang}/guestbook` 등 | `lib/wishes.ts` · `lib/guestbook.ts` · `lib/donations.ts` |
| 관리자 | `/{lang}/admin` | `app/[lang]/admin/` · `app/api/admin/` · `lib/admin.ts` |
| API | `/api/...` | `app/api/` |
| 화면 글자 4개 언어 | - | `messages/*.ts` (키는 ko.ts 기준) · `lib/i18n/` |
| AI 검수·번역 | - | `lib/ai.ts` · `lib/translate.ts` (키 없으면 꺼짐) |
| 공감 1인 1회·위치 | - | `lib/voter.ts` · `lib/crypto.ts` · `lib/geo.ts` |
| DB | - | `prisma/schema.prisma` · `prisma/migrations/` |
| 스크립트 | - | `scripts/` (seed·clear-seed·download-geo·backup) |
| 테스트 | - | `tests/` |

## 알아 둘 것
- DB 바꾸기는 항상 `prisma migrate dev` 로 마이그레이션 파일을 만듦 (`star_shadow` 는 그 임시 DB)
- 저장하는 위치는 나라·도시·도시 중심 좌표(소수 1자리)뿐, IP 원문은 저장 안 함
- 정식 오픈 전 테스트 글 지우기: `npm run db:clear-seed`

## 규칙
binary 코딩 표준: https://github.com/ljs14741/binaryworld/blob/master/CODING-STANDARD.md
