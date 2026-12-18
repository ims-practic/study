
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