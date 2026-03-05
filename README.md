![Python](https://img.shields.io/badge/Python-3.8+-blue)
![AWS](https://img.shields.io/badge/AWS-SageMaker-orange)
![MLflow](https://img.shields.io/badge/MLflow-Tracking-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

# Automated ML Retraining Pipeline with SageMaker

## Overview

This project implements an automated ML training and retraining pipeline using **Amazon SageMaker Pipelines**.  
The pipeline reads data from Amazon S3, runs preprocessing, training, and evaluation steps, and then registers the best model in **SageMaker Model Registry**.

All runs are tracked in **MLflow**, enabling experiment comparison and model versioning.

## Architecture

High-level flow:

1. New or updated training data is stored in an S3 bucket.
2. A SageMaker Pipeline is started (manually or via a trigger).
3. Pipeline steps:
   - Preprocess data
   - Train a model
   - Evaluate metrics
   - Register the model in SageMaker Model Registry if metrics meet a threshold
4. MLflow logs metrics, parameters, and artifacts for each run.

![Architecture](infra/architecture-diagram.png)

## Tech Stack

- Amazon SageMaker Pipelines
- SageMaker Model Registry
- Amazon S3, IAM
- MLflow (experiment tracking)
- Python, boto3, sagemaker SDK

## Repository Structure

```bash
pipelines/           # SageMaker Pipeline definition
src/                 # Training, preprocessing, evaluation code
mlflow/              # MLflow configuration
config/              # Pipeline/configuration settings
infra/               # Infra/IAM/S3 setup notes or scripts
notebooks/           # Optional exploratory notebooks
.github/workflows/   # Optional GitHub Actions to run the pipeline
