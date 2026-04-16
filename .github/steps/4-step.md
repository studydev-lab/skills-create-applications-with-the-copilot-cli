## Step 4: 풀 리퀘스트 생성, 리뷰 및 병합하기

Duck은 풀 리퀘스트를 생성하고, 두 이슈에 연결하고, Copilot에게 리뷰를 받고, 변경 사항을 병합하여 개발 작업을 마무리할 준비가 되었습니다—모두 Copilot CLI로 커맨드 라인에서 수행합니다.

### 📖 이론: Copilot CLI를 사용한 풀 리퀘스트와 코드 리뷰

#### 풀 리퀘스트(PR) 이해하기

풀 리퀘스트는 협업 개발에서 변경 사항을 제안하는 표준 방법입니다:

- 병합 전에 팀원이 코드를 리뷰할 수 있음
- 변경 사항과 결정의 히스토리를 유지
- 더 나은 프로젝트 추적을 위해 이슈에 연결 가능
- CI/CD를 통한 자동 테스트 및 검증 활성화

#### PR과 이슈 연결하기

풀 리퀘스트를 이슈에 연결하면 프로젝트 관리에 도움됩니다:

- PR이 병합되면 이슈를 자동으로 닫음
- 작업 항목과 코드 변경 간의 추적성 제공
- 개발 라이프사이클 전반의 진행 상황 추적 지원
- 무엇이 구축되고 있는지에 대한 팀 커뮤니케이션 개선

#### AI 지원 코드 리뷰

GitHub Copilot은 리뷰어로서 다음을 수행합니다:

- 코드 품질 개선 제안
- 잠재적 버그나 에지 케이스 식별
- 모범 사례와 디자인 패턴 추천
- 구현에 대한 건설적인 피드백 제공

Copilot CLI를 통해 다음을 수행할 수 있습니다:

- 터미널에서 직접 풀 리퀘스트 생성
- Copilot이나 팀원에게 리뷰 요청
- CLI를 떠나지 않고 변경 사항 병합
- 더 빠른 반복을 위한 전체 워크플로우 자동화

#### 참고 자료

- [GitHub CLI로 풀 리퀘스트 생성하기](https://cli.github.com/manual/gh_pr_create)
- [이슈와 PR 연결하기](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue)
- [코드 리뷰어로서의 GitHub Copilot](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/request-a-code-review/use-code-review)

> [!IMPORTANT]
> Codespace를 재시작한 경우 `copilot --allow-all`을 실행한 다음 터미널에서 `!gh auth login`을 실행하여 GitHub에 다시 인증해야 할 수 있습니다.
> 또는 Copilot CLI 세션 내에서 `!gh auth login`을 사용하세요.

### ⌨️ 활동: 풀 리퀘스트 워크플로우 완성하기

1. Copilot CLI 대화형 세션을 시작하세요 (아직 세션이 없는 경우):

   > ![Static Badge](https://img.shields.io/badge/Terminal-text?logo=gnometerminal&labelColor=0969da&color=ddf4ff)
   >
   > ```bash
   > copilot --allow-all --enable-all-github-mcp-tools
   > ```

2. 변경 사항에 대한 풀 리퀘스트를 생성하고 Copilot을 리뷰어로 추가하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > Create a pull request from the current branch with a title "Add calculator enhancements" 
   > and description that includes the main changes: basic calculator operations and expanded 
   > functionality with modulo, power, and square root. Make sure to add @copilot as a reviewer 
   > and request a review on the PR.
   > List the PR link when it is completely created
   > ```

3. 이전에 생성한 두 이슈에 풀 리퀘스트를 연결하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > Link the pull request I just created to both the "Create a calculator" and 
   > "Add more operations" issues so they close automatically when merged.
   > ```

1. Copilot의 리뷰가 완료된 후 풀 리퀘스트를 병합하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > Merge the pull request and close the attached issues
   > ```

> [!NOTE]
> "Closes #<이슈-번호>"를 사용하여 이슈에 연결된 PR을 병합하면
> GitHub이 자동으로 해당 이슈를 닫습니다. 스쿼시 병합 옵션은 main 브랜치의
> 히스토리를 깔끔하게 유지합니다.

4. 두 이슈가 모두 닫혔는지 확인하세요:

   > ![Static Badge](https://img.shields.io/badge/CLI-Prompt-text?style=flat-square&logo=github-copilot&labelColor=8250df&color=fbefff)
   >
   > ```prompt
   > List the closed issues in the repository to confirm both the "Create a calculator" 
   > and "Add more operations" issues are now closed.
   > ```

5. Mona가 작업을 확인하고 피드백을 제공하며 다음 레슨을 공유할 때까지 잠시 기다리세요.

> [!TIP]
> Copilot CLI 세션에서 `/share gist`를 사용하여 GitHub Skills 실습 세션을
> 문서화 및 향후 참고를 위한 GitHub gist로 저장하세요!

<details>
<summary>문제가 있나요? 🤷</summary><br/>

- PR을 생성하기 전에 모든 변경 사항을 커밋하고 푸시했는지 확인하세요
- `gh auth status` 또는 Copilot CLI에서 `!gh auth status`로 GitHub 인증을 확인하세요
- PR 생성이 실패하면 main/master와 다른 브랜치에 있는지 확인하세요
- 이슈를 수동으로 연결하려면 PR 설명에 "Closes #<이슈-번호>"를 포함하도록 편집하세요
- `!gh pr view` 또는 `!gh pr list`로 PR 세부 정보를 볼 수 있습니다
- 자동으로 닫히지 않는 이슈는 GitHub 웹 인터페이스에서 수동으로 연결하세요
- 병합하기 전에 Copilot의 리뷰가 제출되었는지 확인하세요
- `!gh pr merge --squash`를 사용하여 깔끔한 히스토리로 병합하세요

</details>
