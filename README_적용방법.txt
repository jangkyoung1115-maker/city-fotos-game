빛나고 밝은 프로젝트 인트로 수정본

포함 파일
- index.html : 중복 인트로 제어 코드를 정리한 수정본
- bright_and_shining_intro_final_text_timing_refined.gif : 실제 움직이는 원본 GIF (36프레임, 3초)
- bright_and_shining_intro_final_text_timing_refined_fallback.jpg : GIF의 마지막 프레임을 추출한 모바일 대체 화면

적용 방법
1. GitHub 저장소의 기존 index.html을 먼저 백업합니다.
2. ZIP 안의 세 파일을 저장소의 index.html과 같은 최상위 폴더에 업로드합니다.
3. index.html은 교체하고 GIF와 JPG는 새 파일로 추가합니다.
4. GitHub Pages 배포가 끝난 뒤 모바일에서 새로고침하여 확인합니다.

중요
- index.html만 올리면 GIF/JPG를 찾지 못하므로 세 파일을 반드시 같은 폴더에 올려야 합니다.
- 이 수정은 인트로 재생 부분만 다루며, 게임 지도/로그인/게임 규칙 코드는 원본 ZIP의 index.html을 바탕으로 보존했습니다.
- 브라우저에서 21.6MB GIF 다운로드가 20초 내에 완료되지 않거나 오류가 발생하면 마지막 프레임 JPG와 시작 버튼을 표시합니다.


[2026-12-03 수정]
- GIF 재생 시간을 총 3초로 단축했습니다.
- 36개 프레임의 상대적인 움직임을 유지하면서 프레임 표시 시간을 재배분했습니다.
- 마지막 프레임은 0.1초 표시한 뒤 제목/문구/시작 버튼 화면으로 전환됩니다.
- index.html의 인트로 전환 타이머도 3,000ms로 통일했습니다.
