# Uplift-моделирование

Проект по uplift-моделированию на датасете Criteo Uplift Prediction Dataset.

## Датасет
- Оригинальная страница датасета: https://www.kaggle.com/datasets/arashnic/uplift-modeling

Полный датасет большой, поэтому, чтобы воспроизвести
результаты на полном датасете, скачайте и распакуйте файл в корень проекта, а
затем укажите путь в `uplift.ipynb`:

```python
DATA_PATH = "criteo-uplift-v2.1.csv"
SAMPLE_SIZE = None
```

Для быстрого локального запуска можно использовать сэмпл, загруженный в проект.

```python
DATA_PATH = "criteo-uplift-v2.1-10000.csv"
SAMPLE_SIZE = None
```