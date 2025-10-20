# 🌩️ Cloud-Native-MLOps-System

> An end-to-end **MLOps pipeline** integrating **MLflow**, **DVC**, and **AWS CI/CD** for automated training, evaluation, and deployment of ML models.

---

## 📝 Table of Contents

* [About](#about)
* [Features](#features)
* [Architecture](#architecture)
* [Installation](#installation)
* [Usage](#usage)
* [CI/CD & AWS Deployment](#cicd--aws-deployment)
* [Contributing](#contributing)
* [License](#license)

---

## 📌 About

This repository demonstrates a **cloud-native, automated ML pipeline**:

* Ingests and prepares data.
* Trains ML models using configurable parameters.
* Evaluates models and logs metrics to MLflow.
* Version controls datasets and models using **DVC**.
* Automates CI/CD and deployment on **AWS** using GitHub Actions, Docker, ECR, and EC2.

---

## ✨ Features

* MLflow integration for experiment tracking
* DVC integration for dataset and model versioning
* Modular pipeline stages: data ingestion → model preparation → training → evaluation
* Configurable hyperparameters via `params.yaml`
* CI/CD pipelines for automated testing and deployment
* AWS deployment with Docker containers

---

## 🏗️ Architecture

```text
[Data Ingestion] --> [Prepare Base Model] --> [Training] --> [Evaluation] --> [MLflow Logging]
                                   |
                                  DVC
                                   |
                               Versioned Artifacts
```

* **MLflow**: Logs parameters, metrics, and models.
* **DVC**: Tracks datasets and model artifacts.
* **AWS CI/CD**: Automates testing, image build, and deployment.

---

## ⚙️ Installation

1. Clone the repository:

```bash
git clone https://github.com/PradyumnaRaghavendra/Cloud-Native-MLOps-System.git
cd Cloud-Native-MLOps-System
```

2. Create conda environment:

```bash
conda create -n cnncls python=3.11 -y
conda activate cnncls
```

3. Install requirements:

```bash
pip install -r requirements.txt
```

---

## 🚀 Usage

1. Run MLflow UI:

```bash
mlflow ui
```

2. Initialize DVC and reproduce pipeline:

```bash
dvc init
dvc repro
dvc dag
```

3. Run the app locally:

```bash
python app.py
```

---

## 📦 CI/CD & AWS Deployment

* GitHub Actions workflow handles **linting, testing, building Docker images, and deployment to AWS EC2 via ECR**.
* AWS credentials are stored securely in **GitHub Secrets**.
* Deployment steps include:

  1. Build Docker image.
  2. Push to AWS ECR.
  3. Launch EC2 and pull the image.
  4. Run container to serve the ML model.

---

## 🤝 Contributing

* Fork the repo, create a branch, and submit pull requests.
* Make sure all commits are authored with your Git config.

---

## 📄 License

MIT License © 2025 **Pradyumna Raghavendra**
