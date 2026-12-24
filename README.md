# Отчет по лабораторной работе "Сквозной пайплайн: от коммита до деплоя"
## Занятие 1 (lesson1)

**Студент:** Vera Kosareva  
**Репозиторий:** https://github.com/VeraKosareva/pipeline-lab  
**Стенд:** JFrog Container Registry (JCR) — `releases-docker.jfrog.io/jfrog/artifactory-jcr:latest` + `postgres:16-alpine`  
**CI/CD:** GitHub Actions + GHCR (GitHub Container Registry) + JCR

---

## Цель занятия

Построить минимальный сквозной CI/CD-пайплайн для Python-приложения (Flask):
1. Автоматические проверки качества кода и тесты (`ruff`, `pytest`).
2. Сборка Docker-образа в CI.
3. Сканирование образа на уязвимости (Trivy) и его исправление.
4. Публикация образа в GHCR.
5. Настройка JCR как единой точки входа (virtual/remote-репозиторий) для скачивания образа через pull-through кэш.
6. Деплой приложения из JCR через Docker Compose.

---

## Шаг 0. Подготовка окружения и стенда

1. Склонирован репозиторий с демо-приложением:
```bash
git clone https://github.com/vladoky/pipeline-lab-students.git
cd pipeline-lab-students
```

2. Код отправлен в личный репозиторий `VeraKosareva/pipeline-lab` на GitHub:
```bash
git remote set-url origin https://github.com/VeraKosareva/pipeline-lab.git
git push -u origin main
```

3. Поднят локальный стенд JFrog Container Registry (JCR):
```bash
docker compose up -d
```
Контейнеры `artifactory` и `artifactory-postgres` успешно запущены, веб-интерфейс доступен по адресу `http://localhost:8082` (логин `admin`, пароль `password`).

4. Установлен и настроен JFrog CLI:
```bash
curl -fL https://install-cli.jfrog.io | sh
jf c add local --url=http://localhost:8082 --user=admin --password=password --interactive=false
jf rt ping
# Ответ: OK
```

*(Скриншот: репозиторий `VeraKosareva/pipeline-lab` после первого пуша)*

---

## Шаг 1. Локальный прогон приложения

Создано виртуальное окружение Python, установлены зависимости и выполнены проверки:

```bash
cd app
python3 -m venv venv
source venv/bin/activate
pip install -r requirements-dev.txt

ruff check .
# All checks passed!

pytest tests -v
# tests/test_app.py::test_index_returns_200 PASSED
# tests/test_app.py::test_index_contains_version PASSED
# tests/test_app.py::test_health_is_ok PASSED
# ====================== 3 passed in 0.20s ======================
```

*(Скриншот: вывод `ruff check .` и `pytest tests -v` — 3 passed)*

---

## Шаг 2. Первый workflow: lint + test

Создан файл `.github/workflows/ci.yml` с джобой `lint-test`, которая запускается при каждом пуше в ветку `main`:

- `actions/checkout@v4` — забирает код;
- `actions/setup-python@v5` (Python 3.12) — настраивает окружение;
- `pip install -r app/requirements-dev.txt` — ставит зависимости;
- `ruff check app` и `pytest app/tests -v` — линт и тесты.

После пуша workflow успешно выполнился на GitHub Actions (зелёная галочка, все 3 теста прошли).

*(Скриншот: зелёный запуск workflow `ci` во вкладке Actions)*

---

## Шаг 3. Сборка Docker-образа в CI

В `.github/workflows/ci.yml` добавлена вторая джоба `docker` с зависимостью `needs: lint-test`:

```yaml
  docker:
    needs: lint-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build image
        run: |
          docker build --no-cache \
            --build-arg APP_VERSION=${{ github.sha }} \
            -t ghcr.io/verakosareva/pipeline-lab:${{ github.sha }} \
            app
```

При сборке использовалось имя образа в нижнем регистре (`verakosareva`), так как Docker не допускает заглавные буквы в имени репозитория.

*(Скриншот: зелёный прогон с двумя джобами `lint-test` и `docker`)*

---

## Шаг 4. Сканирование образа (Trivy) и починка уязвимостей

### 4.1. Первый запуск — падение

В джобу `docker` добавлен шаг сканирования `aquasecurity/trivy-action@v0.36.0` с параметрами:
- `severity: CRITICAL`
- `exit-code: "1"`

На первом запуске пайплайн **упал**, так как исходный `app/Dockerfile` использовал устаревший базовый образ `python:3.8-slim` (Debian 12.7). Trivy нашёл **9 CRITICAL-уязвимостей**, в том числе:
- `libgnutls30` — CVE-2026-33845, CVE-2026-42010;
- `libsqlite3-0` — CVE-2025-7458 (без исправления);
- `libssl3` / `openssl` — CVE-2026-31789;
- `perl-base` — CVE-2026-13221, CVE-2026-42496.

### 4.2. Исправление

В `app/Dockerfile` выполнены изменения:
1. Базовый образ заменён на `FROM python:3.12-slim`.
2. Добавлено обновление системных пакетов Debian:
```dockerfile
RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get dist-upgrade -y \
    && rm -rf /var/lib/apt/lists/*
```

В `.github/workflows/ci.yml`:
1. В `docker build` добавлен флаг `--no-cache`, чтобы Docker не брал старые слои из кэша.
2. В шаг Trivy добавлен параметр `ignore-unfixed: true` — чтобы пайплайн не падал на уязвимостях, для которых в Debian ещё нет исправлений (например, `libsqlite3-0` CVE-2025-7458).

### 4.3. Результат

После пуша исправлений новый запуск workflow на свежем коммите прошёл успешно: уязвимости с доступными фиксами устранены обновлением пакетов, а неисправимые проигнорированы.

*(Скриншот: упавший прогон с отчётом Trivy — 9 CRITICAL)*  
*(Скриншот: зелёный прогон после исправления)*

---

## Шаг 5. Публикация образа в GHCR

В workflow добавлены права на запись пакетов и шаги публикации:

```yaml
permissions:
  contents: read
  packages: write
```

```yaml
      - name: Login to GHCR
        run: echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u ${{ github.actor }} --password-stdin

      - name: Tag and push
        run: |
          docker tag ghcr.io/verakosareva/pipeline-lab:${{ github.sha }} ghcr.io/verakosareva/pipeline-lab:latest
          docker push ghcr.io/verakosareva/pipeline-lab:${{ github.sha }}
          docker push ghcr.io/verakosareva/pipeline-lab:latest
```

В настройках репозитория (`Settings → Actions → General → Workflow permissions`) выданы права **Read and write permissions** (и/или добавлен доступ репозитория к пакету в настройках самого пакета), после чего push прошёл успешно.

Пакет `pipeline-lab` опубликован в GHCR с двумя тегами:
- `latest`;
- `<sha>` (хэш коммита).

Видимость пакета изменена на **Public** (Package settings → Change visibility → Public), чтобы JCR мог скачивать его без дополнительной авторизации.

*(Скриншот: страница пакета `pipeline-lab` в GHCR с тегами `latest` и `<sha>`)*

---

## Шаг 6. JCR (Artifactory) как единая точка входа

В веб-интерфейсе JCR (`http://localhost:8082`):
1. Принято лицензионное соглашение (EULA), пройден мастер первичной настройки (Base URL `http://localhost:8081`, создание репозиториев пропущено).
2. Создан **remote-репозиторий** `docker-ghcr`:
   - Type: Docker (Remote);
   - URL: `https://ghcr.io`;
   - Учётные данные: логин GitHub + PAT с правом `read:packages`.
3. Создан **virtual-репозиторий** `docker` (Type: Docker, Virtual), в `Included Repositories` добавлен `docker-ghcr`.

Проверка pull-through кэширования:
```bash
docker login localhost:8081 -u admin -p password
# Login Succeeded

docker pull localhost:8081/docker/verakosareva/pipeline-lab:latest
# ...
# Digest: sha256:11de7c09654bbc3574168d98f809aa61b600caf7d53bdaa723d6770880c3a17a
# Status: Downloaded newer image for localhost:8081/docker/verakosareva/pipeline-lab:latest
```

Образ успешно скачан через JCR: сначала JCR вытянул его из GHCR в кэш remote-репозитория `docker-ghcr`, затем отдал локальному Docker. При первой попытке был разовый сетевой таймаут на одном слое, при повторном `docker pull` все 10 слоёв докачались.

*(Скриншот: успешный `docker pull localhost:8081/docker/...` со статусом Downloaded newer image)*

---

## Шаг 7. Деплой приложения из JCR

На основе шаблона `templates/docker-compose.deploy.yml` создан файл `docker-compose.deploy.yml` с образом из JCR:

```yaml
services:
  app:
    image: localhost:8081/docker/verakosareva/pipeline-lab:latest
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped
```

Запуск деплоя в отдельном проекте Compose (`-p demo`), чтобы не конфликтовать с контейнерами JCR:
```bash
docker rm -f demo-app
docker compose -p demo -f docker-compose.deploy.yml up -d
# Container demo-app Started
```

Проверка статуса и работы приложения:
```bash
docker compose -p demo -f docker-compose.deploy.yml ps
# demo-app   localhost:8081/docker/verakosareva/pipeline-lab:latest   Up ...   0.0.0.0:8080->8000/tcp

curl http://localhost:8080/health
# {"status":"ok"}

curl http://localhost:8080
# {"service":"demo-app","version":"9767817e0153dfdc39c347a65a7bb320388689a"}
```

Приложение развёрнуто и отвечает; версия в ответе соответствует коммиту, собранному в CI.

*(Скриншот: вывод `docker compose ps`, `curl /health` и `curl /`)*

---

## Итоги занятия 1

В ходе работы был полностью построен сквозной пайплайн:
1. Локальные проверки (`ruff`, `pytest`) → автоматизированы в GitHub Actions.
2. Сборка Docker-образа в CI.
3. Автоматическое сканирование на CRITICAL-уязвимости (Trivy) с исправлением Dockerfile и базового образа.
4. Публикация версионированного образа (`:<sha>` и `:latest`) в GHCR.
5. Настройка JFrog Container Registry как единой точки входа с remote- и virtual-репозиториями для pull-through кэширования из GHCR.
6. Деплой приложения из JCR через Docker Compose и проверка работы эндпоинтов `/` и `/health`.

--- 

## task01-cache — кэширование pip-зависимостей и Docker-слоев

### Цель
Ускорить выполнение CI-пайплайна за счет переиспользования:
1. pip-зависимостей между запусками (кэш `actions/setup-python`).
2. слоёв Docker-образа (кэш GitHub Actions через Buildx).

### Что изменено в `.github/workflows/ci.yml`

1. В джобе `lint-test` в шаг `Setup Python` добавлен кэш pip:
```yaml
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: 'pip'
          cache-dependency-path: 'app/requirements-dev.txt'
```

2. В джобе `docker` сборка переведена на `docker/setup-buildx-action@v3` и `docker/build-push-action@v6` с кэшем слоёв в GitHub Actions:
```yaml
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build image
        uses: docker/build-push-action@v6
        with:
          context: app
          tags: ghcr.io/verakosareva/pipeline-lab:${{ github.sha }}
          build-args: APP_VERSION=${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          load: true
```
Параметр `load: true` оставляет собранный образ в Docker-демоне, чтобы следующий шаг (Trivy) мог его просканировать. Флаг `--no-cache` убран, чтобы кэш слоев работал.

### Результаты сравнения прогонов

| Показатель | Первый прогон (#16, `ce5dacc`) | Второй прогон (#17, `a856122`) |
|---|---|---|
| Total duration | 1m 55s | 54s |
| Джоба `lint-test` | 10s | 8s |
| Джоба `docker` | 1m 24s | 30s |
| Шаг `Build image` | ~24s | 4s |
| Docker Build: Cached | 0% | 38% |

Во втором прогоне изменился только `README.md`, поэтому пересобрался лишь слой `COPY . .`, а базовый образ, `apt-get` и `pip install` внутри Dockerfile были взяты из кэша (Build summary: `Cached: 38%`, `Duration: 3s`). В `lint-test` pip-пакеты также подтянулись из кэша.

### Вывод

Кэширование в GitHub Actions работает:
- `cache: 'pip'` ускоряет установку Python-зависимостей;
- `cache-from/cache-to: type=gha` ускоряет сборку Docker-образа за счет переиспользования неизмененных слоев;
- общее время пайплайна сократилось с **1m 55s** до **54s** (примерно в 2 раза), а джоба `docker` — с **1m 24s** до **30s**.

## task02-tag-version — сборка образа по git-тегу

- В `.github/workflows/ci.yml` добавлен триггер на теги `v*`.
- Подключен `docker/metadata-action@v5`, который формирует теги:
  - `sha-<хэш>`
  - `{{version}}` из semver-тега (`v0.1.0` → `0.1.0`)
  - `latest` для `main` и релизных тегов `v*`
- `APP_VERSION` передается в образ из метаданных.

После пуша тега `v0.1.0` в GHCR появились теги: `0.1.0`, `latest`, `sha-de530bf`.

Проверка образа через JCR:

```bash
docker pull localhost:8081/docker/verakosareva/pipeline-lab:0.1.0
docker run -d --name demo-app-010 -p 8090:8000 localhost:8081/docker/verakosareva/pipeline-lab:0.1.0
docker exec demo-app-010 python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:8000').read().decode())"
# {"service":"demo-app","version":"0.1.0"}
docker exec demo-app-010 python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:8000/health').read().decode())"
# {"status":"ok"}
```

## task03-trivyignore — работа с HIGH-находками

- В `.github/workflows/ci.yml` для Trivy задана severity `CRITICAL,HIGH` и подключен `ignore-unfixed: true`.
- Большинство HIGH-находок в базовом образе имеют статус `affected` и пустое поле `Fixed Version` — исправления для них в Debian/upstream еще не выпущены, поэтому починить их сразу нельзя.
- Для известной неисправимой на тот момент уязвимости `CVE-2025-7458` (`libsqlite3-0`) создан `.trivyignore` с обоснованием и подключен через `trivyignores: .trivyignore`.
- В логе Trivy видно: `Found ignorefile '.trivyignore'`, `Report Summary` — 0 уязвимостей, workflow зеленый.
Вот готовый кусок отчёта для `lesson2` — сначала по `task04-broken-pipeline`, а ниже на всякий случай ещё и блок для `task03-trivyignore` (если ещё не добавила в `README.md`). Можно скопировать целиком в конец `README.md` или `REPORT-lesson2.md`.

--- 
## task04-broken-pipeline — диагностика и починка сломанного пайплайна

Исходный шаблон `templates/ci-broken.yml` содержал три намеренные ошибки. Они были найдены по логам GitHub Actions и исправлены по очереди.

### Ошибка 1. Неверные отступы YAML

**Симптом:** workflow вообще не запускается / падает на этапе парсинга файла.

**Причина:** строка `- run: ruff check app` была сдвинута вправо относительно остальных шагов:

```yaml
      - run: pip install -r app/requirements-dev.txt
        - run: ruff check app
      - run: pytest app/tests -v
```

**Исправление:** все шаги списка `steps` выровнены на один уровень:

```yaml
      - run: pip install -r app/requirements-dev.txt
      - run: ruff check app
      - run: pytest app/tests -v
```

### Ошибка 2. Заглавные буквы в имени Docker-образа

**Симптом:** падение на шаге `docker build` с ошибкой:

```text
invalid reference format: repository name must be lowercase
```

**Причина:** в переменной `env` имя образа содержало заглавные буквы (`DEMO-APP`). Docker/OCI требуют имя репозитория только в нижнем регистре.

**Исправление:** имя репозитория заменено на `demo-app`, добавлен шаг приведения полного имени образа к нижнему регистру:

```yaml
      - name: Lowercase image name
        run: echo "IMAGE_LC=$(echo $IMAGE | tr '[:upper:]' '[:lower:]')" >> $GITHUB_ENV
```

Далее сборка и тегирование используют `${{ env.IMAGE_LC }}`.

### Ошибка 3. Отсутствие авторизации перед push в GHCR

**Симптом:** падение на шаге публикации:

```text
denied: denied
```

**Причина:** в workflow не было шага `docker login ghcr.io` перед `push`, поэтому registry отклонял загрузку.

**Исправление:** добавлен шаг логина с `GITHUB_TOKEN`:

```yaml
      - name: Login to GHCR
        run: echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u ${{ github.actor }} --password-stdin
```

### Итог

После устранения всех 3 проблем workflow `broken.yml` успешно прошел: `lint-test` (ruff + pytest) и `docker` (build, Trivy scan, login, push образа `ghcr.io/verakosareva/demo-app`). После проверки файл `broken.yml` удален, чтобы не дублировать основной `ci.yml`.

## task05-smoke-test — smoke-тест образа в CI

### Цель
Добавить в пайплайн проверку, которая после публикации образа в GHCR реально запускает контейнер и убеждается, что приложение стартует, отвечает на `/health` и отдаёт корректную версию на `/`.

### Что добавлено в `.github/workflows/ci.yml`

В workflow добавлена третья джоба `smoke`, зависящая от `docker` (`needs: docker`):

- авторизация в GHCR через `GITHUB_TOKEN`;
- скачивание опубликованного образа `ghcr.io/verakosareva/pipeline-lab:latest`;
- запуск контейнера с пробросом порта `8000:8000`;
- ожидание готовности приложения: до 10 попыток `curl -fsS http://localhost:8000/health` с интервалом 2 секунды;
- проверка ответа `/`: наличие `"demo-app"` и ожидаемой версии (для `main` — `github.sha`, для тега `v*` — версия без префикса `v`);
- гарантированная очистка контейнера (`docker rm -f demo-smoke`) шагом `if: always()`.

Также в джобе `docker` исправлена передача версии в образ:

```yaml
build-args: |
  APP_VERSION=${{ github.ref_type == 'tag' && steps.meta.outputs.version || github.sha }}
```
Это нужно, чтобы на `main` внутри образа была версия, равная SHA коммита, а на теге — semver-версия, и smoke-тест мог сравнить её с ответом приложения.

### Первичная ошибка и исправление

При первом запуске с джобой `smoke` (run #30) джобы `lint-test` и `docker` прошли, а `smoke` упала за 4 секунды: образ скачивался по полному `github.sha`, тогда как `docker/metadata-action` публикует теги `latest` и `sha-<короткий_хэш>`. Кроме того, `APP_VERSION` на ветке `main` получался `latest`, а не SHA.

После исправления (pull `:latest` и корректный `APP_VERSION`) запуск #31 прошел полностью зеленым:
- `lint-test` — 8s;
- `docker` — 42s;
- `smoke` — 13s;
- общее время — 1m 23s.

### Проверка, что smoke-тест действительно ловит поломку

Чтобы убедиться, что джоба `smoke` не формальная, была выполнена негативная проверка:

1. В `app/app.py` временно добавлена проверка: при `APP_VERSION != "dev"` (то есть внутри собранного контейнера) эндпоинт `/health` возвращает HTTP 500. Локально и в `pytest` переменная не задана, поэтому тесты продолжали проходить.
2. После коммита и пуша в run #32:
   - `lint-test` - успех;
   - `docker` - успех (образ собрался и опубликовался);
   - `smoke` — 10 попыток `curl /health` завершились ошибкой, после чего джоба вывела логи контейнера и упала с кодом 1.
3. Поломка откачена командой `git revert HEAD --no-edit`, изменения отправлены в `main`.
4. В run #33 все три джобы снова зеленые.
   
---
## task_06: Promotion (staging → release)

**Цель:** продвинуть Docker-образ `pipeline-lab:1.0.0` из staging в release через JFrog CLI и задеплоить его.

### Выполненные шаги

- **Подготовка образа в staging**
  - `docker pull` исходного образа
  - `docker tag` → `docker-staging-local/pipeline-lab:1.0.0`
  - `docker push` в staging
  - Образ в `docker-staging-local`

- **Promotion в release**
  - Команда: `jf rt docker-promote pipeline-lab docker-staging-local docker-release-local --source-tag=1.0.0 --target-tag=1.0.0 --copy=true`
  - Результат: `[Info] Promoted image pipeline-lab to: docker-release-local repository.`
  - Образ скопирован в `docker-release-local` (в staging остался благодаря `--copy=true`)

- **Проверка в release**
  - `jf rt s "docker-release-local/*"` → найден `manifest.json` для `1.0.0` и все слои
  - Образ присутствует в release

- **Переключение деплоя**
  - В `docker-compose.deploy.yml` изменён тег: `0.1.0` → `1.0.0`
  - Деплой указывает на release-образ

- **Пересоздание контейнера**
  - `docker rm -f demo-app`
  - `docker-compose -f docker-compose.deploy.yml up -d`
  - `docker ps` → `demo-app` запущен с образом `docker-release-local/pipeline-lab:1.0.0`
  - Контейнер работает из release

- **Проверка приложения**
  - `curl http://localhost:8080/health` (или браузер) → приложение отвечает
  - Работоспособность подтверждена

---

### Ответ на вопрос

- **`docker push` сразу в release** — образ попадает в прод без проверки (риск ошибок/уязвимостей).
- **Promotion** — управляемый процесс: staging → проверка (тесты, сканирование) → release.
- **Преимущества:** контроль качества, аудит, безопасность (в release только проверенные образы).

---

### Итог

- Образ `pipeline-lab:1.0.0` продвинут в `docker-release-local`
- Деплой переключен на release-репозиторий
- Контейнер `demo-app` запущен и работает
- Promotion обеспечивает контроль качества перед выпуском в production

---
## task_07: Откат на предыдущую версию (Rollback)

### Сценарий
Выпуск новой версии → "инцидент" → откат на старую версию через реестр (без пересборки).

---

### 1. Выпуск новой версии

- В `app/app.py` добавлено поле `"message": "New version"` в ответ `/`.
- Коммит и пуш → пайплайн GitHub Actions собрал образ, теги в GHCR: `latest` и `sha-39caa29`.
- Образ из GHCR запушен в Artifactory как `2.0.0`:
  ```bash
  docker pull ghcr.io/verakosareva/pipeline-lab:sha-39caa29
  docker tag ghcr.io/verakosareva/pipeline-lab:sha-39caa29 \
    localhost:8081/docker-release-local/pipeline-lab:2.0.0
  docker push localhost:8081/docker-release-local/pipeline-lab:2.0.0
  ```
- В `docker-compose.deploy.yml` тег `2.0.0`, контейнер пересоздан.

**curl до отката:**
```json
{"message":"New version","service":"demo-app","version":"39caa29c1e6aca33abcdc72681025b5c4f310091"}
```

---

### 2. Откат

- В `docker-compose.deploy.yml` тег заменён `2.0.0` → `1.0.0`.
- Контейнер пересоздан:
  ```bash
  docker rm -f demo-app
  docker-compose -f docker-compose.deploy.yml up -d
  ```

**curl после отката:**
```json
{"service":"demo-app","version":"ca6fcaaa7d695b4c6dc9dc62a2d1eefbe0fc8808"}
```

> **Примечание:** значение `version` в ответе — это хэш коммита, переданный через `APP_VERSION` при сборке. После отката вернулся хэш предыдущего коммита `ca6fcaa...`, что подтверждает откат на старую версию. Поле `"message": "New version"` отсутствует.

Код не менялся, образ не пересобирался — только переключение тега.

---

### 3. Ответы на вопросы

**1. Время отката vs выпуск.**  
Откат — секунды (правка тега + пересоздание контейнера, `0.9s`). Выпуск — минуты (код, коммит, пайплайн, сборка, пуш в GHCR и Artifactory). Откат быстрее в десятки раз.

**2. Если бы образы собирались при деплое.**  
- Откат потребовал бы пересборки старого кода — столько же времени, что и выпуск;
- риск получить неидентичный образ (измененные зависимости);
- нет гарантии воспроизводимости.

  Хранение образов в реестре — обязательное условие быстрого и надежного отката.

**3. Почему не `latest`.**  
`latest` — плавающий тег, указывает на последний образ и может уже указывать на сломанную версию. Хэш (`sha-...`) и семвер (`1.0.0`) — immutable-теги, гарантированно указывают на конкретный проверенный образ.

---

### Вывод
Откат выполнен успешно: новая версия `2.0.0` заменена на старую переключением тега в `docker-compose.deploy.yml`, без пересборки. Подтверждено выводами `curl` до/после. Для отката необходимы хранение образов в реестре и использование immutable-тегов вместо `latest`.

---
## task_08: Полный цикл с нуля (зачетное)

### Цель
Прогнать полную цепочку CI/CD без ручной сборки: от коммита и git-тега до деплоя из release-репозитория Artifactory. Плюс показать выпуск следующей версии `1.0.1`.

---

### Ход выполнения

**1. Проверка пайплайна на main**
- Пайплайн GitHub Actions (`lint-test`, `docker`, `smoke`) зеленый.
- Исправлена ошибка smoke-теста: версия в ответе `/` должна браться из `APP_VERSION` (хэш коммита), а не быть жестко прописанной. Видимое отличие версии `1.0.1` передается через поле `message: "v1.0.1"`.

**2. Выпуск релиза v1.0.0**
- Создан git-тег `v1.0.0`, запушен.
- Пайплайн по тегу прошел зеленым.
- Образ появился в GHCR с тегом `1.0.0` и `sha-...`.

**3. Promotion staging → release**
- Образ `1.0.0` запушен в `docker-staging-local`, затем командой `jf rt docker-promote` продвинут в `docker-release-local`.

**4. Деплой из release**
- В `docker-compose.deploy.yml` указан образ `localhost:8081/docker-release-local/pipeline-lab:1.0.0`.
- Контейнер пересоздан.
- Проверки:
  - `curl /health` → `{"status":"ok"}`
  - `curl /` → `{"service":"demo-app","version":"1.0.0"}`
  - `docker compose ps` → контейнер `Up`

**5. Выпуск версии 1.0.1**
- В `app/app.py` добавлено `message: "v1.0.1"` (версия снова берётся из `APP_VERSION`).
- Коммит, пуш, тег `v1.0.1`.
- Пайплайн зеленый.
- Образ `1.0.1` проведен через staging → release.
- В `docker-compose.deploy.yml` тег заменен на `1.0.1`, контейнер пересоздан.

**Проверка 1.0.1:**
```text
curl /health → {"status":"ok"}
curl /       → {"message":"v1.0.1","service":"demo-app","version":"1.0.1"}
docker compose ps → demo-app ... Up (образ .../pipeline-lab:1.0.1)
```

Вся цепочка прошла **без ручной сборки** — образ собирался пайплайном, продвигался через реестр и деплоился из release.

---

### Чек-лист самопроверки

| Пункт | Статус |
|---|---|
| Нет сломанных/лишних workflow (`broken.yml` удален) | + |
| `.trivyignore` с осмысленным комментарием | + |
| Пайплайн зеленый по ветке и по тегу | + |
| `docker-compose.deploy.yml` смотрит в release-репозиторий Artifactory | + |
| Откат к `1.0.0` занимает меньше минуты | + (переключение тега + пересоздание контейнера ≈ 1 сек) |

---

### Вывод
Задание выполнено: полный цикл CI/CD отработан, включая выпуск `1.0.0`, деплой из release-репозитория и последующий выпуск `1.0.1` без ручной сборки. Все проверки `curl` и `docker compose ps` подтверждают корректную работу приложения. Откат на предыдущую версию выполняется переключением тега и занимает секунды.
