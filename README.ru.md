### Привет, я Анастасия

[English version](README.md)

Меняю профессию: раньше спортивный тренинг и поддержка клиентов, теперь data science. Ищу **удалённую работу: Junior Data Analyst / Data Scientist / ML Engineer**. Мне нравятся проекты, где первый вопрос звучит так: «Можно ли верить этому числу?»

## Главное

[![Дашборд продаж Olist](https://raw.githubusercontent.com/nastkalugi3/product-analytics-sql-ab/main/reports/figures/olist_dashboard_preview.png)](https://nastkalugi3.github.io/product-analytics-sql-ab/reports/dashboard/olist_dashboard.html)

**[Открыть живой дашборд](https://nastkalugi3.github.io/product-analytics-sql-ab/reports/dashboard/olist_dashboard.html)**: продажи и операции бразильского маркетплейса на одной странице. Сначала требования, затем по одному SQL-запросу на каждый блок, и только потом сама страница.

## Проекты

| Проект | О чём | Результат | Стек |
|---|---|---|---|
| [product-analytics-sql-ab](https://github.com/nastkalugi3/product-analytics-sql-ab) | SQL-аналитика, полный процесс A/B-теста и дашборд выше | У заказов с опозданием (6,79%) средняя оценка 2,27 против 4,29 у доставленных вовремя. В данных A/B-теста (13,98 млн пользователей) проверка баланса показала, что воздействие зависит от признаков (8 из 8 категориальных): знак эффекта устойчив, а его величину определить нельзя | SQL (DuckDB), Python, бутстрэп, CUPED |
| [criteo-uplift-targeting](https://github.com/nastkalugi3/criteo-uplift-targeting) | Кому отправлять сообщение? Uplift-модели против обычной модели отклика на рандомизированном эксперименте с 13,98 млн пользователей; решения записаны до обучения | Если писать 10% пользователей, uplift-модель даёт 621 дополнительный визит на 100 тыс. пользователей против 526 (+96, 95% ДИ 70–126). При 20% и 30% модели равны, так что усложнение окупается только при маленьком бюджете | LightGBM, S/T/X/DR-learner, Qini, бутстрэп |
| [kedo-employer-registry](https://github.com/nastkalugi3/kedo-employer-registry) | Реестр работодателей России от 2 000 сотрудников и использование кадрового ЭДО (кейс WEI Group для Нетологии, этап 1): конвейер из открытых данных, свидетельства со ссылками на источники и [живой дашборд](https://datalens.yandex/cu1kv4i9oubwu) | 590 компаний из открытых данных ФНС и DaData (469 действующих). Признаки внедрения есть у 11 из 18 целевых групп (61,1%, 95% ДИ 39–80%); это целевой пилот, а не доля рынка. Полный объём оценён в 39–391 человеко-день. Конвейер повторяется офлайн: 71 тест, 29 результатов сверяются по SHA-256 | Python, pandas, DaData API, Yandex DataLens, GitHub Actions |
| [rag-pdf-qa](https://github.com/nastkalugi3/rag-pdf-qa) | Вопрос к PDF и ответ с фрагментами-источниками; качество поиска измерено на тестовом наборе | Гибридный поиск находит нужный фрагмент в первых четырёх для 86% из 29 отложенных вопросов (95% ДИ 72–97%) против 34% у первой версии. Преимущество перед обычным BM25 (76%) не доказано. Вопросы подготовлены с помощью ИИ и ещё не проверены человеком; качество ответов не измерено | ChromaDB, эмбеддинги E5, BM25, Streamlit, Docker, CI |
| [customer-churn-api](https://github.com/nastkalugi3/customer-churn-api) | Модель оттока клиентов в виде протестированного API в контейнере | ROC-AUC 0,867 на отложенной выборке и 0,867 ± 0,006 на 5-fold CV. Это крепкий базовый вариант: порог не подобран, проверено одно семейство моделей | scikit-learn, FastAPI, Docker, pytest, CI |
| [forklift-market-forecast](https://github.com/nastkalugi3/forklift-market-forecast) | Квартальный прогноз рынка для производителя (кейс Нетологии) с проверкой на истории | Честный результат: простое «повторить последний квартал» оказалось точнее выбранной модели (ошибка по рынку 26,3% против 29,2%), а модель завышала прогноз в среднем на 34%. Поэтому для плана рекомендована нижняя часть интервала | Python, ETS/ARX, Chronos-2 |
| RSNA Knee MRI (Kaggle, 2026, код пока не опубликован) | Поиск патологий на МРТ колена (несколько меток): валидация по пациентам, разметка из заключений рентгенологов | Собственная модель: AUC 0,918 на private leaderboard. Лучшая отправка, ансамбль публичных моделей других участников: 0,942, 1839-е место из 6299. У первого места 0,960 | PyTorch, timm, 2.5D-модели |
| [kaggle-playground-s6e9](https://github.com/nastkalugi3/kaggle-playground-s6e9) | Соревнование на табличных данных: target encoding без утечек и ранговый бленд GBDT-моделей и TabM | Private LB 0,94504, 1236-е место из 3575 (топ-35%) | CatBoost, XGBoost, LightGBM |
| [claude-agent-team](https://github.com/nastkalugi3/claude-agent-team) | Мультиагентная система на Claude Code: 18 агентов и дирижёр, отдельные проверяющие для кода, фактов и планов | В реальном запуске независимая проверка нашла утечку данных из будущего в бэктесте до публикации | Claude Code |

## Навыки

**Python** (pandas, NumPy, scikit-learn, PyTorch) · **SQL** (CTE, оконные функции, когорты) · **A/B-тесты** (мощность, SRM, бутстрэп, CUPED, uplift-моделирование) · **ML** (градиентный бустинг, временные ряды, валидация без утечек) · **LLM** (RAG, оценка качества поиска) · **Инженерия** (FastAPI, Docker, pytest, GitHub Actions, Git)

## Сейчас

Учусь на программе Data Scientist в Нетологии (выпуск весной 2027 года), участвую в соревнованиях Kaggle и ищу удалённую junior-позицию. Английский: B1, техническую документацию читаю самостоятельно.

## Контакты

[LinkedIn](https://www.linkedin.com/in/anastasia-kalugina-089448444/) · [Kaggle](https://www.kaggle.com/nastijakalugina) · [nastija.av@gmail.com](mailto:nastija.av@gmail.com) · Telegram [@nastija_av](https://t.me/nastija_av)
