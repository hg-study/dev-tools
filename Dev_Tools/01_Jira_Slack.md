# Jira_Slack

- [Jira와 Slack 연동](#jira와-slack-연동)
- [GitHub Actions 워크플로 만들기](#github-actions-워크플로-만들기)
- [Slack에 Jira Cloud 설치](#slack에-jira-cloud-설치)
- [Jira 프로젝트 연결](#jira-프로젝트-연결)
- [Slack에서 이슈 생성](#slack에서-이슈-생성)
- [이슈와 브랜치 자동 생성](#이슈와-브랜치-자동-생성)

<br>

---

### Jira와 Slack 연동

> Slack에서 Jira 이슈를 만들면 GitHub 이슈와 브랜치까지 자동으로 생기게 연동한다.

<br>

| 도구 | 역할 |
| --- | --- |
| Jira | 이슈 관리, 프로젝트는 `내 소프트웨어 팀(KAN)` |
| Slack | 팀 메신저, `/jira` 명령으로 이슈 생성과 알림 |
| GitHub Actions | Jira 신호를 받아 GitHub 이슈와 브랜치 생성 |

<br>

---

### GitHub Actions 워크플로 만들기

> 연동할 저장소 `jira_sync`에 자동화 워크플로를 만든다.

<br>

`Actions` 탭에서 `Simple workflow`의 `Configure`를 누른다.

![GitHub Actions 워크플로 만들기](../.github/images/Jira_Slack/ActionsChooseWorkflow.png)

<br>

파일 이름을 `jira-automation.yml`로 하고 내용을 붙여 넣은 뒤 `Commit changes...`로 저장한다.

![GitHub Actions 워크플로 만들기](../.github/images/Jira_Slack/WorkflowEditor.png)

<br>

워크플로는 아래 순서로 동작한다.

<br>

| 단계 | 하는 일 |
| --- | --- |
| 트리거 | `repository_dispatch`의 `jira-issue-created` 이벤트를 받으면 실행 |
| GitHub 이슈 생성 | `[타입] 제목`으로 만들고 타입 라벨(`epic`, `task`, `story`, `enhancement`, `bug`) 추가 |
| Jira 링크 추가 | Jira REST API(`/rest/api/3/issue/이슈키/remotelink`)로 GitHub 이슈 링크 추가 |
| 브랜치 생성 | `develop`에서 `타입/이슈키-제목` 브랜치를 만들고 `createLinkedBranch`로 이슈와 연결 |

<br>

브랜치 제목은 공백을 `-`로 바꾸고 특수문자를 뺀 뒤 50자까지 쓴다.

<br>

<span style="color:brown">저장소 Secrets에 `JIRA_BASE_URL`, `JIRA_EMAIL`, `JIRA_API_TOKEN`을 등록하고 `${{ secrets.이름 }}`으로 참조한다. 값이 없으면 Jira 링크 추가 단계만 건너뛴다.</span>

<br>

- 예제 코드: [Jira 자동화 워크플로](./jira-automation.yml)

<br>

---

### Slack에 Jira Cloud 설치

> Slack 워크스페이스를 만들고 Jira Cloud 앱을 설치한다.

<br>

`더보기`의 `앱`에서 `Jira Cloud`의 `설치`를 누른다.

![Slack에 Jira Cloud 설치](../.github/images/Jira_Slack/SlackAppList.png)

<br>

권한 화면에서 워크스페이스를 확인하고 `허용`을 눌러 Atlassian 계정과 연결한다.

![Slack에 Jira Cloud 설치](../.github/images/Jira_Slack/SlackJiraPermission.png)

<br>

설치가 끝나면 Jira 앱이 환영 메시지와 바로 쓸 수 있는 버튼을 보여 준다.

![Slack에 Jira Cloud 설치](../.github/images/Jira_Slack/JiraWelcomeMessage.png)

<br>

`/jira help`를 입력하면 명령 목록이 나온다.

![Slack에 Jira Cloud 설치](../.github/images/Jira_Slack/JiraHelpCommand.png)

<br>

| 명령 | 하는 일 |
| --- | --- |
| `/jira notify` | Jira 알림을 Slack에서 받기 |
| `/jira connect` | 알림을 받을 프로젝트 연결 |
| `/jira manage` | 연결과 구독 관리 |
| `/jira create 제목` | 이슈 생성 |
| `/jira DEMO-1` | 특정 이슈 확인 |
| `/jira previews` | 이슈 미리보기 켜고 끄기 |
| `/jira feedback` | 앱 의견 보내기 |
| `/jira help` | 도움말 |
| `/jira logout` | 로그아웃 |

<br>

---

### Jira 프로젝트 연결

> 알림을 받을 Slack 채널에 Jira 프로젝트를 연결한다.

<br>

`Connect project`를 누르면 Jira 사이트를 고르는 칸이 나온다.

![Jira 프로젝트 연결](../.github/images/Jira_Slack/ConnectProject.png)

<br>

사이트, 프로젝트(`KAN`), 채널을 고르고 `Connect`를 누른다.

![Jira 프로젝트 연결](../.github/images/Jira_Slack/SelectSiteProject.png)

<br>

`You have connected 프로젝트 to #채널` 메시지가 나온다.

![Jira 프로젝트 연결](../.github/images/Jira_Slack/ProjectConnected.png)

<br>

채널에도 연결 알림이 남고, 이제 이슈가 만들어지면 여기로 알림이 온다.

![Jira 프로젝트 연결](../.github/images/Jira_Slack/ChannelProjectAdded.png)

<br>

---

### Slack에서 이슈 생성

> 연결한 채널에서 바로 Jira 이슈를 만든다.

<br>

`/jira create`를 입력해 창을 열고 `Project`, `Issue type`, `Summary`, `Description`을 채운 뒤 `Submit`을 누른다. 설명에 `-[ ] 할일1`처럼 쓰면 체크리스트가 된다.

![Slack에서 이슈 생성](../.github/images/Jira_Slack/JiraCreateModal.png)

<br>

Jira 보드의 `해야 할 일`에 만든 이슈가 올라온다.

![Slack에서 이슈 생성](../.github/images/Jira_Slack/JiraBoardIssue.png)

<br>

---

### 이슈와 브랜치 자동 생성

> 이슈가 만들어지면 워크플로가 GitHub 쪽 작업을 이어서 한다.

<br>

GitHub에 `[TASK] 메인 페이지 구축` 이슈가 생기고 체크리스트가 들어간다. `task/KAN-23-메인-페이지-구축` 브랜치가 연결되며 생성 완료 댓글이 달린다.

![이슈와 브랜치 자동 생성](../.github/images/Jira_Slack/GithubIssueBranch.png)

<br>

<br>

---

<br>

**Jira_Slack 요약**

<aside>

> Slack에 Jira Cloud 설치 후 /jira connect, /jira create, /jira help <br>
GitHub Actions: Jira 이슈 생성 시 GitHub 이슈, Jira 링크, 브랜치 자동 생성 <br>
토큰과 계정은 Secrets로 관리

</aside>

<br>

### Link
[Jira Cloud for Slack](https://www.atlassian.com/ko/software/jira/guides/slack) <br>
[GitHub Actions 문서](https://docs.github.com/ko/actions)
