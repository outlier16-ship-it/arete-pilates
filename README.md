# 아레테필라테스 수지동천점 공식 홈페이지

정적 사이트입니다(index.html + assets). GitHub Pages로 배포합니다.

## 배포 순서

1. GitHub에서 **빈 공개 저장소** `arete-pilates` 를 만든다 (README 없이).
2. 이 폴더에서 원격을 연결한다.
   ```
   git remote add origin https://github.com/outlier16-ship-it/arete-pilates.git
   git branch -M main
   git push -u origin main
   ```
3. 저장소 **Settings → Pages → Source: Deploy from a branch → Branch: main / (root)** 로 저장.
4. 배포 주소: https://outlier16-ship-it.github.io/arete-pilates/

## 배포 후 체크

- [ ] 주소가 열리고 이미지·폰트가 정상 표시되는지
- [ ] 네이버 서치어드바이저 소유확인 → `index.html` 의 `<meta name="naver-site-verification">` 값 채우기
- [ ] 구글 서치콘솔 소유확인 → `<meta name="google-site-verification">` 값 채우기
- [ ] `sitemap.xml` 을 두 콘솔에 제출
- [ ] 네이버 플레이스·구글 비즈니스 프로필의 "홈페이지" 칸에 배포 주소 입력
- [ ] 카카오톡으로 링크 공유해 미리보기(og:image 1200×630) 확인

## 기준 URL을 바꿀 때(도메인 연결 등)

`index.html` 의 `canonical` · `og:url` · `og:image` · JSON-LD 의 `url`/`@id`,
`sitemap.xml` 의 `loc` 를 **함께** 바꿔야 합니다. 한 곳만 바뀌면 검색·AI가 다른 주소로 인식합니다.

## 파일

- `index.html` — 전체 페이지(스타일 인라인, 외부 JS 없음)
- `assets/` — WebP 이미지(히어로는 900/1200/1600 3종), `og-cover.jpg`(1200×630), `favicon.svg`, `apple-touch-icon.png`
- `robots.txt`, `sitemap.xml`, `.nojekyll`
