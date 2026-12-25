# 양 만들기

Claude나 별도 서버 없이 동작하는 정적 사이트입니다.

## 로컬 실행

```sh
python3 -m http.server 4173
```

브라우저에서 `http://localhost:4173`으로 접속하세요.

## 배포

이 폴더 전체를 정적 호스팅 서비스에 업로드하세요.

- Netlify: 이 폴더를 드래그 앤 드롭
- GitHub Pages: 이 폴더의 파일을 저장소 루트에 업로드
- Vercel: 이 폴더를 정적 프로젝트로 배포
