# Job A: runs-on ubuntu-latest, без container: (run 46873621137)
===== 1. ИДЕНТИФИКАЦИЯ ОС =====
PRETTY_NAME="Ubuntu 26.04.1 LTS"
NAME="Ubuntu"
VERSION_ID="26.04"
VERSION="26.04.1 LTS (Resolute Raccoon)"
VERSION_CODENAME=resolute
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=resolute
LOGO=ubuntu-logo
forky/sid
Linux runnervm3lb7s 7.0.0-1020-azure #21-Ubuntu SMP PREEMPT Tue Oct 27 22:34:38 UTC 2026 x86_64 GNU/Linux

===== 2. МЫ ВНУТРИ КОНТЕЙНЕРА? =====
-> НЕТ /.dockerenv — похоже, это сама VM раннера
-- cgroup --
0::/init.scope
-- mountinfo (docker/overlay) --

===== 3. PID 1 В ЭТОМ ОКРУЖЕНИИ =====
cmdline: /sbin/init 
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1 19.0  0.1  25668 17044 ?        Ss   11:40   0:03 /sbin/init
root           2  0.0  0.0      0     0 ?        S    11:40   0:00 [kthreadd]
root           3  0.0  0.0      0     0 ?        S    11:40   0:00 [pool_workqueue_release]
root           4  0.0  0.0      0     0 ?        I<   11:40   0:00 [kworker/R-rcu_gp]
root           5  0.0  0.0      0     0 ?        I<   11:40   0:00 [kworker/R-sync_wq]
root           6  0.0  0.0      0     0 ?        I<   11:40   0:00 [kworker/R-kvfree_rcu_reclaim]
root           7  0.0  0.0      0     0 ?        I<   11:40   0:00 [kworker/R-slub_flushwq]
root           8  0.0  0.0      0     0 ?        I<   11:40   0:00 [kworker/R-netns]
root           9  0.0  0.0      0     0 ?        I    11:40   0:00 [kworker/0:0-events]

===== 4. HOSTNAME =====
runnervm3lb7s
runnervm3lb7s

===== 5. DOCKER ВНУТРИ? =====
-> docker CLI найден: /usr/bin/docker
Client: Docker Engine - Community
 Version:           29.4.2
 API version:       1.54
 Go version:        go1.26.2
 Git commit:        055a478
 Built:             Fri May  1 10:24:04 2026
 OS/Arch:           linux/amd64
 Context:           default

Server: Docker Engine - Community
 Engine:
  Version:          29.4.2
  API version:      1.54 (minimum version 1.40)
  Go version:       go1.26.2
  Git commit:       d329809
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
-> ЕСТЬ /var/run/docker.sock
srw-rw---- 1 root docker 0 Dec  2 11:41 /var/run/docker.sock

===== 6. ПОЛЬЗОВАТЕЛЬ И ИНСТРУМЕНТЫ =====
uid=1001(runner) gid=1001(runner) groups=1001(runner),4(adm),100(users),112(docker),999(systemd-journal)
/home/runner/work/action-test/action-test
git: /usr/bin/git
curl: /usr/bin/curl
jq: /usr/bin/jq
python3: /usr/bin/python3
ps: /usr/bin/ps
bash: /usr/bin/bash

===== 7. КОНТЕКСТ CI (переменные окружения) =====
CI=true
GITHUB_ACTION=__run
GITHUB_ACTIONS=true
GITHUB_ACTION_REF=
GITHUB_ACTION_REPOSITORY=
GITHUB_ACTOR=rkochkin
GITHUB_ACTOR_ID=12100943
GITHUB_API_URL=https://api.github.com
GITHUB_ARTIFACTS=/home/runner/work/_temp/_runner_file_commands/artifacts_fb648827-20bd-466a-a99d-21113f79bf8c
GITHUB_ARTIFACTS_LIST=/home/runner/work/_temp/_runner_file_commands/artifacts_list_fb648827-20bd-466a-a99d-21113f79bf8c
GITHUB_BASE_REF=
GITHUB_ENV=/home/runner/work/_temp/_runner_file_commands/set_env_fb648827-20bd-466a-a99d-21113f79bf8c
GITHUB_EVENT_NAME=push
GITHUB_EVENT_PATH=/home/runner/work/_temp/_github_workflow/event.json
GITHUB_GRAPHQL_URL=https://api.github.com/graphql
GITHUB_HEAD_REF=
GITHUB_JOB=probe-default-ubuntu-latest
GITHUB_OUTPUT=/home/runner/work/_temp/_runner_file_commands/set_output_fb648827-20bd-466a-a99d-21113f79bf8c
GITHUB_PATH=/home/runner/work/_temp/_runner_file_commands/add_path_fb648827-20bd-466a-a99d-21113f79bf8c
GITHUB_REF=refs/heads/main
GITHUB_REF_NAME=main
GITHUB_REF_PROTECTED=false
GITHUB_REF_TYPE=branch
GITHUB_REPOSITORY=rkochkin/action-test
GITHUB_REPOSITORY_ID=1480583820
GITHUB_REPOSITORY_OWNER=rkochkin
GITHUB_REPOSITORY_OWNER_ID=12100943
GITHUB_RETENTION_DAYS=90
GITHUB_RUN_ATTEMPT=1
GITHUB_RUN_ID=46873621137
GITHUB_RUN_NUMBER=6
GITHUB_SERVER_URL=https://github.com
GITHUB_SHA=89fee28ea17f170afcf570a8e84b6508c42b9f6f
GITHUB_STATE=/home/runner/work/_temp/_runner_file_commands/save_state_fb648827-20bd-466a-a99d-21113f79bf8c
GITHUB_STEP_SUMMARY=/home/runner/work/_temp/_runner_file_commands/step_summary_fb648827-20bd-466a-a99d-21113f79bf8c
GITHUB_TRIGGERING_ACTOR=rkochkin
GITHUB_WORKFLOW=Container Hypothesis Test (GitHub)
GITHUB_WORKFLOW_REF=rkochkin/action-test/.github/workflows/container-hypothesis-gh.yml@refs/heads/main
GITHUB_WORKFLOW_SHA=89fee28ea17f170afcf570a8e84b6508c42b9f6f
GITHUB_WORKSPACE=/home/runner/work/action-test/action-test
RUNNER_ARCH=X64
RUNNER_ENVIRONMENT=github-hosted
RUNNER_NAME=GitHub Actions 1000000012
RUNNER_OS=Linux
RUNNER_TEMP=/home/runner/work/_temp
RUNNER_TOOL_CACHE=/opt/hostedtoolcache
RUNNER_TRACKING_ID=github_66b2e1ba-3e1d-44a9-b83c-8faf1b2192b1
RUNNER_WORKSPACE=/home/runner/work/action-test
