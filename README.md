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
(`failed to interpolate container.credentials.username`). После добавления
секретов job нужно перезапустить.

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

### Job B — факты

Ожидание после добавления секретов: если утверждение коллеги верно, то
`/etc/os-release` внутри job'а покажет **Debian trixie** (сам образ из
`container:`), `uname -n` — новый случайный ID контейнера, а маркеры образа
(`/opt/toolchains`, `verify-toolchains.sh`, кросс-компиляторы) будут на месте.
Это будет означать, что `container:` просто **заменяет** дефолтный образ
job-контейнера (`gitea/runner-images:ubuntu-latest`), и никакой вложенности
«ubuntu → docker → container» нет.
