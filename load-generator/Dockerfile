FROM python:3.9-slim

WORKDIR /app

COPY load_generator.py .

RUN pip install --no-cache-dir requests

ENV TARGET="http://javabenchmarkapp:8080/primecheck"
ENV FREQUENCY="1"

CMD ["python", "load_generator.py"]