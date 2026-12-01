# 서지호 포트폴리오

개인 포트폴리오 사이트. Astro + Tailwind CSS + TypeScript, Cloudflare Pages 배포.

## 스택

- **Astro 5** — 정적 사이트 생성
- **Tailwind CSS 4** — 유틸리티 스타일
- **TypeScript** — strict 모드
- **Cloudflare Pages** — 무료 호스팅 + CDN

## 로컬 실행

```bash
npm install
npm run dev
```

그리고 http://localhost:4321 접속.

## 빌드

```bash
npm run build
```

결과물은 `dist/` 폴더에 생성됨.

## 배포

GitHub main 브랜치에 push 하면 Cloudflare Pages가 자동 빌드·배포.

## 페이지 구조

```
/                      홈 (Hero · 프로젝트 · 경력 · 스킬 · 연락)
/projects/xrun         XRUN 상세 Case Study
/projects/afterlife    Afterlife 상세 Case Study
/projects/soohyun      노블레스 수현 프로젝트
```
