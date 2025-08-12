# Pinball Race — 5 Balls (Vite + React, Stable)

- 상대 경로(`base: './'`) 사용 → **Vercel/Netlify/GitHub Pages** 어디서든 동작
- React StrictMode 제거 → 개발 중 중복 초기화 방지
- Matter.js/Framer Motion 포함

## 로컬 실행
```bash
npm install
npm run dev
```
http://localhost:5173 접속

## Vercel 배포 (가장 간단)
1. 이 폴더를 새 GitHub 저장소에 푸시
2. Vercel → New Project → 해당 저장소 선택
   - Build Command: `npm run build`
   - Output Directory: `dist`
3. Deploy 클릭 → 발급 URL에서 실행

> `vercel.json` 포함: static-build 사용을 명시합니다.

## GitHub Pages 배포
### 자동(권장: gh-pages 패키지)
```bash
npm install
npm run build
npm run deploy   # gh-pages 브랜치에 dist를 자동 푸시
```
- 저장소 Settings → Pages → **Branch: gh-pages / (root)**

### 수동(subtree)
```bash
npm install
npm run build
git add dist -f
git commit -m "deploy: gh-pages"
git subtree push --prefix dist origin gh-pages
```
