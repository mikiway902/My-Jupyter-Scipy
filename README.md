# JupyterLab для инженерных расчётов

Готовое окружение для работы с ноутбуками, научными библиотеками и Excel. Можно запустить JupyterLab в контейнере или создать локальное окружение Python в Windows. В обоих случаях ноутбуки лежат в одной папке [work](work/).

**[Windows без Docker](#запуск-без-docker)** · [Docker Compose](#первый-запуск) · [Команды управления](#повседневное-использование) · [Настройки редактора](overrides.json)

## Что уже настроено

| Вариант | Окружение | Как запустить |
|---|---|---|
| Windows | Python 3.12 и локальная `.venv` | [start.bat](start.bat) создаёт окружение при первом запуске |
| Docker | [Образ scipy-notebook с Python 3.11](Dockerfile) | [Compose](docker-compose.yml) подключает рабочую папку и открывает порт на `127.0.0.1` |

Для работы с кодом установлены Git, Jupytext, LSP и расширение времени выполнения ячеек. Black и isort форматируют код при сохранении. Для чтения и записи файлов `.xlsx` в оба варианта включён openpyxl.

```mermaid
flowchart LR
  A["Windows · start.bat"] --> B["JupyterLab в .venv"]
  C["Docker Compose"] --> D["JupyterLab в контейнере"]
  B --> E["work/ · ноутбуки и таблицы"]
  D --> E
```

## Стек

| Задача | Решение |
|---|---|
| Воспроизводимое окружение | [Dockerfile](Dockerfile) расширяет образ `quay.io/jupyter/scipy-notebook:python-3.11`. [Docker Compose](docker-compose.yml) подключает рабочую папку и задаёт локальный порт. |
| Запуск в Windows | [start.bat](start.bat) создаёт окружение Python 3.12. NumPy и SciPy нужны для вычислений, SymPy — для символьных преобразований, Matplotlib и seaborn — для графиков. |
| Ноутбуки и таблицы | JupyterLab и Jupytext обеспечивают работу с ноутбуками и их текстовыми версиями. pandas и openpyxl используются для таблиц Excel. |

## Литература и документация

- Базовый образ описан в [каталоге Jupyter Docker Stacks](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/selecting.html). В Dockerfile видно, какие расширения добавлены поверх него.
- Источники пакетов — [conda-forge](https://conda-forge.org/) для контейнера и [PyPI](https://pypi.org/) для установки через pip. Настройки Black и isort приведены в [pyproject.toml](pyproject.toml), параметры редактора — в [overrides.json](overrides.json).

## Проверка после запуска

Откройте новый ноутбук в рабочей папке. Эта ячейка записывает значение в книгу Excel в памяти и сразу проверяет его чтение. Файлы на диске не создаются.

```python
from io import BytesIO

import pandas as pd

table = pd.DataFrame({"value": [42]})
buffer = BytesIO()
table.to_excel(buffer, engine="openpyxl", index=False)
buffer.seek(0)
assert pd.read_excel(buffer, engine="openpyxl").equals(table)
```

## Что можно улучшить

- Сверять список библиотек в `start.bat` и `Dockerfile` автоматически, чтобы при добавлении пакета обновлялись оба варианта.
- Добавить небольшой пример с исходными данными, графиком и выгрузкой в Excel.
- Проверять запуск на чистой Windows и повторное подключение папки `work` после пересборки контейнера.

## Запуск без Docker

Нужен Python 3.12 для Windows (`py -3.12` должен работать). Двойной клик по `start.bat`:
при первом запуске создаётся `.venv` и ставятся пакеты (несколько минут), дальше
JupyterLab сразу открывается в браузере в папке `work/`. Закрыть: Ctrl+C в окне консоли.

Чтобы добавить пакет в текущее окружение, выполните `.venv\Scripts\python -m pip install <пакет>`. Для будущих установок добавьте его также в список в `start.bat`.

## Требования (Docker)

Docker Desktop (запущенный).

## Первый запуск

1. Создайте файл настроек и задайте в нём свой `JUPYTER_TOKEN`:

   ```powershell
   cp .env.example .env
   ```

2. Соберите образ и запустите контейнер (первая сборка долгая, дальше быстрее за счёт кэша):

   ```powershell
   docker compose up -d --build
   ```

3. Откройте в браузере `http://127.0.0.1:8888/?token=<JUPYTER_TOKEN>`
   (порт меняется через `JUPYTER_PORT` в `.env`).

## Повседневное использование

| Действие | Команда |
| --- | --- |
| Запустить | `docker compose up -d` |
| Остановить (автозапуск сохраняется) | `docker compose stop` |
| Запустить после `stop` | `docker compose start` |
| Остановить и удалить контейнер | `docker compose down` |
| Логи | `docker compose logs` |
| Пересобрать после правок `Dockerfile` | `docker compose up -d --build` |

## Автозапуск при старте системы

В `docker-compose.yml` задано `restart: unless-stopped`, поэтому контейнер поднимается вместе с Docker Desktop.
Остаётся включить запуск самого Docker Desktop:

1. Docker Desktop → Settings → General.
2. Включить **Start Docker Desktop when you sign in to your computer** и нажать Apply.

Важно:
- Docker Desktop стартует только после входа в Windows, не раньше.
- Контейнер должен быть создан хотя бы раз через `docker compose up -d`.
- `docker compose down` удаляет контейнер, и после перезагрузки он не поднимется. Чтобы сохранить автозапуск, останавливайте через `docker compose stop`.

## Как добавить расширение JupyterLab

Менеджер расширений в интерфейсе отключён: поиск через PyPI не работает, а всё, что поставлено из интерфейса, пропадает при пересоздании контейнера. Расширения добавляются в `Dockerfile`.

1. Найдите пакет на https://conda-forge.org (предпочтительно) или https://pypi.org. Обычно он называется `jupyterlab-...` или `jupyterlab_...`.
2. Добавьте имя в первый `RUN` с `mamba install` в `Dockerfile`.
   Если пакета нет на conda-forge, добавьте перед `fix-permissions` новый `RUN`:
   `RUN --mount=type=cache,target=/tmp/pip-cache,uid=1000,gid=100 pip install --cache-dir /tmp/pip-cache <новый-пакет>`.
3. Пересоберите и перезапустите:

   ```powershell
   docker compose up -d --build
   ```

4. Обновите страницу JupyterLab. Проверить, что расширение подхвачено:

   ```powershell
   docker compose exec jupyter jupyter labextension list
   ```

Расширению может понадобиться своя настройка (например, форматирование при сохранении настроено в `overrides.json`).
Уже установлены: jupyterlab-git, jupyterlab-lsp, jupyterlab_code_formatter, jupytext, jupyterlab_execute_time.

## Где лежат файлы

Папка `work/` монтируется в `/home/jovyan/work`: всё, что вы сохраняете в Jupyter, остаётся на диске.
Содержимое `work/` не коммитится. Настройки git (имя, email) хранятся в `work/.gitconfig`.

### Fedora / SELinux

Том `work/` подключается с `:Z`, чтобы контейнер получал доступ при включённом SELinux.
Если отдельный файл пропал из списка Jupyter и в логах есть `PermissionError`, проверьте
его метку командой `ls -lZ`: файлы, созданные внешним редактором, могут получить `user_home_t`.
Для такого файла восстановите метку по доступной родительской папке:

```bash
chcon --reference=work/папка work/папка/файл.ipynb
```

Родительская папка должна иметь метку `container_file_t` с категориями текущего контейнера.
Отключать SELinux или выдавать `chmod 777` не требуется.
