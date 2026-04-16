## Step 3: 계산기 기능 확장하기

Duck은 새 이슈를 생성하고 Copilot CLI와 함께 작업하여 계산기에 추가 연산을 구현함으로써 기능을 확장하고자 합니다.

### 📖 이론: Copilot CLI를 사용한 반복적 개발

#### Copilot CLI로 개발 모멘텀 유지하기

독립 실행형 Copilot CLI는 다음을 통해 개발 모멘텀을 유지하는 데 도움됩니다:

- 최신 AI 모델을 사용하여 새 기능의 코드를 빠르게 생성
- 모범 사례와 패턴 제안
- 새로운 기능의 디버그 및 테스트 지원
- 터미널에서 머물며 컨텍스트 전환 감소
- 장기 실행 셸 명령을 보다 효율적으로 처리
- 헤드리스 `-p` 모드로 개선된 자동화 지원

#### 더 큰 작업 위임하기

더 복잡한 작업의 경우 아래와 같이 `/delegate` 명령어를 사용하여 Copilot 코딩 에이전트에 작업을 할당할 수 있습니다:

> ```bash
> copilot
> ```
>
> ```text
> /delegate Add modulo, exponentiation, and square root functions to calculator.js with proper error handling
> ```

Copilot 코딩 에이전트는 다음을 수행합니다:

1. 자동으로 새 브랜치 생성
2. 드래프트 풀 리퀘스트 열기
3. 자율적으로 작업 수행
4. 출력을 터미널로 스트리밍
5. 완료되면 검토 요청

> [!NOTE]
> `/delegate` 명령어를 사용하여 Copilot 코딩 에이전트(CCA)를 활용하면 GitHub Copilot 구독의 프리미엄 요청을 소비합니다. Copilot CLI는 프리미엄 요청을 사용하지 않는 일반 모델로도 사용할 수 있습니다.

#### 테스트 및 개선 워크플로우

기능을 추가할 때 Copilot CLI가 도와줄 수 있는 사항:

- 새 연산에 대한 테스트 케이스 생성
- 고려해야 할 에지 케이스 제안
- 문서 생성
- 더 나은 유지보수성을 위한 코드 리팩토링
- `/share`를 사용하여 개발 세션 저장 및 공유

> [!IMPORTANT]
> Codespace를 재시작한 경우 `copilot --allow-all --enable-all-github-mcp-tools`를 실행한 다음 Copilot CLI 세션 내에서 `!gh auth login`을 실행하여 GitHub에 다시 인증해야 할 수 있습니다.

> [!NOTE]
> Copilot CLI의 `--allow-all` 옵션은 모든 권한을 한 번에 활성화합니다:
> `--allow-all-tools`, `--allow-all-paths`, `--allow-all-urls`와 동일합니다.
> 이를 통해 CLI가 확인 프롬프트 없이 모든 파일 경로에 접근하고, 모든 도구를 사용하며, 모든 URL에 접근할 수 있습니다.
> 주의해서 사용하세요. CLI에 전체 접근 및 자동화 기능을 부여합니다.

### ⌨️ 활동: 계산기에 더 많은 연산 추가하기

1. Copilot CLI 대화형 세션을 시작하세요 (아직 세션이 없는 경우):

   > ![Static Badge](https://img.shields.io/badge/Terminal-text?logo=gnometerminal&labelColor=0969da&color=ddf4ff)
   >
   > ```bash
   > copilot --allow-all --enable-all-github-mcp-tools
   > ```

1. Copilot CLI에 계산기 확장을 위한 새 이슈를 생성해달라고 요청하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > Create a GitHub issue for a Node.js CLI calculator app using the feature_request.md template 
   > as the markdown format.
   > I want to request a feature to add more operations including 
   > - modulo
   > - exponentiation (power)
   > - square root
   > Create the issue directly for the current owner and repository in this session on github.com using the `gh` CLI commands.
   > List the issue link when complete
   > ```

1. Copilot CLI와 함께 새 연산을 구현하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > Add these functions to my existing calculator.js based on latest issue created:
   > 1. modulo(a, b) - returns the remainder of a divided by b
   > 2. power(base, exponent) - returns base raised to the exponent
   > 3. squareRoot(n) - returns the square root of n with error handling for negative numbers
   > ```

   1. 선택적으로 헤드리스 모드를 사용할 수 있습니다:

      > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
      >
      > ```prompt
      > copilot -p "Add these functions to my existing calculator.js based on latest issue created:
      > 1. modulo(a, b) - returns the remainder of a divided by b
      > 2. power(base, exponent) - returns base raised to the exponent
      > 3. squareRoot(n) - returns the square root of n with error handling for negative numbers"
      > ```

1. 새 함수를 테스트하고 테스트를 추가하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > Add tests for the new calculator operations: 
   > - Expand tests based on the following example:
   >   - @images/calc-extended-operations.png
   > - Add new tests for the new operations to the existing src/tests/calculator.test.js file
   > - Use a popular Node.js testing framework if one isn't installed
   > - Make sure to include edge case tests like square root of negative numbers
   > - Make sure all tests run and pass
   > ```

1. 변경 사항을 커밋하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > Add all calculator and test files to git.
   > Commit with message "Implemented additional calculator operations and tests: 
   > modulo, power, square root" 
   > Push the changes
   > ```

1. Mona가 작업을 확인하고 피드백을 제공하며 다음 레슨을 공유할 때까지 잠시 기다리세요.

> [!TIP]
> Copilot CLI 세션에서 `/share gist`를 사용하여 GitHub Skills 실습 세션을 GitHub gist로 저장하여 나중에 참고하세요!

<details>
<summary>문제가 있나요? 🤷</summary><br/>

- 이슈 제목에 "Calculator" 또는 "Operations"가 포함되어 있는지 확인하세요
- calculator.js 파일은 require/import할 수 있는 함수를 내보내야 합니다
- Node.js REPL을 사용하여 수동으로 연산을 테스트할 수 있습니다: `node` 입력 후 코드 작성
- 음수의 제곱근의 경우 `NaN`을 반환하거나 에러를 throw하는 것을 고려하세요
- 코드 변경 사항을 커밋하고 푸시하는 것을 잊지 마세요
- `copilot --help`를 사용하여 사용 가능한 모든 명령 옵션을 확인하세요

</details>
