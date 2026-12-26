![Анастасия Калугина, Data Scientist и аналитик данных](assets/banner.ru.png)

### Привет, я Анастасия

[English version](README.md)

Меняю профессию: раньше спортивный тренинг и поддержка клиентов, теперь data science. Ищу **удалённую работу: Junior Data Analyst / Data Scientist / ML Engineer**. Мне нравятся проекты, где первый вопрос звучит так: «Можно ли верить этому числу?»

## Главное

[![Дашборд продаж Olist](https://raw.githubusercontent.com/nastkalugi3/product-analytics-sql-ab/main/reports/figures/olist_dashboard_preview.png)](https://nastkalugi3.github.io/product-analytics-sql-ab/reports/dashboard/olist_dashboard.html)

**[Открыть живой дашборд](https://nastkalugi3.github.io/product-analytics-sql-ab/reports/dashboard/olist_dashboard.html)**: продажи и операции бразильского маркетплейса на одной странице. Сначала требования, затем по одному SQL-запросу на каждый блок, и только потом сама страница.

## Проекты

| Проект | О чём | Результат | Стек |
|---|---|---|---|
| [clickhouse-product-analytics](https://github.com/nastkalugi3/clickhouse-product-analytics) | Почему изменилась выручка? Небольшое хранилище на 885 тыс. реальных событий магазина: загрузка по дням, модели с тестами, предупреждения о метриках и дашборд в Superset | Весь рост выручки января (+88%) дали видеокарты | ClickHouse, dbt, Airflow, Superset, Docker, CI |
| [product-analytics-sql-ab](https://github.com/nastkalugi3/product-analytics-sql-ab) | SQL-аналитика, полный процесс A/B-теста и дашборд выше | Средняя оценка заказа с опозданием 2,27 против 4,29 вовремя | SQL (DuckDB), Python, бутстрэп, CUPED |
| [criteo-uplift-targeting](https://github.com/nastkalugi3/criteo-uplift-targeting) | Кому отправлять сообщение? Uplift-модели против обычной модели отклика на рандомизированном эксперименте с 13,98 млн пользователей; решения записаны до обучения | 621 против 526 доп. визитов на 100 тыс. при охвате 10%; при 20–30% равенство | LightGBM, S/T/X/DR-learner, Qini, бутстрэп |
| [knee-mri-abnormality-detection](https://github.com/nastkalugi3/knee-mri-abnormality-detection) | Двенадцать находок на МРТ колена (Kaggle RSNA, 2026): путь от файлов DICOM до предсказаний, две версии 2.5D-сети на публичных метках из заключений, разбор ошибок по каждой находке | Собственная модель: private AUC 0,918 (первое место 0,960) | PyTorch, timm, DICOM, pytest, CI |
| [kedo-employer-registry](https://github.com/nastkalugi3/kedo-employer-registry) | Реестр работодателей России от 2 000 сотрудников и использование кадрового ЭДО (кейс WEI Group для Нетологии, этап 1): конвейер из открытых данных, свидетельства со ссылками на источники и [живой дашборд](https://datalens.yandex/cu1kv4i9oubwu) | Пилотный реестр на 590 компаний; признаки внедрения у 11 из 18 групп, это не доля рынка | Python, pandas, DaData API, Yandex DataLens, GitHub Actions |
| [rag-pdf-qa](https://github.com/nastkalugi3/rag-pdf-qa) | Вопрос к PDF и ответ с фрагментами-источниками; качество поиска измерено на тестовом наборе | Нужный фрагмент в топ-4 для 86% из 29 вопросов, составленных с помощью ИИ | ChromaDB, эмбеддинги E5, BM25, Streamlit, Docker, CI |
| [customer-churn-api](https://github.com/nastkalugi3/customer-churn-api) | Модель оттока клиентов в виде протестированного API в контейнере | ROC-AUC 0,873; при выбранном пороге находит 81% уходящих клиентов | CatBoost, scikit-learn, FastAPI, Docker, pytest, CI |
| [forklift-market-forecast](https://github.com/nastkalugi3/forklift-market-forecast) | Квартальный прогноз рынка для производителя (кейс Нетологии) с проверкой на истории | Прогноз по последнему кварталу оказался точнее моей модели (ошибка 26,3% против 29,2%) | Python, ETS/ARX, Chronos-2 |
| [kaggle-playground-s6e9](https://github.com/nastkalugi3/kaggle-playground-s6e9) | Соревнование на табличных данных: target encoding без утечек и ранговый бленд GBDT-моделей и TabM | Private LB 0,945, место 1236 из 3575 (синтетические данные) | CatBoost, XGBoost, LightGBM |
| [claude-agent-team](https://github.com/nastkalugi3/claude-agent-team) | Мультиагентная система на Claude Code: 18 агентов и дирижёр, отдельные проверяющие для кода, фактов и планов | Независимая проверка нашла утечку из будущего до публикации | Claude Code |

## Навыки

**Python** (pandas, NumPy, scikit-learn, PyTorch) · **SQL** (CTE, оконные функции, когорты) · **Стек данных** (ClickHouse, dbt, Airflow, Superset) · **A/B-тесты** (мощность, SRM, бутстрэп, CUPED, uplift-моделирование) · **ML** (градиентный бустинг, временные ряды, валидация без утечек) · **LLM** (RAG, оценка качества поиска) · **Инженерия** (FastAPI, Docker, pytest, GitHub Actions, Git)

## Сейчас

Учусь на программе Data Scientist в Нетологии (выпуск весной 2027 года), участвую в соревнованиях Kaggle и ищу удалённую junior-позицию. Английский: B1, техническую документацию читаю самостоятельно.

## Контакты

[LinkedIn](https://www.linkedin.com/in/anastasia-kalugina-089448444/) · [Kaggle](https://www.kaggle.com/nastijakalugina) · [nastija.av@gmail.com](mailto:nastija.av@gmail.com) · Telegram [@nastija_av](https://t.me/nastija_av)
