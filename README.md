# Smart Community Health & Water-Borne Disease Early Warning System

This project aims to build an ML + DevOps based early warning system 
that predicts outbreaks of water-borne diseases using environmental, 
water-quality, and community health data.

## Main Technologies
- Python, pandas, sklearn
- FastAPI backend
- Docker & Kubernetes
- DVC for data versioning
- MLflow for model tracking
- Prometheus + Grafana for monitoring

## Folder Structure
- data/ → raw + processed datasets
- src/ → ingestion, feature engineering, training, serving
- notebooks/ → EDA & experiments
- api/ → FastAPI code
- k8s/ → Kubernetes manifests
- docs/ → reports, diagrams
