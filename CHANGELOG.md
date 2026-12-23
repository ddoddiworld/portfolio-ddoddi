# Changelog

버전은 [Semantic Versioning](https://semver.org/lang/ko/)을 따릅니다. 각 버전의 소스는 같은 이름의 git 태그에서 볼 수 있습니다.

```bash
git checkout v1.0.0        # 해당 버전 소스 보기
git checkout -b restore/v1 v1.0.0   # 그 버전으로 되돌릴 브랜치 만들기
```

## [Unreleased]
### Changed
- 중복 내용 정리: Journey를 연도별 4개로, 그 외 작업을 4개로 축소, 케이스 스터디 문구 축약
- 사용 중인 이미지를 WebP로 변환
- 사이트 문구를 해요체로 변경, 히어로 문구 교체(모바일 잘림 해결), 프론트엔드 경력 시작 시점 정정
### Removed
- 키워드 마키, 숫자 카운터, 중복된 기술 스택 목록과 velog 카드
- 방명록 화면·API·저장소 (코드는 `v2.0.0` 태그에 보존)
- 사용하지 않는 이미지·폰트·스크립트 약 50MB

## [2.0.0] - 2026-12-23
### Fixed
- 스크롤한 뒤 모바일 메뉴를 열면 헤더 높이로 잘리던 문제, 햄버거 버튼 위치
- 한글이 단어 중간에서 줄바꿈되던 문제, Journey 라벨이 늘어나던 문제
- 공유 미리보기 이미지를 절대 URL로 변경, 이메일 링크 추가
### Changed
- Journey에 2024·2025년 작업 추가
- 케이스 스터디에 구조 다이어그램 추가, 내부 코드·일정 표현 일반화, 셀러 포털 화면 수 정정
- 방명록을 Archive 아래로 이동, README를 프로젝트 소개로 개편
- 소개·타임라인 문구 축약, 반복 회고 및 커밋 수 제거, 기타 작업 접기
### Added
- 로그인 없는 방명록, 작성자 비밀번호 삭제 및 관리자 삭제 API
- Cloudflare Durable Objects 저장소 및 댓글 동작 검증

## [2.0.0-rc.1] - 2026-10-20
### Changed
- 성장 스토리 중심으로 사이트 구조 전면 재구성: Hero · About · Journey(2022→2026 타임라인) · Selected work(케이스 스터디 3건) · More work · Process · Contact · Archive
- 에이전시 톤 리디자인: 풀스크린 키비주얼 영상, 영문 대형 디스플레이 타이포(Archivo) + Pretendard, 흑백 밴드 교차 + 블루 포인트, 키워드 마키, 커스텀 커서, 스크롤 등장·카운터·진행선
- 모바일 · 태블릿 · PC 반응형, 풀스크린 모바일 메뉴, `prefers-reduced-motion` 대응
### Removed
- jQuery · AOS · bxslider 의존성 제거, 바닐라 JS로 교체
- 프로필의 생년월일 · MBTI · 전화번호 노출 제거
### Kept
- 2022 퍼블리셔 과정 수료작 6개는 Archive 섹션과 `mypage/` 폴더에 그대로 보존

## [1.0.0] - 2026-10-19
- 2022년 웹 퍼블리셔 과정 수료 시점의 포트폴리오 (HTML · CSS · jQuery · AOS)
- Profile · Portfolio(클론/창작 사이트 5개 + Comma App) · Skills · Contact
- Cloudflare Workers 정적 에셋 배포 설정 추가 (2026-10-19)
