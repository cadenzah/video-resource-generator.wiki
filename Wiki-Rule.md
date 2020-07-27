이 문서에서는 Github Wiki를 사용하여 작업 과정에서 발생한 여러 문서들을 기록할 때 적용되는 규칙들과 사용 매뉴얼을 설명합니다.

## Github Wiki의 구조
Github Wiki는 하나의 Git Repository이며, Wiki 내용을 수정하는 것은 Git 저장소의 `master` 브랜치에 새로운 커밋을 추가하는 작업과 동치입니다.

## Git Project와 통합 - Git Submodule
Github Wiki를 별도의 디렉토리 상에서 별도로 관리할 수도 있겠지만, 이 프로젝트에서는 Github Wiki를 주 프로젝트에 함께 포함시켜서 함께 관리합니다. 그 동기는 다음과 같습니다.

1. 이번 과제는 단일한 오픈소스 프로젝트를 구성하는 것이다. 따라서 동일 프로젝트에 대한 자료를 별도의 저장소에서 따로 관리하는 양상은 적절해보이지 않는다. 물론, Github Wiki가 외부 Git 저장소이어야 한다는 전제는 변하지 않으므로, Git Submodule을 사용해야 한다는 한계가 존재한다.
2. Wiki 문서의 변경 작업 또한 Documentation 작업으로, Issue 발행 대상이다. Github Wiki의 변경은 주 프로젝트에서 직접 추적할 수 없었는데, Wiki 저장소의 내용을 주 프로젝트에 포함시킨다면 해당 내용의 변경을 시스템적으로 추적할 수 있고, Issue 또한 발급할 수 있다.
3. 이 작업을 통하여 Git Submodule 기능을 익힐 수 있다.

## Github Wiki 관리 규칙

### 1. Github Wiki를 웹 상에서 직접 수정하지 않는다
Github Wiki의 내용을 직접 수정하면 로컬의 주 프로젝트와 서브모듈에는 그 수정 사항이 반영되지 않으므로 Conflict의 가능성이 발생합니다.

### 2. Wiki 문서 수정시 사전에 항상 Submodule Update를 수행
앞서 언급한 Conflict의 위험을 방지하기 위하여 Wiki 수정 및 커밋 전에는 항상 Wiki에 업데이트된 내용이 있는지 확인합니다.

물론 이는 Conflict를 원천 방지할 수는 없으므로 1번 규칙을 최대한 준수하는 것이 중요합니다.

## Wiki의 Local Project 관리
주 프로젝트를 Clone하고 `wiki/` 디렉토리를 확인해보면 아무 파일도 존재하지 않을 것입니다. Github Wiki는 Submodule 형태로 포함되어있으므로, Wiki의 파일들을 가져와야 합니다.

```bash
$ git submodule init
$ git submodule update
```

이제 `wiki/` 디렉토리에 문서들이 추가된 것을 확인할 수 있습니다.

## Wiki 업데이트 절차
기존의 문서를 편집하거나 삭제 또는 새로운 문서를 추가하는 경우, 다음의 단계를 통하여 저장소에 변경사항을 반영합니다.

1. `wiki/` 디렉토리 안으로 들어간 뒤, 변경 사항을 먼저 커밋 및 푸시합니다.
    ```bash
    # 주 프로젝트 최상위 디렉토리에서 시작
    $ cd wiki
    $ git add .
    $ git commit
    $ git push origin master
    ```

    Wiki의 변경 사항은 Github Wiki에 반영되었습니다.

2. 위키의 변경 사항을 주 프로젝트 상에도 기록합니다.
    ```bash
    $ cd ..
    $ git add .
    $ git commit
    $ git push origin master
    ```

    이를 통하여 Commit이 발생하였으므로 연동되는 Issue 또한 발행할 수 있습니다.

## Reference
- [Git 도구 - 서브모듈](https://git-scm.com/book/ko/v2/Git-%EB%8F%84%EA%B5%AC-%EC%84%9C%EB%B8%8C%EB%AA%A8%EB%93%88)
- [Git: 서브모듈 이해하기 (git submodule)](https://ohgyun.com/711)
