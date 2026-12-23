# 장소영 포트폴리오

퍼블리셔에서 프론트엔드 개발자로 넓혀온 작업을 정리한 개인 포트폴리오입니다.

- 사이트: https://portfolio-ddoddi.emily-jang.workers.dev
- 블로그: https://velog.io/@ddoddiworld
- 변경 이력: [CHANGELOG.md](CHANGELOG.md)

## 기술 스택

- 화면: HTML, CSS, Vanilla JS (빌드 과정 없음)
- 배포: `main`에 푸시하면 GitHub Actions가 Cloudflare Workers(정적 에셋)로 배포

## 구조

| 경로 | 내용 |
|---|---|
| `index.html` | 메인 페이지와 케이스 스터디 |
| `css/style.css`, `js/main.js` | 스타일, 메뉴·스크롤·다이얼로그 동작 |
| `images/cases/` | 케이스 스터디 다이어그램 |
| `mypage/` | 2022년 퍼블리셔 과정 작업물 |

로컬 실행: `npx wrangler@4.92.0 dev`
