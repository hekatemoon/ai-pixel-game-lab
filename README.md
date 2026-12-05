
# AI Pixel Game Lab

> Exploring AI agents, creative automation, and pixel art game development.

[English](#about-the-project) | [한국어](#한국어-소개)

## About the Project

AI Pixel Game Lab is a beginner-friendly project exploring AI-assisted game development and creative automation.

It is inspired by my personal experience using AI tools for video editing and developing pixel art roguelike and choice-driven story games.

The goal is to build practical browser-based tools and learning resources for independent creators with limited programming experience.

## Project Status

Early development — v0.2 prototype.

Two browser-based tools have been implemented.

Direct AI model integration remains a future goal.

## Live Demo

- [Project Website](https://hekatemoon.github.io/ai-pixel-game-lab/)
- [Story Prompt Builder v0.1](https://hekatemoon.github.io/ai-pixel-game-lab/story-prompt-builder.html)

The v0.2 editor is included in this development branch and will be available on GitHub Pages after merging and successful deployment.

## Available Tools

### Story Prompt Builder v0.1

A browser-based tool for generating structured AI prompts for game narratives.

- Worldbuilding
- Character settings
- Scene descriptions
- Narrative tone
- Structured prompt generation

[Source file](story-prompt-builder.html)

### Story Branch Editor v0.2

A tool for organizing branching narratives and player choices.

- Create and edit story scenes
- Add and remove player choices
- Define choice outcomes
- Connect choices to destination scenes
- Validate missing connections
- Detect unreachable scenes
- Export JSON-based prompts for AI review

[Source file](story-branch-editor.html)

## Getting Started

1. Download either HTML file from this repository.
2. Open the file in a web browser.
3. Enter your game or story settings.
4. Generate a prompt or organize story branches.
5. Copy the generated prompt into ChatGPT or another AI assistant.

No installation, paid API, or API key is required.

## Testing

The maintainer has manually tested:

- Example story loading
- Valid scene connections
- Detection of deleted destination scenes
- AI prompt generation and copying
- Manual prompt submission to ChatGPT

Further device compatibility testing is planned.

## Development Roadmap

| Feature | Status |
| --- | --- |
| Project documentation | Available |
| Story Prompt Builder v0.1 | Released |
| Story Branch Editor v0.2 | Implemented and manually tested |
| Roguelike Content Generator | Planned |
| JSON file export and import | Planned |
| Local autosave | Planned |
| Integrated development dashboard | Planned |
| Direct AI agent integration | Future research |

## Repository Structure

    ai-pixel-game-lab/
    ├── README.md
    ├── story-prompt-builder.html
    └── story-branch-editor.html

## Technology Stack

- HTML
- CSS
- JavaScript
- GitHub
- GitHub Pages

## Target Audience

- Beginner game developers
- Independent game creators
- Pixel art enthusiasts
- AI agent learners
- Creators interested in automation

## AI-Assisted Development

The project uses ChatGPT for development assistance, code generation, documentation, and learning.

The maintainer manages the repository, performs manual tests, and makes project decisions.

Future experiments may explore Claude for code review, debugging, narrative analysis, and AI agent development.

## Current Limitations

- No direct AI API integration
- No automatic story generation inside the tools
- No automatic saving of story data
- No JSON file import or download yet
- Further mobile compatibility testing is needed

## Development Principles

- Prioritize useful and reproducible experiments.
- Be transparent about AI assistance.
- Distinguish implemented features from planned features.
- Respect copyright and software licenses.
- Document limitations and actual testing results.
- Never fabricate project metrics or contributions.

---

# 한국어 소개

## 프로젝트 소개

AI Pixel Game Lab은 AI 에이전트와 자동화를 활용하여 도트아트 게임 제작 과정을 개선하는 개인 개발 프로젝트입니다.

AI 영상 편집 경험과 로그라이크 게임 및 선택형 스토리 게임 제작 경험을 바탕으로 시작했습니다.

코딩 초보자와 독립 게임 개발자가 활용할 수 있는 실용적인 도구를 만드는 것이 목표입니다.

## 현재 구현된 기능

### v0.1 스토리 프롬프트 생성기

- 세계관 및 등장인물 설정
- 장면과 분위기 설정
- AI 스토리 제작용 프롬프트 생성

### v0.2 스토리 분기 편집기

- 스토리 장면 추가 및 수정
- 플레이어 선택지 관리
- 선택 결과 및 다음 장면 연결
- 잘못된 연결 검사
- 도달할 수 없는 장면 확인
- JSON 기반 AI 검토용 프롬프트 생성

## 사용 방법

1. HTML 파일을 다운로드합니다.
2. 브라우저에서 파일을 실행합니다.
3. 게임 설정이나 스토리 장면을 입력합니다.
4. 프롬프트를 생성하거나 스토리 연결을 검사합니다.
5. 생성된 프롬프트를 AI 도구에 직접 입력합니다.

별도의 프로그램 설치나 유료 API가 필요하지 않습니다.

## 향후 개발 계획

- 로그라이크 콘텐츠 생성기
- JSON 파일 저장 및 불러오기
- 자동 저장 기능
- 통합 게임 개발 대시보드
- 실제 AI 에이전트 연동

## AI 활용 및 개발 기록

ChatGPT의 도움을 받아 코드와 문서를 작성하고, 직접 GitHub 저장소 관리 및 실행 테스트를 진행하고 있습니다.

향후 Claude를 활용한 코드 검토, 오류 분석, AI 에이전트 개발도 탐구할 계획입니다.

---

## Maintainer

- GitHub: [hekatemoon](https://github.com/hekatemoon)
- Interests: AI Agents, Creative Automation, Pixel Art Games

## License

A license has not yet been selected.

## Project Vision

Make AI-assisted game development more accessible through practical tools, transparent experiments, and shared knowledge.
