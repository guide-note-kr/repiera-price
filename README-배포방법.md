# 두드림 리피어라 가격 SEO 원페이지 — 배포 방법

- 예상 URL: `https://guide-note-kr.github.io/repiera-price/`
- 저장소: `guide-note-kr/repiera-price` (Public, 사용자가 생성 완료)
- 구성: `index.html` · `robots.txt` · `sitemap.xml` (외부 이미지·스크립트 0개, 단일 HTML)

## 0. 홍보 링크 (반영 완료)
CTA 2곳(하단 메인 CTA 버튼 + 모바일 하단 고정 바) 모두 리플알바 리피어라 전용 홍보 링크 `https://replyalba.com/pt/FiHjlDXTai`로 반영되어 있습니다.
(`target="_blank" rel="nofollow sponsored noopener"` 유지 · 이 링크는 `https://replyalba.com/intros/dp_ripiera55/` = 리피어라5(idx=564) 랜딩으로 연결됩니다.)

## 1. 푸시 (이 폴더에서)
```
cd downloads/repiera-price-guide
git push -u origin main
```
(`main` 브랜치로 초기 커밋과 origin 원격이 설정되어 있습니다. `qa/` 폴더는 `.gitignore`로 제외됩니다.)

## 2. GitHub Pages 활성화
저장소 → Settings → Pages → Build and deployment
- Source: `Deploy from a branch`
- Branch: `main` / `/ (root)` → Save

## 3. 확인
- `https://guide-note-kr.github.io/repiera-price/` HTTP 200
- `https://guide-note-kr.github.io/repiera-price/robots.txt`, `.../sitemap.xml` HTTP 200
- Google Search Console에 `sitemap.xml` 제출
  (사이트 `<head>`에 기존 소유권 확인 메타태그 `gSHnHqK6jWGvQcONw7uMDqpjlYT5AGxXFYy00ISs0lw` 포함 → 같은 계정의 URL 접두어 속성으로 바로 등록 가능)

## 규정 체크 (리플알바 idx=564, 리피어라5 — 다른 리피어라 캠페인 4개도 동일 규정)
- CTA 2곳 모두 `target="_blank" rel="nofollow sponsored noopener"` · `https://replyalba.com/pt/FiHjlDXTai`
- `무료`·`무료상담`: 원문에 절대 금지 문구 없음. 금지 목록에는 “무료체험, 무료증정, 맛체험 등의 표현 자제”만 있고, 본사 라이브 랜딩 자체가 `무료상담신청` 버튼을 사용 → 모바일 고정 바 문구 `1:1 비공개 안전한 무료상담` 사용, `무료체험·무료증정·맛체험`은 0건
- 가격 숫자·할인율·`최저가`·`가장저렴`·`제일싸다`·`2-3만원` 표기 0건 (라이브 랜딩의 `올해 최저가 즉시할인` 문구도 미사용)
- 의약품 용어 `치료`·`복용`·`알약` 0건, `효능`·`효과` 0건, `후기` 0건, `에스트로겐`·`여성호르몬` 0건, `인증` 0건, `락티움` 0건, 타사명·타사제품명 0건, `사기`·`부작용` 0건
- 기능성 표현은 “도움을 줄 수 있음” 형식, 식약처는 “함유된 기능성 원료가 식약처에서 인정받은 원료”로 표기
- 제휴 고지 하단 메인 CTA 버튼 아래 1곳만
