# links_hub_261216

- JIRA: 없음 (취미)
- 목적: 취미로 만든 웹 프로젝트(GitHub Pages, Claude 아티팩트) 링크를 한 페이지에 모은다.
- 현재 상태: 페이지 완성, 로컬 커밋만 함 (2026-12-16). 레포 yongbard/yongbard.github.io 를 만들고 push 하면 https://yongbard.github.io/ 에 뜬다. push 전.

## 데이터

- 링크 21개: GitHub Pages 9개 + Claude 아티팩트 12개. 업무용 아티팩트 2개(ASN 제로데이 보고서, 오디오 딥페이크 모델 비교)와 내린 f1-race 는 뺌.
- Claude 아티팩트는 기본이 비공개라 다른 사람은 못 열 수 있다.

## 모델(출처)

없음

## 폴더 구조

```
links_hub_261216/
├── README.md, HISTORY.md, .gitignore
├── .github/workflows/pages.yml   main push → src/ 를 GitHub Pages 로 배포
├── src/
│   └── index.html                링크 모음 페이지 (링크 목록은 안의 LINKS 배열)
└── conversations/                대화 기록
```

## 실행

- 링크 추가: src/index.html 의 LINKS 배열에 ["묶음", "이름", "주소", "한 줄 설명"] 한 줄 추가 → 커밋 → push.
- 로컬에서 보기: src/index.html 을 브라우저로 연다.

## 경로

- 로컬: C:\Users\USER\Desktop\yongbeom\links_hub_261216
- 서버: 없음
- 배포: https://yongbard.github.io/ (레포 yongbard/yongbard.github.io, 만들기 전)
