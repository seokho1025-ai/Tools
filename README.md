# tools — 무료 계산기 · 점검기

[목록 페이지 열기](https://seokho1025-ai.github.io/Tools/)

회원가입 없이 바로 쓰는 무료 계산기와 점검기를 한 폴더에 모아 둔 공용 저장소입니다. GitHub Pages로 바로 서비스되며, 빌드 도구나 서버 코드는 없습니다.

## 현재 도구

| 경로 | 도구 | 주소 |
|---|---|---|
| [`salary-2027/`](./salary-2027/) | 2027 최저임금(10,700원)·4대보험 바뀐 금액 점검기 | <https://seokho1025-ai.github.io/Tools/salary-2027/> |
| [`freelancer-2027/`](./freelancer-2027/) | 2027 프리랜서 원천징수 2.2% 계산기 | <https://seokho1025-ai.github.io/Tools/freelancer-2027/> |
| [`unemployment-2027/`](./unemployment-2027/) | 2027 실업급여·퇴직금 계산기 | <https://seokho1025-ai.github.io/Tools/unemployment-2027/> |
| (별도 저장소) | 쿠팡 로켓그로스 2027 계약·프로모션 종료 손익 점검기 | <https://seokho1025-ai.github.io/rocketgrowth-2027-calc/> |

## 폴더 구조

```text
/
├─ index.html            목록(허브) 페이지 — 도구 카드를 모아 둔 곳
├─ salary-2027/
│  └─ index.html         계산기 본체 (HTML·CSS·JS 한 파일)
├─ freelancer-2027/
│  └─ index.html         계산기 본체 (HTML·CSS·JS 한 파일)
├─ unemployment-2027/
│  └─ index.html         계산기 본체 (HTML·CSS·JS 한 파일)
├─ .nojekyll             GitHub Pages에서 Jekyll 처리를 끄는 빈 파일
└─ README.md
```

## 배포 구조

- GitHub Pages 주소: <https://seokho1025-ai.github.io/Tools/> — GitHub Pages가 `gh-pages` 브랜치(`/`)를 배포 소스로 사용합니다.
- `main`이 작업 브랜치이고 `gh-pages`는 배포용 사본입니다. 고친 뒤에는 두 브랜치를 같은 커밋으로 함께 푸시하세요.

```bash
git push origin main
git branch -f gh-pages main && git push origin gh-pages
```

- GitHub 저장소 `Settings → Pages`에서 배포 소스를 `main`(`/`)으로 바꾸면 `main` 하나만 푸시해도 됩니다.
- 저장소 이름이 `Tools`(대문자 T)라서 주소도 `/Tools/`입니다. GitHub Pages 주소는 대소문자를 구분하므로 소문자 `/tools/`는 404입니다.

## 새 계산기 추가하기

1. 새 도구 이름으로 하위 폴더를 만들고 `index.html` 한 파일로 완성합니다. 예: `vacation-pay/index.html` → <https://seokho1025-ai.github.io/Tools/vacation-pay/>
2. 루트 `index.html`의 `<ul class="list">` 안에 카드를 하나 더 넣습니다. 같은 사이트 안의 도구는 `href="./vacation-pay/"` 처럼 상대 경로로, 다른 저장소에 있는 도구는 전체 주소로 연결합니다.
3. `git add` → 커밋 → `git push origin main`. 푸시 후 1~2분 안에 반영됩니다.

저장소를 새로 만들 필요 없이 하위 폴더만 추가하면 됩니다. GitHub Pages 주소에는 저장소 이름의 대소문자가 그대로 들어가므로(현재 `Tools`) 이름을 바꾸면 위 주소도 함께 고칩니다.

## 도구를 만들 때 지키는 원칙

- **단일 파일**: HTML·CSS·자바스크립트를 `index.html` 하나에 담습니다. 빌드 과정이 없습니다.
- **외부 요청 0**: 폰트·이미지·분석·광고 스크립트를 불러오지 않습니다. 아이콘은 인라인 SVG를 씁니다.
- **입력값은 기기 안에만**: 계산은 브라우저에서 끝나고 입력값은 `localStorage`에만 저장합니다.
- **무료 · 로그인 없음**: 개인정보나 계정을 요구하지 않습니다.
- **반응형 · 다크 모드**: 320px 휴대폰부터 1280px 데스크톱까지 가로 넘침이 없어야 하고, `prefers-color-scheme`에 따라 색을 바꿉니다.
- **정직한 표시**: 법령·요율처럼 확정되지 않은 값은 기준일과 함께 확정/예정을 구분해 표시합니다.

## 수익화 링크

각 도구 하단의 제휴·의뢰 카드는 `index.html` 안의 `MONETIZATION` 상수(`coupangPartnersUrl`, `kmongUrl`)로 관리합니다. 빈 문자열이면 카드가 숨겨지고, 주소를 넣으면 해당 카드만 나타납니다.
