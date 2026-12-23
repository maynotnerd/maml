# Методы и алгоритмы машинного обучения

## Клонирование репозитория

```bash
git clone https://github.com/maynotnerd/maml.git
cd maml
```

Поместите файлы `train.csv` и `test.csv` из Kaggle в папку `data/`.

## Виртуальное окружение

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Запуск

```bash
jupyter nbconvert --execute --to webpdf --allow-chromium-download --ExecutePreprocessor.timeout=300 solution.ipynb
```

В корне проекта появятся `submission.csv` с прогнозами и `solution.pdf` с кодом, графиками и результатами.
