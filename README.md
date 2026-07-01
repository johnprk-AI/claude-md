# claude-md

Claude Code가 매 세션 자동으로 읽는 내 지침 파일(`CLAUDE.md`) 모음. "이 사람 밑에서 일하려면 이렇게 해라"를 적어둔 규칙집이다.

Claude Code는 현재 작업 폴더에서 상위로 올라가며 `CLAUDE.md` 를 읽고, `~/.claude/CLAUDE.md` 는 모든 세션에 실린다. 그래서 규칙을 로드 범위별로 나눠 둔다.

| 파일 | 로드 범위 | 무엇 |
|---|---|---|
| [`global/CLAUDE.md`](global/CLAUDE.md) | 모든 세션 (`~/.claude/`) | 회고 · 블로그 글쓰기 규칙 |
| [`woowacourse/CLAUDE.md`](woowacourse/CLAUDE.md) | 우테코 미션 레포 (`woowa_course/` 하위) | Java / IntelliJ 작업 규칙 |

원래 한 파일이었다가, 우테코에서만 쓰는 규칙이 모든 세션에 실리는 게 부담이라 2026-06-10에 범위별로 쪼갰다.

<br>

## 글쓰기 규칙 · [`global/CLAUDE.md`](global/CLAUDE.md)

**하는 일** — 모든 세션(`~/.claude/CLAUDE.md`)에 실려 항상 적용되는 회고 · 블로그 글쓰기 규칙. 어느 폴더에서 작업하든 걸린다.

- 작업 한 묶음이 끝나면 컨텍스트 정리(`/compact` · `/clear`)를 한 줄 안내한다
- 블로그 글에 em dash(`—`) 금지 (한국어에서 번역체로 읽힌다)
- 회고 · 블로그는 문학적 비유 대신 평범한 어휘로 쓴다
- 회고는 처음 읽는 사람도 생생하게, 코드 변경은 before/after 로 보여준다
- 회고 · 블로그 문장은 완결형으로 끝낸다 (`~다` / `~었다` / `~이다`)

<br>

## Java 작업 규칙 · [`woowacourse/CLAUDE.md`](woowacourse/CLAUDE.md)

**하는 일** — `woowa_course/` 하위 세션에서만 실리는 Java · IntelliJ 작업 규칙. 우테코 미션 레포에 자동으로 걸린다.

- 커밋 메시지는 `prefix: 한국어 한 문장` + 본문 불릿(명사 종결), 자동 푸터 금지
- 코드 수정 후엔 요약 말고 실제 diff(before/after)를 보여준다
- 코드 요청에 커밋 · 푸시를 자동 실행하지 않는다 (명시 승인만)
- IntelliJ 포맷 · import 안내를 붙이지 말고 처음부터 맞게 작성한다
- Java import 레이아웃을 IntelliJ Optimize Imports 결과와 일치시킨다
- 테스트 메서드명은 동사 종결 문장형으로 쓴다 (`~반환한다` / `~던진다`)
