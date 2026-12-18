
SqlAlchemy 2.0 это одна из самых популярных Orm-библиотек для работы с базой данных postgresql, имеющая асинхронную поддержку кода.

Архитектура состоит из 3 ключевых компонентов:
1) Engine - управляет пулом соединений и подключением к бд
2) Session - единица работы с базой данных и ее таблицами
3) Orm-Моделей, описывающие столбцы таблиц через классы

Для того, чтобы описать модель таблицы к примеру с пользователями нам потребуется сделать следующие:

from datetime import datetime, date  
from decimal import Decimal  
from typing import Optional  
from sqlalchemy import String, Integer, Float, Numeric, Boolean, DateTime, Date, Text, func  
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column  
  
class Base(DeclarativeBase):  
    pass  
  
class User(Base):  
    __tablename__ = "users"  
  
    id: Mapped[int] = mapped_column(primary_key=True, autoincrement=True)  
    username: Mapped[str] = mapped_column(String(50), unique=True, nullable=False)  
    email: Mapped[str] = mapped_column(String(100), unique=True)  
    age: Mapped[int] = mapped_column(Integer, default=0)  
    balance: Mapped[Decimal] = mapped_column(Numeric(10, 2))  
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)  
    bio: Mapped[str | None] = mapped_column(Text, nullable=True)    # опциональное поле  
    created_at: Mapped[datetime] = mapped_column(DateTime, server_default=func.now())  
    updated_at: Mapped[datetime] = mapped_column(DateTime, onupdate=func.now())  
  
    def __repr__(self):  
        return f"User(id={self.id}, username='{self.username}')"

1) Импортируем необходимые библиотеки перед описанием нашей модели пользователя
2) Объявляем класс Base от которого будут наследоваться остальные модели данных.
DeclarativeBase необходим без него не получиться создать таблицы в нашей базе.
3) Объявляем класс User с наследованием родителя Base
4) __tablename__ в этом атрибуте, указываем название нашей таблицы
5) после указания названия таблицы прописываем поля которые в ней будут.
К примеру, id, username и т.д
6) Mapped это всего лишь аннотация для столбца
7) mapped_column это функция для указания параметров поля
8) primary_key это первичный ключ в таблице значение которых уникальны и не могут отсутствовать
9) autoincrement это генератор числовых id при успешном внесении записи в таблицу
10) Integer, String, Boolean и прочие это тип данных Sql.
значения поля из python типа преобразуются в sql автоматически при внесении их в таблицу.
11) default устанавливает дефолтное значение по умолчанию.


Если необходимо указать что, поле должно быть заполненным, что его значение к примеру email должно быть уникальным то, можно использовать следующие параметры:
1) nullable определяет может ли поле быть пустым или нет, по умолчанию True.
2) unique задает уникальность значение в таблице, то есть в таблице не может быть 2 идентичных записи.


После создания таблицы нам необходимо подключится к нашей базе данных.
Для этого нам потребуется создать асинхронный движок с путем к базе данных и опционально можно прописать параметры для пула соединений

from sqlalchemy.ext.asyncio import create_async_engine

engine = create_async_engine(
    "postgresql+asyncpg://user:password@localhost/mydb",
    echo=True,
    pool_size=10,
    max_overflow=20,
)

Параметр echo=True, выводит все SQL-запросы в консоль.
Полезно при откладке но в проде лучше выключать

pool_size: задает максимальное количество одновременных соединений с базой, которые будут хранится в пуле и поддерживать их в активном состоянии.
По умолчанию пул пустой, Он начнёт заполняться соединениями только после того, как приложение запросит их количество, равное pool_size

max_overflow: это параметр определяющий максимальное кол-во дополнительных соединений, которые могут быть созданы поверх базового пула при привышении количества активных соединений над pool_size. 

Когда подключимся к базе нам нужно создать в ней таблицы, для этого нам нужно использовать следующие:

import asyncio
from sqlalchemy.ext.asyncio import create_async_engine

engine = create_async_engine(DATABASE_URL, echo=True)


async def create_tables() -> None:
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)


async def drop_tables() -> None:
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)


asyncio.run(create_tables())

run_sync оборачивает синхронные вызовы метаданных в async-контекст. Это единственный способ работать с синхронными методами внутри async engine.
Base это класс от которого наследуются все модели данных наших таблиц на основе которого создаются таблицы в нашей базе.
metadata это центральный контейнер собирающий описания структуры базы данных, включающий в себя:таблицы, столбцы, связи, ограничения, первичные ключи и т.д

В дальнейшем нам потребуется работать с нашей базой и ее таблицами, вносить в них данные, обновлять, удалять и предоставлять какие либо данные.
Поэтому нужно реализовать сессию для работы с базой для дальнейшено взаимодействия с ней и ее таблицами

сессия - это объект для взаимодействия с базой данных.

Для создания асинхронной сессии делаем следующие:
from sqlalchemy.ext.asyncio import async_sessionmaker, AsyncSession

AsyncSessionLocal = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
)

async_session - асинхронная фабрика сессий
expire_on_commit=False — важная настройка. Без неё атрибуты объектов становятся недоступны после commit(), что в async-контексте вызывает ошибки при попытке обратиться к ним вне сессии.

Типичный паттерн использования сессии через контекстный менеджер:

async def get_session():
    async with AsyncSessionLocal() as session:
        yield session
    
В FastAPI это оформляется как зависимость:

from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession


async def get_db() -> AsyncSession:
    async with AsyncSessionLocal() as session:
        yield session


@app.get("/users/{user_id}")
async def get_user(user_id: int, db: AsyncSession = Depends(get_db)):
    user = await db.get(User, user_id)
    return user

Для реализации CRUD-Операций можем применять этот шаблон
# CRUD-операции
# Создание записи

async def create_user(name: str, email: str) -> User:
    async with AsyncSessionLocal() as session:
        user = User(name=name, email=email)
        session.add(user)
        await session.commit()
        await session.refresh(user)
        return user
session.refresh(user) обновляет объект из БД после commit — это нужно для получения автоматически сгенерированных значений (id, created_at).

# Чтение записи по ID
async def get_user_by_id(user_id: int) -> User | None:
    async with AsyncSessionLocal() as session:
        return await session.get(User, user_id)

session.get() — самый эффективный способ получить запись по первичному ключу. Если запись не найдена, возвращает None.

# Запросы через select
# Для сложных запросов используется select() из sqlalchemy:

from sqlalchemy import select


async def get_users(skip: int = 0, limit: int = 100) -> list[User]:
    async with AsyncSessionLocal() as session:
        result = await session.execute(
            select(User).offset(skip).limit(limit)
        )
        return list(result.scalars().all())

async def get_user_by_email(email: str) -> User | None:
    async with AsyncSessionLocal() as session:
        result = await session.execute(
            select(User).where(User.email == email)
        )
        return result.scalar_one_or_none()

scalars() извлекает первую колонку результата. scalar_one_or_none() возвращает один объект или None, но выбрасывает исключение при нескольких результатах — используйте его когда уверены в уникальности.

# Обновление записи
from sqlalchemy import update

async def update_user_name(user_id: int, new_name: str) -> User | None:
    async with AsyncSessionLocal() as session:
        user = await session.get(User, user_id)
        if user is None:
            return None
        user.name = new_name
        await session.commit()
        await session.refresh(user)
        return user

# Можно также использовать bulk-update через ORM:

async def deactivate_users(user_ids: list[int]) -> None:
    async with AsyncSessionLocal() as session:
        await session.execute(
            update(User)
            .where(User.id.in_(user_ids))
            .values(is_active=False)
        )
        await session.commit()

# Удаление записи
from sqlalchemy import delete


async def delete_user(user_id: int) -> bool:
    async with AsyncSessionLocal() as session:
        user = await session.get(User, user_id)
        if user is None:
            return False
        await session.delete(user)
        await session.commit()
        return True

Работа со связями и загрузка данных
Асинхронный режим не поддерживает lazy loading — это ключевое ограничение. Попытка обратиться к relationship без предварительной загрузки вызовет MissingGreenlet или DetachedInstanceError.

Используйте selectinload или joinedload для явной загрузки связей:

from sqlalchemy.orm import selectinload, joinedload


async def get_user_with_posts(user_id: int) -> User | None:
    async with AsyncSessionLocal() as session:
        result = await session.execute(
            select(User)
            .options(selectinload(User.posts))
            .where(User.id == user_id)
        )
        return result.scalar_one_or_none()


async def get_posts_with_authors() -> list[Post]:
    async with AsyncSessionLocal() as session:
        result = await session.execute(
            select(Post).options(joinedload(Post.author))
        )
        return list(result.unique().scalars().all())
selectinload выполняет отдельный SELECT для связанных данных — хорошо работает для one-to-many. joinedload выполняет JOIN в одном запросе — эффективнее для many-to-one.

При использовании joinedload с коллекциями вызывайте .unique() перед scalars() — JOIN дублирует строки при нескольких связанных записях.

Транзакции
SQLAlchemy автоматически управляет транзакциями в рамках сессии, но иногда нужен явный контроль:

async def transfer_data(source_id: int, target_id: int, amount: int) -> None:
    async with AsyncSessionLocal() as session:
        async with session.begin():
            source = await session.get(User, source_id)
            target = await session.get(User, target_id)

            if source is None or target is None:
                raise ValueError("User not found")

            # Логика переноса данных
            source.balance -= amount
            target.balance += amount
        # commit вызывается автоматически при выходе из session.begin()
Если внутри блока session.begin() возникает исключение, транзакция автоматически откатывается через rollback().

Работа с несколькими запросами параллельно
AsyncIO позволяет выполнять независимые запросы параллельно через asyncio.gather:

import asyncio


async def get_dashboard_data(user_id: int) -> dict:
    async with AsyncSessionLocal() as session:
        user_query = session.execute(
            select(User).where(User.id == user_id)
        )
        posts_query = session.execute(
            select(Post)
            .where(Post.author_id == user_id)
            .limit(10)
        )

        user_result, posts_result = await asyncio.gather(
            user_query, posts_query
        )

        user = user_result.scalar_one_or_none()
        posts = list(posts_result.scalars().all())

        return {"user": user, "posts": posts}
Оба запроса отправляются одновременно и ждут результата параллельно — это сокращает общее время ожидания.

Правильное закрытие движка
При завершении работы приложения движок нужно явно закрыть:

async def shutdown():
    await engine.dispose()
В FastAPI это делается через lifespan-контекст:

from contextlib import asynccontextmanager
from fastapi import FastAPI


@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield
    # Shutdown
    await engine.dispose()


app = FastAPI(lifespan=lifespan)

Типичные ошибки и как их избежать
MissingGreenlet — возникает при попытке выполнить I/O операцию вне async-контекста. Убедитесь, что все обращения к БД внутри async with сессии.

DetachedInstanceError — объект используется после закрытия сессии. Решение: expire_on_commit=False или загрузите все нужные данные внутри сессии.

SAWarning: SELECT statement has a cartesian product — при joinedload с несколькими коллекциями. Используйте selectinload для множественных связей.

Deadlock при параллельных транзакциях — при параллельном обновлении одних и тех же записей. Используйте SELECT FOR UPDATE или пересмотрите логику:

from sqlalchemy import select

result = await session.execute(
    select(User).where(User.id == user_id).with_for_update()
)
user = result.scalar_one()

Полный пример: репозиторий пользователей
Практический паттерн — вынести всю логику работы с БД в отдельный класс-репозиторий:

from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select, update, delete
from sqlalchemy.orm import selectinload


class UserRepository:
    def __init__(self, session: AsyncSession):
        self.session = session

    async def create(self, name: str, email: str) -> User:
        user = User(name=name, email=email)
        self.session.add(user)
        await self.session.flush()  # получаем id без commit
        await self.session.refresh(user)
        return user

    async def get_by_id(self, user_id: int) -> User | None:
        return await self.session.get(User, user_id)

    async def get_by_email(self, email: str) -> User | None:
        result = await self.session.execute(
            select(User).where(User.email == email)
        )
        return result.scalar_one_or_none()

    async def list_with_posts(self, limit: int = 20) -> list[User]:
        result = await self.session.execute(
            select(User)
            .options(selectinload(User.posts))
            .limit(limit)
        )
        return list(result.scalars().all())

    async def update_name(self, user_id: int, new_name: str) -> User | None:
        user = await self.get_by_id(user_id)
        if user is None:
            return None
        user.name = new_name
        return user

    async def delete(self, user_id: int) -> bool:
        user = await self.get_by_id(user_id)
        if user is None:
            return False
        await self.session.delete(user)
        return True


# Использование
async def example():
    async with AsyncSessionLocal() as session:
        async with session.begin():
            repo = UserRepository(session)
            user = await repo.create("Иван", "ivan@example.com")
            print(f"Создан пользователь: {user.id}")
flush() отправляет SQL в БД в рамках текущей транзакции без фиксации — это позволяет получить сгенерированный id и использовать его в других операциях до commit.

Итог
SQLAlchemy 2.0 async предоставляет мощный инструментарий для неблокирующей работы с базами данных. Ключевые моменты:

Используйте create_async_engine с async-драйвером (asyncpg, aiosqlite)
Всегда явно загружайте связи через selectinload или joinedload — lazy loading не работает в async
Устанавливайте expire_on_commit=False для AsyncSession
Паттерн репозитория помогает организовать код и упрощает тестирование
Закрывайте движок через engine.dispose() при остановке приложения