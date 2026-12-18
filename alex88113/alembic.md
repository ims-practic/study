Alembic – стандартный инструмент миграций для SQlAlchemy 2.0, фиксирующий изменения схемы и воспроизводит ее на окружениях.

Base.metadata.create_all(engine) решает задачу "создать то, чего нет", но не решает задачу "эволюция схемы"

Alembic нужен для того, чтобы:
•	требуется изменять существующие таблицы без потери данных (ALTER TABLE);
•	нужна история изменений и воспроизводимость на dev/stage/prod;
•	нужны откаты (не всегда безопасны, но должны быть управляемы);
•	требуется совместная работа: конфликтующие изменения, ветки, мерджи.

Цель: Alembic должен "видеть" Base.metadata, чтобы --autogenerate сравнивал модели и БД.
Base это родительский класс от которого, будут наследоватся все дочерние классы с таблицами и столбцами.
Следовательно Alembic получить все таблицы и метаданные об описанных Orm-Моделях через Base и на их основе создаст схему базы данных.

Для его установки потребуется:


Если через pip:
Pip install alembic
Alembic init alembic
Если через uv:
Uv pip install alembic
Uv alembic

После этого должны появится:
Alembic.ini – config
Папкa alembic с env.py и versions/ вот в ней обитают миграции
--------------------------------------------------------------------------------------
Предположим структура:
app/
  db/
    base.py # Base
    engine.py # engine (опционально)
  models/
    user.py
    book.py
alembic/
  env.py
app/db/base.py
--------------------------------------------------------------------------------------

from sqlalchemy.orm import DeclarativeBase


class Base(DeclarativeBase):
    pass

Пример модели app/models/user.py

from sqlalchemy import String
from sqlalchemy.orm import Mapped, mapped_column
from app.db.base import Base

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(320), nullable=False, unique=True)
Важно: чтобы таблицы реально попали в Base.metadata, модуль с моделями должен быть импортирован (иначе классы не зарегистрируются).
Настройка alembic/env.py: URL из окружения и target_metadata
Критичная практика: строка подключения не хранится в репозитории как "реальный пароль". Обычно берётся из переменной окружения DATABASE_URL.
Фрагмент типового alembic/env.py (синхронный SQLAlchemy):
from __future__ import annotations

import os
from logging.config import fileConfig

from alembic import context
from sqlalchemy import engine_from_config, pool

from app.db.base import Base

# ВАЖНО: импорт моделей, чтобы они зарегистрировали таблицы в metadata
import app.models.user # noqa: F401

config = context.config

if config.config_file_name is not None:
    fileConfig(config.config_file_name)

target_metadata = Base.metadata


def get_database_url() -> str:
    url = os.getenv("DATABASE_URL")
    if not url:
        # безопасный дефолт только для локальной разработки
        url = "sqlite:///./app.db"
    return url


def run_migrations_offline() -> None:
    """Генерация SQL без подключения к БД."""
    context.configure(
        url=get_database_url(),
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
        compare_type=True,
        compare_server_default=True,
    )

    with context.begin_transaction():
        context.run_migrations()


def run_migrations_online() -> None:
    """Обычный режим с подключением к БД."""
    configuration = config.get_section(config.config_ini_section) or {}
    configuration["sqlalchemy.url"] = get_database_url()

    connectable = engine_from_config(
        configuration,
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    with connectable.connect() as connection:
        context.configure(
            connection=connection,
            target_metadata=target_metadata,
            compare_type=True,
            compare_server_default=True,
        )

        with context.begin_transaction():
            context.run_migrations()


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
Что здесь важно:
•	target_metadata = Base.metadata - основа автогенерации. Alembic autogenerate
•	compare_type=True и compare_server_default=True делают автогенерацию внимательнее к изменениям типов и server_default (не всегда идеально, но полезно). Autogenerate configuration
•	импорт app.models... обязателен, иначе "пустая metadata" и миграция будет неправильной.
Предположим структура:
app/
  db/
    base.py # Base
    engine.py # engine (опционально)
  models/
    user.py
    book.py
alembic/
  env.py
app/db/base.py

from sqlalchemy.orm import DeclarativeBase

class Base(DeclarativeBase):
    pass
Пример модели app/models/user.py
from sqlalchemy import String
from sqlalchemy.orm import Mapped, mapped_column
from app.db.base import Base

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(320), nullable=False, unique=True)

Важно: чтобы таблицы реально попали в Base.metadata, модуль с моделями должен быть импортирован (иначе классы не зарегистрируются).
Настройка alembic/env.py: URL из окружения и target_metadata
Критичная практика: строка подключения не хранится в репозитории как "реальный пароль". Обычно берётся из переменной окружения DATABASE_URL.
Фрагмент типового alembic/env.py (синхронный SQLAlchemy):
from __future__ import annotations

import os
from logging.config import fileConfig

from alembic import context
from sqlalchemy import engine_from_config, pool

from app.db.base import Base

# ВАЖНО: импорт моделей, чтобы они зарегистрировали таблицы в metadata
import app.models.user # noqa: F401

config = context.config

if config.config_file_name is not None:
    fileConfig(config.config_file_name)

target_metadata = Base.metadata


def get_database_url() -> str:
    url = os.getenv("DATABASE_URL")
    if not url:
        # безопасный дефолт только для локальной разработки
        url = "sqlite:///./app.db"
    return url


def run_migrations_offline() -> None:
    """Генерация SQL без подключения к БД."""
    context.configure(
        url=get_database_url(),
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
        compare_type=True,
        compare_server_default=True,
    )

    with context.begin_transaction():
        context.run_migrations()


def run_migrations_online() -> None:
    """Обычный режим с подключением к БД."""
    configuration = config.get_section(config.config_ini_section) or {}
    configuration["sqlalchemy.url"] = get_database_url()

    connectable = engine_from_config(
        configuration,
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    with connectable.connect() as connection:
        context.configure(
            connection=connection,
            target_metadata=target_metadata,
            compare_type=True,
            compare_server_default=True,
        )

        with context.begin_transaction():
            context.run_migrations()


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
Что здесь важно:
•	target_metadata = Base.metadata - основа автогенерации. Alembic autogenerate
•	compare_type=True и compare_server_default=True делают автогенерацию внимательнее к изменениям типов и server_default (не всегда идеально, но полезно). Autogenerate configuration
•	импорт app.models... обязателен, иначе "пустая metadata" и миграция будет неправильной.
Рабочий процесс создания миграций:
alembic revision --autogenerate -m "create users table"
Применить миграции:
alembic upgrade head
Откатить на одну миграцию назад:
alembic downgrade -1
Посмотреть текущую ревизию БД:
alembic current
История:
alembic history
Документация команд: Alembic Command Reference.
Как читать и править автосгенерированную миграцию
Файл в alembic/versions/<rev>_<msg>.py обычно содержит:
•	идентификаторы revision, down_revision;
•	функции upgrade() и downgrade();
•	операции op.create_table, op.add_column, op.create_index, и т.д

Индексы и долгие операции: особенности PostgreSQL
Для PostgreSQL CREATE INDEX CONCURRENTLY нельзя выполнять внутри транзакции. В Alembic для таких случаев используют autocommit_block().

SQLite и "batch mode" для ALTER TABLE
SQLite исторически ограничен в ALTER TABLE (многие операции требуют "пересоздать таблицу"). Alembic предоставляет batch_alter_table для безопасной трансформации. Alembic batch mode

Окружения и конфиги: dev/stage/prod
Рабочие подходы:
1.	DATABASE_URL из окружения + один и тот же env.py
o	dev/stage/prod различаются переменными окружения.
2.	Несколько ini-файлов (реже)
o	например, alembic-dev.ini, alembic-prod.ini, но нужно следить за дрейфом конфигов.
3.	Отдельные базы/схемы и политики прав доступа
o	миграции запускаются под отдельной ролью "schema migrator".
Практические советы эксплуатации:
•	Миграции в CI: поднимается чистая БД, выполняется alembic upgrade head, затем запускаются тесты.
•	Для предотвращения "забытых миграций": проверка, что head существует и рабочая схема соответствует моделям (обычно через --autogenerate в dry-run и проверку, что дифф пустой, но подход зависит от процесса команды). Документация автогенерации: Alembic autogenerate
Ветки и мерджи ревизий
При параллельной разработке могут появиться две миграции с одинаковым down_revision. Тогда создаётся merge revision:
alembic merge -m "merge branches" <rev1> <rev2>
Документация: Branches and Merge Points.
Чек-лист best practices для продакшена
•	Каждое изменение схемы - отдельная миграция, применяемая через alembic upgrade head.
•	Автогенерация всегда проверяется вручную: типы, nullable, индексы, имена constraints.
•	Для больших таблиц: изменения в несколько фаз (expand/backfill/contract).
•	Имена индексов/constraints стабилизируются через naming_convention.
•	Долгие операции (особенно индексы) проектируются под конкретную СУБД: в PostgreSQL часто нужен CONCURRENTLY и autocommit_block().
•	Откаты (downgrade) полезны как инструмент разработки, но в продакшене часто опасны; предпочтительнее "вперёд исправлением" (зависит от политики).
•	Миграции должны быть идемпотентны там, где это уместно (if exists, проверки), но без маскировки реальных ошибок (компромисс).

