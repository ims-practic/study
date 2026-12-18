Примеры того, как будут выглядеть таблицы и их столбцы в нашей базе

1. Схема БД

CREATE TABLE equipment (
    equipment_id    SERIAL PRIMARY KEY,
    name            VARCHAR(100) NOT NULL,
    equipment_type  VARCHAR(50) NOT NULL,        -- turbine / generator / circulation_pump /
                                                 -- heat_exchanger / cooling_system / steam_generator
    commissioned_at DATE,
    is_running      BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE sensor_emulator (
    emulator_id        SERIAL PRIMARY KEY,
    name               VARCHAR(100) NOT NULL,
    interval_ms        INTEGER NOT NULL CHECK (interval_ms > 0),
   failure_probability NUMERIC(5,4) NOT NULL CHECK (failure_probability BETWEEN 0 AND 1),
    is_active          BOOLEAN NOT NULL DEFAULT TRUE,
    started_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE sensor (
    sensor_id       SERIAL PRIMARY KEY,
    equipment_id    INTEGER NOT NULL REFERENCES equipment(equipment_id) ON DELETE CASCADE,
    emulator_id     INTEGER NOT NULL REFERENCES sensor_emulator(emulator_id) ON DELETE CASCADE,
    sensor_type     VARCHAR(30) NOT NULL CHECK (sensor_type IN (
                        'temperature', 'vibration', 'rotation_speed', 'voltage',
                        'frequency', 'pressure', 'water_flow', 'water_level')),
    unit            VARCHAR(20) NOT NULL,
    threshold_value NUMERIC(12,4),               -- порог аномалии, можно задать позже
    is_virtual      BOOLEAN NOT NULL DEFAULT TRUE,
    UNIQUE (equipment_id, sensor_type)           -- один датчик каждого типа на единицу оборудования
);

CREATE TABLE allowed_sensor_types (
    equipment_type VARCHAR(50) NOT NULL,
    sensor_type    VARCHAR(30) NOT NULL,
    min_value      NUMERIC(12,4),
    max_value      NUMERIC(12,4),
    PRIMARY KEY (equipment_type, sensor_type)
);

CREATE TABLE reading (
    reading_id  BIGSERIAL PRIMARY KEY,
    sensor_id   INTEGER NOT NULL REFERENCES sensor(sensor_id) ON DELETE CASCADE,
    value       NUMERIC(15,6) NOT NULL,
    unit        VARCHAR(20) NOT NULL,
    recorded_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    is_anomaly  BOOLEAN NOT NULL DEFAULT FALSE
);

CREATE INDEX idx_sensor_equipment ON sensor(equipment_id);
CREATE INDEX idx_sensor_emulator  ON sensor(emulator_id);
CREATE INDEX idx_reading_sensor   ON reading(sensor_id, recorded_at);
CREATE INDEX idx_reading_anomaly  ON reading(is_anomaly) WHERE is_anomaly;

2. Заполнение данными

INSERT INTO equipment (name, equipment_type) VALUES
    ('Паровая турбина',       'turbine'),
    ('Электрический генератор','generator'),
    ('Циркуляционный насос',  'circulation_pump'),
    ('Теплообменник',         'heat_exchanger'),
    ('Система охлаждения',    'cooling_system'),
    ('Парогенератор',         'steam_generator');

INSERT INTO allowed_sensor_types (equipment_type, sensor_type, min_value, max_value) VALUES
    ('turbine',          'temperature',    20,   600),
    ('turbine',          'vibration',      0,    11.2),
    ('turbine',          'rotation_speed', 0,    3600),
    ('generator',        'temperature',    20,   150),
    ('generator',        'voltage',        0,    27000),
    ('generator',        'frequency',      49,   51),
    ('circulation_pump', 'pressure',       0,    25),
    ('circulation_pump', 'temperature',    0,    120),
    ('circulation_pump', 'vibration',      0,    7.1),
    ('heat_exchanger',   'temperature',    0,    300),
    ('heat_exchanger',   'pressure',       0,    40),
    ('cooling_system',   'temperature',    0,    60),
    ('cooling_system',   'pressure',       0,    10),
    ('cooling_system',   'water_flow',     0,    2000),
    ('steam_generator',  'temperature',    0,    550),
    ('steam_generator',  'pressure',       0,    140),
    ('steam_generator',  'water_level',    0,    1000);

INSERT INTO sensor_emulator (name, interval_ms, failure_probability) VALUES
    ('Эмулятор термодатчиков',      1000, 0.0100),
    ('Эмулятор вибродатчиков',      500,  0.0500),
    ('Эмулятор датчиков давления',  500,  0.0300),
    ('Эмулятор электропараметров',  1000, 0.0200),
    ('Эмулятор датчиков расхода',   500,  0.0100);

-- Датчики создаём сразу для всего оборудования из справочника:
-- какой тип датчика допустим на каком оборудовании — берём из allowed_sensor_types,
-- а эмулятор подбираем по типу датчика. Никаких ручных INSERT на каждую турбину.
INSERT INTO sensor (equipment_id, emulator_id, sensor_type, unit, threshold_value, is_virtual)
SELECT e.equipment_id,
       em.emulator_id,
       a.sensor_type,
       u.unit,
       NULL,
       TRUE
FROM equipment e
JOIN allowed_sensor_types a
     ON a.equipment_type = e.equipment_type
JOIN (VALUES
        ('temperature',    '°C'),
        ('vibration',      'мм/с'),
        ('rotation_speed', 'об/мин'),
        ('voltage',        'В'),
        ('frequency',      'Гц'),
        ('pressure',       'бар'),
        ('water_flow',     'м³/ч'),
        ('water_level',    'мм')
     ) AS u(sensor_type, unit)
     ON u.sensor_type = a.sensor_type
JOIN sensor_emulator em
     ON em.is_active = TRUE
    AND em.name = CASE a.sensor_type
                      WHEN 'temperature'    THEN 'Эмулятор термодатчиков'
                      WHEN 'vibration'      THEN 'Эмулятор вибродатчиков'
                      WHEN 'pressure'       THEN 'Эмулятор датчиков давления'
                      WHEN 'water_flow'     THEN 'Эмулятор датчиков расхода'
                      WHEN 'water_level'    THEN 'Эмулятор датчиков расхода'
                      ELSE 'Эмулятор электропараметров'   -- voltage, frequency, rotation_speed
                  END;



-- Все датчики по каждой единице оборудования
SELECT e.name AS equipment, s.sensor_type, s.unit
FROM equipment e
JOIN sensor s ON s.equipment_id = e.equipment_id
ORDER BY e.equipment_id, s.sensor_type;
3. Типовые запросы 
-- Проверка соответствия схеме: пустой результат = лишних датчиков нет
SELECT s.sensor_id, e.name AS equipment, s.sensor_type
FROM sensor s
JOIN equipment e ON e.equipment_id = s.equipment_id
LEFT JOIN allowed_sensor_types a
       ON a.equipment_type = e.equipment_type
      AND a.sensor_type = s.sensor_type
WHERE a.equipment_type IS NULL;

-- Последние показания по каждому датчику
-- DISTINCT ON берёт одну строку на датчик, ORDER BY ... DESC выбирает самую свежую
SELECT DISTINCT ON (s.sensor_id)
       e.name AS equipment,
       s.sensor_type,
       r.value,
       r.unit,
       r.recorded_at
FROM reading r
JOIN sensor s   ON s.sensor_id = r.sensor_id
JOIN equipment e ON e.equipment_id = s.equipment_id
ORDER BY s.sensor_id, r.recorded_at DESC;

4. Таблица уведомлений

CREATE TABLE notification (
    notification_id BIGSERIAL PRIMARY KEY,
    sensor_id       INTEGER NOT NULL REFERENCES sensor(sensor_id) ON DELETE CASCADE,
    reading_id      BIGINT REFERENCES reading(reading_id),          -- опционально: ссылка на конкретное показание-причину
    event_type      VARCHAR(50) NOT NULL,                           -- например: 'threshold_breach', 'sensor_failure'
    message         TEXT NOT NULL,                                  -- понятный текст для оператора
    severity        VARCHAR(20) NOT NULL CHECK (severity IN ('info', 'warning', 'critical')),
    is_acknowledged BOOLEAN NOT NULL DEFAULT FALSE,                -- подтвердил ли оператор
    acknowledged_at TIMESTAMPTZ,
    target_user     VARCHAR(100),                                  -- email / логин ответственного
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (sensor_id, created_at, event_type)                     -- чтобы не дублировать одинаковые события в одну секунду
);

CREATE INDEX idx_notification_sensor ON notification(sensor_id);
CREATE INDEX idx_notification_severity ON notification(severity);
CREATE INDEX idx_notification_ack ON notification(is_acknowledged);
CREATE INDEX idx_notification_created ON notification(created_at DESC);

Как её использовать: примеры
Создать уведомление при выходе за порог (вручную или из триггера):
INSERT INTO notification (sensor_id, reading_id, event_type, message, severity, target_user)
VALUES (
    123,                        -- sensor_id
    987654,                     -- reading_id (если есть конкретное показание)
    'threshold_breach',         -- event_type
    'Температура турбины превысила 600°C: 612.3°C',
    'critical',
    'engineer_shift_1@power.local'
);
Выбрать все непрочитанные критические уведомления с деталями оборудования:
SELECT
    n.notification_id,
    n.event_type,
    n.message,
    n.severity,
    e.name AS equipment,
    s.sensor_type,
    n.target_user,
    n.created_at
FROM notification n
JOIN sensor s ON s.sensor_id = n.sensor_id
JOIN equipment e ON e.equipment_id = s.equipment_id
WHERE n.is_acknowledged = FALSE
  AND n.severity = 'critical'
ORDER BY n.created_at DESC;
Отметить уведомление как прочитанное (подтверждение оператором):
UPDATE notification
SET is_acknowledged = TRUE,
    acknowledged_at = NOW()
WHERE notification_id = 12345;
