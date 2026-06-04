# Анализ вакансий HeadHunter

SQL-анализ и визуализация данных о вакансиях с платформы [hh.ru](https://hh.ru).

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-336791)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

📓 [Открыть ноутбук (nbviewer)](https://nbviewer.org/github/theKerimKerimov/headhunter-job-vacancy-analysis/blob/main/notebooks/headhunter_vacancy_analysis.ipynb)

## О проекте

Проект исследует рынок вакансий HeadHunter: распределение по регионам и отраслям, требования к навыкам, зарплатные вилки и активность работодателей. Включает дополнительный блок по влиянию опыта и региона на уровень зарплаты.

**Источник данных:** PostgreSQL-база с вакансиями hh.ru (таблицы `vacancies`, `employers`, `areas`, `industries`).

## Структура репозитория

```
├── notebooks/
│   └── headhunter_vacancy_analysis.ipynb   # основной ноутбук с анализом
├── requirements.txt                        # зависимости Python
├── .env.example                            # пример параметров подключения к БД
├── .gitignore
└── LICENSE
```

## Pipeline

| Этап | Содержание |
|------|------------|
| 1 | Предварительный анализ: масштаб базы, работодатели, регионы, отрасли |
| 2 | Детальный анализ вакансий: география, зарплаты, графики, опыт |
| 3 | Анализ работодателей: лидеры рынка, география, отрасли, Яндекс |
| 4 | Предметный анализ: вакансии в Data Science, навыки, зарплаты |
| + | Дополнительное исследование: зарплаты по региону и уровню опыта |

## Технологии

- Python 3.10+
- PostgreSQL, SQL
- Pandas, Matplotlib, Seaborn
- Jupyter Notebook

## Быстрый старт

### 1. Клонировать репозиторий

```bash
git clone https://github.com/theKerimKerimov/headhunter-job-vacancy-analysis.git
cd headhunter-job-vacancy-analysis
```

### 2. Создать виртуальное окружение и установить зависимости

```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux / macOS
pip install -r requirements.txt
```

### 3. Настроить подключение к базе данных

Скопируйте `.env.example` в `.env` и заполните параметры (файл `.env` — в **корне** репозитория):

```bash
copy .env.example .env       # Windows
# cp .env.example .env       # Linux / macOS
```

Переменные в `.env`:

| Переменная | Описание |
|------------|----------|
| `DBNAME` | Имя базы данных |
| `DB_USER` | Пользователь PostgreSQL |
| `DB_PASSWORD` | Пароль |
| `DB_HOST` | Хост сервера |
| `DB_PORT` | Порт (по умолчанию 5432) |

> Для воспроизведения анализа нужен доступ к PostgreSQL с данными вакансий hh.ru в описанной схеме.

Ноутбук автоматически ищет `.env` в **корне** репозитория, даже если Jupyter запущен из папки `notebooks/`.

### 4. Запустить ноутбук

```bash
jupyter notebook notebooks/headhunter_vacancy_analysis.ipynb
```

## Ключевые результаты

- ~49 000 вакансий от ~23 500 работодателей в 1 300+ регионах
- Лидеры по числу вакансий: Москва, Санкт-Петербург, Новосибирск
- Для Data Science наиболее востребованы Python и SQL/PostgreSQL
- Средняя зарплата DS с опытом 3–6 лет: ~243 000 ₽

## 👤 Автор

**Karim** · 2026

[![GitHub](https://img.shields.io/badge/GitHub-theKerimKerimov-181717?logo=github)](https://github.com/theKerimKerimov)<br>
[![Kaggle](https://img.shields.io/badge/Kaggle-kerimkerimov-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/kerimkerimov)<br>
[![LinkedIn](https://img.shields.io/badge/LinkedIn-kerim--kerimov-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kerim-kerimov-79323b400)<br>
[![LeetCode](https://img.shields.io/badge/LeetCode-KerimK-FFA116?logo=leetcode&logoColor=black)](https://leetcode.com/u/KerimK)<br>
[![Email](https://img.shields.io/badge/Email-k.kerimow%40yandex.ru-EA4335?logo=gmail&logoColor=white)](mailto:k.kerimow@yandex.ru)<br>
[![Telegram](https://img.shields.io/badge/Telegram-@theDagestani-26A5E4?logo=telegram&logoColor=white)](https://t.me/theDagestani)<br>

📍 Москва

## Лицензия

[MIT](LICENSE). Данные HeadHunter принадлежат правообладателю платформы; используются исключительно в аналитических целях.
