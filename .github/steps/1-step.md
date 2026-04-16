## Step 1: Copilot CLI 설치 및 이슈 템플릿 사용하기

Duck은 터미널에서 작업하는 것을 선호하며 터미널에서 AI를 사용하고 싶어합니다.
Duck은 새로운 Node.js CLI 계산기 앱을 개발할 준비를 하고 있으며, 터미널에서 애플리케이션을 빌드하기 위해 독립 실행형 Copilot CLI를 설치할 계획입니다.

### 📖 이론: GitHub Copilot CLI - 독립 실행형 터미널 애플리케이션

#### GitHub Copilot CLI란?

GitHub Copilot CLI는 GitHub Copilot의 기능을 커맨드 라인으로 직접 가져오는 **독립 실행형 터미널 애플리케이션**입니다. npm을 통해 설치되며 개발자를 위한 풍부한 대화형 경험을 제공합니다.

<img width="60%" height="60%" alt="CopilotCLI" src="https://raw.githubusercontent.com/skills-kr/create-applications-with-the-copilot-cli/main/.github/images/copilot-cli.png" />

#### 알아야 할 주요 기능 및 옵션:

- OpenAI와 Google의 최신 AI 모델로 구동되는 지능형 명령어 제안
- 터미널에서 직접 코드 스니펫과 스크립트 생성
- Git 작업 및 GitHub 상호작용 지원
- 시각적 컨텍스트를 위한 붙여넣기 및 드래그 앤 드롭을 통한 이미지 입력 지원
- `--enable-all-github-mcp-tools` 플래그는 모든 GitHub MCP(Model Context Protocol) 도구를 활성화하여, Copilot CLI가 이슈 생성, 저장소 관리 등의 GitHub 기능에 접근할 수 있게 합니다.
- Copilot CLI 설정에 따라 (예: `--allow-all` 옵션을 사용하지 않는 경우) 세션 중에 특정 기능을 활성화하라는 프롬프트가 표시될 수 있습니다. 이러한 프롬프트에도 **yes**로 응답하세요.
- `/session`: 현재 채팅 세션의 세부 정보를 보여줍니다.
- `/context`: 현재 토큰 사용량의 시각적 개요를 제공합니다.
- `/usage`: 세션 통계를 볼 수 있습니다. 포함 사항:
  - 현재 세션에서 사용된 프리미엄 요청 수
  - 세션 지속 시간
  - 편집된 총 코드 라인 수
  - 모델별 토큰 사용량 분석
- `/share [file|gist] [path]` - 세션을 마크다운 파일이나 GitHub gist로 공유
- 특화된 프롬프트와 워크플로우를 인코딩하는 **커스텀 에이전트** 생성
- `/delegate` 명령어를 사용하여 **Copilot 코딩 에이전트**에 작업 위임

#### 전역 단축키

```text
 @             파일을 멘션하고 컨텍스트에 내용을 포함
 Esc           현재 작업 취소
 !             로컬 셸에서 명령 실행 (Copilot 우회)
 ctrl+c        작업 취소 / 입력 지우기 / 종료
 ctrl+d        종료
 ctrl+l        화면 지우기
 shift+tab     플랜 모드와 일반 대화형 모드 간 전환
```

#### 설치 요구 사항

Copilot CLI를 설치하려면 다음이 필요합니다:

- Node.js 22 이상
- npm 10 이상
- 활성 GitHub Copilot 구독 (Pro, Pro+, Business 또는 Enterprise)

#### 이슈 템플릿

이슈 템플릿은 팀원이 이슈를 생성할 때 일관성을 유지하는 데 도움됩니다. 이 저장소에는 계산기 앱 이슈를 생성하는 데 사용할 `feature_request.md` 템플릿이 이미 있습니다. 템플릿은 다음을 보장합니다:

- 필요한 모든 정보가 사전에 수집됨
- 이슈가 표준 형식을 따름
- 팀이 이슈를 더 효율적으로 분류하고 응답할 수 있음

#### 참고 자료

- [GitHub Copilot CLI 설치하기](https://docs.github.com/en/copilot/how-tos/set-up/install-copilot-cli)
- [GitHub Copilot CLI 사용하기](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-copilot-cli)
- [GitHub Copilot CLI 101](https://github.blog/ai-and-ml/github-copilot-cli-101-how-to-use-github-copilot-from-the-command-line/)

> [!IMPORTANT]
> Codespace를 재시작한 경우 `copilot --allow-all`을 실행한 다음 터미널에서 `!gh auth login`을 실행하여 GitHub에 다시 인증해야 할 수 있습니다.
> 또는 Copilot CLI 세션 내에서 `!gh auth login`을 사용하세요.

### :keyboard: 활동 1: 개발 환경 알아보기

1. 아래 버튼을 마우스 오른쪽 버튼으로 클릭하여 새 탭에서 **Create Codespace** 페이지를 여세요.

   [![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/{{full_repo_name}}?quickstart=1)
   - 모든 GitHub 계정에 포함된 Codespaces 무료 티어로 충분합니다(남은 시간이 있는 경우).
   - 기본 Codespace 설정으로 충분합니다.

> [!IMPORTANT]
> 이 Codespace VS Code 환경은 터미널에서 Copilot CLI를 사용하는 데 집중할 수 있도록 간소화되었습니다. 전체 VS Code 기능 세트가 아닌 주로 터미널 명령어로 작업하게 됩니다.

1. **Repository** 필드가 원본이 아닌 여러분의 실습 복사본인지 확인한 후 녹색 **Create Codespace** 버튼을 클릭하세요.
   - ✅ 여러분의 복사본: `/{{full_repo_name}}`
   - ❌ 원본: `/arilivigni/create-applications-with-the-copilot-CLI`

1. Visual Studio Code가 로드될 때까지 잠시 기다리세요.

1. CLI에 관한 실습이므로 전체 터미널 창에 집중하겠습니다.

### ⌨️ 활동 2: 독립 실행형 Copilot CLI 설치하기

1. Codespace를 여세요 (아직 열지 않은 경우)

1. 터미널 창에서 다음 명령을 실행하여 독립 실행형 GitHub Copilot CLI를 설치하세요:

   > ![Static Badge](https://img.shields.io/badge/Terminal-text?logo=gnometerminal&labelColor=0969da&color=ddf4ff)

   > ```bash
   > npm install -g @github/copilot
   > ```

1. 다음 명령을 실행하여 설치를 확인하세요:

   > ![Static Badge](https://img.shields.io/badge/Terminal-text?logo=gnometerminal&labelColor=0969da&color=ddf4ff)

   > ```bash
   > copilot --version
   > ```

> [!TIP]
> 설치 후 터미널 어디서든 `copilot` 명령어를 사용하여 대화형 세션을 시작할 수 있습니다!

### ⌨️ 활동 3: Copilot CLI를 사용하여 이슈 생성하기

1. Copilot CLI 대화형 세션을 시작하세요:

   > ![Static Badge](https://img.shields.io/badge/Terminal-text?logo=gnometerminal&labelColor=0969da&color=ddf4ff)
   >
   > ```bash
   > copilot --enable-all-github-mcp-tools
   > ```

> [!NOTE]
> Copilot CLI를 시작할 때 이 폴더를 신뢰할 수 있는 폴더 목록에 추가하고 키 바인딩을 설정하라는 프롬프트가 표시될 수 있습니다. 두 프롬프트 모두 **yes**로 응답하여 계속하세요.

<img width="60%" height="60%" alt="CopilotCLIAddDir" src="https://raw.githubusercontent.com/skills-kr/create-applications-with-the-copilot-cli/main/.github/images/copilot-cli-add-directory.png" />
<br />
<img width="60%" height="60%" alt="CopilotCLITerminalBindings" src="https://raw.githubusercontent.com/skills-kr/create-applications-with-the-copilot-cli/main/.github/images/copilot-cli-terminal-bindings.png" />


2. Copilot CLI에서 GitHub 인증하기 (아직 인증되지 않은 경우):

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > /login
   > ```

> [!NOTE]
> `!gh auth login`을 실행하면 링크와 인증 코드가 제공됩니다. 링크를 클릭하여 브라우저에서 GitHub을 열고 코드를 입력하여 인증 프로세스를 완료하세요.

3. Copilot CLI에서 유용한 슬래시 명령어를 살펴보세요:
   - 현재 세션 정보 보기:

     > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
     >
     > ```prompt
     > /session
     > ```

   - 현재 컨텍스트 정보 보기:

     > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
     >
     > ```prompt
     > /context
     > ```

   - 현재 사용량 정보 보기:

     > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
     >
     > ```prompt
     > /usage
     > ```

> [!NOTE]
>
> - `/session`: 현재 채팅 세션의 세부 정보를 보여줍니다.
> - `/context`: 현재 토큰 사용량의 시각적 개요를 제공합니다.
> - `/usage`: 세션 통계를 볼 수 있습니다. 포함 사항:
>   - 현재 세션에서 사용된 프리미엄 요청 수
>   - 세션 지속 시간
>   - 편집된 총 코드 라인 수
>   - 모델별 토큰 사용량 분석

4. Copilot CLI에 계산기 앱 기능 요청 이슈를 생성해달라고 요청하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > Create a GitHub issue for a Node.js CLI calculator app using the following template
   > .github/ISSUE_TEMPLATE/feature_request.md template and make sure the issue is in a
   > markdown format that contains "calculator" in the title and follows the format of
   > the issue template.
   > I want to request a feature for basic arithmetic operations including
   > - addition
   > - subtraction
   > - multiplication
   > - division
   > The calculator should be implemented in calculator.js
   > Create the issue directly in the current owner in this session
   > and repository on github.com using the `gh` CLI commands.
   > List the issue link when complete
   > ```

5. Mona가 이미 여러분의 작업을 확인하고 있을 것입니다. 잠시 기다리며 댓글을 확인하세요. 진행 정보와 다음 레슨을 받을 수 있습니다.

> [!NOTE]
> Copilot CLI가 이슈 생성 확인 및 `gh issue`와 `git config` 사용을 요청할 수 있습니다.
> 이슈 생성에 **yes**로 응답하고
> **"Yes, and approve `gh issue` or `git config` for the rest of the running session"**을 선택하세요.

<img width="60%" height="60%" alt="CopilotCLIPerms" src="https://raw.githubusercontent.com/skills-kr/create-applications-with-the-copilot-cli/main/.github/images/copilot-cli-permissions.png" />

<details>
<summary>문제가 있나요? 🤷</summary><br/>

- Node.js 22 이상이 설치되어 있는지 확인하세요: `node --version`
- npm install이 실패하면 다음을 시도하세요: `sudo npm install -g @github/copilot`
- 계정에 GitHub Copilot 접근이 활성화되어 있는지 확인하세요
- 인증에 실패하면 `copilot`을 실행하고 `!gh auth login`을 실행하세요
- 필요한 경우 GitHub UI를 통해 이슈를 생성할 수도 있습니다

</details>
