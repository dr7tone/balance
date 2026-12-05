FROM python:3.12-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    DATABASE_URL=sqlite:///./balance.db \
    REDIS_URL= \
    SECRET_KEY=change-me

COPY requirements.txt .
RUN pip install -i https://pypi-mirror.gitverse.ru/simple --trusted-host pypi-mirror.gitverse.ru --default-timeout=1000 --no-cache-dir -r requirements.txt

COPY app ./app

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
