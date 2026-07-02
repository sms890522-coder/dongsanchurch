동산순복음교회 홈페이지 배포 안내

1) index.html, robots.txt, sitemap.xml, assets/logo.png 를 GitHub Pages 저장소 루트에 업로드하세요.
2) index.html 상단의 canonical/og:url/og:image에 있는 https://YOUR-DOMAIN.com/ 을 실제 사이트 주소로 바꾸세요.
   - GitHub Pages 주소 예: https://계정명.github.io/저장소명/
   - 커스텀 도메인 예: https://dongsanchurch.org/
3) 네이버 서치어드바이저에서 HTML 태그 인증 코드를 발급받아
   index.html의 NAVER_SITE_VERIFICATION_CODE 부분에 넣으세요.
4) 공지사항 구글시트 연결:
   - 1행: 제목, 날짜, 내용, 링크, 노출
   - 노출 컬럼은 Y인 항목만 표시됩니다.
   - 파일 > 공유 > 웹에 게시 > CSV 링크를 복사한 뒤 index.html 하단의 NOTICE_CSV_URL에 넣으세요.
5) 네이버 검색 등록:
   - 네이버 서치어드바이저 사이트 등록
   - robots.txt 확인
   - sitemap.xml 제출
   - 수집 요청 진행


[이번 수정 내용]
- 주일 1부/2부/3부 예배, 수요예배, 금요예배 시간을 예배안내에 추가했습니다.
- 유튜브 섹션에 실시간 방송 iframe을 추가했습니다. 실시간 방송이 진행 중이면 바로 재생됩니다.
- 유튜브 최신 영상 4개가 자동으로 표시되도록 RSS 연동 코드를 추가했습니다.
- 지도 검색용 주소는 "경기도 고양시 덕양구 충장로 118-27"로 설정했고, 화면에 보이는 주소는 기존처럼 "지하"까지 표시되도록 유지했습니다.
- 카드 배경 장식 오브젝트가 글자를 가리지 않도록 z-index/pointer-events 보정을 추가했습니다.
