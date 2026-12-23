# 장소영 포트폴리오

퍼블리셔에서 프론트엔드 개발자로 넓혀온 작업을 정리한 개인 포트폴리오입니다.

- 사이트: https://portfolio-ddoddi.emily-jang.workers.dev
- 블로그: https://velog.io/@ddoddiworld
- 변경 이력: [CHANGELOG.md](CHANGELOG.md)

## 기술 스택

- 화면: HTML, CSS, Vanilla JS (빌드 과정 없음)
- 방명록 API(현재 화면에서는 사용하지 않음): Cloudflare Workers, Durable Objects(SQLite)
- 배포: `main`에 푸시하면 GitHub Actions가 테스트 후 Cloudflare Workers로 배포

## 구조

| 경로 | 내용 |
|---|---|
| `index.html` | 메인 페이지와 케이스 스터디 |
| `css/style.css`, `js/main.js` | 스타일, 메뉴·스크롤·다이얼로그 동작 |
| `server/worker.js` | 방명록 API |
| `images/cases/` | 케이스 스터디 다이어그램 |
| `mypage/` | 2022년 퍼블리셔 과정 작업물 |
| `tests/` | 방명록 API 테스트 |

## Guestbook

방명록 화면은 제거했고 API와 저장소만 남아 있습니다. 화면 코드는 `v2.0.0` 태그에서 볼 수 있습니다.

댓글은 Cloudflare Durable Objects의 SQLite 저장소에 저장됩니다. 배포 시 `comments-v1` 마이그레이션이 저장소를 생성합니다. 방문자 비밀번호는 개별 salt와 PBKDF2-SHA256(100,000회)으로 해시하며 조회 API에 포함하지 않습니다.

관리자 전체 삭제를 활성화하려면 Cloudflare의 `portfolio-ddoddi` Worker → Settings → Variables and Secrets에서 **Secret** 형식으로 `ADMIN_PASSWORD`를 설정하세요(다른 곳에서 쓰지 않는 16자 이상의 비밀번호 권장). 값은 저장소나 프론트엔드에 넣지 않습니다. 미설정 시 방문자 댓글 작성·본인 삭제는 동작하고 관리자 삭제는 거절됩니다. 삭제 창에서 ‘관리자 비밀번호로 삭제’를 선택하면 됩니다.

로컬 실행: `npx wrangler@4.92.0 dev`. 로컬 관리자 테스트는 무시되는 `.dev.vars`에 테스트용 `ADMIN_PASSWORD`를 설정합니다.

검증: Node.js 22에서 `node --test tests/comments.test.mjs`.
