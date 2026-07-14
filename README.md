# 🌌 Gravitational Waves Catalog

Небольшой проект для загрузки открытого каталога гравитационно-волновых событий в ClickHouse и их исследования в интерактивном Streamlit-дашборде.

Источник данных — [GWOSC](https://gwosc.org/): каталог подтверждённых событий GWTC-1. Для каждого события проект сохраняет массы компонентов, расстояние, красное смещение, SNR и тип слияния.

## Что внутри

| Файл | Назначение |
| --- | --- |
| `load.py` | Скачивает каталог GWOSC, классифицирует слияния и загружает их в ClickHouse. |
| `dashboard.py` | Запускает интерактивный дашборд Streamlit. |
| `clickhouse_docker.sh` | Поднимает ClickHouse в Docker. |
| `check_connection.sh` | Проверяет, что HTTP-интерфейс ClickHouse доступен. |

Типы слияний определяются по массам объектов:

- `BBH` — две чёрные дыры;
- `BNS` — две нейтронные звезды;
- `NSBH` — нейтронная звезда и чёрная дыра.

> Классификация учебная: объект с массой меньше `3 M☉` считается нейтронной звездой.

## Быстрый старт

### 1. Требования

- Python 3.10+;
- Docker;
- доступ в интернет, чтобы скачать каталог GWOSC.

Создайте и активируйте виртуальное окружение, затем установите зависимости:

```bash
python3 -m venv venv
source venv/bin/activate
pip install requests clickhouse-driver streamlit pandas
```

### 2. Запуск ClickHouse

Сделайте скрипты исполняемыми и поднимите контейнер:

```bash
chmod +x clickhouse_docker.sh check_connection.sh
./clickhouse_docker.sh
./check_connection.sh
```

Ожидаемый ответ проверки — `Ok.`. ClickHouse будет доступен на портах `8123` (HTTP) и `9000` (нативный протокол).

Чтобы посмотреть логи контейнера:

```bash
docker logs -f gw-clickhouse
```

Чтобы остановить и позже снова запустить его:

```bash
docker stop gw-clickhouse
docker start gw-clickhouse
```

### 3. Создание базы и таблицы

Выполните SQL в клиенте контейнера:

```bash
docker exec -it gw-clickhouse clickhouse-client --user default --password clickhouse
```

```sql
CREATE DATABASE IF NOT EXISTS gw;

CREATE TABLE gw.events (
    common_name          String,
    gps                  Float64,
    mass_1_source        Nullable(Float32),
    mass_2_source        Nullable(Float32),
    total_mass_source    Nullable(Float32),
    network_snr          Nullable(Float32),
    luminosity_distance  Nullable(Float32),
    redshift             Nullable(Float32),
    catalog              Nullable(String),
    merger_type          String,
    _loaded_at           DateTime DEFAULT now()
) ENGINE = MergeTree()
ORDER BY common_name;
```

Выйдите из клиента командой `exit`.

### 4. Загрузка данных и дашборд

```bash
python load.py
streamlit run dashboard.py
```

После запуска откройте адрес, который напечатает Streamlit (обычно `http://localhost:8501`). Скрипт `load.py` перед загрузкой очищает `gw.events`, поэтому его можно безопасно запускать повторно.


## Лицензия

Учебный проект. Перед публичным переиспользованием добавьте подходящую лицензию, например MIT.
