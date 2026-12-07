# Network Degradation Prediction

Учебный проект: прогнозирование поведения пользователей и активности базовых станций.

[Условие](<ML Engineer — Predictive Network Degradation & Root Cause.md>)

Подготовка данных — [00_prepare_data.ipynb](notebooks/00_prepare_data.ipynb): скачивает датасет по ссылке из задания и создаёт общие таблицы для ноутбуков `01`–`05`.

Перед запуском ноутбуков `01`–`05` выполните `00_prepare_data.ipynb` целиком (Restart & Run All): 
он создаст `data/processed/sessions.parquet`, `transitions.parquet` и `tower_hourly.parquet`,
которые читают остальные ноутбуки. 
После подготовки данных каждый ноутбук `01`–`05` запускается независимо от других.

Исходные и обработанные данные хранятся локально в `data/` и не входят в Git.
