# SMART BOARDING · 김해공항 국제선 보안검색 안내

## 폴더 구조
```
index.html                 → 접속하면 02_INT_SECURITY/ko/ 로 자동 이동
assets/style.css           → 전체 디자인 (색상, 글꼴, 카드 모양)
02_INT_SECURITY/ko/        → 한국어 (메인 + 세부 6페이지)
02_INT_SECURITY/en/        → 영어
```
세부 페이지: recheck(다시 위탁) · bottle(공병) · storage(보관소) · disposal(폐기) · battery(보조배터리) · reentry(재진입)

## 게시 전 채워야 할 곳 (노란 형광펜 표시)
- [ ] recheck: 항공사 체크인 카운터 위치, 국제선 수속 마감 시간
- [ ] bottle: 공병 판매처 위치, 판매 품목·가격
- [ ] storage: 짐캐리 보관소(국제선 3층, 1544-8215) 운영시간·요금
- [ ] battery: 최신 규정 재확인 (2026.4.20 시행 기준으로 작성)
- [ ] reentry: 출국심사 후 재진입 절차
- [ ] 다 채운 뒤 `<mark class="todo">…</mark>` 태그 삭제

## GitHub Pages로 올리기 (무료)
1. github.com 가입 (가능하면 부서 공용 계정)
2. New repository → 이름 예: `smart-boarding-gimhae` → **Public** → Create
3. "uploading an existing file" 클릭 → 이 폴더 안의 파일·폴더를 모두 끌어다 놓기 → Commit
4. Settings → Pages → Branch: `main` / `/(root)` → Save
5. 1~2분 뒤 `https://계정명.github.io/smart-boarding-gimhae/` 접속 확인
6. qr.naver.com 에서 위 주소로 QR 생성 → 포스터에 삽입

## 수정하는 법
- 문구 수정: 해당 html 파일을 GitHub에서 열고 연필(✏️) 아이콘 → 고치고 Commit → 1~2분 뒤 반영
- QR은 다시 만들 필요 없음
