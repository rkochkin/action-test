# ci-test — проверка гипотезы про `runs-on: ubuntu-latest` + `container:`

## Вопрос

Гипотеза: на `runs-on: ubuntu-latest` запускается контейнер, внутри него
запускается docker, и уже внутри docker запускается контейнер, прописанный
в `container:` (т.е. **вложенные** контейнеры).

Утверждение коллеги: всё, что указано в `container:`, — это **отдельный**
контейнер, а не вложенный.

## Как устроен эксперимент

Workflow: `.gitea/workflows/container-hypothesis.yml`

| Job | runs-on | container: | Что делает |
|-----|---------|------------|------------|
| A | `ubuntu-latest` | нет | Собирает факты о базовом окружении: что вообще скрывается за меткой `ubuntu-latest` |
| B | `ubuntu-latest` | `dev.incomsystem.ru:3000/plc/cross-toolchains:trixie` | Те же факты + маркеры образа (тулчейны, verify-toolchains.sh) |

В обоих job'ах собираются одинаковые факты:

1. `/etc/os-release` — какая ОС вокруг выполняемого шага;
2. наличие `/.dockerenv`, содержимое `/proc/1/cgroup`, `mountinfo` — контейнер это или нет;
3. `cmdline` PID 1 — кто главный процесс;
4. hostname — у docker это короткий ID контейнера;
5. наличие `docker` CLI и `/var/run/docker.sock` — есть ли докер «внутри»;
6. пользователь и инструменты;
7. переменные окружения CI;
8. (только B) маркеры образа `cross-toolchains:trixie`: `/usr/local/bin/verify-toolchains.sh`,
   `/opt/toolchains`, кросс-компиляторы, смоук-тест тулчейнов.

## Как трактовать результаты

### Если права коллега (`container:` — отдельный контейнер)

- Job B: `/etc/os-release` показывает **Debian trixie** (образ из `container:`),
  а **не Ubuntu** — значит, шаги выполняются прямо в указанном образе,
  никакой ubuntu-«обёртки» сверху нет.
- Job B: hostname — случайный короткий ID, свой для каждого job'а.
- Job B: внутри нет ни `docker` CLI, ни `/var/run/docker.sock` — нечему запускать
  «вложенные» контейнеры изнутри.
- Job A: `ubuntu-latest` — это тоже просто контейнер (образ по умолчанию для
  метки), запущенный раннером на хосте. A и B — **соседние (sibling) контейнеры**
  на одном docker-демоне хоста раннера, а не «матрёшка».

### Если права гипотеза (вложенность ubuntu → docker → container)

- Job B: `/etc/os-release` показал бы **Ubuntu** (шаги идут на ubuntu-хосте),
  внутри был бы работающий docker, а образ trixie был бы доступен только через
  `docker run`.

## Что нужно репозиторию

Секреты репозитория (Settings → Actions → Secrets) для pull приватных образов
из реестра `dev.incomsystem.ru:3000`:

- `CI_USER` — логин;
- `CI_TOKEN` — токен (достаточно read-only: на pull образов прав хватает,
  проверено через basic auth к `/v2/`).

Без них Job B упадёт на этапе pull образа (Job A от секретов не зависит).

## Результаты

### Run #53070 (push от 2026-12-02)

Job A — success: http://dev.incomsystem.ru:3000/RomanKochkin/ci-test/actions/runs/53070
Job B — failure: секреты `CI_USER`/`CI_TOKEN` не заданы в репозитории
(`failed to interpolate container.credentials.username`).

### Run #53075 (после добавления секретов)

Job A — success, Job B — success:
http://dev.incomsystem.ru:3000/RomanKochkin/ci-test/actions/runs/53075

### Job A — факты

Окружение: act_runner `docker-build` v5.2.2, хост раннера Ubuntu 22.04.5 LTS,
метки раннера: `shell-ubuntu, ubuntu-latest, ubuntu-22.04, ubuntu-24.04,
ubuntu-26.04, docker-on-ubuntu-22.04`.

Ключевые строки лога:

1. **`runs-on: ubuntu-latest` — это уже контейнер.** Раннер сам создаёт
   job-контейнер из образа по умолчанию для метки:
   ```
   ::group::Starting job container
   image: gitea/runner-images:ubuntu-latest
   docker pull image=gitea/runner-images:ubuntu-latest ... forcePull=true
   docker create ... entrypoint=["sleep" "7200"]
   docker run ...
   ```
   внутри: `PRETTY_NAME="Ubuntu 26.04.1 LTS"`, PID 1 = `sleep 7200`.
2. **Шаги выполняются внутри docker-контейнера, а не на хосте:**
   `/.dockerenv` существует; hostname = `c3f127e50016` (короткий ID контейнера);
   mountinfo: overlayfs с `lowerdir=/var/lib/docker/overlay2/...` **хостового**
   демона; workspace — docker-том
   `GITEA-ACTIONS-TASK-.../_data`, смонтированный в `/workspace/RomanKochkin/ci-test`.
3. **Docker-сокет хоста проброшен в job-контейнер** (настройка раннера):
   ```
   -> docker CLI найден: /usr/bin/docker  (v29.10.1)
   -> ЕСТЬ /var/run/docker.sock
   ```
   Поэтому из шагов можно управлять docker'ом — но это контейнеры-**соседи**
   на демоне хоста, не вложенные.
4. Пользователь — `root`; на каждый job создаётся своя docker-сеть
   `...-probe-default-ubuntu-latest-network`.

### Job B — факты (run #53075)

Окружение: тот же раннер `docker-build`, хост Ubuntu 22.04.5.

1. **Раннер создал РОВНО ОДИН контейнер — сразу из образа `container:`**
   (без промежуточного ubuntu и без «докера внутри»):
   ```
   ::group::Starting job container
   image: dev.incomsystem.ru:3000/plc/cross-toolchains:trixie
   docker pull ... username=*** forcePull=true
   docker create ... entrypoint=["sleep" "7200"]
   docker run ...
   ```
2. **Шаги выполняются прямо в этом образе — ОС Debian, не Ubuntu:**
   ```
   PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
   13.8
   ```
3. **Это соседний (sibling) контейнер, а не тот же самый:**
   hostname `06bb12c1f67f` — свой ID (у Job A был `c3f127e50016`),
   `/proc/self/mountinfo` указывает на `/var/lib/docker/...` того же
   хостового демона; workspace — тот же механизм docker-томов.
4. **Docker-демона внутри нет:** docker CLI в PATH отсутствует
   (`/var/run/docker.sock` проброшен раннером — это сокет демона хоста,
   через него шаги могут запускать контейнеры-соседи, как в `shell-ubuntu`
   job'ах с `docker build`).
5. **Идентичность образа подтверждена:** `/usr/local/bin/verify-toolchains.sh`
   на месте, `/opt/toolchains` с cmake/env для всех таргетов, смоук-тест:
   `PASS=9 FAIL=0` (stretch/bullseye/trixie armhf+arm64+amd64, QNX neutrino
   armhf/arm64, node v24.23.0).

## Итоговый вывод

**Гипотеза опровергнута.** Вложенности «ubuntu-latest-контейнер → docker →
контейнер из `container:`» нет. Подтверждено утверждение коллеги:

- `runs-on` — это лишь метка выбора раннера (фактический хост — Ubuntu
  22.04.5, act_runner `docker-build`).
- Для каждого job'а раннер создаёт **один** job-контейнер на docker-демоне
  хоста: из образа по умолчанию метки (`gitea/runner-images:ubuntu-latest`),
  либо — если задан `container:` — **вместо** него из указанного образа.
- Контейнеры Job A и Job B — соседи (разные ID, один демон), а не матрёшка.
- `forcePull=true` в логе: образ пересматривается из реестра на каждый job,
  поэтому для приватных образов `container.credentials` (секреты) обязательны.
- Доступ к docker из шагов есть на этом раннере (проброс
  `/var/run/docker.sock`), но все контейнеры через него — дети демона
  **хоста**, т.е. соседи job-контейнера, а не вложенные в него.

## Тот же эксперимент на GitHub Actions (rkochkin/action-test)

Аналогичный workflow (`.github/workflows/container-hypothesis-gh.yml`,
этот файл есть только в GitHub-репозитории; образ `debian:trixie` из
Docker Hub, т.к. реестр `dev.incomsystem.ru` недоступен из облака GitHub)
выполнен на GitHub-hosted раннерах
(`ubuntu-latest` = одноразовая VM: Ubuntu 26.04.1, ядро azure).
Логи job'ов GitHub анонимно не отдаёт (нужен токен), поэтому workflow
публикует отчёты в ветки `ci-report-a` / `ci-report-b`.

### Факты GitHub

- **Job A (без `container:`): шаги выполняются прямо на VM раннера** —
  это главное отличие от gitea act_runner:
  - `/.dockerenv` **отсутствует**, `cgroup: 0::/init.scope`;
  - PID 1 = `/sbin/init` (systemd), видны kthreads ядра;
  - hostname `runnervm*`, пользователь `runner` (uid 1001, в группе docker);
  - docker-демон — самой VM (Client и Server 29.4.2 локально).
- **Job B (`container: debian:trixie`): раннер запускает один контейнер на
  docker-демоне VM, шаги — прямо в нём:**
  - внутри Debian 13.8 (не Ubuntu), `/.dockerenv` есть;
  - hostname `d146c17eacd1` = ID контейнера (совпадает с mountinfo);
  - PID 1 = `tail -f /dev/null`, пользователь root;
  - overlay rootfs — containerd snapshotter той же VM
    (`/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/...`);
  - `/run/docker.sock` смонтирован в контейнер (сокет демона VM) — как и на
    нашем gitea-раннере, но CLI docker в образе нет; контейнеры снова соседи.
- Нюанс отладки: в container-job шаги по умолчанию исполняются под `sh`
  (BASH_VERSION пуста), поэтому конструкция `exec > >(tee ...)` падала;
  рабочая форма — `{ ... } | tee`.

### Сравнение платформ

| | Gitea (act_runner `docker-build`) | GitHub (hosted) |
|---|---|---|
| job без `container:` | docker-контейнер `gitea/runner-images:ubuntu-latest` | прямо на VM раннера |
| job с `container:` | один job-контейнер из указанного образа на демоне хоста | один job-контейнер из указанного образа на демоне VM |
| PID 1 в job с `container:` | `sleep 7200` | `tail -f /dev/null` |
| вложенность ubuntu → docker → container | нет | нет |
| `container:` замещает дефолтное окружение | да | да |
| docker.sock в job-контейнере | да (настройка раннера) | да (сокет демона VM) |

**Итог по обеим платформам:** `container:` — отдельный контейнер уровня job'а
(в Gitea он заменяет дефолтный контейнер метки, в GitHub — выполнение на VM),
а не вложенный. Утверждение коллеги верно в обоих случаях.

## Железный признак: контейнер запущен демоном именно этого хоста

Шаг «Self-see through docker.sock» (раздел 9 в логах): ID своего контейнера
берём из собственного `/proc/self/mountinfo` и спрашиваем у демона через
проброшенный сокет `GET /containers/json`.

**Gitea (run #53097, Job B):**
```
мой container ID (из mountinfo): a3e59a24ec42c471...
GET /containers/json -> [{"Id":"a3e59a24ec42c471...","Image":"dev.incomsystem.ru:3000/plc/cross-toolchains:trixie",
                          "Command":"sleep 7200","State":"running","NetworkMode":"...-probe-ubuntu-latest-with-container-network"}]
-> ДЕМОН ЗА СОКЕТОМ ЗНАЕТ НАШ КОНТЕЙНЕР
GET /info -> KernelVersion: 5.15.0-204-generic, OperatingSystem: Ubuntu 22.04.5 LTS, Name: dev.incomsystem.ru:3000
```

**GitHub (Job B, debian:trixie):**
```
мой container ID (из mountinfo): b9a8fa635d994492...
GET /containers/json -> [{"Id":"b9a8fa635d994492...","Image":"debian:trixie",
                          "Command":"tail -f /dev/null","State":"running","NetworkMode":"github_network_..."}]
-> ДЕМОН ЗА СОКЕТОМ ЗНАЕТ НАШ КОНТЕЙНЕР
GET /info -> KernelVersion: 7.0.0-1020-azure, OperatingSystem: Ubuntu 26.04.1 LTS,
            DockerRootDir: /var/lib/docker, Name: runnervm3lb7s
```

Цепочка доказательства: демон за сокетом знает наш контейнер (значит, он нас
создал) → его `KernelVersion`/`OperatingSystem` совпадают с тем, что мы видим
через `uname` и `/etc/os-release` → `DockerRootDir` и имена bind-источников в
нашем `mountinfo` (`/var/lib/docker`, `/var/lib/containerd`, устройство
`/dev/root`) указывают на локальный диск этого же хоста. Удалённый демон не
смог бы ни знать наш ID, ни держать нашу rootfs на своём диске.

Нюанс: job'ы A и B на GitHub — разные одноразовые VM, поэтому доказывается
не «тот же инстанс VM, что в Job A», а строго то, что нужно: контейнер из
`container:` работает на docker-демоне **той VM, на которой выполняется сам
job** — того же класса машин (`runnervm*`, ядро azure), что и VM из Job A.
