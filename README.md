# Copilot CLI로 애플리케이션 만들기

_독립 실행형 터미널 애플리케이션인 GitHub Copilot CLI를 사용하여 이슈 관리 및 Node.js 계산기 애플리케이션을 구축하는 방법을 배워보세요._

> **참고**: 이 Skills 실습은 [GitHub Skills: Create applications with the Copilot CLI](https://github.com/skills/create-applications-with-the-copilot-cli)의 한국어 번역본입니다.

## 환영합니다

- **대상**: 독립 실행형 GitHub Copilot CLI를 사용하여 개발 워크플로우를 간소화하는 방법을 배우고 싶은 개발자
- **학습 내용**: GitHub Copilot CLI를 독립 실행형 터미널 도구로 설치하고 사용하여 이슈 생성, 코드 생성 및 커맨드 라인에서의 대화형 협업 방법
- **구축할 것**: Copilot CLI를 사용하여 프로젝트 설정, 이슈 관리 및 협업 개발을 수행하는 Node.js 계산기 앱
- **사전 요구 사항**:
  - 기본 명령줄(CLI) 작업에 대한 이해
  - GitHub 저장소에 대한 기본 지식
  - Node.js 22 이상 (Copilot CLI 설치용)
  - GitHub Copilot 구독 (Pro, Pro+, Business 또는 Enterprise)

- **소요 시간**: 이 실습은 완료하는 데 60분 미만이 소요됩니다.

이 실습에서는 다음을 수행합니다:

1. 독립 실행형 Copilot CLI를 설치하고 이슈 템플릿을 사용하는 방법 학습
1. Copilot CLI를 사용하여 기존 템플릿에서 Node.js 계산기 앱 이슈 생성
1. 커맨드 라인에서 Copilot과 함께 반복적 개발 실습

### Copilot CLI의 새로운 기능

GitHub Copilot CLI는 흥미로운 기능을 갖춘 독립 실행형 터미널 애플리케이션입니다:
- **최신 AI 모델**: OpenAI와 Google의 최신 모델 접근
- **커스텀 에이전트**: `.github/agents/`를 사용하여 워크플로우에 특화된 에이전트 페르소나 생성
- **`/delegate` 명령어**: Copilot 코딩 에이전트에 작업을 위임하여 자율적으로 수행
- **`/share` 명령어**: 채팅 세션을 Markdown 파일이나 GitHub gist로 저장
- **향상된 이미지 지원**: 붙여넣기 및 드래그 앤 드롭으로 이미지 추가
- **MCP 서버 지원**: Model Context Protocol 도구와 통합
- **향상된 안정성**: 장기 실행 명령 처리 개선 및 헤드리스 `-p` 모드로 자동화 강화


### 이 실습을 시작하는 방법

실습을 여러분의 계정으로 복사한 다음, 귀여운 옥토캣 모나(Mona)에게 **약 20초**를 주고 첫 번째 레슨을 준비시킨 후, **페이지를 새로고침**하세요.

[![](https://img.shields.io/badge/Copy%20Exercise-%E2%86%92-1f883d?style=for-the-badge&logo=github&labelColor=197935)](https://github.com/new?template_owner=skills-kr&template_name=create-applications-with-the-copilot-cli&owner=%40me&name=skills-create-applications-with-the-copilot-cli&description=Exercise:+Create+Applications+with+the+Copilot+CLI&visibility=public)

<details>
<summary>문제가 있나요? 🤷</summary><br/>

실습을 복사할 때 다음 설정을 권장합니다:

- 소유자는 저장소를 호스팅할 개인 계정이나 조직을 선택하세요.

- 공개 저장소 생성을 권장합니다. 비공개 저장소는 Actions 시간을 사용합니다.

20초 내에 실습이 준비되지 않으면 [Actions](../../actions) 탭을 확인하세요.

- 작업이 실행 중인지 확인하세요. 때로는 시간이 조금 더 걸릴 수 있습니다.

- 페이지에 실패한 작업이 표시되면 이슈를 제출해 주세요. 버그를 발견했습니다! 🐛

</details>

---

&copy; 2026 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)
