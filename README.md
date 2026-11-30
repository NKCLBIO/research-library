# NKCL Digital Research Library v1.0

NKCCM·RKNK™ 연구보고서 17개 항목(한글·영문 PDF 34개, 656페이지)을 열람하는 웹앱입니다.

## 폴더 구성
- `index.html` — 웹앱 본체 (화면·기능)
- `data.js` — 연구자료 목록 데이터 (항목 추가·수정은 이 파일만)
- `pdf/kr/`, `pdf/en/` — 한글·영문 PDF 각 17개
- `assets/` — 로고, 앱 아이콘
- `manifest.webmanifest` — 바탕화면·홈화면 설치용 설정
- `robots.txt` — 검색엔진 수집 차단

## 내 PC에서 미리 보기
PDF 뷰어는 파일을 더블클릭하면 작동하지 않습니다. 아래처럼 간이 서버로 엽니다.
```
cd nkcl-library
python -m http.server 8000
```
브라우저에서 http://localhost:8000 에 접속합니다.

## GitHub Pages 배포 (공개 저장소)
1. GitHub에서 새 저장소(Public)를 만듭니다.
2. 이 폴더의 파일을 모두 업로드합니다. 저장소 최상단에 `index.html`이 있어야 합니다.
3. Settings → Pages → Branch를 `main` / `(root)`로 지정하고 저장합니다.
4. 1~2분 뒤 `https://<계정>.github.io/<저장소>/` 주소가 생성됩니다.

## 보안 유의사항
- 검색엔진 차단(noindex, robots.txt)은 노출만 줄일 뿐입니다. 링크를 아는 사람은 누구나 PDF를 열 수 있습니다.
- 공개 기간이 끝나면 저장소를 Private으로 바꾸거나 삭제합니다. 그러면 무료 요금제에서는 사이트 자체가 내려갑니다.
- 이미 다운로드된 PDF와 Git 기록은 회수할 수 없습니다.
- 지정한 사람만 보게 하려면 Cloudflare Pages와 Cloudflare Access(이메일 인증, 50명까지 무료)를 연결합니다.

## 자료 추가·교체
1. PDF를 `pdf/kr/` 또는 `pdf/en/`에 넣습니다.
2. `data.js`에 항목을 추가하거나 수정합니다. 수정할 값은 `pdfKR`, `pdfEN`, 페이지 수, 시험명입니다.
3. 바뀐 파일만 GitHub에 다시 올립니다.
