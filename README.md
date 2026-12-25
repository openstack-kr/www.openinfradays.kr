# www.openinfradays.kr

`www.openinfradays.kr` 으로 들어온 요청을 <https://2025.openinfradays.kr> 으로 넘기는 리다이렉트 전용 저장소입니다. GitHub Pages로 서비스합니다.

- `index.html` 과 `404.html` 이 같은 내용이고, 스크립트로 경로를 유지한 채 넘깁니다(`/about` → `https://2025.openinfradays.kr/about`).
- GitHub Pages는 서버 쪽 301 응답을 낼 수 없어서 이 방식을 씁니다.
- 넘길 주소를 바꾸려면 두 파일을 함께 고칩니다.
