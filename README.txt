나의 플래너 - GitHub Pages 앱 설치 파일

[포함 파일]
- index.html       플래너 본체
- manifest.json    앱 설치 정보
- icon-192.png     앱 아이콘(192x192)
- icon-512.png     앱 아이콘(512x512)

[GitHub Pages에 올리는 방법]
1. 이 ZIP 파일의 압축을 풉니다.
2. GitHub에서 새 Repository(저장소)를 만듭니다.
3. 압축을 푼 폴더 안의 파일 4개를 저장소 최상위(root)에 모두 올립니다.
4. 저장소의 Settings → Pages로 이동합니다.
5. Build and deployment에서 Deploy from a branch를 선택합니다.
6. Branch는 main, 폴더는 /(root)로 선택하고 Save를 누릅니다.
7. 배포가 끝나면 표시되는 주소를 엽니다.

[홈 화면에 설치]
- Android/Chrome: 메뉴에서 '앱 설치' 또는 '홈 화면에 추가'
- iPhone/Safari: 공유 버튼 → '홈 화면에 추가'
- PC Chrome/Edge: 주소창의 설치 아이콘 또는 브라우저 메뉴의 '앱 설치'

[데이터 주의]
이 플래너는 브라우저의 localStorage에 데이터를 저장합니다.
브라우저 데이터 삭제, 다른 브라우저 사용, 다른 기기 사용 시 데이터가 자동으로 옮겨지지 않습니다.
플래너 안의 데이터 백업 기능을 이용해 주기적으로 백업 파일을 보관하세요.

참고: GitHub에 실제 업로드하거나 웹사이트를 공개하는 단계는 사용자의 GitHub 계정에서 진행해야 합니다.
