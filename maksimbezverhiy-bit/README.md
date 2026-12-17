//База данных: система мониторинга оборудования электростанции
//СУБД: PostgreSQL

//Список оборудования
CREATE TABLE equipment (
    equipment_id     SERIAL PRIMARY KEY,
    name             VARCHAR(100) NOT NULL,
    equipment_type   VARCHAR(50)  NOT NULL,   //turbine / generator / circulation_pump
                                              //heat_exchanger / cooling_system / steam_generator
    commissioned_at  DATE,
    is_running       BOOLEAN NOT NULL DEFAULT TRUE
);

//Эмулятор датчиков
CREATE TABLE sensor_emulator (
    emulator_id         SERIAL PRIMARY KEY,
    name                VARCHAR(100) NOT NULL,
    interval_ms         INTEGER NOT NULL CHECK (interval_ms > 0),          -- период опроса, мс
    failure_probability NUMERIC(5,4) NOT NULL CHECK (failure_probability BETWEEN 0 AND 1),
    is_active           BOOLEAN NOT NULL DEFAULT TRUE,
    started_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

//Датчики (одна таблица на все типы)
CREATE TABLE sensor (
    sensor_id       SERIAL PRIMARY KEY,
    equipment_id    INTEGER NOT NULL REFERENCES equipment(equipment_id) ON DELETE CASCADE,
    emulator_id     INTEGER NOT NULL REFERENCES sensor_emulator(emulator_id) ON DELETE CASCADE,
    sensor_type     VARCHAR(30) NOT NULL CHECK (sensor_type IN (
                        'temperature', 'vibration', 'rotation_speed',
                        'voltage', 'frequency', 'pressure',
                        'water_flow', 'water_level')),
    unit            VARCHAR(20) NOT NULL,
    threshold_value NUMERIC(12,4),          //порог для детекции аномалий
    is_virtual      BOOLEAN NOT NULL DEFAULT TRUE,
    UNIQUE (equipment_id, sensor_type)      //на каждой единице оборудования один датчик каждого типа
);

//Справочник допустимых датчиков и рабочих границ
CREATE TABLE allowed_sensor_types (
    equipment_type VARCHAR(50) NOT NULL,
    sensor_type    VARCHAR(30) NOT NULL,
    min_value      NUMERIC(12,4),
    max_value      NUMERIC(12,4),
    PRIMARY KEY (equipment_type, sensor_type)
);

//Показания датчиков
CREATE TABLE reading (
    reading_id  BIGSERIAL PRIMARY KEY,
    sensor_id   INTEGER NOT NULL REFERENCES sensor(sensor_id) ON DELETE CASCADE,
    value       NUMERIC(15,6) NOT NULL,
    unit        VARCHAR(20) NOT NULL,
    recorded_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    is_anomaly  BOOLEAN NOT NULL DEFAULT FALSE
);

//Индексы для быстрой выборки
CREATE INDEX idx_sensor_equipment ON sensor(equipment_id);
CREATE INDEX idx_sensor_emulator  ON sensor(emulator_id);
CREATE INDEX idx_reading_sensor   ON reading(sensor_id, recorded_at);
CREATE INDEX idx_reading_anomaly  ON reading(is_anomaly) WHERE is_anomaly;

//2 Наполнение данными
//Оборудование из списка
INSERT INTO equipment (name, equipment_type) VALUES
    ('Паровая турбина',         'turbine'),
    ('Электрический генератор', 'generator'),
    ('Циркуляционный насос',    'circulation_pump'),
    ('Теплообменник',           'heat_exchanger'),
    ('Система охлаждения',      'cooling_system'),
    ('Парогенератор',           'steam_generator');

//Допустимые типы датчиков с рабочими границами
INSERT INTO allowed_sensor_types (equipment_type, sensor_type, min_value, max_value) VALUES
    ('turbine',         'temperature',    20,    600),    //°C
    ('turbine',         'vibration',       0,     11.2),   //мм/с
    ('turbine',         'rotation_speed',  0,   3600),     //об/мин
    ('generator',       'temperature',    20,    150),
    ('generator',       'voltage',         0,  27000),     //В
    ('generator',       'frequency',      49,     51),     //Гц
    ('circulation_pump','pressure',        0,     25),     //бар
    ('circulation_pump','temperature',     0,    120),
    ('circulation_pump','vibration',       0,      7.1),
    ('heat_exchanger',  'temperature',     0,    300),
    ('heat_exchanger',  'pressure',        0,     40),
    ('cooling_system',  'temperature',     0,     60),
    ('cooling_system',  'pressure',        0,     10),
    ('cooling_system',  'water_flow',      0,   2000),     //м³/ч
    ('steam_generator', 'temperature',     0,    550),
    ('steam_generator', 'pressure',        0,    140),     //бар
    ('steam_generator', 'water_level',     0,   1000);     //мм

//Эмуляторы датчиков
INSERT INTO sensor_emulator (name, interval_ms, failure_probability, is_active) VALUES
    ('Эмулятор термодатчиков',     1000, 0.0100, TRUE),
    ('Эмулятор вибродатчиков',      500, 0.0500, TRUE),
    ('Эмулятор датчиков давления',  500, 0.0300, TRUE),
    ('Эмулятор электропараметров', 1000, 0.0200, TRUE),
    ('Эмулятор датчиков расхода',   500, 0.0100, TRUE);

// Датчики: пример для паровой турбины
INSERT INTO sensor (equipment_id, emulator_id, sensor_type, unit, threshold_value, is_virtual)
SELECT e.equipment_id, em.emulator_id, st.sensor_type, st.unit, NULL, TRUE
FROM (SELECT equipment_id FROM equipment WHERE equipment_type = 'turbine') e
CROSS JOIN (VALUES
    ('temperature',    '°C'),
    ('vibration',      'мм/с'),
    ('rotation_speed', 'об/мин')
) AS st(sensor_type, unit)
JOIN sensor_emulator em ON em.is_active = TRUE;


//3 Проверка и типовые запросы
//Все датчики по каждой единице оборудования
SELECT e.name AS equipment, s.sensor_type, s.unit
FROM equipment e
JOIN sensor s ON s.equipment_id = e.equipment_id
ORDER BY e.equipment_id, s.sensor_type;

//Проверка соответствия схеме (нет ли лишних датчиков)
SELECT s.sensor_id, e.name AS equipment, s.sensor_type
FROM sensor s
JOIN equipment e ON e.equipment_id = s.equipment_id
LEFT JOIN allowed_sensor_types a
       ON a.equipment_type = e.equipment_type AND a.sensor_type = s.sensor_type
WHERE a.equipment_type IS NULL;          //результат пуст = всё в порядке

//Последние показания по каждому датчику
SELECT DISTINCT ON (s.sensor_id)
       e.name AS equipment, s.sensor_type, r.value, r.unit, r.recorded_at
FROM reading r
JOIN sensor s ON s.sensor_id = r.sensor_id
JOIN equipment e ON e.equipment_id = s.equipment_id
ORDER BY s.sensor_id, r.recorded_at DESC;
