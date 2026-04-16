## Step 2: Copilot CLI로 계산기 이슈 작업하기

이슈가 생성되었으므로, Duck은 독립 실행형 Copilot CLI와 대화형으로 작업하여 계산기 애플리케이션을 구축하기 시작합니다.

### 📖 이론: Copilot CLI를 사용한 협업 개발

#### Copilot CLI를 사용한 대화형 개발

독립 실행형 Copilot CLI(`copilot` 명령어)는 개발을 위한 풍부한 대화형 경험을 제공합니다:

- 터미널에서 `copilot`을 실행하여 세션 시작
- 코드에 대해 자연스러운 대화를 나누고 지능적인 제안을 받기
- 요구 사항에 따른 보일러플레이트 코드 생성
- 최신 AI 모델을 사용하여 최첨단 응답 받기
- `/share [file|gist] [path]` - 세션을 마크다운 파일이나 GitHub gist로 공유

#### 커스텀 에이전트

Copilot CLI는 저장소에서 정의할 수 있는 커스텀 에이전트를 지원합니다:

- `.github/agents/` 디렉토리에 에이전트 프로필 생성
- 특화된 프롬프트, 도구 선택 및 워크플로우 인코딩
- `/agent <name>` 명령어로 에이전트 호출
- 문서화, 인프라, 보안 또는 도메인별 작업에 적합

#### 작업 위임

더 큰 작업이 있을 때 Copilot 코딩 에이전트에 위임할 수 있습니다:

- `/delegate TASK-DESCRIPTION`으로 작업 할당
- Copilot이 새 브랜치와 드래프트 풀 리퀘스트 생성
- 코딩 에이전트가 백그라운드에서 자율적으로 작업
- 완료되면 변경 사항 검토

> [!NOTE]
> 참고 자료:
>
> - [GitHub Copilot CLI 사용하기](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-copilot-cli)
> - [Copilot CLI의 커스텀 에이전트](https://github.blog/changelog/2025-10-28-github-copilot-cli-use-custom-agents-and-delegate-to-copilot-coding-agent/)
> - [커스텀 에이전트에 대하여](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-custom-agents)

> [!IMPORTANT]
> Codespace를 재시작한 경우 `copilot --allow-all --enable-all-github-mcp-tools`를 실행한 다음 Copilot CLI에서 `!gh auth login`을 실행하여 GitHub에 다시 인증해야 할 수 있습니다.

### ⌨️ 활동: 계산기 앱을 위한 새 브랜치 생성하기

1. 새 Copilot CLI 대화형 세션을 시작하세요 (이전 세션은 `/exit`로 종료):

   > ![Static Badge](https://img.shields.io/badge/Terminal-text?logo=gnometerminal&labelColor=0969da&color=ddf4ff)
   >
   > ```bash
   > copilot --allow-all --enable-all-github-mcp-tools
   > ```

> [!NOTE]
> Copilot CLI의 `--allow-all` 옵션은 모든 권한을 한 번에 활성화합니다:
> `--allow-all-tools`, `--allow-all-paths`, `--allow-all-urls`와 동일합니다.
> 이를 통해 CLI가 확인 프롬프트 없이 모든 파일 경로에 접근하고, 모든 도구를 사용하며, 모든 URL에 접근할 수 있습니다.
> 주의해서 사용하세요. CLI에 전체 접근 및 자동화 기능을 부여합니다.

2. `create-calc-app`이라는 새 브랜치를 생성하고 푸시하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > Create and push a new branch called 'create-calc-app'
   > ```

<details>
<summary>문제가 있나요? 🤷</summary><br/>

Copilot CLI에서 `!` 명령어를 사용하여 채팅 세션에서 직접 셸 명령을 실행할 수 있습니다. 예를 들어, 채팅을 떠나지 않고 브랜치를 생성하고 푸시하려면:

 ```prompt
 !git checkout -b create-calc-app && git push -u origin create-calc-app
 ```

 이후 현재 브랜치를 확인하세요:

 ```prompt
 !git branch --show-current
 ```
</details>

### ⌨️ 활동: 이미지 기반으로 Copilot CLI를 사용하여 계산기 코드 생성하기

1. Copilot CLI에 이미지와 이전에 생성한 GitHub 이슈를 기반으로 계산기 함수를 만들어달라고 요청하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > @images/js-calculator.png help me create a Node.js CLI calculator app 
   > based only on the four basic math operations in this image and outlined
   > in the latest issue in this owner/repository.
   > Create the code and put it in the 'src' directory.
   > Make sure the calculator is commented with the operations it supports.
   > ```

   1. 선택적으로 헤드리스 모드와 프롬프트를 사용할 수 있습니다:

      > ![Static Badge](https://img.shields.io/badge/Terminal-text?logo=gnometerminal&labelColor=0969da&color=ddf4ff)
      >
      > ```bash
      > copilot -p "@images/js-calculator.png help me create a Node.js CLI calculator app 
      > based only on the four basic math operations in this image and outlined
      > in the latest issue in this owner/repository.
      > Create the code and put it in the 'src' directory.
      > Make sure the calculator is commented with the operations it supports."
      > ```

> [!NOTE]
> 이 예제는 웹 JavaScript 계산기 이미지를 사용하지만, Copilot CLI에서 파일(이미지 포함)을 사용하여 요청에 컨텍스트를 제공하는 방법을 보여줍니다.

2. Copilot CLI에 계산기 함수를 실행하고 테스트해달라고 요청하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > Run and test the calculator functions with some example operations 
   > shown in the image @images/calc-basic-operations.png.
   > ```

3. Copilot CLI에 계산기 함수에 대한 포괄적인 테스트를 만들어달라고 요청하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > Create comprehensive unit tests for all the calculator functions:
   > - Expand tests based on the following example:
   >   - @images/calc-basic-operations.png
   > - Add these tests to a src/tests/calculator.test.js file
   > - Use a popular Node.js testing framework if one isn't installed
   > - addition, subtraction, multiplication, and division
   > - test edge cases like division by zero
   > - Make sure all tests run and pass
   > ```

> [!NOTE]
> ctrl+o를 눌러 Copilot CLI가 실행한 테스트 통과 결과를 확인하세요!
  
4. 코드에 만족하면 Copilot CLI를 통해 변경 사항을 커밋하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > Add all calculator and test files to git.
   > Commit with message "Implement basic calculator operations and tests: 
   > addition, subtraction, multiplication, division"
   > Push the changes
   > ```

5. Mona가 작업을 확인하고 피드백을 제공하며 다음 레슨을 공유할 때까지 잠시 기다리세요.

> [!TIP]
> Copilot CLI에 이미지를 붙여넣거나 드래그 앤 드롭하여 질문에 시각적 컨텍스트를 제공할 수 있습니다!

> [!NOTE]
> 변경 사항을 푸시하면 워크플로우가 트리거되어 작업을 검증하고 다음 단계를 준비합니다!

<details>
<summary>문제가 있나요? 🤷</summary><br/>

- 명령을 실행할 때 저장소 디렉토리에 있는지 확인하세요
- `copilot` 명령어는 Node.js 22 이상이 설치되어 있어야 합니다
- 인증에 실패하면 `copilot`을 실행하고 로그인 프롬프트를 따르세요
- Copilot의 제안에 따라 calculator.js 파일을 수동으로 편집할 수도 있습니다
- `module.exports`를 사용하여 함수를 내보내는 것을 잊지 마세요

</details>
