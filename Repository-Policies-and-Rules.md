# Introduction
This page is about the policies and rules of this repository. Although the owner of this repository is the only contributor, it has been decided that setting rules and policies is necessary to maintain consistency in decisions.

The policies and Rules are defined as follow:

# Definition of Ready(DoR) & Definition of Done(DoD)
## Task DoR
Before start working on tasks, they should;
- have description with its outcome.
- have a clear outcome.
- have estimated priority.
- have (estimated) due date.
- be start before all prerequisite tasks are done.
- be estimated hours to be done.
- not be (relatively) huge to done.
- not be duplicated with other tasks.

## Task DoD
To declare tasks are done, they should;
- be created automated testing and the automated testing should be run successfully without any failure or error or both.
- have doc-strings for each method and class. (Getter and Setter are not necessary).
- have no code smells.
- follow naming convention.

## Story DoR
The story is defined ready when stories;
- have clear acceptance criteria.
- have estimated priorites.
- have date to start.
- have no or finished prerequisite stories.
- should have at least one task.

## Story DoD
To declare stories are done, they should;
- be done all tasks.
- be reviewed before being merge to parent branches or develop branch.
- pass all related unit test.
- pass all related integration test.
- pass all story acceptance test.

## Sprint DoR
To start a sprint, each sprint should;
- have stories are all ready.
- has start and closing date.

## Sprint DoD
To finish a sprint, each sprint should;
- done all stories.
- pass all automated test.
- pass manual test.
- Update all kinds of documentation in this repository.

---
# Branch Naming Rules
This is about how we creating a branch name when we creating one. This repository adheres to the Git Flow workflow principles.

There are a few branch names are already reserved.

### `main`
- Purpose: Stores production-ready source code for official deployment to the server.
- Read-Only: Direct pushes to the main branch are prohibited.
- Merging: Changes are merged from the `develop` branch or `hotfix/**` branches only after sufficient testing.
- Deployment: Actual deployment to production is managed through tags, not direct pushes.
 
### `develop`
- Purpose: Stores all implemented source codes for testing product before deploy.
- Read-Only: Direct pushes to the main branch are prohibited.
- Merging: Changes are merged from `feature/**` branches or `hotfix/**` branches only after sufficient testing.

### `feature`
- purpose: Develop new features separately from the `develop` codebase, ensuring isolated development and easier integration.
- Naming: Feature branches use the `feature/` prefix, following the format `feature/<branch_name>`.

### `hotfix`
- Purpose: To quickly address and resolve critical issues or bugs in the production code without affecting ongoing development.
- Naming: Hotfix branches use the `hotfix/` prefix, following the format `hotfix/<version number>`.
- Merging: Changes are merged to both `develop` and `main` branches only after sufficient testing.

### `bugfix`
- Purpose: Fixes any bugs that exist in `develop` codebase.
- Naming: Bugfix branches use the `bugfix/` prefix, following the format `bugfix/<branch_name>`.

---
# Commit Rules

The commit rule in this repository will follow **`conventional Commits`**.

The format will looks like

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```


`Commit types` are defined as follows and are used consistently to clarify the purpose of each commit:

|<center>Type</center>| <center> Description </center>
|---------------------|:-------------------------------------------------------------------------------------------------------|
|feat    |Introduces a new feature for the user, not a new feature for build scripts or tooling.                  |
|fix     |Fixes a bug or issue.                                                                                   |
|docs    |Adds or improves documentation only (e.g., README updates).                                             |
|refactor|Code changes that neither fix a bug nor add a feature                                                   |
|perf    |Improves performance without altering functionality.                                                    |
|test    |Adds or corrects tests without affecting production code.                                               |
|chore   |Updates build tasks, package manager configs, or other tasks that don't directly affect production code.|
|ci      |Changes to CI configuration files and scripts.                                                          |
|build   |Changes that affect the build system or external dependencies.                                          |

---
---
# 소개
이 페이지는 이 저장소의 정책과 규칙에 관한 것입니다. 비록 이 저장소의 소유자가 유일한 기여자이지만, 일관된 결정을 유지하기 위해 규칙과 정책을 설정하는 것이 필요하다고 판단되었습니다.

정책과 규칙은 아래와 같이 정의됩니다:

# 준비의 정의(DoR)와 완료의 정의(DoD)
## 작업 DoR

작업을 시작하기 전에 작업은 다음과 같아야 합니다:

- 결과와 함께 설명이 있어야 합니다.
- 명확한 결과가 있어야 합니다.
- 우선순위가 추정되어야 합니다.
- (추정된) 마감일이 있어야 합니다.
- 모든 선행 작업이 완료된 후에 시작되어야 합니다.
- 완료까지 추정 시간이 있어야 합니다.
- 작업이 너무 크면 안됩니다.
- 다른 작업과 중복되지 않아야 합니다.

## 작업 DoD

작업이 완료되었다고 선언하려면, 작업은 다음을 충족해야 합니다:

- 자동화된 테스트가 생성되고, 자동화된 테스트는 실패나 오류 없이 성공적으로 실행되어야 합니다.
- 각 메소드와 클래스에 doc-string이 있어야 합니다. (Getter와 Setter는 필요하지 않습니다).
- 코드 냄새가 없어야 합니다.
- 네이밍 규칙을 따라야 합니다.

## 스토리 DoR

스토리가 준비 완료로 정의되려면, 스토리는 다음과 같아야 합니다:

- 명확한 수용 기준이 있어야 합니다.
- 추정된 우선순위가 있어야 합니다.
- 시작 날짜가 있어야 합니다.
- 선행 스토리가 없거나 완료된 상태여야 합니다.
- 적어도 하나의 작업이 있어야 합니다.

## 스토리 DoD

스토리가 완료되었다고 선언하려면, 스토리는 다음을 충족해야 합니다:

- 모든 작업이 완료되었어야 합니다.
- 부모 브랜치나 develop 브랜치에 병합되기 전에 리뷰를 받아야 합니다.
- 모든 관련 단위 테스트를 통과해야 합니다.
- 모든 관련 통합 테스트를 통과해야 합니다.
- 모든 스토리 수용 테스트를 통과해야 합니다.

## 스프린트 DoR

스프린트를 시작하려면, 각 스프린트는 다음을 충족해야 합니다:

- 모든 스토리가 준비 완료 상태여야 합니다.
- 시작 및 종료 날짜가 있어야 합니다.

## 스프린트 DoD

스프린트를 완료하려면, 각 스프린트는 다음을 충족해야 합니다:

- 모든 스토리가 완료되어야 합니다.
- 모든 자동화된 테스트를 통과해야 합니다.
- 수동 테스트를 통과해야 합니다.
- 이 저장소의 모든 문서가 업데이트되어야 합니다.

# 브랜치 네이밍 규칙

이것은 브랜치를 생성할 때 이름을 어떻게 지정할지에 관한 것입니다. 이 저장소는 Git Flow 워크플로우 원칙을 따릅니다.

이미 몇 가지 브랜치 이름이 예약되어 있습니다.
### `main`
- 목적: 서버에 정식으로 배포되는, 준비가 된 소스 코드를 저장합니다.
- 읽기 전용: main 브랜치에 직접 푸시하는 것은 금지됩니다.
- 병합: 충분한 테스트 후 develop 브랜치나 hotfix/** 브랜치에서 변경 사항을 병합합니다.
- 배포: 실제 배포는 태그를 통해 관리되며, 직접 푸시하는 방식은 사용되지 않습니다.

### `develop`

- 목적: 배포 전 테스트를 위한 모든 구현된 소스 코드를 저장합니다.
- 읽기 전용: main 브랜치에 직접 푸시하는 것은 금지됩니다.
- 병합: feature/** 브랜치나 hotfix/** 브랜치에서 충분한 테스트 후 변경 사항을 병합합니다.

### `feature`

- 목적: develop 코드베이스와 분리하여 새로운 기능을 개발하고, 독립적인 개발과 더 쉬운 통합을 보장합니다.
- 이름 규칙: feature 브랜치는 feature/ 접두사를 사용하며, 형식은 feature/<branch_name>입니다.

### `hotfix`

- 목적: 생산 코드에서 중요한 문제나 버그를 빠르게 해결하여 진행 중인 개발에 영향을 주지 않도록 합니다.
- 이름 규칙: hotfix 브랜치는 hotfix/ 접두사를 사용하며, 형식은 hotfix/<version number>입니다.
- 병합: 충분한 테스트 후 develop 및 main 브랜치에 변경 사항을 병합합니다.

### `bugfix`

- 목적: develop 코드베이스에 존재하는 버그를 수정합니다.
- 이름 규칙: bugfix 브랜치는 bugfix/ 접두사를 사용하며, 형식은 bugfix/<branch_name>입니다.

# 커밋 규칙

이 저장소의 커밋 규칙은 **`conventional Commits`** 을 따릅니다.

포맷은 다음과 같습니다:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

커밋 타입은 다음과 같이 정의되며, 각 커밋의 목적을 명확히 하기 위해 일관되게 사용됩니다:
|<center>타입</center>|설명                                                                    |
|--------------------|-----------------------------------------------------------------------|
|feat	             |사용자를 위한 새로운 기능을 추가합니다. 빌드 스크립트나 도구의 새로운 기능은 제외됩니다.    |
|fix	             |버그나 문제를 수정합니다.                                                    |
|docs	             |문서만 추가하거나 개선합니다 (예: README 업데이트).                              |
|refactor            |버그를 수정하거나 기능을 추가하지 않고 코드 변경을 합니다.                           |
|perf	             |기능을 변경하지 않고 성능을 개선합니다.                                          |
|test	             |생산 코드에 영향을 미치지 않으면서 테스트를 추가하거나 수정합니다.                     |
|chore	             |생산 코드에 직접 영향을 미치지 않는 빌드 작업, 패키지 관리자 설정 등 작업을 업데이트합니다. |
|ci	             |CI 설정 파일과 스크립트의 변경 사항입니다.                                       |
|build	             |빌드 시스템이나 외부 의존성에 영향을 미치는 변경 사항입니다.                          |
