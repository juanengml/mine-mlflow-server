# mlflow/Dockerfile
FROM ghcr.io/mlflow/mlflow:v2.14.1

# Driver do Postgres + utilitários úteis
RUN pip install --no-cache-dir \
    psycopg2-binary==2.9.9

# (opcional) se quiser fixar sqlalchemy/psycopg:
# RUN pip install --no-cache-dir "sqlalchemy<2.0"  # se sua org exigir
