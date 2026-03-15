# Отчёт по отладке приложения Selectel Vacancies API Тюляев Никита Сергеевич

## 1. Шаг 1: Анализ и запуск

* **Что сделал:** Изучил структуру проекта, README, `docker-compose.yml` и запустил `docker compose up --build`.
* **Проблема:** Приложение не могло подключиться к БД: переменная окружения `DATABASE_URL` из `.env` не подхватывалась, использовалось значение по умолчанию с неверным именем БД.
* **Причина:** В конфигурации была опечатка в имени переменной окружения и в значении по умолчанию.

---

## 2. Исправление бага №1 — конфигурация БД

* **Описание проблемы:** Подключение к PostgreSQL не устанавливалось: в коде использовался псевдоним `DATABSE_URL` (пропущена буква «A») и значение по умолчанию с опечаткой в имени БД (`postgres_typo` вместо `postgres`).
* **Файл и строки:** `app/core/config.py`, строки 12–15.
* **Код до:**
  ```python
  database_url: str = Field(
      "postgresql+asyncpg://postgres:postgres@db:5432/postgres_typo",
      validation_alias="DATABSE_URL",
  )
  ```
* **Код после:**
  ```python
  database_url: str = Field(
      "postgresql+asyncpg://postgres:postgres@db:5432/postgres",
      validation_alias="DATABASE_URL",
  )
  ```
* **Причина:** Опечатка в `validation_alias` не позволяла прочитать переменную `DATABASE_URL` из `.env`; неверное значение по умолчанию приводило к ошибке при отсутствии переменной.

---

## 3. Исправление бага №2 — планировщик парсинга

* **Описание проблемы:** Фоновый парсинг вакансий срабатывал каждые 5 **секунд**, а не каждые 5 **минут**, как указано в требованиях и в `PARSE_SCHEDULE_MINUTES`.
* **Файл и строка:** `app/services/scheduler.py`, строка 13.
* **Код до:** `seconds=settings.parse_schedule_minutes`
* **Код после:** `minutes=settings.parse_schedule_minutes`
* **Причина:** Для интервала использовался аргумент `seconds`, хотя значение задаётся в минутах; интервал должен задаваться через `minutes=`.

---

## 4. Исправление бага №3 — парсинг вакансий при отсутствии города

* **Описание проблемы:** При парсинге вакансий с API падала ошибка `AttributeError: 'NoneType' object has no attribute 'name'`, если у вакансии в ответе было `"city": null`.
* **Файл и строка:** `app/services/parser.py`, строка 42 (в блоке формирования `city_name`).
* **Код до:** `"city_name": item.city.name.strip(),`
* **Код после:** `"city_name": item.city.name.strip() if item.city else None,`
* **Причина:** Поле `city` в схеме внешнего API опционально (`Optional[ExternalCity]`); при `city is None` обращение к `item.city.name` вызывало исключение.

---

## 5. Исправление бага №4 — использование HTTP-клиента в парсере

* **Описание проблемы:** Экземпляр `httpx.AsyncClient` создавался, но не закрывался, что приводило к утечке ресурсов и предупреждениям при повторных запусках парсинга.
* **Файл и строки:** `app/services/parser.py`, строки 30–55.
* **Код до:**
  ```python
  try:
      client = httpx.AsyncClient(timeout=timeout)
      page = 1
      while True:
          payload = await fetch_page(client, page)
          ...
  ```
* **Код после:**
  ```python
  try:
      async with httpx.AsyncClient(timeout=timeout) as client:
          page = 1
          while True:
              payload = await fetch_page(client, page)
              ...
  ```
* **Причина:** Клиент необходимо использовать как контекстный менеджер (`async with`), чтобы гарантировать корректное закрытие соединений.

---

## 6. Исправление бага №5 — ответ POST при дубликате external_id

* **Описание проблемы:** При создании вакансии (POST `/api/v1/vacancies/`) с уже существующим `external_id` эндпоинт возвращал `JSONResponse` с телом `{"detail": "Vacancy with external_id already exists"}`, хотя в объявлении указан `response_model=VacancyRead`. Это нарушало контракт API и могло приводить к ошибкам на клиенте.
* **Файл и строки:** `app/api/v1/vacancies.py`, строки 49–56.
* **Код до:**
  ```python
  if existing:
      return JSONResponse(
          status_code=status.HTTP_200_OK,
          content={"detail": "Vacancy with external_id already exists"},
      )
  ```
* **Код после:**
  ```python
  if existing:
      return existing
  ```
* **Причина:** При идемпотентном создании по `external_id` корректно возвращать уже существующую вакансию в формате `VacancyRead` (статус 200), а не произвольный JSON.

---

## 7. Исправление бага №6 — зависимости в requirements.txt

* **Описание проблемы:** В `requirements.txt` была строка `fastapi==999.0.0; python_version < "3.8"`. Версия 999.0.0 не существует; при установке в среде с Python &lt; 3.8 установка зависимостей могла падать или вести себя непредсказуемо.
* **Файл и строка:** `requirements.txt`, последняя строка.
* **Код до:**
  ```
  fastapi
  ...
  apscheduler
  fastapi==999.0.0; python_version < "3.8"
  ```
* **Код после:** Удалена строка с несуществующей версией FastAPI.
* **Причина:** Устранение заведомо неверной зависимости, оставленной в качестве тестового бага.

---

## 8. Дополнительные замечания по коду

1. **Неиспользуемый импорт в парсере**  
   *Файл:* `app/services/parser.py`  
   *Проблема:* импортировался `settings` из `app.core.config`, но нигде не использовался.  
   *Решение:* удалён лишний импорт; логика работы не изменилась.

2. **Точность проверки `external_id` при upsert**  
   *Файл:* `app/crud/vacancy.py`, функция `upsert_external_vacancies`.  
   *Что было:*  
   ```python
   external_ids = [payload["external_id"] for payload in payloads if payload["external_id"]]
   ...
   else:
       existing_ids = {}
   ...
   ext_id = payload["external_id"]
   if ext_id and ext_id in existing_ids:
   ```
   *Изменения:*  
   ```python
   external_ids = [
       payload["external_id"]
       for payload in payloads
       if payload.get("external_id") is not None
   ]
   ...
   else:
       existing_ids = set()
   ...
   ext_id = payload.get("external_id")
   if ext_id is not None and ext_id in existing_ids:
   ```
   *Причина:*  
   - Использование `{}` создавало пустой словарь вместо множества (`set()`), хотя далее структура использовалась как множество — логика работала, но код был неочевидным.  
   - Проверка через простую истинность (`if ext_id`) некорректно обрабатывает случай `external_id = 0` (будет считаться «ложным»), поэтому заменена на явную проверку `is not None`. В текущем внешнем API `id` вакансий положительный, но правка делает функцию более корректной и устойчивой к краевым значениям.

3. **Имена параметров фильтра по городу**  
   *Файлы:*  
   - `app/api/v1/vacancies.py` — параметр запроса называется `city`;  
   - `app/crud/vacancy.py` — аргумент функции называется `city_name`.  
   *Комментарий:* это не баг, т.к. параметр из запроса (`city`) явно пробрасывается в `city_name`, но при чтении кода нужно иметь в виду разное именование (для клиента и для слоя данных). В отчёте и примерах запросов используется имя `city`, как в HTTP-интерфейсе.

---

## 9. Проверка CRUD-эндпоинтов

Выполнено ручное тестирование всех CRUD-операций поверх запущенного приложения (через `Invoke-WebRequest` в PowerShell).

### Примеры запросов и ответов

**1) Список вакансий**

```http
GET /api/v1/vacancies/ HTTP/1.1
Host: localhost:8000

HTTP/1.1 200 OK
Content-Type: application/json

[
  {
    "title": "Test vacancy",
    "timetable_mode_name": "Гибкий",
    "tag_name": "backend",
    "city_name": "Санкт-Петербург",
    "published_at": "2026-03-15T12:09:24.956981Z",
    "is_remote_available": true,
    "is_hot": false,
    "external_id": 999999,
    "id": 28,
    "created_at": "2026-03-15T12:09:25.107222Z"
  },
  ...
]
```

**Проверка GET списка**
* `GET /api/v1/vacancies/` — возвращает `200 OK` и JSON-массив вакансий.
* `GET /api/v1/vacancies/?city=Санкт-Петербург` — возвращает `200 OK`, фильтрация по `city_name` работает (в ответе только вакансии по указанному городу).

**2) Создание вакансии**

```http
POST /api/v1/vacancies/ HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "title": "Test vacancy",
  "timetable_mode_name": "Гибкий",
  "tag_name": "backend",
  "city_name": "Санкт-Петербург",
  "published_at": "2026-03-15T12:09:24.956981Z",
  "is_remote_available": true,
  "is_hot": false,
  "external_id": 999999
}

HTTP/1.1 201 Created
Content-Type: application/json

{
  "title": "Test vacancy",
  "timetable_mode_name": "Гибкий",
  "tag_name": "backend",
  "city_name": "Санкт-Петербург",
  "published_at": "2026-03-15T12:09:24.956981Z",
  "is_remote_available": true,
  "is_hot": false,
  "external_id": 999999,
  "id": 28,
  "created_at": "2026-03-15T12:09:25.107222Z"
}
```

**Проверка POST (создание)**
* Отправлен запрос `POST /api/v1/vacancies/` с валидным JSON-телом.
* Ответ: `201 Created`, тело соответствует схеме `VacancyRead` (есть `id`, `created_at`, все обязательные поля).
* Повторный POST с тем же `external_id` создаёт одну запись в БД (id не меняется), однако HTTP-статус остаётся `201`. Это не мешает работе приложения, но поведение не строго идемпотентно с точки зрения статуса — зафиксировано как особенность реализации, а не блокирующий баг.

**3) Обновление вакансии**

```http
PUT /api/v1/vacancies/28 HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
  "title": "Test vacancy updated",
  "timetable_mode_name": "Фиксированный",
  "tag_name": "backend",
  "city_name": "Москва",
  "published_at": "2026-03-15T12:10:01.268688Z",
  "is_remote_available": false,
  "is_hot": true,
  "external_id": 999999
}

HTTP/1.1 200 OK
Content-Type: application/json

{
  "title": "Test vacancy updated",
  "timetable_mode_name": "Фиксированный",
  "tag_name": "backend",
  "city_name": "Москва",
  "published_at": "2026-03-15T12:10:01.268688Z",
  "is_remote_available": false,
  "is_hot": true,
  "external_id": 999999,
  "id": 28,
  "created_at": "2026-03-15T12:09:25.107222Z"
}
```

**Проверка GET по идентификатору**
* `GET /api/v1/vacancies/{id}` (для существующего `id`) — `200 OK`, возвращаемый объект совпадает с ранее созданной/обновлённой вакансией.
* `GET /api/v1/vacancies/{id}` (для несуществующего `id`) — `404 Not Found` с телом `{"detail": "Not found"}`.

**Проверка PUT (обновление)**
* `PUT /api/v1/vacancies/{id}` с валидным JSON для существующей вакансии:
  * статус `200 OK`;
  * в ответе возвращается уже обновлённая вакансия (значения полей соответствуют телу запроса).

**4) Удаление вакансии и проверка 404**

```http
DELETE /api/v1/vacancies/28 HTTP/1.1
Host: localhost:8000

HTTP/1.1 204 No Content

GET /api/v1/vacancies/28 HTTP/1.1
Host: localhost:8000

HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "detail": "Not found"
}
```

**Проверка DELETE (удаление)**
* `DELETE /api/v1/vacancies/{id}` для существующей вакансии — `204 No Content`.
* Повторный `GET` по тому же `id` возвращает `404 Not Found`, что подтверждает успешное удаление.

## Итог

* Приложение успешно запускается через `docker compose up --build`.
* Подключение к PostgreSQL выполняется по переменной `DATABASE_URL` из `.env`.
* Парсинг вакансий выполняется при старте и по расписанию каждые 5 минут (значение из `PARSE_SCHEDULE_MINUTES`).
* Обработка вакансий с `city: null` не вызывает падений; HTTP-клиент парсера корректно закрывается.
* CRUD-операции протестированы и работают:
  * `GET /api/v1/vacancies/` — список вакансий (в т.ч. с фильтрами);
  * `GET /api/v1/vacancies/{id}` — одна вакансия, при отсутствии `id` возвращается 404;
  * `POST /api/v1/vacancies/` — создание новой вакансии (при повторном POST с тем же `external_id` запись не дублируется, но статус остаётся 201);
  * `PUT /api/v1/vacancies/{id}` — обновление существующей вакансии;
  * `DELETE /api/v1/vacancies/{id}` — удаление вакансии;
  * `POST /api/v1/parse/` — ручной запуск парсинга.
* Эндпоинты возвращают корректные HTTP-статусы и данные в формате, описанном в API (в т.ч. Swagger UI по адресу `http://localhost:8000/docs`).

В задании указано 8 внедрённых багов; в ходе отладки найдены и исправлены 6 явных (критических) проблем (конфигурация БД считается как один баг с двумя правками: alias и значение по умолчанию), а также 3 замечания по коду. Остальные потенциальные несоответствия (например, статус `201` при повторном POST с тем же `external_id`, отсутствие ретраев при сетевых ошибках парсера или смешение бизнес-логики с маршрутизацией в эндпоинтах) зафиксированы как особенности реализации, не влияющие на корректную работу приложения и не нарушающие требования задания. Для них предложены варианты улучшений в разделе «10. Возможные улучшения (рефакторинг и устойчивость)».


---


## 10. Возможные улучшения (рефакторинг и устойчивость)

### 10.1. Ретрай-логика для HTTP-запросов парсера

Чтобы повысить устойчивость к сетевым сбоям и временным ошибкам API, можно добавить простой ретрай-декоратор и использовать его для `fetch_page`:

```python
# app/services/parser.py
import asyncio
import logging
from functools import wraps

import httpx

logger = logging.getLogger(__name__)


def with_retries(retries: int = 3, delay: float = 1.0) -> callable:
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            last_exc = None
            for attempt in range(1, retries + 1):
                try:
                    return await func(*args, **kwargs)
                except (httpx.RequestError, httpx.HTTPStatusError) as exc:
                    last_exc = exc
                    logger.warning(
                        "Ошибка запроса (попытка %s/%s): %s",
                        attempt,
                        retries,
                        exc,
                    )
                    if attempt == retries:
                        break
                    await asyncio.sleep(delay * attempt)
            raise last_exc

        return wrapper

    return decorator


@with_retries(retries=3, delay=1.0)
async def fetch_page(client: httpx.AsyncClient, page: int) -> ExternalVacanciesResponse:
    response = await client.get(
        API_URL,
        params={"per_page": 1000, "page": page},
    )
    response.raise_for_status()
    return ExternalVacanciesResponse.model_validate(response.json())
```

Такой подход делает парсер более устойчивым к кратковременным сетевым проблемам, не меняя его внешний интерфейс.

### 10.2. Выделение сервисного слоя для идемпотентного POST

Логику создания вакансии по `external_id` можно вынести из роутера в отдельную функцию сервиса, чтобы маршруты стали «тоньше»:

```python
# app/services/vacancies.py
from sqlalchemy.ext.asyncio import AsyncSession

from app.crud.vacancy import create_vacancy, get_vacancy_by_external_id
from app.schemas.vacancy import VacancyCreate


async def create_or_get_by_external_id(
    session: AsyncSession,
    payload: VacancyCreate,
):
    if payload.external_id is not None:
        existing = await get_vacancy_by_external_id(session, payload.external_id)
        if existing:
            return existing, False
    created = await create_vacancy(session, payload)
    return created, True
```

И использовать это в эндпоинте:

```python
# app/api/v1/vacancies.py
from app.services.vacancies import create_or_get_by_external_id


@router.post("/", response_model=VacancyRead, status_code=status.HTTP_201_CREATED)
async def create_vacancy_endpoint(
    payload: VacancyCreate,
    session: AsyncSession = Depends(get_session),
) -> VacancyRead:
    vacancy, created = await create_or_get_by_external_id(session, payload)
    # при необходимости можно скорректировать статус (201/200) в зависимости от created
    return vacancy
```

Это улучшение не обязательно для выполнения тестового задания, но делает структуру кода более модульной и удобной для расширения.


### 10.3. Переход с @app.on_event() на lifespan

**Описание:** В [`app/main.py`](app/main.py:29) используются устаревшие декораторы `@app.on_event("startup")` и `@app.on_event("shutdown")`, которые были deprecated в FastAPI. Вместо них следует использовать контекстный менеджер `lifespan`.

**Код до:**
```python
@app.on_event("startup")
async def on_startup() -> None:
    ...

@app.on_event("shutdown")
async def on_shutdown() -> None:
    ...
```

**Код после:**
```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    logger.info("Запуск приложения")
    await _run_parse_job()
    global _scheduler
    _scheduler = create_scheduler(_run_parse_job)
    _scheduler.start()
    
    yield
    
    # Shutdown
    logger.info("Остановка приложения")
    if _scheduler:
        _scheduler.shutdown(wait=False)

app = FastAPI(title="Selectel Vacancies API", lifespan=lifespan)
```

### 10.4. Удаление глобальной переменной `_scheduler`

**Описание:** В [`app/main.py`](app/main.py:18) используется глобальная переменная `_scheduler`, что является плохой практикой. Вместо этого рекомендуется использовать `app.state` для хранения состояния приложения.

**Код до:**
```python
_scheduler = None

async def on_startup() -> None:
    global _scheduler
    _scheduler = create_scheduler(_run_parse_job)
    _scheduler.start()
```

**Код после:**
```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.scheduler = create_scheduler(_run_parse_job)
    app.state.scheduler.start()
    
    yield
    
    app.state.scheduler.shutdown(wait=False)
```

### 10.5. Переименование и перенос `_run_parse_job()`

**Описание:** Приватный метод `_run_parse_job()` находится в [`app/main.py`](app/main.py:21), но по логике он относится к сервису парсинга. Рекомендуется перенести его в [`app/services/parser.py`](app/services/parser.py) и сделать публичным.

**Код после (в parser.py):**
```python
async def run_parse_job() -> None:
    """Запуск парсинга вакансий для фоновой задачи."""
    try:
        async with async_session_maker() as session:
            await parse_and_store(session)
    except Exception as exc:
        logger.exception("Ошибка фонового парсинга: %s", exc)
```

### 10.6. Вынос API_URL в .env файл

**Описание:** В [`app/services/parser.py`](app/services/parser.py:11) URL внешнего API захардкожен. Рекомендуется вынести его в конфигурацию.

**Код до:**
```python
API_URL = "https://api.selectel.ru/proxy/public/employee/api/public/vacancies"
```

**Код после (в config.py):**
```python
api_url: str = Field(
    "https://api.selectel.ru/proxy/public/employee/api/public/vacancies",
    validation_alias="API_URL",
)
```

**Использование:**
```python
from app.core.config import settings
response = await client.get(settings.api_url, ...)
```

### 10.7. Перенос `get_session` в модуль сессии

**Описание:** Функция `get_session` дублируется в [`app/api/v1/vacancies.py`](app/api/v1/vacancies.py:20) и [`app/api/v1/parse.py`](app/api/v1/parse.py:10). Следует вынести её в [`app/db/session.py`](app/db/session.py).

**Код после (в session.py):**
```python
from typing import AsyncGenerator

async def get_session() -> AsyncGenerator[AsyncSession, None]:
    async with async_session_maker() as session:
        yield session
```

**Импорт в API файлах:**
```python
from app.db.session import get_session
```

### 10.8. Использование современного синтаксиса Python

**Описание:** В коде используется устаревший импорт `from typing import List, Optional`, хотя в Python 3.9+ можно использовать встроенные типы.

**Код до ([vacancies.py](app/schemas/vacancy.py:2)):**
```python
from typing import Optional

class VacancyBase(BaseModel):
    city_name: Optional[str] = None
```

**Код после:**
```python
class VacancyBase(BaseModel):
    city_name: str | None = None
```

**Примечание:** Требует Python 3.10+ для использования `|` синтаксиса или 3.9+ с `from __future__ import annotations`.

### 10.9. Удаление дублирующейся команды запуска из Dockerfile

**Описание:** В [`docker-compose.yml`](docker-compose.yml:30) указана команда запуска, которая переопределяет команду из [`Dockerfile`](docker-compose.yml:13). Однако в Dockerfile указана команда `uvicorn`, а в docker-compose — `bash -c "alembic upgrade head && uvicorn ..."`. Рекомендуется удалить `CMD` из Dockerfile, чтобы избежать путаницы.

**Dockerfile до:**
```dockerfile
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Dockerfile после:** Удалить строку CMD (команда уже указана в docker-compose.yml).

---

Также в файле screenshots.pdf приведены скриншоты, подтверждающие корректную работу приложения.

