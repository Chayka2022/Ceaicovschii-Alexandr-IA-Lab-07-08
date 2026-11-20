# Lab 07-08: SVM și arbori de decizie

Решение лабораторных работ №7 и №8 по дисциплине IA на темы «Метод опорных векторов и ядра» и «Деревья решений».

Выполнил: Alexandr Ceaicovschii

## Содержимое репозитория

| Файл | Описание |
|---|---|
| `Ceaicovschii_Alexandr_Lab_7.ipynb` | Лабораторная 7: SVM и ядра (код, результаты, графики) |
| `Ceaicovschii_Alexandr_Lab_7.pdf` | PDF-версия лабораторной 7 |
| `Ceaicovschii_Alexandr_Lab_8.ipynb` | Лабораторная 8: деревья решений |
| `Ceaicovschii_Alexandr_Lab_8.pdf` | PDF-версия лабораторной 8 |
| `data/Wine_Quality_Data.csv` | Исходные данные для обеих работ |

## Данные

Набор Wine Quality: 6497 вин (4898 белых и 1599 красных), 11 химических свойств, оценка качества от 3 до 9 и цвет.

## Лабораторная 7: SVM и ядра

1. Целевая переменная «красное вино», парный график, корреляции признаков с цветом, два самых связанных признака (`total_sulfur_dioxide`, `volatile_acidity`) с `MinMaxScaler`.
2. Граница решения `LinearSVC` и влияние параметра `C`.
3. Функция для рисования границы решения, SVC с гауссовым ядром при разных `gamma` и `C`.
4. Время обучения SVC и Nystroem + `SGDClassifier` на исходных данных и на пятикратно увеличенных.

| Метод | 6 497 строк | 32 485 строк | Accuracy |
|---|---|---|---|
| SVC (rbf) | 513 мс | 5.7 с | 0.937 |
| Nystroem + SGD | 179 мс | 0.55 с | 0.857 |

## Лабораторная 8: деревья решений

1. Знакомство с данными, кодирование цвета.
2. Стратифицированное по качеству разбиение 70/30.
3. Дерево без ограничений: 143 узла, глубина 20, accuracy 0.9996 на train и 0.9862 на test.
4. `GridSearchCV` по глубине и `max_features`: дерево глубины 9 (105 узлов), accuracy 0.9856 на test.
5. Дерево регрессии для остаточного сахара: MSE на test 2.89–3.15 при дисперсии 21.45.
6. Визуализация деревьев через `sklearn.tree.plot_tree`.

## Запуск

Финальный прогон обеих работ выполнен в Google Colab с Intel® Extension for Scikit-learn (scikit-learn 1.6.1, pandas 2.2.3). Первые ячейки скачивают данные и устанавливают `scikit-learn-intelex`. Локально (без `sklearnex`, он не ставится на Apple Silicon) достаточно убрать первые две ячейки и строки с `patch_sklearn`:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Ceaicovschii_Alexandr_Lab_7.ipynb
```
