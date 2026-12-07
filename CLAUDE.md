# CLAUDE.md

## 커밋 요청 시 절차

1. `docs/PRD.md` 업데이트 (아래 범위 기준)
2. 아래 구조지도가 최신이 아니면 업데이트
3. 한글로 commit
4. 완료 응답: `PRD 업데이트 및 커밋 완료`
5. 오류 발생 시 해결 여부도 함께 보고

## PRD 업데이트 범위

- 이번 커밋으로 충족된 마일스톤 완료 기준 체크박스 → `[x]`
- 명세(요구사항) 변경 시 문서 버전 올리고 변경 이력에 한 줄 추가
- 해당 사항 없으면 PRD 수정하지 않음

## 커밋 메시지

- 형식: gitmoji + Conventional Commits
- 변경 성격에 맞는 gitmoji 사용
- 제목은 한글 (예: `✨ 새로운 기능`)
- PowerShell here-string(`@'...'@`) 사용 금지. 변수에 담아 사용:

```powershell
$msg = "✨ 제목`n`n- 항목1`n- 항목2"; git commit -m $msg
```

## 금지 사항

- `git push` 금지
- 사용자의 명시적 지시 전 코드 작성 금지 (PRD 상태 참고)
- 비밀값 저장소 반입 금지: 서비스 계정 키, OAuth 시크릿, 웹훅 URL, 세션 키, Turnstile 시크릿, `.env`
- `.gitignore`를 가장 먼저 생성

## 구조지도

```
nullchong.github.io/          GitHub Pages 정적 사이트
├── .gitignore                비밀값·OS·에디터 파일 제외
├── CLAUDE.md                 작업 규칙
├── index.html                메인 링크 모음 페이지 (치지직, GitHub 등)
├── 늘춍프사.png               프로필 이미지
├── google1537ecbd47b37319.html  Google Search Console 소유 확인 파일
└── art/                      팬아트 페이지
    ├── index.html            팬아트 갤러리 + 업로드 바로가기
    ├── icon.png              업로드 버튼 아이콘
    ├── privacy.html          개인정보처리방침
    └── terms.html            서비스 약관
```
