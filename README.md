# Эффект программы лояльности

Сколько выручки принесла магазинам программа лояльности, если отделить её вклад от общего роста: метод Difference-in-Differences на Python.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![statsmodels](https://img.shields.io/badge/statsmodels-4B5563?style=flat-square) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

[Открыть ноутбук](loyalty_program_did.ipynb)

![Средняя выручка двух групп до и после запуска](images/did-effect.png)

## Задача

Компания запустила программу в части магазинов, остальные работали без неё. Нужно оценить, привела ли программа к росту выручки.

## Главные выводы

| Показатель | Значение |
|---|---|
| Чистый эффект программы | **+35,74 доллара** к месячной выручке магазина |
| Статистическая значимость | p < 0,001 |
| 95% доверительный интервал | от 16,4 до 55,1 доллара |
| Рост контрольной группы за то же время | +19,89 доллара |
| Разница групп до запуска | −2,82 доллара, незначима (p = 0,685) |

**Вывод:** программа дала дополнительный рост сверх естественного временного тренда.

## Как сделан анализ

1. **Факторы выручки.** Регрессия на возраст и доход посетителей: оба значимы, вместе объясняют 43% вариации.
2. **Difference-in-Differences.** Добавлено взаимодействие «магазин с программой × период после запуска», его коэффициент и есть чистый эффект.
3. **График.** Средняя выручка двух групп до и после запуска.

```python
df["intersection"] = df["Новый_Маркетинг"] * df["После_Обновления"]
X = sm.add_constant(df[["Новый_Маркетинг", "После_Обновления", "intersection"]])
model = sm.OLS(df["Выручка_Магазина"], X).fit()
```

В данных 200 наблюдений, по 50 в каждой группе до и после запуска.

## Как запустить

```bash
pip install pandas statsmodels matplotlib jupyter
jupyter notebook loyalty_program_did.ipynb
```

Для запуска нужен файл `DID_test.csv`, в репозиторий он не входит. Результаты сохранены в ноутбуке.

---

Анализ, код и выводы выполнены мной. Оформление ноутбука и README подготовлены с помощью Claude.

**Автор:** Акбаян Молдашова, аналитик данных · [другие проекты](https://github.com/akbayan4work-cyber?tab=repositories)
