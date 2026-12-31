# SignalStabilizerPro (1)

`SignalStabilizerPro (1).html` 파일을 GitHub Pages에 바로 배포할 수 있도록 구성된 패키지입니다.

## 포함 파일
- `index.html`: 메인 웹 페이지
- `icon.png`, `manifest.json`: 앱 아이콘과 웹앱 정보
- `.nojekyll`: Jekyll 빌드 비활성화
- `.github/workflows/deploy.yml`: GitHub Actions 자동 배포

## 배포 방법
1. GitHub에서 새 저장소(Repository)를 생성합니다.
2. 이 ZIP의 압축을 풀고 숨김 파일(`.nojekyll`, `.github`)을 포함한 모든 파일을 저장소에 업로드합니다.
3. 저장소의 Settings -> Pages에서 Source를 `GitHub Actions`로 선택합니다.
4. 잠시 후 제공되는 URL로 접속하여 확인합니다.
