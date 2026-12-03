# ShopFast AI — Sistema Integral de Recomendación Empresarial (EFT — ITY1102)

Repositorio oficial del **Equipo N° 5** (*Araceli Salgado y Andrés Concha*) para la **Evaluación Final Transversal (EFT)** de *Arquitectura de Sistemas de Inteligencia Artificial* (ITY1102 — Duoc UC, Docente: Ricardo Alberto Aravena Videla).

## Resumen de la Arquitectura Final (arc42 + C4)
- **Modelo ML Real (`ml/train_model.py`, `data/generate_dataset.py`):** `GradientBoostingClassifier` (`scikit-learn`) entrenado sobre 20.000 interacciones y catálogo de 240 productos tecnológicos en 8 categorías (`Accuracy 84,23%`, `Precision 86,42%`, `Recall 92,97%`, `F1-Score 89,58%`, `ROC-AUC 89,58%`).
- **API REST Empresarial (`app/main.py`):** FastAPI + OpenAPI 3.1 (`/docs`), autenticación `X-API-Key`, Rate Limiting (`429`), anonimización `SHA-256 + salt` (Ley N° 19.628), caché TTL en memoria, **Circuit Breaker** con fallback heurístico (`< 8 ms`), correlación (`X-Correlation-ID`) y observabilidad RED (`/metrics`, `/health`).
- **Comunicación Distribuida (`app/messaging.py`, `worker/event_worker.py`):** mensajería asíncrona desacoplada compatible con **Amazon SQS**, **RabbitMQ** y cola local persistente.
- **Plataforma AIaaS AWS SageMaker (`sagemaker/`):** contrato de inferencia (`inference.py`) y script de despliegue automatizado (`deploy_sagemaker.py`) con Application Auto Scaling (1–4 instancias).
- **Dashboard Interactivo (`dashboard/app.py`):** interfaz Streamlit conectada en vivo a la API para recomendaciones interpretables, métricas del modelo y observabilidad RED.
- **CI/CD Automatizado (`.github/workflows/ci-cd.yml`):** pipeline GitHub Actions en 3 etapas: *Build/Lint/Pytest (12 pruebas)* → *Docker Multi-Stage Build & Smoke Test* → *Deploy a AWS EC2 con verificación `/health` y rollback automático*.
- **Seguridad Perimetral y Contenedores:** `Dockerfile` Multi-Stage no privilegiado, `docker-compose.yml` y `nginx/nginx.conf` (TLS 1.3 + rate limiting perimetral).

## Ejecución Rápida Local
```bash
# 1. Instalar dependencias
pip install -r requirements-dev.txt

# 2. Generar dataset y entrenar modelo real
python -m data.generate_dataset
python -m ml.train_model

# 3. Ejecutar suite de 12 pruebas automatizadas (unitarias, integración, seguridad, E2E)
pytest -v tests/test_api_and_model.py

# 4. Iniciar API REST (puerto 8000) y Dashboard Streamlit (puerto 8501)
uvicorn app.main:app --host 0.0.0.0 --port 8000
streamlit run dashboard/app.py --server.port 8501
```

## Despliegue en AWS / Docker Compose
```bash
docker compose up --build -d
# API Swagger: http://<EC2-OR-ALB>/docs
# Dashboard:   http://<EC2-OR-ALB>:8501
# Métricas:    http://<EC2-OR-ALB>/metrics
```
