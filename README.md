# Bank Marketing Analysis

Анализ данных маркетинговой кампании португальского банка.
Цель — предсказать, откроет ли клиент депозит, и выявить
ключевые факторы влияющие на это решение.

## Структура проекта

```

bank-marketing-analysis/
├── notebooks/
│   ├── 01\_EDA.ipynb
│   ├── 02\_SQL\_analysis.ipynb
│   └── 03\_ML\_model.ipynb
├── data/
│   └── bank.csv
├── requirements.txt
└── README.md

```

## Данные

Источник: Bank Marketing Dataset (Kaggle)
11 162 строки, 17 признаков
Целевая переменная: deposit (yes/no)
Скачать датасет: https://www.kaggle.com/datasets/janiobachmann/bank-marketing-dataset

## Ключевые инсайты

* Duration — главный фактор: клиенты открывшие депозит
разговаривали в среднем в 2.6 раза дольше отказавших
* Студенты и пенсионеры конвертируются лучше всего (74.7% и 66.3%)
* Оптимальное число звонков — не более 2-3, после 5 конверсия
стремится к нулю
* Лучшие месяцы для обзвона — декабрь и март (конверсия 90%+)
* Клиенты без кредитов и ипотеки конвертируются в 1.6 раза лучше

## Результаты модели

|Модель|ROC-AUC (test)|ROC-AUC (cv)|Recall|
|-|-|-|-|
|Logistic Regression|0.89|—|0.79|
|Random Forest|0.91|0.86|0.88|

Random Forest выбран как основная модель.
Кросс-валидация выявила лёгкое переобучение —
реальная сила модели ближе к 0.86.

## Ограничения

Duration известна только после звонка — использовать
её для предсказания до звонка нельзя. Без duration
ROC-AUC вероятно снизится до 0.80-0.82.

## Стек

<<<<<<< HEAD
Python, Pandas, NumPy, Scikit-learn, Matplotlib,
Seaborn, SQLite

=======
Python, Pandas, NumPy, Scikit-learn, Matplotlib, 
Seaborn, SQLite
>>>>>>> 53a368b3c1b0823f13db288441457731e3a30251
