# 깃 브랜치 전략 결정 : Git Lab flow 사용

## 깃 브런치 전략의 유형

### Git Flow

- 전통적이고 복잡한 방법
- 버전 관리를 하는 제품에 유리

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ca0b4ee9-2b5a-4eb7-86fe-002d93c22a2c/Untitled.png)

Git Flow는 Vincent Driessen이 개발한 Git 작업 프로세스 중 하나로, Git을 사용하여 소프트웨어 개발을 관리하는 데 유용합니다. 이 접근 방식은 개발자들이 브랜치를 효과적으로 관리하여 프로젝트를 보다 체계적으로 유지하고 병합 충돌을 최소화할 수 있도록 도와줍니다.

Git Flow는 다음과 같은 브랜치 모델을 사용합니다.

1. **`master`**: 제품으로 출시될 수 있는 브랜치
2. **`develop`**: 다음 출시 버전을 개발하는 브랜치
3. **`feature`**: 기능 개발을 위한 브랜치
4. **`release`**: 이번 출시 버전을 준비하는 브랜치
5. **`hotfix`**: 출시 버전에서 발생한 버그를 수정하는 브랜치

Git Flow 전략은 각각의 브랜치를 사용하여 작업을 구분하고, 각각의 브랜치에서 해당하는 작업을 수행하도록 권장합니다.

### Git Hub Flow

- 간단하고 빠른 개발
- feature에 변경사항을 빠르게 배포함

[Introduction to Git workflows | GitLab](https://docs.gitlab.com/ee/topics/gitlab_flow.html)

GitHub Flow는 GitHub에서 개발한 Git 작업 전략으로, 간단하고 직관적인 구성을 가지고 있습니다. 이전 Git-Flow와 Git-How-Flow와 달리, 오직 하나의 브랜치만 사용합니다.GitHub Flow는 다음과 같은 단계로 이루어집니다.

![Screen Shot 2023-04-07 at 3.18.56 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ca2fcd22-b641-4ad1-8742-e5317259e47b/Screen_Shot_2023-04-07_at_3.18.56_PM.png)

1. **`main`**: 제품으로 출시될 수 있는 안정적인 브랜치입니다.
2. **`feature`**: 새로운 기능을 개발하는 브랜치입니다.

먼저, 새로운 기능을 개발하기 위해 **`feature`** 브랜치를 만듭니다. 이 브랜치에서는 새로운 코드를 작성하고, 변경 사항을 커밋합니다. 개발이 완료되면 **`main`** 브랜치로 **`pull request`**를 작성합니다. **`pull request`**는 코드 리뷰를 위해 다른 개발자들에게 알립니다. 리뷰어들은 변경 사항을 확인하고, 코드에 대한 피드백을 제공합니다. 코드 리뷰 후, **`pull request`**를 **`merge`**하여 변경 사항을 **`main`** 브랜치로 병합합니다.

GitHub Flow는 빠른 배포와 피드백 주기를 강조합니다. 작은 단위의 변경 사항을 빠르게 배포하고, 사용자들의 피드백을 수집하여 더 나은 제품을 만들어 나가는 것을 목표로 합니다. 이를 통해 릴리스 관리를 간소화하고, 빠른 반응성과 유연성을 가진 개발 프로세스를 구성할 수 있습니다 이 접근 방식은 린과 지속적인 배포의 최적 사례에 부합됩니다. 그러나 이 플로우는 여전히 배포, 환경, 릴리스 및 이슈와의 통합과 관련하여 많은 질문을 남겨둡니다.

### Git Lab Flow

- Git Flow와 Git hub Flow의 중간 정도 복잡도
- 빠른 개발 속도와 코드 안정성 중시

Git flow는 복잡성으로 인해 사용자들이 develop 브랜치를 사용해야 한다는 문제점이 있으며, 핫픽스 및 릴리스 브랜치에서의 복잡성도 일부 조직에 대해서만 유용할 뿐 대부분의 조직에서는 불필요합니다. 또한 Git flow는 대부분의 사용 사례에 너무 복잡해서 개발자들이 실수할 가능성도 있습니다.

![Screen Shot 2023-04-07 at 3.33.45 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6c3ad620-8797-43ac-ba7e-336177cd6c15/Screen_Shot_2023-04-07_at_3.33.45_PM.png)

반면, GitLab Flow는 기능 브랜치를 병합할 때마다 프로덕션에 배포할 수 있도록 하지 않고, 프로덕션 브랜치를 따로 유지합니다. 이렇게 하면 App Store 검증과 같이 프로덕션 릴리스에 대한 검증 절차가 필요한 경우에도 유용합니다. 또한 GitLab Flow는 지속적인 배포를 지원하므로 핫픽스 및 릴리스 브랜치를 제거할 수 있습니다.

GitLab Flow에서의 핫픽스 처리법은 기능 브랜치에서 개발한 후 머지 리퀘스트를 사용하여 프로덕션 브랜치로 병합하고, 수동 또는 자동 테스트를 거쳐 프로덕션 브랜치에 병합합니다.

![Screen Shot 2023-04-07 at 3.33.54 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2cb1dd35-028c-4cdb-8abe-1e1aa244e407/Screen_Shot_2023-04-07_at_3.33.54_PM.png)

릴리스 전략에서는 가능한 한 늦게 브랜치를 만들고, main 브랜치를 시작점으로하여 안정적인 브랜치를 생성합니다. 릴리스 브랜치를 발표한 후, 심각한 버그 수정만 브랜치에 추가하고, 버그 수정을 먼저 main 브랜치에 병합한 다음 릴리스 브랜치로 체리픽합니다. 버그 수정을 릴리스 브랜치에 병합하기 전에는 새로운 태그를 설정하여 패치 버전을 높이며, 최신 릴리스 브랜치와 동일한 커밋을 가리키는 안정 브랜치를 유지할 수 있습니다.

# 깃 레포 브론치 설정

## 깃 브런치 유형

- main
- develop
- feature

## feature 브런치 예시

```coq
feature/nest-install
```

### 브런치 보호하기

**코드리뷰자 설정**

![Screen Shot 2023-04-07 at 5.16.01 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/40314110-8332-4bd1-9bc6-14ac0ff7f93b/Screen_Shot_2023-04-07_at_5.16.01_PM.png)

**강제로 머지하기 피하기**

- "Merge without waiting for requirements to be met (bypass branch protections)”
    - 이런 명령어가 생김
- 답변

![Screen Shot 2023-04-07 at 5.15.43 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/85b28d57-f635-4fe8-b769-0767df7fbd64/Screen_Shot_2023-04-07_at_5.15.43_PM.png)

It's still in branch protection rules as mentioned in the accepted answer above, but its worded slightly different now.

# 깃 커밋 메세지 양식 넣기

### 설정하는 방법

.gitmessage.txt에 설정하는 방법

- 가장 간단한 방법
- 루트에 .gitmessage.txt를 만든다
- 업데이트를 위해 git config commit.template .gitmessage.txt를 입력한다

```coq
# <타입>: <제목>
# 본문
# 꼬리말
# 필요한 경우 주석 처리(#)를 지우고 사용. 이슈 트래킹을 위함
# Issues: #이슈번호
# Resolves: #이슈번호
# See also: #이슈번호
# ------------------
# <타입> 리스트
#   feat    : 기능 (새로운 기능)
#   fix     : 버그 (버그 수정)
#   design  : CSS 등 사용자 UI 디자인 변경
#   style   : 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)
#   refactor: 리팩토링
#   comment : 필요한 주석 추가 및 변경
#   docs    : 문서 (문서 추가, 수정, 삭제)
#   test    : 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)
#   chore   : 기타 변경사항 (빌드 스크립트, 패키지 매니저 설정 수정 등)
#   rename  : 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
#   remove  : 파일을 삭제하는 작업만 수행한 경우
#   !HOTFIX : 급하게 치명적인 버그를 고쳐야하는 경우
#   !BREAKING CHANGE : CHANGE 커다란 API 변경의 경우
# ------------------
#     제목과 본문을 한 줄 띄워 분리하기
#     제목 첫 글자를 대문자로
#     제목은 영어 50자 이내 (한글은 25자 이내)
#     제목은 명령문으로 (적용 시, 이 커밋은 <커밋 메시지> 합니다)
#     제목 끝에 마침표(.) 금지
#     본문은 영어 72자 마다 개행 (한글은 36자 마다)
#     본문은 "어떻게" 보다 "무엇을", "왜"를 설명한다.
#     본문에 여러줄의 메시지를 작성할 땐 "-"로 구분
# ------------------
#     꼬리말은 optional이고 이슈 트래커 ID를 작성합니다.
#     꼬리말은 "유형: #이슈 번호" 형식으로 사용합니다.
#     여러 개의 이슈 번호를 적을 때는 쉼표로 구분합니다.
#     이슈 트래커 유형은 다음 중 하나를 사용합니다.
#       - Fixes: 이슈 수정중 (아직 해결되지 않은 경우)
#       - Resolves: 이슈를 해결했을 때 사용
#       - Ref: 참고할 이슈가 있을 때 사용
#       - Related to: 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우)
#     ex) Fixes: #45 Related to: #34, #23
#-------------------
#   Emoji   Description
#    🎨       코드의 형식 / 구조를 개선 할 때
#    📰       새 파일을 만들 때
#    📝       사소한 코드 또는 언어를 변경할 때
#    🐎       성능을 향상시킬 때
#    📚       문서를 쓸 때
#    🐛       버그 reporting할 때, @FIXME 주석 태그 삽입
#    🚑       버그를 고칠 때
#    🐧       리눅스에서 무언가를 고칠 때
#    🍎       Mac OS에서 무언가를 고칠 때
#    🏁       Windows에서 무언가를 고칠 때
#    🔥       코드 또는 파일 제거할 때 , @CHANGED주석 태그와 함께
#    🚜       파일 구조를 변경할 때 . 🎨과 함께 사용
#    🔨       코드를 리팩토링 할 때
#    ☔️      테스트를 추가 할 때
#    🔬       코드 범위를 추가 할 때
#    💚       CI 빌드를 고칠 때
#    🔒       보안을 다룰 때
#    ⬆️      종속성을 업그레이드 할 때
#    ⬇️      종속성을 다운 그레이드 할 때
#    ⏩       이전 버전 / 지점에서 기능을 전달할 때
#    ⏪       최신 버전 / 지점에서 기능을 백 포트 할 때
#    👕       linter / strict / deprecation 경고를 제거 할 때
#    💄       UI / style 개선시
#    ♿️     접근성을 향상시킬 때
#    🚧       WIP (진행중인 작업)에 커밋, @REVIEW주석 태그와 함께 사용
#    💎       New Release
#    🔖       버전 태그
#    🎉       Initial Commit
#    🔈       로깅을 추가 할 때
#    🔇       로깅을 줄일 때
#    ✨       새로운 기능을 소개 할 때
#    ⚡️      도입 할 때 이전 버전과 호환되지 않는 특징, @CHANGED주석 태그 사용
#    💡       새로운 아이디어, @IDEA주석 태그
#    🚀       배포 / 개발 작업 과 관련된 모든 것
#    🐘       PostgreSQL 데이터베이스 별 (마이그레이션, 스크립트, 확장 등)
#    🐬       MySQL 데이터베이스 특정 (마이그레이션, 스크립트, 확장 등)
#    🍃       MongoDB 데이터베이스 특정 (마이그레이션, 스크립트, 확장 등)
```

기타./git/hooks에 **`prepare-commit-msg`** 사용

- 쉘 스크립트로 조금 더 복잡하게 할 수 있음

### .gitmessage 파일 수정 후 적용이 안 될 때

```coq
git config commit.template .gitmessage.txt --> 이거 입력하기
```

### 자동으로 커밋할 때 이슈를 close 하는 방법

풀 리스퀘스트 할 때 close #5