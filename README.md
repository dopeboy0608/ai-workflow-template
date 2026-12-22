<!-- ai-workflow-template -->
# ai-workflow-template

AI 코딩 워크플로우(작업 규칙, 이슈 작업 시작, 개발환경)를 새 프로젝트에 설정하는 템플릿입니다.
A template that sets up an AI coding workflow (working rules, issue start, development environment) in a new project.

## 쓰는 법

1. GitHub에서 **Use this template**으로 새 저장소를 만듭니다.
2. 새 저장소를 체크아웃합니다.
3. 그 폴더에서 Claude Code를 열고 실행합니다.

```
/ai-workflow-setup
```

진행 순서:

- **규칙 문서**: 7개 질문 인터뷰 → 미리보기 승인 → `CLAUDE.md`, `docs/ARCHITECTURE.md`, `docs/TROUBLE_SHOOTING.md`, `issue-start` 스킬 생성
- **개발환경**: 프로젝트 생성기 → 의존성 → 포매터·린터·테스트 → CI → 디렉터리 → 필요한 도구 확인 (단계마다 승인)

파일을 쓰거나 명령을 실행하기 전에 항상 승인을 받고, 기존 파일은 덮어쓰지 않습니다. 중간에 멈춰도 같은 명령으로 이어서 진행합니다.

## 선택할 수 있는 것

| 항목 | 선택지 |
|---|---|
| 문서 언어 | English, 한국어, 기타 |
| 스택 | 프론트엔드(최적화 대상), 백엔드, 풀스택 |
| 이슈 트래커 | GitHub 이슈, 없음, 기타 |

`feature-strategy`, `code-organizer`, `fowler-refactor`는 별도 플러그인 [dopeboy0608-skills](https://github.com/dopeboy0608/skills)에서 제공합니다. 필요하면 설정 중에 설치 방법을 안내합니다.

프로젝트에 생성되는 스킬은 `issue-start` 하나입니다. 이슈를 읽고 **직접 구현**(작은 작업)과 **`feature-strategy` 진행**(큰 작업) 중 하나를 추천합니다.

## How to use (English)

Create a repository with **Use this template**, check it out, open Claude Code in it and run `/ai-workflow-setup`. It interviews you (choose your document language), writes the rule documents after you approve a preview, then sets up the development environment step by step, asking before every write and command.
