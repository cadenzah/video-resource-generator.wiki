# Branch, Commit, Merge Rule
이 문서에서는 저장소에서 Branch를 유지하는 규칙, 각 Branch에서 Commit시 메시지 작성 규칙, 각 상위 단계 Branch로 Merge할 때의 규칙 등을 설명합니다.

## Branch Management Strategy
이 저장소에서는 아래와 같은 형식의 Branch 구조를 사용합니다. [Git Flow](https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html)를 기반으로 일부 간소화하였습니다. 또한, 각 브랜치는 [Github에서 인식하는 명령어](https://docs.github.com/en/enterprise/2.16/user/github/managing-your-work-on-github/closing-issues-using-keywords)를 포함한 커밋 메시지로 구성하여 Github Issue와 통합합니다.

> 고정된 출시 및 관리 일정에 기반한 서비스를 개발하는 것이 아니므로 `release` 브랜치는 사용하지 않기로 결정하였습니다. 다만, `release` 브랜치는 작업 내용들을 `master` 브랜치에 병합하기 앞서 안정성을 확보하기 위하여 사용되는 만큼, `dev` 브랜치 상의 내용물은 단위 테스트, 통합 테스트 등을 철저하게 수행하여 `release` 브랜치의 역할을 충분히 대체할 수 있도록 운영합니다.

### `feature`
새로운 기능 개발, 버그 수정, 문서 작업 등 개발 관련 모든 작업이 시작되는 브랜치 종류입니다. 해당 개발 사항에 대하여 필요시 **단위 테스트**가 이루어져야 하며, 이를 모두 통과한 브랜치만 `dev`로 병합하는 것이 원칙입니다.

`feature/` 브랜치는 다음과 같은 명명 규칙을 가집니다.

```
feature/{Issue No.}-{Issue Name}
```

즉, `feature` 단계의 브랜치를 새로 생성하려면 반드시 관련 Issue가 Github 저장소 상에 생성되어야 합니다. 관련 내용은 [Issue Rule]() 페이지에서 확인할 수 있습니다.

### `dev`
`feature/*` 브랜치에서 개발된 기능 구현들을 병합하고, 통합 테스트가 이루어지는 코드입니다. **통합 테스트**를 모두 통과한 브랜치만 `master`로 병합하는 것이 원칙입니다.

### `hotfix`
`master` 브랜치 상에서 미처 식별하지 못한 버그가 발생하였을 때 긴급하게 수정하기 위한 브랜치입니다.

### `master`
외부로 공개될 수 있는 수준의 개발과 테스트가 이루어진 브랜치입니다.

## Commit Rule

### `feature`
해당 Issue Branch에서 작업한 내용을 간략하게 요약하여 메시지로 작성합니다.

Issue에 하위 작업이 존재한다면, 해당 하위 작업들을 모두 완료 및 `dev` 브랜치에 병합한 뒤 현재 Branch를 완료하는 것이 원칙입니다. 이 경우, 커밋 메시지에는 하위 작업에 대응하는 이슈들의 목록을 함께 작성합니다.

```bash
# Commit Message
Superset Issue of #2, #3, #4
```

Merge Commit은 `dev`에 대하여서만 진행하며, `--no-ff` 옵션을 함께 사용하여 커밋 메시지를 반드시 기록합니다.

```bash
$ git checkout dev
$ git merge feature/1-github-init --no-ff
```

이때, 현재 브랜치에 대응하는 Github Repo 상의 Issue를 함께 명시하여 Issue Close합니다. Merge Commit시 기본 생성되는 메시지 내용 뒤에 Issue Close 명령어를 추가합니다.

```bash
# Commit Message
Merge branch 'feature/1-github-init' into dev, Closes #1
```

### `dev`
Merge Commit은 `master`에 대하여서만 진행하며, `--no-ff` 옵션을 함께 사용하여 커밋 메시지를 반드시 기록합니다.

```bash
$ git checkout master
$ git merge dev --no-ff
```
